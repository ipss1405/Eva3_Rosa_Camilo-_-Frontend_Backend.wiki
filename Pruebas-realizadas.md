# Pruebas realizadas

Esta página reúne las pruebas funcionales realizadas para validar el funcionamiento del proyecto ProviEmplea.

Las pruebas fueron realizadas principalmente desde:

- Swagger UI para validar el backend.
- Navegador web para validar el frontend.
- phpMyAdmin para revisar la base de datos.
- Terminal/CMD para verificar ejecución de backend y frontend.

> Nota: En este proyecto no se utilizó Postman como herramienta principal de evidencia. La validación se realizó mediante Swagger UI y pruebas desde el frontend conectado al backend.

---

## 1. Backend levantado correctamente

Se levantó el backend desde la carpeta:

```txt
eva3-backend-main/src
```

Comando utilizado:

```bash
npm.cmd start
```

Resultado esperado:

```txt
Servidor ejecutándose en puerto 3000
```

**Evidencia:**

```txt
Captura 01 - Backend ejecutándose en terminal
```
<img width="566" height="370" alt="image" src="https://github.com/user-attachments/assets/6df573aa-8d4c-4fa8-9cad-0acf7d8e38f8" />
<img width="840" height="317" alt="image" src="https://github.com/user-attachments/assets/010c1830-b299-43d5-a7be-5b9708dc3124" />

---

## 2. Swagger UI funcionando

Se verificó que Swagger UI cargara correctamente desde:

```txt
http://localhost:3000/api-docs/
```

Swagger permite revisar los endpoints documentados del backend y validar las operaciones principales.

**Evidencia:**

```txt
Captura 02 - Swagger UI abierto
```
<img width="966" height="583" alt="image" src="https://github.com/user-attachments/assets/87ec46a9-d523-42ad-be40-cda44108ffd5" />
<img width="965" height="412" alt="image" src="https://github.com/user-attachments/assets/18d51846-9b8a-4a55-a5d3-e0604db38c76" />
<img width="1001" height="396" alt="image" src="https://github.com/user-attachments/assets/83f3db8c-5907-4e4e-8934-ba23ff8c46e6" />
<img width="785" height="393" alt="image" src="https://github.com/user-attachments/assets/915b0206-6849-4c05-bb30-21b1e0877228" />
<img width="825" height="391" alt="image" src="https://github.com/user-attachments/assets/4fd9f999-e387-4326-8440-f25b162341ee" />
<img width="765" height="360" alt="image" src="https://github.com/user-attachments/assets/6302e725-c404-4709-8422-eef3f86a6986" />

---
### Validación de endpoints desde Swagger

Además de verificar que Swagger UI cargara correctamente, se probaron endpoints principales usando la opción **Try it out** y **Execute**, obteniendo respuestas correctas desde el backend.

Endpoints validados:

- GET `/api/talentos`
<img width="718" height="453" alt="image" src="https://github.com/user-attachments/assets/8a36f4e3-3b63-4d30-938a-2efe2efff4bc" />
<img width="718" height="453" alt="image" src="https://github.com/user-attachments/assets/8a36f4e3-3b63-4d30-938a-2efe2efff4bc" />

- GET `/api/empresas`
<img width="1100" height="456" alt="image" src="https://github.com/user-attachments/assets/bcf41e40-cf07-4cd4-87ba-48d5cb7152b9" />
<img width="1100" height="456" alt="image" src="https://github.com/user-attachments/assets/bcf41e40-cf07-4cd4-87ba-48d5cb7152b9" />

- GET `/api/solicitudes`
<img width="914" height="440" alt="image" src="https://github.com/user-attachments/assets/dc4d16c4-5649-4f27-8932-f481435b55c3" />
<img width="914" height="440" alt="image" src="https://github.com/user-attachments/assets/dc4d16c4-5649-4f27-8932-f481435b55c3" />

- GET `/api/seguimientos`

<img width="870" height="490" alt="image" src="https://github.com/user-attachments/assets/48f427f5-21ff-42c6-a883-1648c4302926" />
<img width="870" height="490" alt="image" src="https://github.com/user-attachments/assets/48f427f5-21ff-42c6-a883-1648c4302926" />

