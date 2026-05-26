# Base de datos

Esta página describe la base de datos utilizada en el proyecto ProviEmplea, sus tablas principales, relaciones y datos de prueba.

---

## 1. Motor de base de datos

El proyecto utiliza MySQL mediante XAMPP.

La base de datos utilizada es:

```txt
proviemplea_api_grupal
```

El backend se conecta a esta base de datos mediante Sequelize ORM.

---

## 2. Configuración local

La configuración de conexión se encuentra en el archivo:

```txt
eva3-backend-main/src/config/config.json
```

Configuración usada en ambiente local con XAMPP:

```json
{
  "development": {
    "username": "root",
    "password": null,
    "database": "proviemplea_api_grupal",
    "host": "127.0.0.1",
    "dialect": "mysql"
  }
}
```

> Nota: En XAMPP local, si el usuario `root` no tiene contraseña, el campo `"password"` debe quedar como `null`.

---

## 3. Tablas principales

El sistema utiliza las siguientes tablas principales:

| Tabla | Propósito |
|---|---|
| `Talentos` | Guarda los perfiles laborales de personas inscritas. |
| `Empresas` | Guarda los datos de empresas participantes. |
| `SolicitudContactos` | Registra solicitudes de contacto entre empresas y talentos. |
| `Seguimientos` | Registra avances del proceso laboral. |
| `Catalogos` | Guarda valores reutilizables del sistema. |
| `UsuarioSistemas` | Guarda usuarios de acceso, roles y relación con empresa o talento. |
| `SequelizeMeta` | Registra las migraciones ejecutadas por Sequelize. |

---

## 4. Tabla Talentos

La tabla `Talentos` almacena la información laboral de las personas inscritas en el sistema.

Información principal:

- Código de talento.
- RUT.
- Nombre.
- Correo.
- Teléfono.
- Resumen profesional.
- Área profesional.
- Nivel educacional.
- Experiencia laboral.
- Competencias técnicas.
- Pretensión de renta.
- Estado del perfil.
- Campo activo para eliminación lógica.

Esta tabla permite aplicar la lógica de CV Ciego, mostrando a empresas solo información laboral y ocultando datos personales antes de la aprobación municipal.

---

## 5. Tabla Empresas

La tabla `Empresas` almacena información de empresas participantes.

Información principal:

- Nombre o razón social.
- RUT empresa.
- Correo.
- Teléfono.
- Rubro.
- Estado de validación.
- Campo activo para eliminación lógica.

Esta tabla permite identificar a las empresas que pueden buscar perfiles laborales y enviar solicitudes de contacto.

---

## 6. Tabla SolicitudContactos

La tabla `SolicitudContactos` registra las solicitudes que realiza una empresa para contactar a un talento.

Información principal:

- ID de empresa.
- ID de talento.
- Estado de solicitud.
- Mensaje o descripción.
- Fecha de creación.
- Campo activo.

Estados posibles:

- Pendiente.
- Aprobada.
- Rechazada.

Esta tabla es clave para controlar que los datos personales solo se entreguen después de una aprobación municipal.

---

## 7. Tabla Seguimientos

La tabla `Seguimientos` permite registrar avances del proceso laboral.

Información principal:

- ID de solicitud de contacto.
- ID de empresa.
- ID de talento.
- Tipo de seguimiento.
- Estado del seguimiento.
- Descripción.
- Fecha de registro.

Se utiliza como bitácora del proceso, permitiendo dejar evidencia de los avances realizados.

---

## 8. Tabla Catalogos

La tabla `Catalogos` guarda valores reutilizables del sistema.

Ejemplos de datos que puede contener:

- Estados.
- Rubros.
- Modalidades.
- Jornadas.
- Idiomas.
- Niveles educacionales.

Esta tabla ayuda a evitar que ciertos valores se repitan de forma manual en varias partes del sistema.

---

## 9. Tabla UsuarioSistemas

La tabla `UsuarioSistemas` permite administrar los usuarios que pueden ingresar al sistema.

Información principal:

- Nombre.
- Email.
- Contraseña encriptada.
- Rol.
- Empresa asociada.
- Talento asociado.

Roles utilizados:

| Rol | Descripción |
|---|---|
| `admin` | Usuario municipal administrador. |
| `empresa` | Usuario asociado a una empresa. |
| `talento` | Usuario asociado a una persona inscrita. |

Relaciones usadas:

```txt
empresa_id
talento_id
```

Estas relaciones permiten saber si un usuario pertenece a una empresa o a un talento específico.

---

## 10. Relaciones principales

Las relaciones principales del modelo son:

```txt
Empresa 1 ─── N SolicitudContactos
Talento 1 ─── N SolicitudContactos
SolicitudContacto 1 ─── N Seguimientos
Empresa 1 ─── N Seguimientos
Talento 1 ─── N Seguimientos
UsuarioSistema N ─── 1 Empresa
UsuarioSistema N ─── 1 Talento
```

Estas relaciones permiten representar el flujo completo:

```txt
Empresa solicita contacto → Municipalidad revisa → Se aprueba o rechaza → Se registra seguimiento
```

---

## 11. Migraciones

Las tablas fueron creadas mediante migraciones Sequelize.

Las migraciones se encuentran en:

```txt
eva3-backend-main/src/migrations
```

Comando para ejecutar migraciones:

```bash
npx.cmd sequelize-cli db:migrate
```

Comando para revisar estado de migraciones:

```bash
npx.cmd sequelize-cli db:migrate:status
```

> Nota: Si la base de datos ya está creada y las migraciones aparecen como `up`, no es necesario volver a ejecutarlas.

---

## 12. Seeders

Los seeders permiten cargar datos de prueba en la base de datos.

Los seeders se encuentran en:

```txt
eva3-backend-main/src/seeders
```

Comando para ejecutar seeders:

```bash
npx.cmd sequelize-cli db:seed:all
```

Los seeders permiten cargar:

- Talentos demo.
- Empresas demo.
- Solicitudes demo.
- Seguimientos demo.
- Catálogos demo.
- Usuarios demo.

---

## 13. Usuarios demo

Los usuarios demo permiten probar el inicio de sesión por rol.

| Rol | Correo | Contraseña |
|---|---|---|
| Administrador | admin@proviemplea.cl | admin123 |
| Empresa | empresa@proviemplea.cl | empresa123 |
| Persona inscrita | talento@proviemplea.cl | talento123 |

Las contraseñas son almacenadas en la base de datos de forma encriptada mediante bcrypt.

---

## 14. Eliminación lógica

El sistema utiliza eliminación lógica mediante el campo:

```txt
activo
```

Esto permite ocultar registros sin eliminarlos físicamente de la base de datos.

Ejemplo:

```txt
activo = true  → registro visible
activo = false → registro inactivo o eliminado lógicamente
```

---

## 15. Importancia para el flujo CV Ciego

La base de datos permite implementar el flujo de CV Ciego porque separa la información laboral de la información personal.

Antes de una aprobación municipal, la empresa solo puede ver información laboral del talento.

Después de una solicitud aprobada, el sistema permite consultar el contacto autorizado.

---

## 16. Conclusión

La base de datos de ProviEmplea permite administrar talentos, empresas, solicitudes, seguimientos, catálogos y usuarios del sistema.

Su estructura permite mantener el flujo principal del proyecto: búsqueda de perfiles mediante CV Ciego, solicitud de contacto, aprobación municipal y contacto autorizado.
