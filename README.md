# OnixApi — colección Bruno

Abrir esta carpeta en Bruno como colección YAML/OpenCollection 1.0.0.
Backend: `../APIOnix`, NestJS y Prisma. El contrato HTTP vigente está en
Swagger: http://localhost:3000/api/v1/docs; JSON: http://localhost:3000/api/v1/openapi.json.
Reglas funcionales: [`APIOnix/docs/funcionalidad/`](../APIOnix/docs/funcionalidad/).

## Preparación

1. Preparar API y PostgreSQL locales en Docker según la
   [guía del backend](../APIOnix/docs/operacion/GUIA-DESARROLLADORES.md).
   `.env.docker` configura desarrollo local; el `.env` del backend conserva AWS/QA.
   Aplicar migraciones y semilla mediante el servicio `tools`, no mediante scripts de la base histórica.
2. Levantar el API y comprobar `/api/v1/health/ready`. Sin SMTP en desarrollo, las temporales y
   códigos de correo aparecen en los logs del contenedor `api`; con SMTP se envían al correo.
3. Seleccionar ONIX LOCAL. Conservar URL como origen, sin `/api/v1` ni barra final.
4. Configurar las variables locales de la tabla. No guardar secretos en commits.
5. Primer superadministrador: [PRIMER-ADMIN.md](../APIOnix/docs/operacion/PRIMER-ADMIN.md).
   La semilla crea la cuenta solo si no hay otro activo; no restablece una contraseña existente.

Comandos de actualización local, ejecutados desde `APIOnix/`:

```bash
docker compose --env-file .env.docker -f compose.yaml -f compose.local.yaml build api tools
docker compose --env-file .env.docker -f compose.yaml -f compose.local.yaml run --rm tools pnpm db:deploy
docker compose --env-file .env.docker -f compose.yaml -f compose.local.yaml run --rm tools pnpm db:seed
docker compose --env-file .env.docker -f compose.yaml -f compose.local.yaml up -d --wait api
```

El API usa código compilado, sin recarga automática. Después de cambiarlo, reconstruir las imágenes.

## Variables locales

| Variable         | Uso                                                                               |
| ---------------- | --------------------------------------------------------------------------------- |
| URL              | Origen del API, por ejemplo http://localhost:3000                                 |
| TOKEN            | JWT del usuario; capturado al iniciar sesión o verificar MFA                      |
| ID_DESAFIO       | UUID de desafío; capturado en login, o copiar de data.idDesafio al configurar MFA |
| TOKEN_RENOVACION | Último token de renovación móvil; en web usar cookie jar                          |

El script de login conserva las credenciales existentes del request, captura
data.tokenAcceso y limpia TOKEN cuando no hay tokens. Leer el siguiente paso en data.paso.
Escribir contraseñas y códigos directamente en el cuerpo de cada petición.
Reemplazar los IDs de ejemplo en las URLs: UUID para usuarios; números para clientes,
instalaciones, puestos, dispositivos, canales/zonas y correos. El ID interno de un cliente no es su `idPerseo`.
Las peticiones nuevas usan `1` como ejemplo; copiar el `data.id` real antes de ejecutarlas.
Los ejemplos de Catálogos usan provincia `17`, cantón `1701` y parroquia `170151` solo como
referencia; obtener los IDs vigentes desde las consultas geográficas de cada ambiente.
Las peticiones administrativas usan TOKEN: iniciar sesión con el actor autorizado.
En Auditoría, ajustar `desde` y, si se necesita, `hasta` a la fecha del ambiente; los ejemplos
usan noviembre de 2026. El ID de auditoría es numérico; `idRecurso` identifica la entidad
afectada y puede ser UUID o texto numérico, según `recurso`.
Si se alternan cuentas, copiar el token del actor directamente en el Bearer de la
petición que deba conservarlo, antes de iniciar sesión con la otra cuenta.
No hay tests ni aserciones automáticas, solo scripts para capturar credenciales.

## Flujos de contraseña

| Petición                   | POST después de /api/v1                   | Acceso                              |
| -------------------------- | ----------------------------------------- | ----------------------------------- |
| cambiar-contrasena-inicial | /autenticacion/cambiar-contrasena-inicial | Sesión cambio_contrasena            |
| cambiar-contrasena         | /autenticacion/cambiar-contrasena         | Sesión completa + contraseña actual |
| restablecer-contrasena     | /usuarios/:id/restablecer-contrasena      | usuario.editar y alcance            |

Inicial y propio reciben nuevaContrasena y confirmacionContrasena; el propio agrega
contrasenaActual. No se recortan espacios; estos no cuentan como símbolo. Se exige
minúscula, mayúscula y número o símbolo. La nueva debe ser distinta de la anterior.
El cambio inicial continúa al siguiente paso y emite las credenciales necesarias sin
pedir usuario y contraseña otra vez. El cambio propio sí revoca la sesión y limpia la
cookie: iniciar sesión nuevamente.
El restablecimiento no recibe contraseña: genera una temporal, la envía al correo,
revoca sesiones y exige cambio inicial. Conserva bloqueo e intentos; desbloquear es
una acción separada mediante PATCH /usuarios/:id/estado con accion=desbloquear.
Cambiar/restablecer conserva la configuración MFA e invalida desafíos pendientes.

## Login y MFA

Enviar usuario y contrasena con X-Onix-Client web o mobile y leer data.paso:

- cambio_contrasena: ejecutar cambio inicial; su respuesta continúa a configurar_mfa,
  mfa o sesion y actualiza TOKEN/ID_DESAFIO.
- configurar_mfa: obtener configuración por correo/TOTP, copiar data.idDesafio al
  cuerpo de mfa-confirmar junto con el código recibido; la confirmación devuelve la
  sesión completa y actualiza TOKEN.
- mfa: el login captura ID_DESAFIO; ejecutar mfa-verificar y obtener tokens.
- sesion: TOKEN completo, usar me y operaciones autorizadas.

