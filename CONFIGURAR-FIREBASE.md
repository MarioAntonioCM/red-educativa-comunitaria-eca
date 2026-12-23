# Configurar Firebase para la aplicación ECA

Esta guía es necesaria para que el acceso con Google y el guardado de datos funcionen en el dominio publicado.

## 1. Autorizar el dominio de Netlify

1. Publica el repositorio en un sitio de Netlify conectado a GitHub.
2. Copia el dominio que Netlify asignó, por ejemplo `nombre-del-sitio.netlify.app`.
3. Abre [Firebase Console](https://console.firebase.google.com/) y selecciona **Red Educativa Comunitaria**.
4. Entra a **Authentication → Configuración → Dominios autorizados**.
5. Pulsa **Agregar dominio** y pega solo el dominio, sin `https://` y sin rutas.
6. Guarda.

## 2. Comprobar Google

En **Authentication → Método de acceso**, comprueba que el proveedor **Google** esté habilitado. Esta aplicación utiliza la cuenta de Google de cada ECA.

## 3. Publicar reglas privadas de Firestore

1. Abre **Firestore Database → Reglas**.
2. Sustituye el contenido por el archivo `firestore.rules` de este repositorio.
3. Pulsa **Publicar**.

Las reglas permiten que cada cuenta acceda solamente a su propio documento y a sus subcolecciones privadas `regions` y `requests`. No habilites lectura pública ni uses reglas de prueba abiertas.

## 4. Probar

1. Abre el dominio HTTPS de Netlify.
2. Inicia sesión con Google.
3. Crea una microrregión de prueba.
4. Crea una solicitud de prueba.
5. Cierra sesión y vuelve a entrar con la misma cuenta. Los registros deben seguir ahí.

Si aparece `auth/unauthorized-domain`, revisa el paso 1. Si aparece `permission-denied`, revisa el paso 3.

## Nota sobre la integración EC–ECA

Las reglas de esta etapa aíslan los datos de cada ECA. No habilitan todavía invitaciones ni acceso de EC a solicitudes compartidas. Eso requiere una segunda etapa de diseño de permisos y reglas para consentimiento, microrregiones y documentos autorizados. No se deben abrir estas reglas para acelerar esa integración.