#### Se validaron endpoints principales desde Swagger UI mediante la opción Try it out y Execute, obteniendo respuestas 200 OK desde el backend. Las operaciones de creación, edición, aprobación y consulta también fueron validadas desde el frontend, ya que las pantallas consumen directamente los endpoints de la API mediante Fetch API.
---

## 3. Frontend levantado correctamente

Se levantó el frontend desde la carpeta:

```txt
eva3-frontend-main
```

Comando utilizado:

```bash
npm.cmd run dev
```

Resultado esperado:

```txt
http://localhost:5173
```

**Evidencia :**

```txt
Captura 03 - Frontend ejecutándose en terminal
```
<img width="840" height="253" alt="image" src="https://github.com/user-attachments/assets/73fb99fa-797c-424d-9790-cc1214e8d344" />

---

## 4. Página inicial del sistema

Se verificó que la página inicial de ProviEmplea cargara correctamente desde:

```txt
http://localhost:5173
```

Esta pantalla permite acceder al inicio de sesión del sistema.

**Evidencia sugerida:**

```txt
Captura 04 - Página inicial del frontend
```
<img width="1271" height="673" alt="image" src="https://github.com/user-attachments/assets/6133dc35-4375-4965-bb08-e112a719ea50" />

---

## 5. Prueba de login

Se probaron los tres usuarios demo del sistema.

| Rol | Correo | Contraseña | Resultado |
|---|---|---|---|
| Administrador | admin@proviemplea.cl | admin123 | Acceso correcto |
| Empresa | empresa@proviemplea.cl | empresa123 | Acceso correcto |
| Persona inscrita | talento@proviemplea.cl | talento123 | Acceso correcto |

Resultado esperado:

```txt
Cada usuario ingresa al panel correspondiente según su rol.
```

**Evidencia:**

```txt
Captura 05 - Login del sistema
```
<img width="1349" height="646" alt="image" src="https://github.com/user-attachments/assets/b1f594da-fc00-4f68-b0b6-15b7e3a1dcc8" />

---

## 6. Panel administrador municipal

Se ingresó con el usuario administrador:

```txt
admin@proviemplea.cl
admin123
```

El sistema redirigió correctamente al panel administrador.

Desde este rol se revisaron los módulos:

- Talentos.
- Empresas.
- Solicitudes.
- Seguimientos.

**Evidencia sugerida:**

```txt
Captura 06 - Panel administrador
```
<img width="1304" height="653" alt="image" src="https://github.com/user-attachments/assets/3e24b3e0-87e0-4501-96e7-d51549e8fe77" />

---

## 7. Módulo Talentos

Se revisó el módulo de gestión de talentos desde el rol administrador.

Funcionalidades validadas:

- Listar talentos.
- Ver detalle.
- Crear talento.
- Editar talento.
- Validar perfil.
- Eliminar registro.

Resultado esperado:

```txt
El administrador puede gestionar perfiles laborales de personas inscritas.
```

**Evidencia:**

```txt
Captura 07 - Módulo Talentos
```
<img width="1139" height="449" alt="image" src="https://github.com/user-attachments/assets/1df89218-50bd-451b-ac87-817167c2c8cb" />

---

## 8. Módulo Empresas

Se revisó el módulo de gestión de empresas desde el rol administrador.

Funcionalidades validadas:

- Listar empresas.
- Ver detalle.
- Crear empresa.
- Editar empresa.
- Validar empresa.
- Eliminar registro.

Resultado esperado:

```txt
El administrador puede gestionar empresas participantes del sistema.
```

**Evidencia sugerida:**

```txt
Captura 08 - Módulo Empresas
```
<img width="1144" height="455" alt="image" src="https://github.com/user-attachments/assets/dc573dfe-4643-4c87-a18f-12f9860e13e0" />

---

## 9. Módulo Solicitudes

Se revisó el módulo de solicitudes desde el rol administrador.

Funcionalidades validadas:

- Listar solicitudes.
- Ver detalle de solicitud.
- Aprobar solicitud.
- Rechazar solicitud.

Resultado esperado:

```txt
El administrador municipal puede aprobar o rechazar solicitudes de contacto.
```

**Evidencia :**

```txt
Captura 09 - Módulo Solicitudes
```
<img width="1153" height="517" alt="image" src="https://github.com/user-attachments/assets/5cd953a2-1442-4caf-be9c-d06583b9fe28" />

---

## 10. Módulo Seguimientos

Se revisó el módulo de seguimientos desde el rol administrador.

