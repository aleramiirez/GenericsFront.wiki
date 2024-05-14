# 1. Estructura del Proyecto

## Detalles del servicio

- Descripción: Servicio frontend que proporciona la interfaz de usuario para interactuar con los microservicios del sistema.
- Tecnologías y Frameworks:
    - ``React.js``
    - ``Redux`` (para la gestión del estado)
    - ``React Router`` (para el enrutamiento)
    - ``Material-UI`` (para la interfaz de usuario)
    - ``Axios`` (para realizar solicitudes HTTP)
    - ``JWT Decode`` (para decodificar tokens JWT)
    - ``Formik`` (para la gestión de formularios)
    - ``Yup`` (para la validación de formularios)
    - ``Enzyme`` (para pruebas de componentes)
    - ``ESLint y Prettier`` (para el formateo y linting del código)

##  Componentes Principales

### Login Component

- Descripción: Componente para el inicio de sesión de usuarios.
- Funcionalidades:
   - Validación de credenciales.
   - Envío de solicitudes de inicio de sesión al servicio de registro.
   - Almacenamiento del token JWT devuelto para autenticación posterior.

### Register Component
- Descripción: Componente para el registro de nuevos usuarios.
- Funcionalidades:
    - Validación de datos de registro.
    - Envío de solicitudes de registro al servicio de registro.

### User Management Component

- Descripción: Componente para la gestión de usuarios.
- Funcionalidades:
    - Visualización de la lista de usuarios registrados.
    - Creación de usuarios
    - Edición y eliminación de usuarios.
    - Visualización de usuarios por ``nombre``, ``apellidos``, ``edad``, ``correo``, ``dirección`` y ``teléfono``

## Seguridad
Para garantizar la seguridad en el front-end, se implementan las siguientes medidas:

- Autenticación basada en tokens JWT: Se envía el token JWT al backend en cada solicitud para validar la identidad del usuario.
- Almacenamiento seguro de tokens: Los tokens JWT se almacenan de forma segura en el almacenamiento local del navegador y se envían solo a través de conexiones HTTPS.
- Protección contra XSS y CSRF: Se aplican medidas de seguridad para prevenir ataques de scripting entre sitios (XSS) y falsificación de solicitudes entre sitios (CSRF).

## Requisitos del Sistema
- ``Node.js``: Se requiere Node.js 14 o superior para la ejecución del front-end.
- ``Navegador Web``: Se recomienda utilizar Google Chrome, Mozilla Firefox o Microsoft Edge para la visualización óptima de la interfaz de usuario.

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