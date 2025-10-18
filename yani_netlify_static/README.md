Yani de todo un poco — Static site + Netlify CMS (free)
======================================================

Contenido del ZIP
-----------------
- index.html             -> Catálogo público + carrito (sin backend)
- admin-local.html       -> Panel local sencillo para agregar productos y descargar JSON
- admin/index.html       -> Netlify CMS loader (requiere configuración en Netlify)
- admin/config.yml       -> Configuración de Netlify CMS (usa git-gateway)
- content/products.json  -> Productos iniciales (puedes editar)
- public/_redirects      -> Para Netlify (rutas SPA)
- images/ (vacío)        -> Aquí se guardarán las imágenes si usás Netlify CMS

Número de WhatsApp configurado en index.html: +54 9 11 2170 1998 (5491121701998)
Si querés cambiarlo, editá la variable WA_NUMBER en index.html.

Cómo publicar en Netlify + GitHub (resumen)
------------------------------------------
1) Subí este proyecto a un repositorio público en GitHub (ej. "yani-de-todo-un-poco").

2) En Netlify:
   - Conectá el repo (Add new site → Import from GitHub).
   - Build command: no hace falta (sitio estático).
   - Publish directory: la raíz del repo.

3) Activá Netlify Identity en la configuración del sitio (Site settings → Identity → Enable Identity).
   - En "Services", activá Git Gateway.
   - En "Identity → Settings" invite a los administradores que usarán el CMS (tu cuenta de Netlify).

4) Una vez Identity + Git Gateway activados, entrá a:
   https://<tu-sitio>.netlify.app/admin
   - Iniciá sesión con Netlify Identity (te enviarán un correo para confirmar).
   - Netlify CMS ahora podrá editar productos directamente y crear commits en tu repo.

Nota importante: para que Netlify CMS pueda commitear y subir imágenes al repo necesitas:
- Tener el repo conectado.
- Habilitar Git Gateway (requiere Identity habilitado).
Estos pasos son gratuitos en Netlify (Spark).

Si preferís no configurar Netlify Identity, podés usar admin-local.html para agregar productos localmente y descargar el archivo JSON. Luego subilo manualmente al repo en content/products.json.

Soporte
-------
Si querés, yo te dejo el repo listo y te explico paso a paso (con capturas) cómo:
- Crear el repo en GitHub y subir los archivos.
- Conectar el repo a Netlify.
- Activar Netlify Identity y Git Gateway.
- Probar /admin con Netlify CMS.
