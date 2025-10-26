# Modelo de Datos Esencial para Sistema de Gestión de Selección (ATS)
Como arquitecto de software, analizando los casos de uso, las entidades esenciales se centran en la relación entre la Vacante, el Candidato y la Postulación (el proceso que los une).

* Vacante (Job Opening)	La posición abierta que se debe cubrir.
* Candidato (Candidate)	La persona que aplica o es registrada en el sistema.
* Postulación (Application)	La relación específica entre un Candidato y una Vacante, representando el Proceso de Selección.
* Usuario (User)	Los miembros del equipo interno (reclutadores, managers, admins) que interactúan con el sistema.
* Etapa (Stage)	Las fases definidas del pipeline de selección.
* Comentario/Feedback (Comment/Feedback)	Las notas, evaluaciones y calificaciones internas.
* Archivo Adjunto (Attachment)	Documentos como CVs, cartas de presentación o información complementaria.

---

1. Vacante (Job Opening)

    * ID_Vacante (PK) Identificador Único	Clave principal.
    * Título Cadena de texto Título del puesto.
    * Descripción Texto largo Detalles del trabajo.
    * Requisitos	Texto largo / Lista	Habilidades o experiencia requerida.
    * Salario	Número / Rango	Salario ofrecido.
    * Responsable (FK)	ID_Usuario	Usuario asignado como responsable.
    * Fecha_Cierre	Fecha	Fecha límite para aplicar o cierre de la vacante.
    * Estado	Enum (Abierta, Cerrada, Borrador)	Estado actual de la vacante.

--- 

2. Candidato (Candidate)

    * ID_Candidato (PK)	Identificador Único	Clave principal.
    * Nombre_Completo	Cadena de texto	Nombre del candidato.
    * Email	Cadena de texto	Contacto principal.
    * Experiencia	Texto largo / JSON	Resumen de experiencia laboral y habilidades.
    * Origen	Cadena de texto	Cómo fue registrado (Web, LinkedIn, Job board, Manual).
    * Ultima_Actualizacion	Timestamp	Fecha de la última modificación de su perfil.
    * Estado_Base	Enum (Activo, Archivado, Eliminado)	Para mantener la base limpia.

3. Postulación (Application)

    * ID_Postulacion (PK)	Identificador Único	Clave principal.
    * ID_Candidato (FK)	ID_Candidato	Relación con el Candidato.
    * ID_Vacante (FK)	ID_Vacante	Relación con la Vacante.
    * ID_Etapa_Actual (FK)	ID_Etapa	Etapa actual en el proceso (preselección, entrevista, etc.).
    * Fecha_Aplicacion	Timestamp	Momento en que el candidato se postuló.
    * Score_Calculado	Número	Puntuación de afinidad candidato-vacante.
    * Estado_Postulacion	Enum (Activa, Contratado, Rechazado, Retirada)	Resultado final del proceso.

4. Entidades de Soporte Clave

    * Etapa	ID_Etapa (PK), Nombre (Ej. "Oferta"), Orden	Postulación → Etapa (N:1)
    * Usuario	ID_Usuario (PK), Nombre, Email, Rol (Reclutador, Admin, Manager)	Vacante → Usuario (N:1); Comentario → Usuario (N:1)
    * Comentario/Feedback	ID_Comentario (PK), ID_Postulacion (FK), ID_Usuario (FK), Contenido, Calificación (Opcional)	Postulación → Comentario (1:N)
    * Archivo Adjunto	ID_Archivo (PK), ID_Candidato (FK), Nombre_Archivo, URL_Almacenamiento, Tipo (CV, Portafolio)	Candidato → Archivo Adjunto (1:N)

## Resumen de Relaciones
El modelo se centra en la relación N:M (muchos a muchos) entre Candidato y Vacante, resuelta por la entidad Postulación.

* Candidato ↔ Postulación: 1:N (Un candidato puede tener varias postulaciones).
* Vacante ↔ Postulación: 1:N (Una vacante recibe múltiples postulaciones).
* Postulación ↔ Etapa: N:1 (Muchas postulaciones están en una misma etapa).
* Vacante ↔ Usuario: N:1 (Una vacante es gestionada por un único responsable).
* Postulación ↔ Comentario: 1:N (Una postulación genera múltiples comentarios y feedbacks).
* Candidato ↔ Archivo Adjunto: 1:N (Un candidato sube múltiples archivos/documentos).

### Contenido del segundo prompt para obtener entidades adicionales para manejar la personalización, la interacción y la analítica del proceso.

## Entidades Adicionales Clave para un ATS

1. Plantilla de Vacante (Job Template)

Permite a los reclutadores crear vacantes rápidamente a partir de modelos predefinidos. Esto es crucial para la consistencia y eficiencia en organizaciones con puestos recurrentes.

* ID_Plantilla (PK)	Identificador Único	Clave principal.
* Nombre	Cadena de texto	Nombre de la plantilla (Ej. "Plantilla Desarrollador Senior").
* Contenido_Base	Texto largo / JSON	Descripción y requisitos predefinidos que se copian a la * Vacante.
* ID_Etapas_Default (FK)	ID_Etapa (Lista)	Secuencia de etapas preestablecida para la * vacante creada.
* Activa	Booleano	Si la plantilla está disponible para uso.

Relación Clave

    Plantilla de Vacante → Vacante (1:N): Una plantilla puede ser utilizada para crear múltiples vacantes.

2. Interacción (Interaction / Communication Log)

Registra todas las comunicaciones con el candidato (correos electrónicos, llamadas, reuniones). Esto proporciona una historia completa y evita la duplicación de esfuerzos por parte del equipo.

* ID_Interaccion (PK)	Identificador Único	Clave principal.
* ID_Postulacion (FK)	ID_Postulacion	Relación clave con el proceso específico.
* ID_Usuario (FK)	ID_Usuario	Usuario interno que realizó/registró la interacción.
* Tipo	Enum (Email, Llamada, Reunión, Nota)	Tipo de contacto.
* Fecha_Interaccion	Timestamp	Momento en que ocurrió la interacción.
* Contenido	Texto largo	El cuerpo del mensaje, resumen de la llamada, etc.
* Éxito	Booleano	Si la interacción fue exitosa (Ej. Candidato respondió).

Relación Clave

    Postulación → Interacción (1:N): Una postulación genera un registro histórico de múltiples interacciones.

3. Habilidad (Skill / Competency)

Permite estandarizar las habilidades requeridas en las vacantes y las que posee el candidato. Es fundamental para la búsqueda, el filtrado y el cálculo de afinidad (Score_Calculado).

* ID_Habilidad (PK)	Identificador Único	Clave principal.
* Nombre	Cadena de texto	Nombre de la habilidad (Ej. "Python", "Liderazgo", "MySQL").
* Categoría	Cadena de texto	Clasificación (Ej. "Técnica", "Blanda", "Idioma").
* Tipo_Afiliacion	Enum (Requerida, Deseable)	Para ponderar su importancia en la Vacante.

Relación Clave (Entidad de Unión)

La relación entre Habilidad y Vacante o Candidato es N:M (muchos a muchos), por lo que requerirás una tabla de unión:

    Vacante_Habilidad:

        ID_Vacante (FK), ID_Habilidad (FK) (PK compuesta).

        Campo adicional: Nivel_Requerido (Ej. 1-5) para la vacante.

    Candidato_Habilidad:

        ID_Candidato (FK), ID_Habilidad (FK) (PK compuesta).

        Campo adicional: Nivel_Candidato (Ej. 1-5) para el candidato.