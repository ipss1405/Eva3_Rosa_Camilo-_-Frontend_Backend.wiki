# Backend y Swagger

Esta página describe el backend del proyecto ProviEmplea y la documentación Swagger/OpenAPI utilizada para revisar y probar los endpoints de la API.

---

## 1. Descripción del backend

El backend de ProviEmplea corresponde a una API REST desarrollada con Node.js, Express, Sequelize ORM y MySQL.

Su objetivo principal es gestionar los datos del sistema y entregar servicios al frontend para los distintos roles:

- Administrador municipal.
- Empresa.
- Persona inscrita o talento.

El backend permite administrar:

- Talentos.
- Empresas.
- Solicitudes de contacto.
- Seguimientos.
- Catálogos.
- Usuarios del sistema.
- Autenticación y roles.
- Contacto autorizado bajo aprobación municipal.

---

## 2. Tecnologías utilizadas

El backend fue desarrollado utilizando:

- Node.js.
- Express.
- Sequelize ORM.
- Sequelize CLI.
- MySQL.
- XAMPP.
- JWT.
- bcryptjs.
- Swagger / OpenAPI.
- OpenAPI Generator.
- Middleware de autenticación.
- Middleware de roles.

---

## 3. Arquitectura general

El proyecto backend fue trabajado siguiendo una estructura organizada en capas:

```txt
src/
├── api/
├── config/
├── controllers/
├── middlewares/
├── migrations/
├── models/
├── routes/
├── seeders/
├── services/
├── utils/
├── expressServer.js
├── index.js
└── logger.js
```

La lógica del backend se organiza principalmente en:

| Carpeta | Descripción |
|---|---|
| `controllers` | Reciben las solicitudes y coordinan las respuestas. |
| `services` | Contienen la lógica principal del sistema. |
| `models` | Definen las entidades Sequelize. |
| `routes` | Definen las rutas disponibles. |
| `middlewares` | Validan autenticación y roles. |
| `migrations` | Crean y modifican tablas en MySQL. |
| `seeders` | Cargan datos de prueba. |
| `config` | Contiene configuración de conexión a base de datos. |

---

## 4. Swagger / OpenAPI

El backend cuenta con documentación Swagger disponible en:

```txt
http://localhost:3000/api-docs/
```

Swagger permite visualizar los endpoints, revisar sus parámetros y probar las operaciones disponibles desde el navegador.

El proyecto incluye archivos OpenAPI como:

```txt
openapi.yaml
openapi_completo_ok.yaml
openapi_talentos_ok.yaml
```

La documentación principal permite revisar los módulos de:

- Sistema.
- Talentos.
- Empresas.
- Solicitudes.
- Seguimientos.
- Catálogos.

---

## 5. Ejecución del backend

Para levantar el backend se debe iniciar MySQL desde XAMPP.

Luego se debe entrar a la carpeta:

```txt
eva3-backend-main/src
```

Ejecutar:

```bash
npm.cmd start
```

El backend queda disponible en:

```txt
http://localhost:3000
```

Swagger queda disponible en:

```txt
http://localhost:3000/api-docs/
```

---

## 6. Autenticación JWT

El backend implementa autenticación mediante JSON Web Token.

Endpoint de login:

```txt
POST /api/auth/login
```

Ejemplo de credenciales:

```json
{
  "email": "admin@proviemplea.cl",
  "password": "admin123"
}
```

Respuesta esperada:

```json
{
  "status": "ok",
  "message": "Login exitoso",
  "token": "TOKEN_JWT",
  "usuario": {
    "id": 1,
    "email": "admin@proviemplea.cl",
    "rol": "admin"
  }
}
```

El token permite acceder a rutas protegidas del sistema.

---

## 7. Roles implementados

El backend considera tres roles principales:

| Rol | Descripción |
|---|---|
| `admin` | Usuario municipal que administra talentos, empresas, solicitudes y seguimientos. |
| `empresa` | Usuario asociado a una empresa registrada. Puede buscar perfiles y solicitar contacto. |
| `talento` | Usuario asociado a una persona inscrita o perfil laboral. |

Además, la tabla de usuarios permite asociar:

```txt
empresa_id
talento_id
```

Esto permite que el backend identifique si el usuario pertenece a una empresa o a un talento específico.

---

## 8. Middlewares

Se implementaron middlewares para proteger rutas.

Archivos principales:

```txt
src/middlewares/authMiddleware.js
src/middlewares/roleMiddleware.js
```

### authMiddleware

Valida que la solicitud tenga un token JWT válido.

### roleMiddleware

Permite restringir rutas según el rol del usuario autenticado.

Ejemplo:

```js
roleMiddleware('admin', 'empresa')
```

---

## 9. Endpoints principales

### Sistema

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/health` | Verifica el estado de la API. |

---

### Talentos

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/talentos` | Lista talentos aplicando CV Ciego. |
| GET | `/api/talentos/:id` | Obtiene talento completo por ID. |
| POST | `/api/talentos` | Crea un talento. |
| PUT | `/api/talentos/:id` | Actualiza un talento. |
| PATCH | `/api/talentos/:id/estado` | Cambia estado del perfil. |
| DELETE | `/api/talentos/:id` | Eliminación lógica del talento. |

