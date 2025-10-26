# Historias de Usuario – LTI

## Publicar Vacante

**Como** reclutador,
**quiero** publicar una nueva vacante en la plataforma,
**para que** los candidatos puedan postularse fácilmente y el proceso de selección inicie de forma centralizada.

**Criterios de Aceptación:**
- Debo poder ingresar los detalles de la vacante (título, descripción, requisitos, ubicación, etc.).
- La vacante debe quedar visible en el portal de candidatos.
- Debo recibir confirmación de que la vacante fue publicada correctamente.

**Notas Adicionales:**
- Integración con job boards externos opcional.

**Historias de Usuario Relacionadas:**
- Gestionar postulaciones de candidatos.

---

## Visualizar Pipeline de Selección

**Como** miembro del equipo de talento,
**quiero** visualizar el pipeline de candidatos para cada vacante,
**para que** pueda monitorear el avance y tomar decisiones informadas.

**Criterios de Aceptación:**
- Debo ver las etapas del proceso y los candidatos en cada etapa.
- Puedo mover candidatos entre etapas.
- El pipeline se actualiza en tiempo real.

**Notas Adicionales:**
- Acceso restringido según permisos.

**Historias de Usuario Relacionadas:**
- Calificar candidatos.

---

## Recibir Notificaciones Inteligentes

**Como** candidato,
**quiero** recibir notificaciones sobre el estado de mi postulación,
**para que** esté informado de los avances y próximos pasos.

**Criterios de Aceptación:**
- Recibo notificaciones por email o push en cada cambio relevante.
- El mensaje es claro y personalizado.
- Puedo configurar mis preferencias de notificación.

**Notas Adicionales:**
- Integración con servicios de email y push.

**Historias de Usuario Relacionadas:**
- Postularme a vacantes.

---

## Calificar y Comentar Candidatos

**Como** hiring manager,
**quiero** calificar y dejar comentarios sobre los candidatos,
**para que** el equipo pueda tomar decisiones colaborativas y documentadas.

**Criterios de Aceptación:**
- Puedo asignar un puntaje o calificación a cada candidato.
- Puedo dejar comentarios visibles para el equipo.
- El historial de calificaciones y comentarios queda registrado.

**Notas Adicionales:**
- Notificaciones automáticas al equipo cuando se deja feedback.

**Historias de Usuario Relacionadas:**
- Visualizar pipeline de selección.

---

## Generar Reportes y Analítica

**Como** responsable de recursos humanos,
**quiero** generar reportes y visualizar analíticas del proceso de selección,
**para que** pueda identificar cuellos de botella y mejorar la eficiencia.

**Criterios de Aceptación:**
- Puedo seleccionar el tipo de reporte y el rango de fechas.
- Los reportes incluyen métricas clave (tiempo de contratación, fuentes de candidatos, etc.).
- Puedo exportar los reportes en formatos estándar (PDF, Excel).

**Notas Adicionales:**
- Acceso solo para usuarios autorizados.

**Historias de Usuario Relacionadas:**
- Publicar vacante
- Visualizar pipeline.

---

# Priorización y Estimación de Historias de Usuario

| Historia de Usuario                   | Impacto en el Usuario y Valor de Negocio                                                                 | Urgencia (Mercado/Feedback) | Complejidad y Esfuerzo      | Riesgos y Dependencias                                                                                  |
|---------------------------------------|---------------------------------------------------------------------------------------------------------|-----------------------------|-----------------------------|---------------------------------------------------------------------------------------------------------|
| Publicar Vacante                      | Alta: Permite iniciar el proceso de selección, visibilidad y captación de talento.                      | Muy alta                    | Media                       | Dependencia de integración con job boards externos.                                                     |
| Visualizar Pipeline de Selección      | Alta: Mejora la gestión y visibilidad del proceso, facilita decisiones rápidas y colaborativas.          | Alta                        | Media                       | Depende de la gestión de vacantes y postulaciones; requiere actualización en tiempo real.               |
| Recibir Notificaciones Inteligentes   | Media-Alta: Mejora la experiencia del candidato y reduce incertidumbre, aumenta engagement.              | Alta                        | Media                       | Integración con servicios de email/push; depende de eventos generados por otras funcionalidades.        |
| Calificar y Comentar Candidatos       | Alta: Facilita la colaboración y la toma de decisiones informadas, mejora la calidad de contratación.    | Media-Alta                  | Media                       | Depende de la visualización del pipeline y la gestión de candidatos; riesgo de baja adopción interna.   |
| Generar Reportes y Analítica          | Muy alta: Permite optimización continua, identificación de cuellos de botella y reporting estratégico.   | Alta                        | Alta                        | Depende de la calidad de los datos recolectados; requiere acceso a múltiples fuentes y permisos.        |

