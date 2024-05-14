# Estructura del Proyecto

El proyecto sigue una estructura de carpetas y archivos común para una aplicación web basada en Node.js:

- app.js: Este archivo es el punto de entrada principal de la aplicación. Contiene la configuración del servidor Express, la definición de rutas, la configuración de middleware y la lógica de manejo de solicitudes.
- views: Esta carpeta contiene los archivos de plantillas EJS utilizados para renderizar las páginas HTML dinámicas.
    - user.ejs: Plantilla para la página de usuario que permite realizar operaciones CRUD.
    - login.ejs: Plantilla para la página de inicio de sesión y registro.
    - home.ejs: Plantilla para la página de inicio.
    - check.ejs: Plantilla para la página de verificación de autenticación de dos factores (2FA).
- lib\img: Esta carpeta contiene archivos estáticos como imágenes.
- js: Esta carpeta contiene archivos estáticos JS.
- cs: Esta carpeta contiene archivos estáticos CS.