---

### Empresas

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/empresas` | Lista empresas. |
| GET | `/api/empresas/:id` | Obtiene empresa por ID. |
| POST | `/api/empresas` | Crea una empresa. |
| PUT | `/api/empresas/:id` | Actualiza una empresa. |
| PATCH | `/api/empresas/:id/validacion` | Cambia estado de validación. |
| DELETE | `/api/empresas/:id` | Eliminación lógica de empresa. |

---

### Solicitudes

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/solicitudes` | Lista solicitudes de contacto. |
| GET | `/api/solicitudes/:id` | Obtiene solicitud por ID. |
| POST | `/api/solicitudes` | Crea una solicitud de contacto. |
| PUT | `/api/solicitudes/:id` | Actualiza una solicitud. |
| PATCH | `/api/solicitudes/:id/estado` | Cambia estado de solicitud. |
| DELETE | `/api/solicitudes/:id` | Eliminación lógica de solicitud. |

---

### Seguimientos

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/seguimientos` | Lista seguimientos. |
| GET | `/api/seguimientos/:id` | Obtiene seguimiento por ID. |
| POST | `/api/seguimientos` | Crea un seguimiento. |
| PUT | `/api/seguimientos/:id` | Actualiza seguimiento. |
| PATCH | `/api/seguimientos/:id/estado` | Cambia estado del seguimiento. |
| DELETE | `/api/seguimientos/:id` | Eliminación lógica de seguimiento. |

---

### Catálogos

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/catalogos` | Lista catálogos. |
| GET | `/api/catalogos/:id` | Obtiene catálogo por ID. |
| POST | `/api/catalogos` | Crea catálogo. |
| PUT | `/api/catalogos/:id` | Actualiza catálogo. |
| DELETE | `/api/catalogos/:id` | Eliminación lógica de catálogo. |

---

### Contacto autorizado

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/v1/solicitudes/:id/contacto` | Libera contacto solo si la solicitud está aprobada. |

Este endpoint está protegido por JWT y respeta el principio de CV Ciego.

---

## 10. Reglas de negocio implementadas

El backend incorpora reglas de negocio como:

- No permitir talentos duplicados por RUT, correo o código.
- No permitir empresas duplicadas por RUT o correo.
- Evitar solicitudes pendientes duplicadas para la misma empresa y talento.
- Permitir validar talentos desde administración.
- Permitir validar empresas desde administración.
- Permitir aprobar o rechazar solicitudes.
- Registrar seguimientos del proceso.
- Usar eliminación lógica mediante el campo `activo`.
- Liberar datos personales solo cuando existe aprobación municipal.

---

## 11. CV Ciego desde backend

El endpoint:

```txt
GET /api/talentos
```

aplica la lógica de CV Ciego.

Esto significa que entrega información laboral del talento, pero oculta datos personales como:

- Nombre.
- RUT.
- Correo.
- Teléfono.
- Dirección.
- Fecha de nacimiento.

La empresa puede revisar perfiles laborales, pero no acceder a datos personales hasta que una solicitud sea aprobada por la Municipalidad.

---

## 12. Códigos de respuesta usados

| Código | Uso |
|---|---|
| 200 | Operación exitosa. |
| 201 | Recurso creado correctamente. |
| 400 | Datos inválidos o incompletos. |
| 401 | Token inválido, ausente o expirado. |
| 403 | Usuario sin permisos suficientes. |
| 404 | Recurso no encontrado. |
| 409 | Conflicto por duplicado o regla de negocio. |
| 500 | Error interno del servidor. |

---

## 13. Pruebas realizadas desde Swagger

Desde Swagger UI se revisaron los endpoints principales del backend:

- Listar talentos.
- Crear talento.
- Validar talento.
- Eliminar talento.
- Listar empresas.
- Crear empresa.
- Validar empresa.
- Listar solicitudes.
- Aprobar o rechazar solicitudes.
- Listar seguimientos.
- Crear seguimiento.
- Listar catálogos.
- Probar reglas de negocio y respuestas de error.

También se validó el login JWT desde backend y el uso de usuarios demo.

---

## 14. Observación técnica

Durante el desarrollo se ajustó la configuración local de MySQL para trabajar con XAMPP sin contraseña.

En el archivo:

```txt
src/config/config.json
```

la configuración local debe quedar con:

```json
"password": null
```

Esto evita errores de conexión cuando el usuario `root` de XAMPP no tiene contraseña.

---

## 15. Conclusión

El backend de ProviEmplea permite gestionar los datos principales del sistema, proteger rutas mediante JWT, aplicar roles de usuario y documentar la API mediante Swagger/OpenAPI.

Además, implementa la lógica de CV Ciego, evitando que las empresas accedan a datos personales antes de una aprobación municipal.
