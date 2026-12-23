# Configurar Firebase para la aplicación ECA

Esta guía permite habilitar el acceso con Google y el almacenamiento privado de los módulos de organización y acompañamiento.

## 1. Autorizar el dominio de Netlify

1. Publica el repositorio en un sitio de Netlify conectado a GitHub.
2. Copia el dominio que Netlify asignó.
3. Abre Firebase Console y selecciona **Red Educativa Comunitaria**.
4. Entra a **Authentication → Configuración → Dominios autorizados**.
5. Agrega solo el dominio, sin `https://` ni rutas.

## 2. Comprobar Google

En **Authentication → Método de acceso**, comprueba que Google esté habilitado. No es necesario activar otro proveedor para esta aplicación.

## 3. Publicar las reglas de Firestore actualizadas

1. Abre **Firestore Database → Reglas**.
2. Sustituye el contenido por el archivo `firestore.rules` de este repositorio.
3. Pulsa **Publicar**.

Las reglas permiten a cada cuenta ECA acceder solo a su propio espacio y a las colecciones privadas incluidas expresamente en las reglas: microrregiones, solicitudes, comunidades, visitas, fichas documentales, colegiados, APEC, acuerdos, proyectos, formación y reportes. No habilitan lectura cruzada entre cuentas ni acceso de EC.

**No uses reglas públicas ni reglas de prueba abiertas.** No habilites Firebase Storage ni cambies de plan para esta entrega.

## 4. Probar la aplicación

1. Abre el dominio HTTPS de Netlify.
2. Inicia sesión con Google.
3. Crea una microrregión y una comunidad de prueba.
4. Registra una visita y un acuerdo de prueba.
5. Cierra sesión y vuelve a entrar con la misma cuenta. Los registros deben permanecer.

Si aparece `auth/unauthorized-domain`, revisa el paso 1. Si aparece `permission-denied`, comprueba que publicaste las reglas del repositorio.

## 5. Alcance y límites actuales

- La sección Documentos y RPT registra fichas de recepción y revisión; todavía no carga, almacena ni transfiere archivos.
- Las solicitudes se guardan en el espacio privado de la ECA; todavía no llegan a la aplicación EC.
- El directorio EC, las invitaciones, las notificaciones push y la sincronización entre aplicaciones no están habilitados.
- Los reportes son concentrados de trabajo que la ECA puede preparar; no se entregan automáticamente al ECAR.
- El EC conservará el control de sus documentos y de cuándo autoriza compartirlos.

La futura integración requiere diseñar y probar permisos, consentimiento y reglas específicas antes de habilitar el intercambio entre cuentas.
