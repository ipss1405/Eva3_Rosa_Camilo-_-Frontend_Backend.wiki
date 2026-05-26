# Mejoras futuras

Esta página presenta mejoras que podrían incorporarse en versiones posteriores del proyecto ProviEmplea.

Las mejoras futuras no forman parte obligatoria del alcance actual, pero permiten proyectar el crecimiento del sistema y dejar identificadas funcionalidades que podrían desarrollarse más adelante.

---

## 1. Registro público de personas inscritas

En la versión actual, la gestión de talentos o personas inscritas se realiza desde el panel administrador municipal.

Como mejora futura, se propone implementar un formulario público para que una persona pueda registrarse directamente en la plataforma.

Este flujo debería considerar:

- Formulario de inscripción.
- Validación de RUT.
- Validación de correo.
- Control de duplicados.
- Creación automática del perfil laboral.
- Creación de usuario con rol talento.
- Asociación entre usuario y talento.
- Confirmación de registro.

---

## 2. Perfil personal del usuario talento

Actualmente el portal persona inscrita funciona como una vista informativa.

Como mejora futura, se podría implementar una vista real donde la persona pueda revisar su perfil desde datos entregados por el backend.

Ejemplo de endpoint futuro:

```txt
GET /api/talentos/me
```

Esto permitiría mostrar información como:

- Estado del perfil.
- Área profesional.
- Nivel educacional.
- Experiencia.
- Competencias.
- Pretensión de renta.
- Estado de validación.

---

## 3. Actualización de antecedentes

Otra mejora futura sería permitir que la persona inscrita solicite actualización de sus antecedentes.

Esto podría implementarse mediante un endpoint como:

```txt
POST /api/talentos/me/solicitud-actualizacion
```

La solicitud podría quedar pendiente de revisión por parte de la Municipalidad.

El flujo sería:

```txt
Persona solicita actualización → Municipalidad revisa → Admin aprueba o modifica datos
```

---

## 4. Estado real del proceso para persona inscrita

Se propone implementar una vista donde la persona inscrita pueda consultar el avance real de su proceso laboral.

La vista podría mostrar:

- Perfil registrado.
- Perfil en revisión.
- Perfil validado.
- Empresa interesada.
- Solicitud de contacto aprobada.
- Seguimiento iniciado.
- Proceso finalizado.

Esto permitiría entregar mayor transparencia a la persona usuaria.

---

## 5. Panel de usuarios del sistema

Actualmente el sistema trabaja con usuarios demo para los roles principales.

Como mejora futura, se podría implementar un módulo administrativo para gestionar usuarios del sistema.

Este módulo permitiría:

- Crear usuarios.
- Editar usuarios.
- Asignar roles.
- Asociar usuario a empresa.
- Asociar usuario a talento.
- Activar o desactivar cuentas.

---

## 6. Recuperación de contraseña

Se podría incorporar un flujo de recuperación de contraseña para los usuarios registrados.

Este flujo podría incluir:

- Solicitud de recuperación.
- Envío de enlace al correo.
- Token temporal.
- Cambio seguro de contraseña.
- Validación de expiración del enlace.

---

## 7. Notificaciones por correo

Otra mejora importante sería implementar notificaciones automáticas por correo electrónico.

Ejemplos de notificaciones:

- Confirmación de registro.
- Solicitud de contacto enviada.
- Solicitud aprobada.
- Solicitud rechazada.
- Nuevo seguimiento registrado.
- Actualización de estado del perfil.

Esto permitiría mejorar la comunicación entre Municipalidad, empresas y personas inscritas.

---

## 8. Reportes administrativos

Se propone agregar reportes para apoyar la gestión municipal.

Ejemplos:

- Cantidad de talentos registrados.
- Cantidad de empresas validadas.
- Solicitudes pendientes.
- Solicitudes aprobadas.
- Solicitudes rechazadas.
- Seguimientos por estado.
- Áreas profesionales más solicitadas.

Estos reportes podrían exportarse en formatos como Excel o PDF.

---

## 9. Mejora visual y responsive

Aunque el frontend cuenta con diseño responsive, se pueden seguir incorporando mejoras visuales.

Mejoras posibles:

- Ajustes para celulares.
- Mejoras de accesibilidad.
- Mejor contraste de colores.
- Mejoras en tablas responsivas.
- Mensajes visuales más claros.
- Indicadores de carga.
- Confirmaciones más amigables.

---

## 10. Mejoras de seguridad

Como mejora futura, se podrían reforzar aspectos de seguridad del sistema.

Ejemplos:

- Expiración y renovación de token.
- Bloqueo por múltiples intentos fallidos.
- Validación avanzada de permisos.
- Registro de auditoría.
- Control de acciones administrativas.
- Sanitización adicional de entradas.
- Validación de datos sensibles.

---

## 11. Historial y auditoría

Se podría agregar un registro de auditoría para dejar constancia de acciones importantes dentro del sistema.

Ejemplos:

- Usuario que creó un talento.
- Usuario que validó una empresa.
- Usuario que aprobó una solicitud.
- Fecha y hora de cada acción.
- Cambios realizados en registros importantes.

Esto permitiría mayor trazabilidad del proceso municipal.

---

## 12. Mejoras en CV Ciego

El CV Ciego puede seguir fortaleciéndose.

Mejoras posibles:

- Código anónimo por talento.
- Mayor control de campos visibles para empresas.
- Revisión municipal antes de publicar perfiles.
- Registro de quién accede a un contacto.
- Control de permisos por solicitud.
- Filtros avanzados sin revelar identidad.

---

## 13. Integración con documentos

Como mejora futura, se podría permitir que las personas inscritas adjunten documentos relacionados con su perfil laboral.

Ejemplos:

- Currículum.
- Certificados.
- Licencias.
- Portafolio.
- Antecedentes laborales.

Estos documentos deberían mantenerse protegidos y visibles solo para usuarios autorizados.

---

## 14. Mejoras en seguimiento laboral

El módulo Seguimientos puede crecer para representar mejor el avance del proceso.

Mejoras posibles:

- Línea de tiempo del proceso.
- Estados personalizados.
- Comentarios internos.
- Fechas de entrevistas.
- Resultado final del proceso.
- Alertas de seguimiento pendiente.

---

## 15. Despliegue en servidor

Actualmente el proyecto fue probado en ambiente local.

Como mejora futura, se podría desplegar el sistema en un servidor o plataforma en la nube.

Esto requeriría:

- Configuración de servidor.
- Base de datos en ambiente productivo.
- Variables de entorno seguras.
- Dominio o subdominio.
- Certificado SSL.
- Configuración de despliegue frontend.
- Configuración de despliegue backend.

---

## 16. Conclusión

Las mejoras futuras propuestas permitirían transformar ProviEmplea en una plataforma más completa y cercana a un entorno productivo.

El alcance actual permitió implementar el flujo principal del sistema: administración municipal, búsqueda bajo CV Ciego, solicitudes de contacto, aprobación municipal, contacto autorizado y seguimiento del proceso.

Las funcionalidades futuras quedarían como una segunda etapa de desarrollo.
