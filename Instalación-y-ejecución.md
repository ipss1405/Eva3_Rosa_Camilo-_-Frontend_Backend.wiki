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