En web la renovación llega en cookie HttpOnly onix_refresh, administrada por Bruno.
En móvil llega data.tokenRenovacion: copiar el último valor a TOKEN_RENOVACION.
Renovar rota la credencial, por lo que debe usarse siempre la más reciente.
Una sola sesión activa por cuenta: un login que emite sesión sustituye la anterior.

## Cobertura

- Autenticacion/MFA: login, me, edición propia, renovación, cierre, cambios de contraseña,
  configuración correo/TOTP, verificación, confirmación, estado y desactivación MFA.
- Usuarios: alta, listado general o filtrado por cliente, consulta, edición,
  estado, desbloqueo, restablecimiento, consulta/reinicio MFA y asignaciones del Responsable.
- Clientes: listado y filtros, opciones para selectores internos, ficha, resumen, historial,
  sincronización manual desde Perseo, comprobación de codificación de MAURER y gestión de correos locales.
- Catálogos: provincias, cantones y parroquias de Perseo; carga inicial automática y actualización
  manual de soporte.
- Perfiles: catálogo, permisos y reemplazo de matriz.
- Instalaciones: las 11 rutas de instalaciones y puestos, con selección geográfica por IDs,
  horario, estado, ubicación desde mapa/GPS, verificación e historial.
- Salud: live y ready.
- Dispositivos: las 10 rutas de inventario, canales/zonas, credenciales, historial y conectores;
  ejemplos de alta de NVR con 16 canales y panel con 8 zonas.
- Auditoría: las seis rutas de consulta, detalle, resumen, acciones, clave pública y exportación
  ZIP firmada; filtros opcionales disponibles y desactivados en Params del listado.
- Video: listado de canales y solicitud de acceso con `camara.ver`; las tres rutas ONVIF PTZ
  con `camara.controlar`.

Los permisos se leen de la base en cada petición. Los servicios y políticas del API aplican
las reglas y el alcance; Prisma realiza el acceso a datos. Los perfiles de cliente tienen
alcance limitado a su cliente, siempre que su matriz les conceda el permiso de la operación.

## Listado y acceso a video

Abrir la carpeta **Video, acceso y control PTZ**. `listar-canales` y `solicitar-acceso-canal`
requieren **camara.ver**, sesión completa y alcance. Es distinto de **camara.controlar**, que
solo aplica a PTZ.

1. Ejecutar `listar-canales` con ONIX LOCAL y TOKEN. Devuelve `data` paginada y `meta`.
   Los filtros opcionales están desactivados en Params: `idCliente`, `idInstalacion`,
   `idDispositivo`, `busqueda` y `estadoVideo`; habilitar solo los necesarios.
2. Interpretar `estadoVideo`: `en_linea`, `sin_senal`, `sin_configurar` o `sin_observar`.
   `sin_observar` no afirma que la cámara esté caída: usa una instantánea pasiva y puede
   indicar ruta ausente o MediaMTX inaccesible. `calidades` devuelve `["principal"]` o `[]`.
3. Copiar `data[n].idCanalZona` a `solicitar-acceso-canal`; no usar el ID del dispositivo.
4. El POST responde `200` con `urlReproductor`, `urlWhep`, `token` y `venceEn`. Abrir la URL
   en el reproductor o integrar WHEP. Renovar solicitando otro acceso antes de vencer.
5. El token y las URLs son temporales y sensibles: `Cache-Control: no-store`. No guardarlos
   en logs ni en la colección. El acceso no transporta video ni prueba visualización.

