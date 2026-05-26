
# ProviEmplea - Documentación del Proyecto

## Descripción general

ProviEmplea es una plataforma de intermediación laboral desarrollada como proyecto frontend-backend. El sistema permite que la Municipalidad administre talentos, empresas, solicitudes de contacto y seguimientos del proceso laboral.

El proyecto incorpora el principio de CV Ciego, permitiendo que las empresas revisen información laboral de personas inscritas sin visualizar datos personales antes de una autorización municipal.

---

## Tecnologías utilizadas

### Backend

- Node.js
- Express
- Sequelize ORM
- MySQL
- JWT
- Swagger / OpenAPI
- OpenAPI Generator

### Frontend

- React
- Vite
- JavaScript
- Bootstrap
- React Router DOM
- Fetch API

---

## Roles del sistema

| Rol | Descripción |
|---|---|
| Administrador municipal | Gestiona talentos, empresas, solicitudes y seguimientos. |
| Empresa | Busca talentos mediante CV Ciego y solicita contacto. |
| Persona inscrita | Visualiza su espacio laboral y estado general del perfil. |

---

## Flujo principal

1. La empresa inicia sesión.
2. Busca perfiles laborales mediante CV Ciego.
3. Solicita contacto de una persona inscrita.
4. La Municipalidad revisa la solicitud.
5. El administrador aprueba o rechaza la solicitud.
6. Si la solicitud es aprobada, la empresa puede visualizar el contacto autorizado.

---

## Usuarios demo

| Rol | Correo | Contraseña |
|---|---|---|
| Administrador | admin@proviemplea.cl | admin123 |
| Empresa | empresa@proviemplea.cl | empresa123 |
| Persona inscrita | talento@proviemplea.cl | talento123 |

---

## Enlaces locales del sistema

Backend:

`http://localhost:3000`

Swagger:

`http://localhost:3000/api-docs/`

Frontend:

`http://localhost:5173`

---

## Documentación del proyecto

Esta Wiki organiza la documentación del proyecto en las siguientes secciones:

- Instalación y ejecución
- Backend y Swagger
- Frontend y roles
- Base de datos
- CV Ciego
- Pruebas realizadas
- Mejoras futuras

---

## Estado del proyecto

El sistema cuenta con backend funcional, frontend conectado, autenticación por roles, documentación Swagger, CRUD de módulos principales y flujo de CV Ciego con contacto autorizado.
