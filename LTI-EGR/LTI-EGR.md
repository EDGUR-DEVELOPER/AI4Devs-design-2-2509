# Descripción breve del software
El sistema “LTI” es una plataforma de gestión de procesos de selección (ATS – Applicant Tracking System) diseñada para empresas que desean optimizar todo el ciclo de contratación, desde la publicación de vacantes hasta la incorporación y seguimiento del candidato.
Fue creado con el propósito de agilizar, centralizar y hacer más inteligente el proceso de reclutamiento, dirigido a equipos de talento (TA), recursos humanos, hiring managers y reclutadores internos o externos en industrias que contratan regularmente (por ejemplo tecnología, servicios profesionales, retail, manufactura). El problema que busca resolver es la dispersión de datos, la comunicación fragmentada, largos tiempos de contratación, baja visibilidad del proceso, y la dificultad para medir calidad de contratación y optimizar pipelines.  

A diferencia de muchos ATS tradicionales (monolíticos, poco flexibles) o de soluciones open-source genéricas, “LTI” se posiciona como una plataforma modular, altamente integrable y centrada en experiencia tanto del candidato como del reclutador, lo que permite acelerar adopción y obtener valor desde el inicio.

## Beneficios concretos para el usuario/cliente:

* Reducción significativa del tiempo de contratación gracias a automatización de tareas rutinarias y mejor pipeline visual.
* Mejora de la calidad del hire mediante scoring, análisis de datos e integración con assessment externos.
* Visibilidad de todo el proceso con dashboards en tiempo real, permitiendo decisiones más informadas.
* Mejor experiencia del candidato (portal moderno, comunicación fluida) y del equipo interno (colaboración integrada, menor fricción).

## Aspectos innovadores/únicos:

* Arquitectura “plug-and-play” para integraciones con job boards, HRIS, plataformas de assessment, calendarios y herramientas de video entrevistа.
* Motor de matching inteligente + recomendación de candidatos basado en perfiles, skills y métricas de éxito histórico.
* UX moderno tanto en web como móvil, con notificaciones inteligentes y colaboración en equipo (comentarios, tareas, feedback de hiring manager).

## Ventajas competitivas frente a alternativas:

* Frente a open-source: mayor robustez, soporte, interfaz pulida, menos necesidad de inversión inicial de desarrollo.
* Frente a soluciones comerciales maduras: más flexibilidad, menor lock-in, posibilidad de ajuste rápido para nichos o especializaciones (por ejemplo, contratar roles muy técnicos o globales) y mejor adaptabilidad para startups o empresas “disruptivas”.

# Modelo de negocio. 
![alt text](<resources/Sistema LTI.svg>)

# Casos de uso principales

![alt text](<resources/Casos Usos/CU-1.svg>)

![alt text](<resources/Casos Usos/CU-2.svg>)

![alt text](<resources/Casos Usos/CU-3.svg>)

# Modelo de datos 

![alt text](<resources/Entidades y Relaciones/E_R_LTI.svg>)

# Diseño de alto nivel.
![alt text](resources/Arquitecturas/Microservices_Architecture.svg)

## Descripción de la Arquitectura
Este diagrama ilustra una arquitectura de microservicios robusta y desacoplada, utilizando un patrón de API Gateway y un Bus de Mensajes para la comunicación asíncrona.

### Componentes Clave
Frontend (WEB/Móvil) 📱💻

    Representa las aplicaciones del usuario final.
    Se comunica exclusivamente con el API Gateway.

API GATEWAY 🚦

    Es el único punto de contacto con el mundo exterior.

    Se encarga de la distribución de tráfico (routing), balanceo de carga, y posiblemente la autenticación/autorización inicial.

Backend - Modelo de Negocio (MVP) 🧱

    El Microservicio Core que contiene la lógica de negocio central de la aplicación.

    Interactúa directamente con la base de datos principal (DB).

Servicio para Disparar Eventos 📢

    Actúa como un publisher de eventos.

    Es invocado por el MVP Core cuando ocurre un cambio de estado significativo (ej. "Usuario Creado", "Pedido Procesado").

    Envía el evento al Bus de Mensajes.

Bus de Mensajes ✉️

    Es el mecanismo de comunicación asíncrona entre los microservicios (por ejemplo, implementado con tecnologías como Kafka o RabbitMQ).

    Garantiza el desacoplamiento entre los servicios.

### Servicios Auxiliares

Servicio de Notificaciones (Email/JSON) 📧

    Es un consumidor del Bus de Mensajes.

    Escucha eventos relevantes (ej. "Usuario Creado") para mandar correos de bienvenida o notificaciones push (JSON).

Servicio para Adjuntar Archivos 🗃️

    Se encarga de la subida, almacenamiento (ej. S3, Azure Blob) y gestión de archivos.

    Se accede a través del API Gateway.

Servicio para Reportes y Analítica 📊

    Puede recibir solicitudes a través del API Gateway para generar reportes en tiempo real.

    También puede ser un consumidor de eventos del bus para mantener un datastore optimizado para analítica (CQRS).

# Diagrama C4
## Level 1: Context
![alt text](resources/Arquitecturas/Context.svg)

## Level 2: Containers
![alt text](resources/Arquitecturas/Containers.svg)

## Level 3: Components
![alt text](resources/Arquitecturas/Components.svg)

## Level 4: Code
![alt text](resources/Arquitecturas/C4_Code.svg)