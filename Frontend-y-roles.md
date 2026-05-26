# Frontend y roles

Esta página describe el frontend del proyecto ProviEmplea, sus tecnologías, rutas principales y comportamiento según el rol del usuario autenticado.

---

## 1. Descripción del frontend

El frontend de ProviEmplea fue desarrollado como una aplicación web en React. Su objetivo es entregar una interfaz clara para que los distintos usuarios puedan interactuar con el sistema según su rol.

La aplicación permite acceder a tres tipos de vistas principales:

- Panel administrador municipal.
- Portal empresa.
- Portal persona inscrita.

El frontend se conecta con el backend mediante Fetch API, consumiendo los endpoints disponibles en:

```txt
http://localhost:3000
```

---

## 2. Tecnologías utilizadas

El frontend fue desarrollado utilizando:

- React.
- Vite.
- JavaScript.
- Bootstrap.
- React Router DOM.
- Fetch API.
- CSS personalizado.

---

## 3. Ejecución del frontend

Para ejecutar el frontend se debe ingresar a la carpeta:

```txt
eva3-frontend-main
```

Instalar dependencias:

```bash
npm.cmd install
```

Levantar el proyecto:

```bash
npm.cmd run dev
```

El sistema queda disponible en:

```txt
http://localhost:5173
```

---

## 4. Conexión con backend

El frontend consume la API del backend mediante solicitudes HTTP realizadas con Fetch API.

Para que el frontend funcione correctamente, el backend debe estar ejecutándose en:

```txt
http://localhost:3000
```

Además, la base de datos MySQL debe estar activa mediante XAMPP.

---

## 5. Login por roles

El sistema cuenta con una pantalla de inicio de sesión que permite acceder según el rol del usuario.

Usuarios demo:

| Rol | Correo | Contraseña |
|---|---|---|
| Administrador | admin@proviemplea.cl | admin123 |
| Empresa | empresa@proviemplea.cl | empresa123 |
| Persona inscrita | talento@proviemplea.cl | talento123 |

Al iniciar sesión correctamente, el sistema guarda el token JWT y los datos del usuario en el navegador.

---

## 6. Redirección según rol

Después del login, el sistema redirige al usuario según su rol:

```txt
admin   → /admin
empresa → /empresa
talento → /talento
```

Esto permite separar las funcionalidades disponibles para cada tipo de usuario.

---

## 7. Rutas principales

| Ruta | Rol | Descripción |
|---|---|---|
| `/` | Público | Página de inicio del sistema. |
| `/login` | Público | Pantalla de inicio de sesión. |
| `/admin` | Admin | Panel principal del administrador municipal. |
| `/talentos` | Admin | Gestión de talentos. |
| `/empresas` | Admin | Gestión de empresas. |
| `/solicitudes` | Admin | Gestión de solicitudes de contacto. |
| `/seguimientos` | Admin | Gestión de seguimientos del proceso. |
| `/empresa` | Empresa | Panel principal de empresa. |
| `/buscar-talentos` | Empresa | Búsqueda de perfiles laborales mediante CV Ciego. |
| `/mis-solicitudes` | Empresa | Consulta de solicitudes enviadas por la empresa. |
| `/contacto-aprobado` | Empresa | Consulta de contacto autorizado por la Municipalidad. |
| `/talento` | Talento | Portal informativo de persona inscrita. |

---

## 8. Rutas protegidas

El frontend utiliza rutas protegidas para evitar que un usuario acceda a pantallas que no corresponden a su rol.

Ejemplo:

- Un usuario empresa no debe acceder al panel administrador.
- Un usuario talento no debe acceder a módulos de empresa.
- Un usuario no autenticado debe volver al login.

Esto permite mantener una navegación ordenada y coherente con los permisos definidos en el sistema.

---

## 9. Navbar dinámico

El menú de navegación cambia según el rol autenticado.

### Administrador municipal

El administrador visualiza accesos a:

- Inicio.
- Talentos.
- Empresas.
- Solicitudes.
- Seguimientos.

### Empresa

La empresa visualiza accesos a:

- Inicio.
- Buscar talentos.
- Mis solicitudes.
- Contacto aprobado.

### Persona inscrita

La persona inscrita visualiza su acceso al portal informativo.

---

## 10. Panel administrador municipal

El panel administrador permite gestionar los módulos principales del sistema.

Funcionalidades disponibles:

- Ver panel general.
- Gestionar talentos.
- Gestionar empresas.
- Revisar solicitudes.
- Registrar seguimientos.

Este rol representa a la Municipalidad como entidad encargada de validar perfiles, revisar empresas y aprobar o rechazar solicitudes de contacto.