## Tickets de Trabajo para la Historia de Usuario: Publicar Vacante

---

### Ticket 1: Crear Formulario de Publicación de Vacante

**Descripción Detallada:**  
Desarrollar el formulario en la interfaz de usuario para que los reclutadores puedan ingresar los detalles de una nueva vacante (título, descripción, requisitos, ubicación, etc.).  
Propósito: Permitir la captura estructurada de información relevante para la vacante.

**Criterios de Aceptación:**  
- El formulario debe incluir todos los campos requeridos.
- Validaciones de campos obligatorios y formatos.
- Mensaje de error en caso de datos incompletos o inválidos.

**Prioridad:** Alta

**Estimación de Esfuerzo:** 3 puntos de historia

**Asignación:** Equipo Frontend

**Etiquetas o Tags:** UI, feature, vacantes, alta

**Comentarios y Notas:**  
Considerar usabilidad y accesibilidad.

**Enlaces o Referencias:**  
- [Historia de Usuario: Publicar Vacante](#publicar-vacante)

**Historial de Cambios:**  
- Creación inicial del ticket.

---

### Ticket 2: Implementar Endpoint Backend para Crear Vacante

**Descripción Detallada:**  
Desarrollar el endpoint en el backend que reciba y procese la información del formulario de vacante, almacenando los datos en la base de datos.

**Criterios de Aceptación:**  
- El endpoint debe recibir y validar los datos enviados.
- Persistencia correcta en la base de datos.
- Respuesta adecuada ante éxito o error.

**Prioridad:** Alta

**Estimación de Esfuerzo:** 3 puntos de historia

**Asignación:** Equipo Backend

**Etiquetas o Tags:** backend, API, vacantes, alta

**Comentarios y Notas:**  
Asegurar validación de datos y manejo de errores.

**Enlaces o Referencias:**  
- [Historia de Usuario: Publicar Vacante](#publicar-vacante)

**Historial de Cambios:**  
- Creación inicial del ticket.

---

### Ticket 3: Mostrar Vacante Publicada en el Portal de Candidatos

**Descripción Detallada:**  
Permitir que las vacantes publicadas sean visibles en el portal de candidatos, mostrando la información relevante y permitiendo la postulación.

**Criterios de Aceptación:**  
- Las vacantes nuevas aparecen en el listado del portal.
- Visualización clara de los detalles de la vacante.
- Botón de postulación disponible.

**Prioridad:** Alta

**Estimación de Esfuerzo:** 2 puntos de historia

**Asignación:** Equipo Frontend

**Etiquetas o Tags:** UI, feature, portal-candidatos, vacantes

**Comentarios y Notas:**  
Verificar que solo vacantes activas sean visibles.

**Enlaces o Referencias:**  
- [Historia de Usuario: Publicar Vacante](#publicar-vacante)

**Historial de Cambios:**  
- Creación inicial del ticket.

---

### Ticket 4: Integración Opcional con Job Boards Externos

**Descripción Detallada:**  
Desarrollar la funcionalidad para publicar automáticamente la vacante en portales de empleo externos seleccionados.

**Criterios de Aceptación:**  
- Configuración para seleccionar job boards externos.
- Confirmación de publicación exitosa o manejo de errores.
- Registro de los portales donde se publicó la vacante.

**Prioridad:** Media

**Estimación de Esfuerzo:** 5 puntos de historia

**Asignación:** Equipo Backend / Integraciones

**Etiquetas o Tags:** integración, job-boards, vacantes, opcional

**Comentarios y Notas:**  
Considerar APIs de los principales portales de empleo.

**Enlaces o Referencias:**  
- [Historia de Usuario: Publicar Vacante](#publicar-vacante)

**Historial de Cambios:**  
- Creación inicial del ticket.

---

### Ticket 5: Notificación de Publicación Exitosa al Reclutador

**Descripción Detallada:**  
Enviar una notificación (email o mensaje en la plataforma) al reclutador confirmando la publicación exitosa de la vacante.

**Criterios de Aceptación:**  
- Notificación enviada automáticamente tras la publicación.
- Mensaje claro y personalizado.
- Registro de notificaciones enviadas.

**Prioridad:** Media

**Estimación de Esfuerzo:** 2 puntos de historia

**Asignación:** Equipo Backend / Notificaciones

**Etiquetas o Tags:** notificaciones, backend, vacantes

**Comentarios y Notas:**  
Permitir configuración de preferencias de notificación.

**Enlaces o Referencias:**  
- [Historia de Usuario: Publicar Vacante](#publicar-vacante)

**Historial de Cambios:**  
- Creación inicial del ticket.

---