Funcionalidades validadas:

- Listar seguimientos.
- Ver detalle.
- Crear nuevo seguimiento.
- Asociar seguimiento a solicitud, empresa y talento.

Resultado esperado:

```txt
El sistema permite registrar avances del proceso laboral como bitácora.
```

**Evidencia sugerida:**

```txt
Captura 10 - Módulo Seguimientos
```
<img width="1094" height="517" alt="image" src="https://github.com/user-attachments/assets/522fc0bf-5fb5-4275-b474-7d54534fae85" />

---

## 11. Portal empresa

Se ingresó con el usuario empresa:

```txt
empresa@proviemplea.cl
empresa123
```

El sistema redirigió correctamente al portal empresa.

Desde este rol se revisaron los módulos:

- Buscar talentos.
- Mis solicitudes.
- Contacto aprobado.

**Evidencia sugerida:**

```txt
Captura 11 - Portal empresa
```
<img width="1324" height="633" alt="image" src="https://github.com/user-attachments/assets/e9b9a78e-1a51-4907-85c3-d8e7d3bbb5f8" />

---

## 12. Búsqueda de talentos con CV Ciego

Desde el portal empresa se revisó la vista:

```txt
/buscar-talentos
```

Se validó que la empresa pueda revisar perfiles laborales sin acceder directamente a datos personales.

Datos visibles:

- Área profesional.
- Nivel educacional.
- Experiencia.
- Competencias.
- Pretensión de renta.
- Estado del perfil.

Datos protegidos antes de aprobación:

- Nombre.
- RUT.
- Correo.
- Teléfono.

Resultado esperado:

```txt
La empresa puede revisar perfiles laborales bajo modalidad de CV Ciego.
```

**Evidencia sugerida:**

```txt
Captura 12 - Buscar talentos con CV Ciego
```
<img width="1172" height="494" alt="image" src="https://github.com/user-attachments/assets/50f11e65-aa5e-43cf-9e0f-704493916015" />

---

## 13. Solicitud de contacto

Desde la vista Buscar talentos, la empresa puede enviar una solicitud de contacto.

Resultado esperado:

```txt
La solicitud queda registrada y en estado pendiente o en revisión municipal.
```

También se validó que el sistema controle solicitudes duplicadas pendientes para la misma empresa y talento.

**Evidencia sugerida:**

```txt
Captura 13 - Solicitud de contacto enviada
```
<img width="1230" height="483" alt="image" src="https://github.com/user-attachments/assets/67d1ad61-b19a-4cda-80f6-18558a3e378a" />

---

## 14. Mis solicitudes

Desde el portal empresa se revisó la vista:

```txt
/mis-solicitudes
```

Esta vista permite consultar el estado de las solicitudes realizadas por la empresa.

Estados posibles:

- En revisión.
- Aprobada.
- Rechazada.

Resultado esperado:

```txt
La empresa puede revisar el avance de sus solicitudes sin modificar decisiones municipales.
```

**Evidencia sugerida:**

```txt
Captura 14 - Mis solicitudes de empresa
```
<img width="1084" height="497" alt="image" src="https://github.com/user-attachments/assets/12013d86-c807-4b15-b764-f1844ff57386" />

---

## 15. Contacto aprobado

Se revisó la vista:

```txt
/contacto-aprobado
```

Esta vista permite consultar los datos de contacto solo cuando la solicitud fue aprobada por la Municipalidad.

Resultado esperado:

```txt
El contacto solo se muestra si la solicitud está aprobada.
```

**Evidencia sugerida:**

```txt
Captura 15 - Contacto autorizado visible
```
<img width="1174" height="476" alt="image" src="https://github.com/user-attachments/assets/54f9d994-65e9-4055-830c-048be599fab8" />

---

## 16. Portal persona inscrita

Se ingresó con el usuario talento/persona inscrita:

```txt
talento@proviemplea.cl
talento123
```

Se verificó la vista informativa:

```txt
/talento
```

Esta vista muestra el espacio laboral de la persona inscrita, estado general del perfil y explicación de la protección de datos.

Resultado esperado:

```txt
La persona inscrita puede acceder a una vista informativa de su perfil y estado general.
```

**Evidencia sugerida:**

```txt
Captura 16 - Portal persona inscrita
```
<img width="1258" height="655" alt="image" src="https://github.com/user-attachments/assets/df56adcd-1eb2-4429-830a-75551f46c292" />

