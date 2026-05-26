# CV Ciego

Esta página describe la lógica de CV Ciego implementada en el proyecto ProviEmplea y cómo se aplica dentro del flujo entre empresa, Municipalidad y persona inscrita.

---

## 1. ¿Qué es el CV Ciego?

El CV Ciego es una forma de presentar perfiles laborales ocultando datos personales de la persona inscrita.

Su objetivo es que las empresas evalúen primero la experiencia, competencias y antecedentes laborales, sin acceder directamente a información personal que pueda generar sesgos.

En ProviEmplea, este principio se aplica para proteger los datos personales de los talentos registrados en el sistema.

---

## 2. Objetivo dentro del sistema

El objetivo del CV Ciego en ProviEmplea es permitir que una empresa revise perfiles laborales sin ver información sensible antes de una autorización municipal.

Esto permite:

- Proteger los datos personales de la persona inscrita.
- Reducir sesgos en la revisión inicial.
- Mantener control municipal sobre la entrega de información.
- Permitir que el contacto se entregue solo si existe una solicitud aprobada.

---

## 3. Datos visibles para la empresa

Cuando una empresa busca talentos, puede visualizar información laboral y profesional.

Ejemplos de datos visibles:

| Dato | Descripción |
|---|---|
| Área profesional | Área en la que se desempeña la persona. |
| Nivel educacional | Formación o estudios registrados. |
| Experiencia laboral | Experiencia general del perfil. |
| Competencias técnicas | Habilidades principales. |
| Idiomas | Idiomas registrados, si corresponde. |
| Pretensión de renta | Renta esperada. |
| Estado del perfil | Estado de validación o disponibilidad. |
| Resumen profesional | Descripción general del perfil laboral. |

Estos datos permiten que la empresa evalúe la pertinencia laboral del perfil sin conocer todavía la identidad de la persona.

---

## 4. Datos ocultos antes de la aprobación

Antes de que la Municipalidad apruebe una solicitud de contacto, la empresa no debe visualizar datos personales.

Ejemplos de datos ocultos:

| Dato oculto | Motivo |
|---|---|
| Nombre | Evita identificar directamente a la persona. |
| RUT | Dato personal sensible. |
| Correo | Dato de contacto protegido. |
| Teléfono | Dato de contacto protegido. |
| Dirección | Dato personal y de ubicación. |
| Fecha de nacimiento | Puede generar sesgos por edad. |
| Género | Puede generar sesgos. |

Estos datos solo pueden visualizarse cuando existe una solicitud aprobada por la Municipalidad.

---

## 5. Flujo de CV Ciego

El flujo principal funciona de la siguiente forma:

```txt
1. La empresa inicia sesión.
2. Ingresa al módulo Buscar talentos.
3. Visualiza perfiles laborales bajo modalidad de CV Ciego.
4. Selecciona un perfil de interés.
5. Envía una solicitud de contacto.
6. La solicitud queda en revisión municipal.
7. El administrador municipal aprueba o rechaza.
8. Si se aprueba, la empresa puede visualizar el contacto autorizado.
```

---

## 6. Búsqueda de talentos

Desde el frontend, la empresa accede a la vista:

```txt
/buscar-talentos
```

En esta vista se muestran perfiles laborales sin datos personales directos.

La empresa puede buscar o filtrar perfiles según criterios como:

- Área profesional.
- Pretensión de renta.
- Estado del perfil.
- Competencias.

Esto permite realizar una búsqueda inicial sin romper la lógica de CV Ciego.

---

## 7. Solicitud de contacto

Si una empresa se interesa en un perfil, puede enviar una solicitud de contacto.

La solicitud queda registrada en el sistema y debe ser revisada por la Municipalidad.

Estados principales:

| Estado | Descripción |
|---|---|
| Pendiente / En revisión | La solicitud fue enviada y espera revisión municipal. |
| Aprobada | La Municipalidad autorizó la entrega de contacto. |
| Rechazada | La Municipalidad no autorizó la entrega de contacto. |

---

## 8. Aprobación municipal

El administrador municipal revisa las solicitudes desde el módulo:

```txt
/solicitudes
```

Desde esta vista puede:

- Ver la solicitud.
- Aprobar la solicitud.
- Rechazar la solicitud.

La aprobación municipal es el paso que permite liberar los datos de contacto.

---

## 9. Contacto autorizado

Cuando una solicitud es aprobada, la empresa puede consultar el contacto desde la vista:

```txt
/contacto-aprobado
```

También puede acceder desde:

```txt
/mis-solicitudes
```

si la solicitud aparece como aprobada.

El contacto autorizado puede incluir:

- Nombre.
- Correo.
- Teléfono.
- Área profesional.

Estos datos se muestran solo después de la aprobación municipal.

---

## 10. Endpoint protegido de contacto

El backend cuenta con un endpoint protegido para liberar contacto autorizado:

```txt
GET /api/v1/solicitudes/:id/contacto
```

Este endpoint valida:

- Que exista un token JWT válido.
- Que el usuario tenga rol autorizado.
- Que la solicitud exista.
- Que la solicitud esté aprobada.
- Que la empresa tenga permiso para consultar esa solicitud.

Si la solicitud está pendiente o rechazada, el contacto no se libera.

---

## 11. Relación con seguridad

El CV Ciego se complementa con autenticación y roles.

El sistema utiliza:

- Login con JWT.
- Rutas protegidas.
- Validación de roles.
- Relación entre usuario y empresa.
- Relación entre usuario y talento.
- Validación del estado de la solicitud.

Esto evita que un usuario no autorizado consulte información personal.

---

## 12. Validación desde frontend

Desde el frontend se valida el flujo:

```txt
Empresa → Buscar talentos → Solicitar contacto → Mis solicitudes → Contacto aprobado
```

La empresa puede revisar el estado de sus solicitudes y solo puede consultar el contacto cuando la solicitud está aprobada.

---

## 13. Validación desde backend

Desde el backend se valida que la información personal no sea entregada directamente en la búsqueda de talentos.

El endpoint de talentos aplica la lógica de CV Ciego, mostrando información laboral y ocultando información personal.

Además, el endpoint de contacto autorizado solo entrega datos si se cumplen las condiciones de seguridad y aprobación.

---

## 14. Importancia del CV Ciego en el proyecto

El CV Ciego es una parte central del sistema porque permite cumplir con el objetivo de proteger a las personas inscritas durante el proceso laboral.

También permite que la Municipalidad actúe como entidad intermediaria y autorizadora antes de entregar datos de contacto a una empresa.

---

## 15. Conclusión

La lógica de CV Ciego en ProviEmplea permite que las empresas evalúen perfiles laborales sin acceder inicialmente a datos personales.

Los datos de contacto solo se muestran cuando existe una solicitud aprobada por la Municipalidad, lo que permite proteger la información de las personas inscritas y mantener un flujo controlado dentro del sistema.
