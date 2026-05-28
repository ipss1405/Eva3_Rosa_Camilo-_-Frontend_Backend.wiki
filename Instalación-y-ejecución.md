# Instalación y ejecución

Esta página describe los pasos necesarios para levantar el proyecto ProviEmplea en ambiente local.

El sistema está dividido en dos partes:

- Backend: API REST desarrollada con Node.js, Express, Sequelize y MySQL.
- Frontend: aplicación React desarrollada con Vite y Bootstrap.

---

## 1. Requisitos previos

Antes de ejecutar el sistema se debe tener instalado:

- Node.js v18 o superior.
- npm.
- XAMPP con MySQL activo.
- Visual Studio Code.
- Navegador web.

---

## 2. Base de datos

El backend utiliza MySQL mediante XAMPP.

La base de datos utilizada es:

```txt
proviemplea_api_grupal
```

Antes de levantar el backend, se debe iniciar XAMPP y activar:

```txt
MySQL
```

---

## 3. Configuración del backend

El backend se encuentra en la carpeta:

```txt
eva3-backend-main
```

Dentro del backend, la configuración local de la base de datos se encuentra en:

```txt
src/config/config.json
```

Para XAMPP local, la configuración debe quedar con usuario `root` y contraseña `null`:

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

También se debe contar con el archivo:

```txt
src/.env
```

Ejemplo de contenido:

```env
PORT=3000
JWT_SECRET=proviemplea_secret_demo
JWT_EXPIRES_IN=8h
```

---

## 4. Instalación de dependencias del backend

Desde la carpeta del backend:

```bash
cd C:\Users\rosita\Eva3_Camilo_Rosa\eva3-backend-main
```

Instalar dependencias principales:

```bash
npm.cmd install
```

Luego entrar a la carpeta `src`:

```bash
cd src
```

Instalar dependencias del servidor generado:

```bash
npm.cmd install
```

---

## 5. Migraciones y seeders

Las migraciones crean las tablas en la base de datos.

Desde la carpeta:

```txt
eva3-backend-main\src
```

Comando para ejecutar migraciones:

```bash
npx.cmd sequelize-cli db:migrate
```

Comando para cargar datos demo:

```bash
npx.cmd sequelize-cli db:seed:all
```

Los seeders cargan usuarios y datos de prueba para poder iniciar sesión y probar el sistema.

Usuarios demo:

| Rol | Correo | Contraseña |
|---|---|---|
| Administrador | admin@proviemplea.cl | admin123 |
| Empresa | empresa@proviemplea.cl | empresa123 |
| Persona inscrita | talento@proviemplea.cl | talento123 |

> Nota: Si la base de datos ya fue migrada y los datos demo ya existen, no es necesario volver a ejecutar migraciones ni seeders.

---

## 6. Levantar backend

Para iniciar el backend, entrar a:

```bash
cd C:\Users\rosita\Eva3_Camilo_Rosa\eva3-backend-main\src
```

Ejecutar:

```bash
npm.cmd start
```

El backend queda disponible en:

```txt
http://localhost:3000
```

La documentación Swagger queda disponible en:

```txt
http://localhost:3000/api-docs/
```

---

## 7. Instalación de dependencias del frontend

El frontend se encuentra en la carpeta:

```txt
eva3-frontend-main
```

Entrar a la carpeta del frontend:

```bash
cd C:\Users\rosita\Eva3_Camilo_Rosa\eva3-frontend-main
```

Instalar dependencias:

```bash
npm.cmd install
```

---

## 8. Levantar frontend

Desde la carpeta:

```txt
eva3-frontend-main
```

Ejecutar:

```bash
npm.cmd run dev
```

El frontend queda disponible en:

```txt
http://localhost:5173
```

---

## 9. Orden correcto para ejecutar el sistema

Para probar el sistema completo, se debe seguir este orden:

```txt
1. Abrir XAMPP.
2. Activar MySQL.
3. Levantar backend desde eva3-backend-main/src con npm.cmd start.
4. Verificar Swagger en http://localhost:3000/api-docs/.
5. Levantar frontend desde eva3-frontend-main con npm.cmd run dev.
6. Abrir http://localhost:5173.
7. Iniciar sesión con alguno de los usuarios demo.
```

---

## 10. Consideraciones importantes

- No se suben carpetas `node_modules` al repositorio.
- Las dependencias se instalan con `npm.cmd install`.
- El backend debe estar levantado antes de probar el frontend.
- El frontend consume la API del backend en `http://localhost:3000`.
- El archivo `.env` no debe subirse con datos sensibles.
- El archivo `.env.example` sí puede quedar en el proyecto como referencia.
- Si se usa XAMPP sin contraseña para MySQL, en `config.json` debe quedar `"password": null`.

---

## 11. Enlaces locales

Backend:

```txt
http://localhost:3000
```

Swagger:

```txt
http://localhost:3000/api-docs/
```

Frontend:

```txt
http://localhost:5173
```

## Recomendaciones para evitar errores comunes

Esta sección reúne recomendaciones para evitar errores comunes al configurar y ejecutar el backend del proyecto ProviEmplea.