---

## 11. Gestión de talentos

Desde el módulo Talentos, el administrador puede:

- Listar talentos.
- Ver detalle.
- Crear talento.
- Editar información.
- Validar perfil.
- Eliminar registros de prueba o registros inactivos.

Este módulo permite administrar la información laboral de las personas inscritas.

---

## 12. Gestión de empresas

Desde el módulo Empresas, el administrador puede:

- Listar empresas.
- Ver detalle.
- Crear empresa.
- Editar información.
- Validar empresa.
- Eliminar registros.

Este módulo permite controlar qué empresas forman parte del sistema.

---

## 13. Gestión de solicitudes

Desde el módulo Solicitudes, el administrador puede revisar las solicitudes de contacto enviadas por empresas.

Acciones disponibles:

- Ver solicitud.
- Aprobar solicitud.
- Rechazar solicitud.

La aprobación municipal es necesaria para que una empresa pueda acceder al contacto de una persona inscrita.

---

## 14. Gestión de seguimientos

Desde el módulo Seguimientos, el administrador puede registrar avances del proceso laboral.

El módulo se utiliza como bitácora, permitiendo dejar registro de:

- Solicitud asociada.
- Empresa.
- Talento.
- Tipo de avance.
- Estado.
- Descripción.

---

## 15. Portal empresa

El portal empresa permite que una empresa revise perfiles laborales bajo la modalidad de CV Ciego.

Funcionalidades disponibles:

- Buscar talentos.
- Filtrar perfiles.
- Solicitar contacto.
- Revisar solicitudes enviadas.
- Consultar contacto autorizado.

La empresa no puede ver datos personales antes de que exista una aprobación municipal.

---

## 16. Buscar talentos

La vista Buscar talentos permite explorar perfiles laborales.

La empresa puede revisar información como:

- Área profesional.
- Nivel educacional.
- Experiencia.
- Competencias.
- Pretensión de renta.
- Estado del perfil.

Los datos personales no se muestran en esta etapa, respetando el principio de CV Ciego.

---

## 17. Mis solicitudes

La vista Mis solicitudes permite que la empresa revise el estado de sus solicitudes.

Estados posibles:

- En revisión.
- Aprobada.
- Rechazada.

Cuando una solicitud está aprobada, se habilita la consulta de contacto autorizado.

---

## 18. Contacto aprobado

La vista Contacto aprobado permite consultar los datos de contacto de una persona inscrita solo cuando la solicitud fue aprobada por la Municipalidad.

El sistema puede consultar el contacto ingresando el ID de la solicitud o recibiendo el ID desde la vista Mis solicitudes.

---

## 19. Portal persona inscrita

El portal persona inscrita representa el acceso informativo del usuario con rol talento.

La vista permite visualizar:

- Correo de la sesión.
- Tipo de acceso.
- Estado general del perfil.
- Etapas del proceso.
- Explicación del CV Ciego.
- Información sobre contacto autorizado.

En esta versión, el portal persona funciona como una vista informativa/demo. La inscripción directa y actualización real de datos quedan propuestas como mejora futura.

---

## 20. Flujo principal desde frontend

```txt
1. El usuario ingresa a la página inicial.
2. Selecciona iniciar sesión.
3. Ingresa credenciales.
4. El sistema identifica el rol.
5. Redirige al panel correspondiente.
6. El usuario accede solo a las opciones permitidas para su rol.
```

---

## 21. Flujo empresa con CV Ciego

```txt
1. La empresa inicia sesión.
2. Ingresa a Buscar talentos.
3. Revisa perfiles laborales sin datos personales.
4. Solicita contacto de un talento.
5. La solicitud queda en revisión municipal.
6. El administrador aprueba o rechaza.
7. Si se aprueba, la empresa accede a Contacto aprobado.
```

---

## 22. Pruebas realizadas en frontend

Se validó desde el navegador:

- Carga de la página inicial.
- Login con usuario administrador.
- Login con usuario empresa.
- Login con usuario talento.
- Redirección según rol.
- Acceso a rutas protegidas.
- Visualización del panel administrador.
- Visualización del portal empresa.
- Visualización del portal persona inscrita.
- Búsqueda de talentos.
- Consulta de solicitudes.
- Consulta de contacto aprobado.
- Conexión correcta con el backend.

---

## 23. Conclusión

El frontend de ProviEmplea permite interactuar con el sistema de forma diferenciada según el rol del usuario.

La aplicación se conecta correctamente al backend, respeta la separación de permisos y permite demostrar el flujo principal de CV Ciego, solicitud de contacto, aprobación municipal y contacto autorizado.
