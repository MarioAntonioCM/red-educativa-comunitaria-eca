# Integración segura EC–ECA (diseño técnico)

## Estado actual verificado

- La aplicación ECA inicia sesión con Google y guarda sus datos en `/users/{uid}/...`.
- Las microrregiones y solicitudes ECA son subcolecciones privadas de la cuenta ECA.
- La aplicación EC usa autenticación anónima de Firebase y conserva su expediente docente local.
- Actualmente no existe una relación real entre las microrregiones ECA y las cuentas EC. El directorio ECA todavía muestra un aviso de función pendiente.
- No se deben publicar reglas que permitan a cualquier cuenta anónima crear microrregiones o declararse ECA.

## Modelo propuesto para Firebase Spark

Mantener los espacios privados actuales de ECA y añadir colecciones compartidas de alcance limitado:

- `/microregions/{regionId}`: ficha mínima de la microrregión, con `ownerUid` (cuenta Google ECA), nombre, estado y metadatos no sensibles.
- `/microregions/{regionId}/invitations/{inviteId}`: invitación aleatoria, activa/caducada, con fecha de expiración y creador ECA.
- `/microregions/{regionId}/members/{ecUid}`: vínculo aceptado, con UID anónimo EC, estado y fecha de aceptación. No copiar datos del alumnado.
- `/microregions/{regionId}/requests/{requestId}`: solicitud ECA dirigida a un EC o plantel, con categoría, alcance, descripción, vencimiento y estado.
- `/microregions/{regionId}/requests/{requestId}/responses/{ecUid}`: respuesta preparada por el EC, que solo se comparte cuando el EC pulsa explícitamente Enviar.

La cuenta ECA conserva el control de crear/editar/archivar microrregiones e invitar. La cuenta EC solo puede consultar invitaciones dirigidas a ella, aceptar una invitación y consultar solicitudes de sus microrregiones aceptadas.

## Separación de roles sin Cloud Functions

Firebase Authentication emite el proveedor de inicio de sesión en el token. Las reglas pueden distinguir:
- ECA: `request.auth.token.firebase.sign_in_provider == 'google.com'`.
- EC: `request.auth.token.firebase.sign_in_provider == 'anonymous'`.

Las reglas deben comprobar además la propiedad `ownerUid == request.auth.uid` para las acciones ECA y la existencia de `members/{request.auth.uid}` para el acceso EC. El campo editable `role` del perfil de Firestore no se considera prueba de autorización.

Las invitaciones deben usar identificadores aleatorios de alta entropía, permitir únicamente lectura puntual por identificador y caducar. No se debe habilitar lectura pública de la colección de invitaciones ni permitir que EC cree documentos de microrregión.

## Solicitudes y autonomía del EC

Cada solicitud debe incluir:
- `targetType`: `plantel` o `alumno`.
- `targetId`: identificador interno del plantel/alumno, evitando duplicar datos personales en la solicitud.
- `category`: clasificación operativa configurable (por ejemplo, LC, becas, general u otra; conservar “LC” como sigla hasta que se confirme su significado).
- `requestedItems`: lista explícita de documentos/datos solicitados.
- `dueDate`, `priority`, `description`, `status`.

Crear una solicitud no debe activar tareas, adjuntar archivos ni compartir información automáticamente. La app EC debe mostrar una notificación; al abrirla, el EC prepara la respuesta y decide cuándo enviarla. El estado “enviada” solo cambia después de una acción explícita del EC.

## Secuencia de implementación

1. Confirmar el significado de “LC” y los campos exactos de las solicitudes.
2. Implementar en ECA la publicación de la ficha mínima y la generación/gestión de invitaciones.
3. Implementar en EC la aceptación explícita y la consulta de solicitudes de la microrregión.
4. Incorporar respuestas EC con revisión previa y botón de envío manual.
5. Escribir reglas Firestore completas para el esquema final y probarlas con cuentas Google ECA y anónimas EC en Firebase Emulator Suite.
6. Solo después de las pruebas, publicar reglas y desplegar ambas aplicaciones.

## Restricciones de seguridad

- No publicar reglas parciales ni relajar la denegación por defecto.
- No confiar en `role: "eca"` almacenado por el cliente.
- No compartir automáticamente expedientes, CURP, actas, domicilios ni documentos de alumnos.
- No activar sincronización o envío de respuestas sin una acción del EC.
- Este documento es una especificación; no afirma que la vinculación esté implementada ni probada.