Estas indicaciones son importantes porque el backend requiere variables de entorno, conexión a base de datos y ejecución desde el directorio correcto.

---

### 1. Archivo `.env` obligatorio en ambiente local

El backend requiere un archivo `.env` dentro de la carpeta:

```txt
eva3-backend-main/src/
```

Este archivo se utiliza para configurar variables necesarias del servidor, especialmente la clave usada para generar y validar tokens JWT.

El archivo `.env` real debe existir solo en el computador local y **no debe subirse al repositorio GitHub**.

El repositorio incluye un archivo de referencia llamado:

```txt
.env.example
```

Ejemplo de contenido del archivo `.env.example`:

```env
PORT=3000
JWT_SECRET=reemplazar_con_una_clave_secreta_larga
JWT_EXPIRES_IN=8h
NODE_ENV=development
```

Para ejecutar el backend en otro computador, se debe crear manualmente un archivo `.env` tomando como referencia el contenido de `.env.example`.

**Evidencia:**

```txt
CAPTURA XX - Verificación de archivos .env y .env.example en la carpeta src
```

<img width="921" height="323" alt="image" src="https://github.com/user-attachments/assets/b93b6cee-2fbd-426c-a78d-41abcbc95c07" />


```powershell
Get-ChildItem -Force .env*
```

---

### 2. Contenido del archivo `.env.example`

Se verificó que el archivo `.env.example` contenga las variables necesarias para orientar la configuración local del backend.

**Evidencia:**

```txt
CAPTURA XX - Contenido del archivo .env.example
```

<img width="921" height="172" alt="image" src="https://github.com/user-attachments/assets/81032c0f-5d47-4819-b855-52661ae91008" />


```powershell
Get-Content .env.example
```

---

### 3. Base de datos requerida

Sequelize no crea automáticamente la base de datos principal.

Antes de ejecutar migraciones, debe existir en MySQL una base de datos con el nombre:

```txt
proviemplea_api_grupal
```

Esta base se puede crear desde phpMyAdmin, usando XAMPP.

Recomendación:

```txt
Cotejamiento: utf8mb4_general_ci
```

---

### 4. Directorio correcto para ejecutar el backend

Los comandos del backend deben ejecutarse desde la carpeta:

```txt
eva3-backend-main/src/
```

No se deben ejecutar desde la raíz `eva3-backend-main/`, ya que el servidor principal se encuentra dentro de `src`.

Comandos principales:

```bash
cd eva3-backend-main/src
npm install
npm start
```

**Evidencia:**

```txt
CAPTURA XX - Backend levantado correctamente desde la carpeta src
```

<img width="710" height="453" alt="image" src="https://github.com/user-attachments/assets/ad34cb4c-a484-468d-ac63-3abbbd9d6d36" />


```powershell
npm.cmd start
```

La captura debe mostrar que el servidor se ejecuta correctamente y que existe conexión con MySQL.

---

### 5. Comandos de Sequelize

Los comandos de Sequelize también deben ejecutarse desde:

```txt
eva3-backend-main/src/
```

Comandos usados para preparar la base de datos en un ambiente nuevo:

```bash
npx sequelize-cli db:migrate
npx sequelize-cli db:seed:all
```

Sin embargo, si la base de datos ya está creada y cargada, **no se recomienda ejecutar nuevamente migraciones o seeders**, salvo que se quiera reiniciar el ambiente de pruebas.

Para revisar el estado de las migraciones sin modificar la base de datos, se puede usar:

```bash
npx.cmd sequelize-cli db:migrate:status
```

**Evidencia opcional:**

```txt
CAPTURA XX - Estado de migraciones Sequelize
```
<img width="921" height="414" alt="image" src="https://github.com/user-attachments/assets/99d34c7b-4fe7-4532-af53-9e00dbd26068" />
<img width="919" height="305" alt="image" src="https://github.com/user-attachments/assets/6244ba27-a32c-4485-887d-2c70c04248b8" />



```powershell
npx.cmd sequelize-cli db:migrate:status
```

---

### 6. Directorio correcto para ejecutar el frontend

Los comandos del frontend deben ejecutarse desde la carpeta:

```txt
eva3-frontend-main/
```

Comandos principales:

```bash
cd eva3-frontend-main
npm install
npm run dev
```

El frontend se ejecuta en ambiente local mediante Vite.

---

### 7. Resumen de ubicaciones importantes

| Acción | Directorio |
|---|---|
| Instalar dependencias del backend | `eva3-backend-main/src/` |
| Ejecutar backend | `eva3-backend-main/src/` |
| Ejecutar migraciones Sequelize | `eva3-backend-main/src/` |
| Ejecutar seeders Sequelize | `eva3-backend-main/src/` |
| Instalar dependencias del frontend | `eva3-frontend-main/` |
| Ejecutar frontend | `eva3-frontend-main/` |

---

### 8. Recomendación final

No se debe subir al repositorio el archivo `.env` real.

El archivo que sí debe mantenerse en GitHub es:

```txt
.env.example
```

Este archivo sirve como guía para que otro integrante del equipo pueda crear su propio `.env` local y ejecutar correctamente el backend.
