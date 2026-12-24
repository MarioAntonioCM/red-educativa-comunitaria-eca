# Red Educativa Comunitaria · ECA

Aplicación web progresiva (PWA) para coordinación de microrregiones y seguimiento de solicitudes por parte del ECA.

**Repositorio:** https://github.com/MarioAntonioCM/red-educativa-comunitaria-eca  
**Rama de trabajo:** `main`  
**Hosting previsto:** Netlify  
**Autenticación y datos:** Firebase Authentication (Google) y Cloud Firestore.

## Qué incluye esta primera entrega

- Inicio de sesión con Google mediante Firebase Authentication.
- Perfil privado de la cuenta ECA.
- Alta, consulta, archivo, reactivación y eliminación de microrregiones.
- Registro de comunidades y servicios vinculados a una microrregión.
- Bitácora de visitas: planeación, actividades, asesoría, Relación Tutora, reflexión y acuerdos.
- Control de fichas documentales y RPT: tipo, remitente, recepción y revisión (sin carga de archivos todavía).
- Organización de colegiados microrregionales, participantes, temas, memoria y acuerdos.
- Registro de información de APEC, asambleas, mesa directiva y convenios.
- Seguimiento de acuerdos, proyectos comunitarios, redes de aprendizaje y formación de la ECA.
- Preparación de concentrados y reportes para ECAR (sin envío automático).
- Solicitudes a EC vinculados, individuales o en paquetes de varios documentos, con catálogo de control escolar, expedientes, planeación, RT, RO, RPA, proyectos comunitarios y evidencias.
- Selección de microrregión y destinatario, periodo, fecha límite, prioridad e instrucciones; consulta de respuestas y archivos compartidos por los EC cuando estén disponibles.
- Panel con indicadores y actividad reciente.
- Diseño adaptable a celular y escritorio.
- Instalación como PWA y caché básica de la aplicación.
- Reglas iniciales de Firestore con acceso privado por usuario.

## Importante: alcance real de esta versión

Esta es la **primera versión funcional de la base ECA**, no la integración terminada entre ECA y Control Educativo Comunitario.

En esta entrega:
- Los registros de microrregiones, comunidades, visitas, fichas documentales, colegiados, APEC, acuerdos, proyectos, formación, reportes y solicitudes se guardan en Firestore dentro del espacio privado de la cuenta ECA.
- Los registros documentales son fichas de control; todavía no se cargan ni transfieren archivos.
- El directorio EC todavía no recibe vínculos reales.
- Las solicitudes de documentos se publican en la microrregión compartida para que los EC destinatarios puedan consultarlas. La captura, generación y carga de archivos desde EC requiere que la versión EC implemente ese flujo; esta actualización no modifica la aplicación EC.
- No se generan invitaciones operativas ni se comparten archivos.
- La solicitud se consulta desde el flujo de solicitudes compartidas de la aplicación EC; las notificaciones push del sistema operativo no están incluidas en esta entrega.

La interfaz informa expresamente cuando una acción aún no está conectada, para evitar dar por enviado algo que no se ha enviado. El EC conservará siempre el control para aceptar vínculos, preparar documentos y autorizar qué comparte.

## Configuración Firebase requerida

El proyecto Firebase usado es `red-educativa-comunitaria`, con la aplicación web `REC-Web`.

Antes de iniciar sesión desde el dominio de Netlify:

1. Abre Firebase Console y selecciona el proyecto **Red Educativa Comunitaria**.
2. En **Authentication → Configuración → Dominios autorizados**, agrega el dominio exacto asignado por Netlify (por ejemplo, `tu-sitio.netlify.app`). No agregues una URL con rutas; solo el dominio.
3. Confirma en **Authentication → Método de acceso** que Google esté habilitado.
4. En **Firestore Database → Reglas**, publica el contenido de `firestore.rules` de este repositorio.

Las reglas incluidas permiten a cada usuario autenticado acceder únicamente a `users/{su propio UID}` y a las subcolecciones de trabajo enumeradas en `firestore.rules`. Todo lo demás queda denegado. No se debe abrir Firestore con reglas públicas.

> La configuración web de Firebase contiene una API key de identificación de proyecto, no una contraseña. La protección real de los datos depende de Authentication y de las reglas de Firestore. Nunca publiques claves privadas de cuentas de servicio.

## Publicar en Netlify

1. En Netlify, crea un sitio nuevo importando este repositorio de GitHub.
2. Selecciona la rama `main`.
3. Como es una aplicación estática sin proceso de compilación, deja vacío el comando de build.
4. Usa `.` como directorio de publicación.
5. Despliega el sitio.
6. Copia el dominio generado y agrégalo a los dominios autorizados de Firebase Authentication como se indica arriba.

Cada actualización confirmada en `main` puede activar un nuevo despliegue automático si la integración Git está habilitada.

## Estructura

- `index.html`: interfaz y lógica de la aplicación.
- `manifest.webmanifest`: configuración instalable de la PWA.
- `sw.js`: service worker y caché básica del shell.
- `icons/icon.svg`: identidad visual.
- `firestore.rules`: reglas iniciales de seguridad de Firestore.

## Instalación en Android

Abre el dominio HTTPS de Netlify en Chrome → menú ⋮ → **Instalar aplicación** o **Añadir a pantalla de inicio** (el texto puede variar).

## Privacidad y límites

No cargues información personal sensible de niñas, niños o adolescentes. Los registros de visitas y acompañamiento deben centrarse en la práctica educativa y evitar datos innecesarios de estudiantes. El directorio EC, las invitaciones y el intercambio real de documentos aún no están habilitados. Las fichas documentales no almacenan archivos. La futura vinculación EC–ECA deberá usar consentimiento explícito, permisos por microrregión y acceso únicamente a los documentos que el EC decida compartir.

## Proyecto independiente

Desarrollado como herramienta independiente de organización y comunicación. No es una aplicación oficial ni está afiliada institucionalmente a CONAFE.