`POST /video/autorizar` es el callback de MediaMTX; no se agrega como petición manual.
Un ID fuera de alcance responde `404` auditado; canal/padres inactivos responden `422`;
sin ruta configurada, `503` `VIDEO_UNAVAILABLE`. Reglas en
[VIDEO.md](../APIOnix/docs/funcionalidad/VIDEO.md#listado-de-canales).

## Control PTZ

Las peticiones PTZ de la carpeta `Video/` son `consultar-capacidades-ptz`,
`mover-camara-ptz` y `detener-camara-ptz`. Requieren **camara.controlar**, distinto de
`camara.ver`.
Desplegar el API actualizado y ejecutar la semilla en el ambiente correcto para
crear el permiso y asignarlo al Superadministrador; los demás perfiles usan su matriz.

1. Preparar la ficha en Dispositivos: `tipoEquipo=camara_ip`, `conector=onvif`, un
   canal de video, dirección vigente, `puertos.http` y credencial cifrada. La red y
   la credencial no se envían en las peticiones PTZ. El API debe alcanzar la cámara.
2. Sustituir `1` en las tres URLs por el **ID del canal**, obtenido en la ficha del
   dispositivo, y usar `TOKEN` de una sesión completa autorizada.
3. Consultar capacidades. Respuesta dentro de `data`: movimiento horizontal/vertical
   y duraciones mínima/máxima compatibles. Consultar no mueve la cámara.
4. Con imagen abierta, ejecutar manualmente mover. El ejemplo usa izquierda,
   velocidad 0.3 y 1000 ms: la Imou Ranger Mini probada anuncia mínimo de un segundo.
   Para otros equipos usar el rango publicado, respetando el máximo del API.
5. Ejecutar detener para comprobar la parada. Ambos POST responden 204 sin cuerpo;
   comprobar el resultado físico, no solo el código HTTP.

No reintentar movimientos automáticamente ante un timeout: podrían haberse ejecutado.
El timeout se envía a la cámara y el API solicita una parada explícita al finalizar
el pulso. Las órdenes se coordinan por proceso; una orden simultánea puede devolver
409 `PTZ_BUSY`. Mantener una sola instancia de control hasta contar con coordinación
distribuida. El adaptador PTZ no habilita la prueba genérica de conexión del inventario.

Pruebas manuales de rechazo: solo `camara.ver` → 403; canal fuera de alcance → 404
auditado; padres inactivos/configuración insuficiente → 422; parámetros inválidos →
400; credencial rechazada o cámara no disponible → 503. Revisar auditoría de solicitud
y resultado sin secretos. Actualizar la colección no acredita el despliegue ni una
prueba física. Reglas y recorrido completo en
[VIDEO.md](../APIOnix/docs/funcionalidad/VIDEO.md#control-onvif-ptz).

## Clientes y Perseo

### Alcance del Responsable por instalación

Aplicar primero la migración `20261201161257_alcance_instalacion` y `pnpm db:seed`, y
reconstruir el API. Cambiar de rama no revierte la base. Los Responsables existentes sin
asignaciones quedan con alcance vacío hasta que el panel les asigne instalaciones.

Con una sesión administradora usar `Usuarios/crear-responsable-instalacion` o
`Usuarios/asignar-instalaciones-responsable`, reemplazando los IDs del ejemplo. Para el
Responsable, `idsInstalaciones` exige al menos una activa del mismo cliente. Omitir el campo
en PATCH conserva asignaciones; enviarlo reemplaza el conjunto. Un cambio efectivo revoca
su sesión; la respuesta de usuario incluye `instalaciones: [{ id, nombre }]`.

Reabrir sesión como Responsable: `/autenticacion/me`, `/portal/resumen` y `/dispositivos`
solo deben mostrar instalaciones asignadas activas. Un ID no asignado del mismo cliente en
portal, dispositivo o historial → 404 auditado. Instalaciones/mapa requieren además sus
permisos: el alcance no los concede. Desactivar una instalación asignada la retira del
alcance desde la siguiente petición. Cliente administrador conserva todas las de su empresa.

### Catálogo comercial

Perseo administra los datos comerciales y el estado `activo`/`inactivo`. Se retiraron de la
colección `crear-cliente` y `editar-cliente`: el API ya no ofrece esas rutas.

1. Configurar `PERSEO_SERVER` y `PERSEO_API_KEY` en el backend local (`.env.docker`) y recrear
   el servicio `api`. La clave del proveedor no se envía desde Bruno.
2. Con una sesión interna con `cliente.sincronizar`, ejecutar `sincronizar-clientes` sin cuerpo.
   HTTP 200 puede contener incidencias en `data.errores`: revisar también ese arreglo y los contadores.
3. Consultar `listar-clientes`: admite `busqueda`, `estado`, `sector` y `enPerseo` además de paginación.
   Los inactivos siguen visibles y los ausentes del proveedor quedan `enPerseo=false`, sin borrarse.
   Para selectores usar `listar-opciones-clientes`: solo perfiles internos autenticados, sin
   `cliente.ver`, con `busqueda`, `ids` CSV y respuesta mínima `{ id, razonSocial, estado }`.
4. Ejecutar `buscar-cliente-maurer`: se espera `MAURER BOLAÑOS JURGEN SAMMY` cuando el origen
   entregue el nombre correcto. No asumir un ID entre ambientes: en el servidor verificado el
   26/11/2026 tiene `idPerseo=72`, no 62, y ya llega deteriorado desde Perseo.
   El backend respeta el charset y recupera bytes UTF-8 inválidos
   como Windows-1252; no recodifica texto UTF-8 válido solo por contener `Ã`.
5. Repetir la sincronización: sin cambios comerciales cuenta en `sinCambios`; una corrección de
   nombre cuenta en `actualizados` y conserva el ID interno y las relaciones.

Los consumidores finales (tipo `F` o identificación genérica de 10/13 nueves) se excluyen antes
de importar. `total` incluye todos los recibidos y `excluidos` cuenta estas omisiones, sin errores.
Los registros 1 y 71 del servidor verificado corresponden a esos consumidores finales;
la regla no depende de sus IDs. Los demás datos inválidos se corrigen en Perseo.
Sin configuración: `503 PERSEO_NOT_CONFIGURED`; conflicto de sincronización: `409`.

El uso `facturacion` pertenece al correo que llega de Perseo. En `agregar-correo-cliente` y al
agregarlo en `editar-usos-correo-cliente`, el API responde `400 VALIDATION_ERROR` con
"La facturación va al correo que llega de Perseo."; conservarlo o quitarlo en un correo existente
es válido.

No hay clientes de prueba en la semilla; para crear una instalación se necesita un cliente activo.

## Catálogo geográfico

Perseo también es la fuente de provincias, cantones y parroquias. La semilla no crea una geografía
fija ni llama al proveedor. Si no hay provincias al arrancar, el API intenta cargar los tres
niveles en segundo plano, sin bloquear el arranque ni las peticiones. Con provincias ya cargadas,
reiniciar no actualiza el catálogo. Hay un intento por proceso y arranque, sin programación mensual.

1. Configurar los mismos `PERSEO_SERVER`, `PERSEO_API_KEY` y `PERSEO_TIMEOUT_MS` del backend
   descritos para clientes. La clave no se envía desde Bruno.
2. Aplicar migraciones y semilla, arrancar el API y revisar el log de carga automática si no hay
   provincias. Consultar `listar-provincias`: puede devolver `data: []` mientras termina la carga
   o si falla Perseo. Ante un fallo, el log incluye el código y el API sigue disponible; no vuelve
   a intentarlo durante ese arranque. La ejecución automática se audita con usuario `null` y
   `aplicacion: "sistema"`.
3. Recorrer `listar-provincias` → `listar-cantones` → `listar-parroquias`, copiando el `id` de
   cada respuesta a la URL siguiente. Las tres devuelven `{ id, nombre }` sin paginar, ordenadas
   por nombre; no requieren permiso propio, pero sí sesión completa y perfil interno.
4. Usar esos IDs en instalaciones como `idCanton` e `idParroquia`. La provincia se deriva del
   cantón; no se envía como texto. Al cambiar de cantón, enviar una parroquia compatible o
    `idParroquia: null`.

Para actualizar el catálogo o recuperar una carga fallida, soporte puede ejecutar
`Catálogos/sincronizar-catalogos` sin cuerpo, con sesión interna y `catalogo.sincronizar`.
Inicialmente solo lo recibe el Superadministrador. La semilla lo retira del Administrador
existente y revoca sus sesiones si cambió la matriz; iniciar sesión nuevamente después.
Las matrices siguen siendo editables: la autorización no impone exclusividad por código de perfil.
Revisar en `data` los contadores por nivel: `recibidos`, `creados`, `actualizados`, `sinCambios`
y `ausentesEnPerseo`. Los ausentes se conservan. La ruta comparte el bloqueo con la carga
automática; si hay otra sincronización activa, devuelve `409 CATALOG_SYNC_IN_PROGRESS`.

No asumir las cifras clásicas de 24 provincias y 221 cantones. En la verificación local de
Perseo llegaron 25 provincias, 228 cantones y 1.436 parroquias; Quito (`1701`) tuvo 70
parroquias y una de sus parroquias es `170151` ALANGASÍ. Incluir zonas no delimitadas si el
proveedor las entrega. Las lecturas `404` son `PROVINCE_NOT_FOUND` o `CANTON_NOT_FOUND`;
la sincronización puede responder `503` si falla la configuración, el proveedor o la
validación de jerarquía. Un perfil de cliente recibe `403 FORBIDDEN`.

Contrato y casos en [CATALOGO-GEOGRAFICO.md](../APIOnix/docs/funcionalidad/CATALOGO-GEOGRAFICO.md)
y [INSTALACIONES.md](../APIOnix/docs/funcionalidad/INSTALACIONES.md).

### Comprobación manual de la carga y los permisos

1. En una base aislada con geografía vacía, arrancar sin invocar `sincronizar-catalogos`.
   Comprobar salud 200 y consultar los tres niveles después de que termine la carga. No exigir
   un número fijo de provincias. Reiniciar con catálogo cargado no debe generar otra ejecución.
2. Con catálogo vacío y Perseo inaccesible, comprobar que el API responde, registra el fallo y
   conserva las tablas vacías. Restaurar la configuración para otro arranque o una carga manual.
3. Después de la semilla, iniciar sesiones nuevas y ejecutar la misma petición
   `sincronizar-catalogos`: Administrador → `403 FORBIDDEN`; Superadministrador → 200 si Perseo
   está disponible. Si la semilla cambió la matriz, el token anterior queda revocado.
4. Mientras la carga automática está activa, ejecutar la sincronización manual con Superadmin:
   `409 CATALOG_SYNC_IN_PROGRESS`. La carga automática debe finalizar sin datos parciales y
   liberar su bloqueo. Repetir manualmente después debe devolver 200, sin duplicados.

Evidencia del backend, con Perseo real y base local aislada:
[verificación del 27/11/2026](../APIOnix/docs/integracion/VERIFICACION-LOCAL-20261127.md).
Estos pasos describen la aceptación desde Bruno; el enlace no acredita su ejecución en cada ambiente.

## Instalaciones y puestos

Abrir la carpeta **Instalaciones y puestos** y usar una sesión completa con los permisos requeridos.
La petición `crear-instalacion` lleva un ejemplo nocturno; `editar-instalacion`, uno de 24 horas.
Los ejemplos incluyen `idCanton` e `idParroquia` tomados del catálogo; reemplazarlos por los IDs
vigentes del ambiente.

### Geografía

1. Obtener provincia, cantón y parroquia desde **Catálogos**. Enviar solo `idCanton` e
   `idParroquia`; la provincia se calcula y devuelve como objeto `{ id, nombre }`.
2. Crear una instalación con un cantón existente y, si se envía, una parroquia de ese cantón.
   Un cantón inexistente o una parroquia ajena responde `400 VALIDATION_ERROR`.
3. En `editar-instalacion`, omitir un ID conserva el valor y `null` lo elimina. Al cambiar el
   cantón, enviar una parroquia compatible o `idParroquia: null`.
4. Comprobar que ficha y listado devuelven `canton`, `provincia` y `parroquia` como objetos o `null`.
   Los filtros `idProvincia`, `idCanton` e `idParroquia` son combinables; `busqueda` incluye el
   nombre del cantón. Las fotos nuevas del historial incluyen los IDs y nombres geográficos.

### Horarios

Probar cada caso en creación (con nombre único y un cliente activo) y edición:

| Apertura / cierre | POST | PATCH |
| --- | --- | --- |
| `18:00` / `08:00` | `201` | `200` |
| `00:00` / `00:00` | `201` | `200` |
| `09:00` / `09:00` | `400 INVALID_SCHEDULE` | `400 INVALID_SCHEDULE` |
| Ambas `null` | `201` | `200` |
| Una hora informada y la otra `null` | `400 INVALID_SCHEDULE` | `400 INVALID_SCHEDULE` |

El cierre menor que la apertura termina al día siguiente. En PATCH se valida el estado combinado:
omitir una hora conserva la guardada; para quitar el horario existente enviar ambas como `null`.
Un formato como `25:00` responde `400 VALIDATION_ERROR`, no `INVALID_SCHEDULE`.

### Permisos y matrices existentes

`instalacion.ver` se asigna inicialmente a `superadmin`, `administrador`, `supervisor`, `tecnico`
y `auditorInterno`. No se asigna a `operador`, `gerencia`, `dpd`, `clienteAdministrador`,
`clienteResponsableInstalacion` ni `clienteConsulta`. La autorización depende de la matriz vigente.

Para una base ya creada, `pnpm db:seed` retira `instalacion.ver` de los seis perfiles anteriores
y revoca sus sesiones si cambió la matriz. No hace falta editar las matrices a mano:

1. Ejecutar `Perfiles/listar` con un actor con `perfil.ver` y `perfil.editar`.
2. Comprobar que los seis perfiles ya no incluyen `instalacion.ver` después de ejecutar la semilla.
   Si se vuelve a conceder con `Perfiles/reemplazar-permisos`, la siguiente semilla lo retirará.
   El PUT reemplaza **toda** la matriz; para otros ajustes conservar los demás permisos.
3. Volver a iniciar sesión con los perfiles afectados. La semilla no registra auditoría de estos
   retiros; los cambios de matriz hechos por el API sí se auditan y revocan sesiones.
4. Con Operador: listado, ficha e historial → `403 FORBIDDEN`. Con Auditor interno con permiso:
   listado → `200`. Volver a la cuenta autorizada para continuar los cambios.

### Usuarios y permisos de consulta

`usuario.ver` se asigna inicialmente a `superadmin`, `administrador`, `supervisor`,
`auditorInterno` y `clienteAdministrador`. Este último lo ejerce solo sobre los usuarios de su
cliente. No se asigna a `gerencia` ni a `dpd`: la matriz sigue la fila "Administrar usuarios
internos".

Al igual que con `instalacion.ver`, en bases ya creadas `pnpm db:seed` elimina `usuario.ver` de
`seguridad.roles_permisos` para gerencia y DPD y revoca sus sesiones vigentes en la misma
transacción. No hace falta enviar el PUT para retirarlo; si se vuelve a conceder con
`Perfiles/reemplazar-permisos`, la siguiente semilla lo quitará otra vez.

1. Ejecutar `Perfiles/listar` con `perfil.ver`: Gerencia y DPD no deben incluir `usuario.ver`;
   conservan sus demás permisos, incluidos los de auditoría que se describen abajo.
   Supervisor, Auditor interno y Cliente administrador conservan `usuario.ver`.
2. Si el ambiente no tiene cuentas con esos perfiles, crearlas con `Usuarios/crear-usuario`
   (la de cliente administrador necesita un `idCliente` activo) e iniciar sesión con
   `Autenticacion/iniciar-sesion`, completando cambio inicial y MFA cuando aparezcan.
3. Ejecutar `Usuarios/listar-usuarios` con cada token: `403 FORBIDDEN` con Gerencia y DPD; `200`
   con Supervisor y Auditor interno; `200` y solo usuarios de su empresa con Cliente
   administrador.
4. Repetir la semilla: no debe volver a cambiar la matriz. Para comprobar la revocación, conceder
   `usuario.ver` a Gerencia con `Perfiles/reemplazar-permisos`, iniciar sesión y repetir la
   semilla; el token anterior debe dar `401 SESSION_INACTIVE`.

### Puestos, historial y ubicación

1. Crear un puesto, editar su nombre y cambiar su estado; usar el ID del puesto en `/puestos/:id`.
2. Consultar `historial-instalacion` usando el ID de la instalación padre. Las entradas nuevas
   manuales `PUESTO_CREADO`, `PUESTO_ACTUALIZADO` y `PUESTO_ESTADO` deben tener `motivo: null` y
   `nuevo.puesto_nombre`; las actualizaciones conservan el nombre anterior en `anterior`.
3. Cambiar el estado de la instalación con motivo: su entrada `INSTALACION_ESTADO` sí lo conserva.
   El estado de un puesto solo recibe `estado`, no `motivo`. Los históricos no se reescriben.
4. Registrar coordenadas con `fuente: "mapa"`: precisión `aproximada`. Con `fuente: "gps"` y
   `instalacion.verificarUbicacion`: `verificada`. Registrar requiere `instalacion.ubicar`.
5. Sin coordenadas, verificar devuelve `422 LOCATION_MISSING`. Con coordenadas y permiso,
   `verificar-ubicacion` devuelve `200` y registra actor/fecha de verificación.

### Baja/reactivación en cadena

Aplicar `20261201210813_baja_cadena_instalacion` y reconstruir el API. No requiere semilla
adicional. Las marcas anteriores son null: no se interpretan motivos históricos. Cambiar de
rama no revierte la base.

1. Preparar una instalación con puestos, equipos y canales activos y otros ya inactivos.
2. Ejecutar `cambiar-estado-instalacion` como Administrador: deben quedar todos inactivos y
   los conteos activos en cero. Cada recurso afectado tiene evento con antes/después; los hijos
   anotan "baja por desactivación de la instalación" y la instalación conserva el motivo enviado.
3. Repetir la baja: no debe duplicar eventos ni cambiar el lote. Crear o activar puestos durante
   el cierre responde 409 INSTALLATION_INACTIVE.
4. Confirmar manualmente la baja de un puesto, equipo o canal para excluirlo de restauración.
   Para canal con padres inactivos enviar solo estado=inactivo y motivo, sin otros campos;
   una baja manual de equipo excluye también sus canales.
5. Ejecutar `reactivar-instalacion`: solo vuelven las bajas de la cadena, conservando las previas
   y las manuales posteriores. Se conservan los puestos asignados y los usuarios responsables.
6. Si se ocupó la serie de un equipo durante la baja: 409 DUPLICATE_SERIAL, sin restaurar nada
   parcialmente. Un canal marcado con equipo no restaurable: 409 INSTALLATION_REACTIVATION_CONFLICT.
7. Verificar historial-instalacion e historial-dispositivo; con Responsable, comprobar que portal
   y /autenticacion/me pierden/recuperan la instalación. Una instalación antigua sin marca de
   cadena se reactiva sin levantar sus hijos automáticamente.

Reglas y contrato: [INSTALACIONES.md](../APIOnix/docs/funcionalidad/INSTALACIONES.md) y OpenAPI.
Esta guía describe la aceptación manual; no acredita su ejecución contra un ambiente concreto.
Resultados del entorno Docker local del 26/11/2026, incluidas exclusiones y el problema de nombre
en el origen: [evidencia del backend](../APIOnix/docs/integracion/VERIFICACION-LOCAL-20261126.md).

## Dispositivos y canales

Abrir **Dispositivos y canales** con ONIX LOCAL y una sesión completa en TOKEN. La carpeta
incluye 11 peticiones para las 10 rutas: hay dos ejemplos de alta en el mismo endpoint.
Reemplazar los IDs `1` por los IDs reales de instalación, dispositivo y canal según corresponda.
Los ejemplos no capturan IDs automáticamente y no dependen de variables nuevas del ambiente.

### Preparación

1. Reconstruir el API con la rama de Dispositivos, aplicar migración y semilla. Iniciar sesión
   nuevamente si cambiaron los permisos del perfil; la semilla revoca esas sesiones.
2. Consultar una instalación **activa** en Instalaciones. Si no existe, crearla con una cuenta
   autorizada y un cliente activo sincronizado desde Perseo. No asumir que la instalación 1
   esté activa ni que los IDs sean iguales entre ambientes.
3. Para probar credenciales en local, configurar `DEVICE_VAULT=local` y una clave propia de
   64 hex en `DEVICE_CREDENTIALS_KEY`, dentro de `.env.docker` del backend. Recrear el API.
   Bruno no recibe la clave de cifrado ni configuración AWS. Sin clave local, el inventario
   funciona y guardar credenciales responde `503 DEVICE_VAULT_UNAVAILABLE`.

### Puesto por canal/zona

Aplicar la migración `20261201200847_puesto_por_canal` y reconstruir el API; este ajuste no
requiere semilla adicional. Los canales anteriores quedan con `idPuesto: null`. La base no
se revierte al cambiar de rama.

Crear dos puestos activos en una instalación. Reemplazar los `idPuesto` de los canales 1 y 2
de `crear-nvr-16-canales` por esos IDs, o enviar null si no se van a asignar. El puesto de cada
canal es independiente del puesto del equipo: omitirlo no hereda ninguna asignación.

En `editar-canal-zona`, un ID asigna/cambia el puesto, omitirlo conserva y null desasigna.
Inexistente, inactivo o de otra instalación → 422 `POST_NOT_IN_INSTALLATION`, sin cambios;
en alta tampoco debe quedar un equipo parcial. Revisar `id_puesto` antes/después en historial.
El alcance por instalación del Responsable se mantiene: un canal no asignado → 404 auditado,
incluso teniendo permiso de edición. Las respuestas de canal, ficha y listado incluyen idPuesto.

### Recorrido sugerido

| Orden | Petición | Resultado esperado |
| --- | --- | --- |
| 1 | `listar-conectores` | 200, seis conectores con `disponible=false` |
| 2 | `listar-dispositivos` | 200, lista en `data` y paginación en `meta` |
| 3 | `crear-nvr-16-canales` | 201, 16 canales de video |
| 4 | `crear-panel-8-zonas` | 201, 8 zonas de alarma |
| 5 | `obtener-dispositivo` | 200, ficha del ID creado |
| 6 | `editar-dispositivo` | 200, campos actualizados |
| 7 | `reemplazar-credencial-dispositivo` | Completar campos vacíos localmente; 204 sin cuerpo |
| 8 | `probar-conexion` | Cuerpo completo de ejemplo → 501 `CONNECTOR_NOT_AVAILABLE` |
| 9 | `editar-canal-zona` | 200, puesto/nombre/privacidad del canal actualizados |
| 10 | `historial-dispositivo` | Cambios de equipo/canal y evento de credencial sin secretos |
| 11 | `cambiar-estado-dispositivo` | 200, baja de equipo y canales activos con motivo |

Guardar manualmente `data.id` del NVR y del panel. Para editar un canal usar su propio
`data.canalesZonas[n].id`, no el ID del equipo. Después del PUT volver a consultar la ficha:
`tieneCredencial=true`; nunca debe aparecer el usuario/contraseña del equipo ni el ID de bóveda.
Después de la baja volver a consultar ficha e historial para comprobar la cascada lógica.

Los equipos nuevos quedan `pendiente_conexion`: `Falta la credencial` si no tienen una o
`Conector no disponible todavía` si ya la tienen. `estado` es el estado lógico; no confundirlo
con `estadoComunicacion`. La fase 1 no ofrece una ruta para simular estados de comunicación.

### Catálogo y cuerpo de prueba de conexión

El catálogo incluye `hikvision_isapi`, `onvif`, `dahua_http` (Dahua/Imou), `rtsp`,
`sia_dc09` y `monitoreo_365`. Todos tienen `disponible=false`. El panel de ejemplo utiliza
`sia_dc09`; para registrar un gateway adaptar el alta con `tipoEquipo=gateway`,
`canalesZonas=[]` y `conector=monitoreo_365`.

`probar-conexion` acepta `tipoEquipo`, `conector`, `ipDdns`, `puertos` y
`credencial: { usuario, contrasena }`. Su ejemplo usa valores ficticios y no requiere una
credencial real ni configurar la bóveda. La credencial no se guarda, audita ni devuelve.
Solo `conector` es obligatorio en fase 1, por compatibilidad con el cuerpo anterior.
Un cuerpo válido devuelve 501. Un puerto 65536 o IP/dominio inválido devuelve 400
`INVALID_NETWORK_ADDRESS`; una credencial incompleta devuelve 400 `VALIDATION_ERROR`.

### Casos de error y permisos

- Repetir serie activa en un alta: `409 DUPLICATE_SERIAL`; el error incluye la instalación del
  conflicto si está en alcance. Dar de baja el equipo libera la serie. Si otro activo la usa,
  reactivar el anterior debe responder el mismo 409.
- Instalación inactiva: `409 INSTALLATION_INACTIVE`. Puesto ajeno o inactivo:
  `422 POST_NOT_IN_INSTALLATION`. Puerto 65536, MAC/IP inválidas: `400 INVALID_NETWORK_ADDRESS`.
- Mezclar canales de video con paneles, zonas de alarma con NVR o repetir números:
  `422 INVALID_DEVICE_CHANNELS`. Gateway no admite canales y solo admite `monitoreo_365`
  dentro del catálogo actual.
- Edición vacía: `400 EMPTY_UPDATE`; `nombre: null` no es válido. Audio habilitado sin motivo:
  `422 AUDIO_REASON_REQUIRED`. Baja de canal sin motivo: `422 CHANNEL_REASON_REQUIRED`.
- Técnico crea/edita y reemplaza credenciales; Supervisor consulta pero recibe 403 al escribir;
  Auditor interno consulta. Cliente consulta y Gerencia reciben `403 FORBIDDEN` al listar con
  su matriz inicial. Superadmin/Administrador reciben consulta, edición y credenciales.
- Cliente administrador y Responsable consultan según su alcance por cliente en fase 1.
  Ficha o filtro explícito de otra empresa: 404 auditado; listado sin filtros no incluye equipos ajenos.
- Las credenciales se escriben solo por PUT o en alta con el permiso adicional. El historial
  conserva `DISPOSITIVO_CREDENCIAL_CAMBIADA` sin valores de credencial. En Auditoría se pueden
  filtrar recursos `dispositivos` y `canales_zonas` con sus IDs y permiso de consulta adecuado.

Las comprobaciones son manuales; no ejecutar altas repetidamente esperando que sean idempotentes.
La baja no elimina inventario. Reactivar manualmente un equipo no reactiva automáticamente
sus canales; la cadena de instalación restaura únicamente los que bajaron por su operación.
Reglas: [DISPOSITIVOS.md](../APIOnix/docs/funcionalidad/DISPOSITIVOS.md).
Evidencia del backend: [verificación local del 30/11/2026](../APIOnix/docs/integracion/VERIFICACION-DISPOSITIVOS-20261130.md).
Estos enlaces no acreditan ejecución desde Bruno ni aceptación en otro ambiente.

## Auditoría

Abrir **Auditoría** y usar una sesión completa del actor. Aplicar primero las migraciones y
la semilla del backend; si cambiaron permisos, iniciar sesión nuevamente porque la semilla
revoca las sesiones afectadas.

### Permisos de consulta y exportación

`auditoria.ver` habilita la consulta; uno o más permisos de alcance limitan los registros y
se suman. `auditoria.exportar` se exige además de `auditoria.ver` al exportar.

| Perfil inicial | Permiso de alcance | Visibilidad |
| --- | --- | --- |
| Superadministrador | Todos los permisos del catálogo | Toda la bitácora |
| Auditor interno y Gerencia | `auditoria.verTodo` | Toda la bitácora |
| Administrador | `auditoria.verConfiguracion` | Cambios de configuración |
| DPD | `auditoria.verDatosPersonales` | Datos personales, autenticación y sesiones |

Los cinco perfiles reciben `auditoria.ver` y `auditoria.exportar`. Operador, Técnico,
Supervisor y perfiles cliente no los reciben inicialmente. La matriz sigue siendo editable;
la autorización no depende del nombre del perfil. Con `auditoria.ver` pero sin alcance, la
lista y el catálogo están vacíos; el resumen devuelve cero registros y `sin_verificar`.
Sin el permiso de la operación: 403 `FORBIDDEN`, registrado como `PERMISO_DENEGADO`.

### Peticiones y filtros

| Petición de Bruno | Método y ruta después de `/api/v1` | Resultado |
| --- | --- | --- |
| `listar-auditoria` | `GET /auditoria` | `data` paginada y `meta`; sin fotos antes/después |
| `obtener-auditoria` | `GET /auditoria/:id` | Detalle con `valorAnterior` y `valorNuevo` |
| `resumen-auditoria` | `GET /auditoria/resumen` | Contadores e integridad del intervalo |
| `acciones-auditoria` | `GET /auditoria/acciones` | Arreglo de `{ codigo, nombre, grupos }` |
| `clave-publica-auditoria` | `GET /auditoria/clave-publica` | `{ algoritmo: "Ed25519", clavePublica: "...PEM..." }` |
| `exportar-auditoria` | `POST /auditoria/exportar` | ZIP binario firmado o error JSON |

Lista, resumen y exportación requieren `desde` ISO 8601; `hasta` es opcional y toma la hora
actual si se omite. Extremos inclusivos, intervalo máximo 366 días. Adaptar las fechas de
ejemplo: un `desde` antiguo puede superar el máximo aunque se omita `hasta`.

En **Params** de `listar-auditoria`, los filtros opcionales están desactivados. Habilitar
solo los necesarios y reemplazar los IDs de ejemplo:

- `idUsuario`: UUID del actor que realizó la acción.
- `accion`: un código o varios separados por coma, por ejemplo
  `USUARIO_ACTUALIZADO,USUARIO_CREADO`; obtenerlos con `acciones-auditoria`.
- `grupo`: `configuracion`, `datos_personales`, `sesiones` o `seguridad`. Una acción puede
  pertenecer a varios grupos, pero el filtro recibe un solo grupo.
- `recurso` e `idRecurso`: combinar ambos para el historial de una entidad, por ejemplo
  `recurso=usuarios` y el UUID del usuario afectado en `idRecurso`.
- `idCliente`: ID interno positivo del cliente, no `idPerseo`.
- `resultado`: `exito`, `denegado` o `error`.
- `pagina` desde 1 y `limite` hasta 100; valores iniciales 1 y 20.

`resumen-auditoria` solo admite `desde` y `hasta`, sin los filtros adicionales del listado.
El detalle y los catálogos no necesitan fechas. Copiar el `data.id` numérico de una entrada
al detalle; no usar su `idRecurso`. Fuera de alcance: 404 `AUDIT_NOT_FOUND` auditado.
Las fotos históricas conservan snake_case, sin contraseñas, secretos MFA ni tokens.
El perfil es el del momento del registro; en históricos anteriores puede ser null.

### ZIP y verificación de firma

`exportar-auditoria` envía `{ filtros, motivo }`. El cuerpo inicial solo filtra por `desde`;
se pueden añadir los filtros anteriores salvo `pagina` y `limite`. El motivo se recorta y
debe tener de 10 a 500 caracteres.

1. Configurar `AUDIT_SIGNING_PRIVATE_KEY_BASE64` únicamente en el backend y recrear el API.
   Instrucciones en [AUDITORIA.md](../APIOnix/docs/funcionalidad/AUDITORIA.md#configuración).
   Bruno nunca recibe la clave privada. Si falta, clave pública y exportación responden
   503 `AUDIT_SIGNING_UNAVAILABLE`; las consultas siguen disponibles.
2. Ejecutar `clave-publica-auditoria` y guardar **el valor** de `data.clavePublica` como
   `auditoria-publica.pem`, con saltos de línea reales. No guardar el sobre JSON completo.
3. Ejecutar `exportar-auditoria` con ambos permisos. Guardar/descargar la respuesta como
   `auditoria.zip` y descomprimirla. El éxito es 200 `application/zip`, sin sobre ni `data`.
4. Verificar la firma con las instrucciones de `LEEME.txt` antes de editar el CSV:

   ```bash
   base64 --decode auditoria.csv.sig > auditoria.sig
   openssl pkeyutl -verify -pubin -inkey auditoria-publica.pem -rawin -in auditoria.csv -sigfile auditoria.sig
   ```

El ZIP contiene `auditoria.csv`, `auditoria.csv.sig` en base64 y `LEEME.txt`. El CSV incluye
huella y huellaAnterior por fila; es UTF-8 con coma y CRLF. Los textos que podrían ejecutarse
como fórmulas llevan un apóstrofo inicial. Conservar la clave pública al rotar claves.
La exportación deja `AUDITORIA_EXPORTADA` con motivo, filtros y número de filas; el evento
no se incluye en su propio archivo. Si falla la escritura de auditoría, no se entrega el ZIP.

Más de 10 000 filas: 422 `AUDIT_EXPORT_TOO_LARGE` con `details: { total, limite: 10000 }`;
acotar filtros y repetir. Los errores siguen siendo JSON. V1 no devuelve 202 ni envía correo.

### Recorrido manual

1. Con Auditor/Gerencia, consultar listado y catálogo; con Administrador, comprobar cambios
   de usuarios y ausencia de sesiones de otros; con DPD, ver sesiones y probar que un detalle
   de instalación conocido devuelve 404. Operador/Supervisor/cliente sin permiso: 403.
2. Combinar acción, recurso e ID; comprobar paginación, ausencia de fotos en la lista y
   antes/después en el detalle. Una acción ajena al catálogo da 400 `AUDIT_INVALID_ACTION`.
3. Omitir `desde`, invertir las fechas, superar 366 días o pedir límite 101: 400.
4. Consultar resumen: `accesosImagenes` es 0 hasta implementar video;
   `descargasExportaciones` cuenta actualmente `AUDITORIA_EXPORTADA`. Los contadores respetan
   el alcance. `cadena` verifica el intervalo físico completo y puede ser `integra`, `alterada`
   o `sin_verificar`; por encima de `AUDIT_INTEGRITY_MAX_RECORDS` (10 000 por defecto) no se
   verifica. No hay un proceso nocturno implementado. Un actor sin alcance recibe `sin_verificar`.
5. Exportar con motivo, verificar el ZIP y consultar su evento. Si el ambiente tiene más de
   10 000 filas visibles en el rango, comprobar el 422 con total y reducir el intervalo.

Contrato, límites de la cadena y resultados reales del backend:
[guía](../APIOnix/docs/funcionalidad/AUDITORIA.md) y
[verificación local](../APIOnix/docs/integracion/VERIFICACION-AUDITORIA-20261127.md).
Este recorrido no acredita aceptación desde la interfaz de Bruno ni desde el frontend.

## Respuestas y comprobación manual

Éxito JSON: `{ success: true, statusCode, data, meta?, path, timestamp }`.
Error: `{ success: false, statusCode, code, message, details?, path, timestamp }`.
Leer datos JSON dentro de data. Reemplazar credencial de dispositivo devuelve 204 sin cuerpo.
Exportar auditoría con éxito devuelve un ZIP binario, sin
sobre JSON; sus errores sí usan el sobre anterior. 400 validación; 401 credenciales/sesión; 403 permisos o
sesión restringida; 404 inexistente/fuera de alcance; 409 duplicado/conflicto;
422 regla de negocio; 501 conector de dispositivo no disponible todavía;
503 base/correo/proveedor/bóveda no disponible.

1. Completar login inicial y MFA; comprobar me con sesión completa.
2. Cambiar clave desde el perfil: clave actual incorrecta → 401; confirmación
   distinta o reutilización → 400; cambio correcto → 200.
3. Comprobar que JWT y renovación anteriores ya no sirven. Login con clave nueva.
4. Desde otra cuenta autorizada, restablecer al objetivo; comprobar correo,
   revocación, login con temporal y cambio inicial obligatorio.
5. Comprobar sin permiso → 403, fuera de alcance → 404 y bloqueo conservado.
6. Revisar auditoría sin contraseñas ni hashes.

Si correo devuelve MAIL_UNAVAILABLE, el cambio puede estar guardado: repetir el
restablecimiento genera otra temporal. No repetir el alta ciegamente.
Detalle: [AUTENTICACION.md](../APIOnix/docs/funcionalidad/AUTENTICACION.md) y
[USUARIOS.md](../APIOnix/docs/funcionalidad/USUARIOS.md).