---

## 17. Base de datos en phpMyAdmin

Se revisó la base de datos desde phpMyAdmin.

Base de datos utilizada:

```txt
proviemplea_api_grupal
```

Tablas principales revisadas:

- Talentos.
- Empresas.
- SolicitudContactos.
- Seguimientos.
- Catalogos.
- UsuarioSistemas.
- SequelizeMeta.

Resultado esperado:

```txt
Las tablas se encuentran creadas y con datos de prueba cargados.
```

**Evidencia sugerida:**

```txt
Captura 17 - Base de datos en phpMyAdmin
```
<img width="1341" height="312" alt="image" src="https://github.com/user-attachments/assets/7fc6b770-84af-4a2b-99b3-78dcb506f110" />

<img width="1280" height="398" alt="image" src="https://github.com/user-attachments/assets/72b85323-7854-4fb6-9708-a7df695028d8" />
<img width="1090" height="532" alt="image" src="https://github.com/user-attachments/assets/3d2e6eeb-0b4d-4640-8dbe-b87b721e607d" />
<img width="1039" height="169" alt="image" src="https://github.com/user-attachments/assets/f5daddf2-99fe-4c34-8c93-d0f7a2b6792b" />

<img width="1065" height="537" alt="image" src="https://github.com/user-attachments/assets/87e3c436-8a5d-4bd5-9f37-1fec8fbd5105" />
<img width="1053" height="505" alt="image" src="https://github.com/user-attachments/assets/fdad2873-7fd7-4128-96f3-ec57c2bf2b97" />
<img width="1015" height="543" alt="image" src="https://github.com/user-attachments/assets/297f63da-ceab-442e-86a1-eed5743919a1" />
<img width="966" height="374" alt="image" src="https://github.com/user-attachments/assets/40754dd4-9eb0-4f9c-86d5-825d534ca57c" />
<img width="970" height="503" alt="image" src="https://github.com/user-attachments/assets/5fff6f3f-18fb-4a89-b249-fd55a8e6759a" />

---

## 18. Pruebas de seguridad y roles

Se validó que el sistema trabaje con roles diferenciados:

- Administrador municipal.
- Empresa.
- Persona inscrita.

Cada rol accede a vistas específicas según sus permisos.

Resultado esperado:

```txt
Los usuarios solo visualizan las opciones correspondientes a su rol.
```

**Evidencia:**

```txt
Captura 18 - Navegación por rol
```
La seguridad por roles se validó mediante las capturas anteriores de los tres accesos principales:

- Captura 06: Panel administrador.
- Captura 11: Portal empresa.
- Captura 16: Portal persona inscrita.

Estas evidencias muestran que cada usuario accede únicamente a las vistas correspondientes a su rol.

---

## 19. Pruebas de contacto protegido

Se validó que los datos personales del talento no se muestran directamente durante la búsqueda de perfiles.

Los datos de contacto solo se liberan cuando:

- Existe una solicitud de contacto.
- La solicitud fue aprobada por la Municipalidad.
- El usuario tiene permisos para consultar la solicitud.

Resultado esperado:

```txt
El sistema protege los datos personales hasta que exista autorización municipal.
```

**Evidencia sugerida:**

```txt
Captura 19 - Contacto protegido / contacto autorizado
```
<img width="1203" height="494" alt="image" src="https://github.com/user-attachments/assets/2c3f8ba1-039f-435f-acff-d5086404c7fa" />

---

## 20. Resumen de resultados

| Prueba | Resultado |
|---|---|
| Backend levantado | Correcto |
| Swagger funcionando | Correcto |
| Frontend levantado | Correcto |
| Login admin | Correcto |
| Login empresa | Correcto |
| Login persona inscrita | Correcto |
| Panel administrador | Correcto |
| Portal empresa | Correcto |
| Portal persona inscrita | Correcto |
| CV Ciego | Correcto |
| Contacto autorizado | Correcto |
| Base de datos conectada | Correcto |

---

## 21. Conclusión de pruebas

Las pruebas realizadas permitieron confirmar que el sistema ProviEmplea funciona correctamente en ambiente local.

Se validó la conexión entre frontend y backend, el inicio de sesión por roles, la gestión de módulos principales, la lógica de CV Ciego y el acceso controlado a datos personales mediante aprobación municipal.
