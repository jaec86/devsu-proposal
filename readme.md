# Propuesta de Arquitectura

## Plataforma de Banca Digital BP

**Autor:** Javier Estupiñán  
**Versión:** 1.0  
**Fecha:** 09/06/2026

---

# 1. Resumen Ejecutivo

## 1.1 Objetivo

El presente documento describe la propuesta de arquitectura para la Plataforma de Banca Digital BP.

La solución propuesta tiene como objetivo proporcionar una plataforma bancaria digital moderna que permita a los clientes acceder a servicios financieros mediante canales web y móviles, garantizando altos niveles de seguridad, disponibilidad, escalabilidad y cumplimiento normativo.

La arquitectura fue diseñada considerando los requerimientos funcionales y no funcionales identificados para la solución, así como las mejores prácticas de la industria financiera para sistemas distribuidos desplegados en entornos cloud.

## 1.2 Resumen de la Solución

La solución adopta una arquitectura híbrida basada en servicios de dominio desplegada sobre Amazon Web Services (AWS).

Las capacidades de negocio se organizan mediante servicios especializados responsables de dominios funcionales claramente definidos, permitiendo desacoplamiento, mantenibilidad y evolución independiente.

Los canales digitales estarán compuestos por una aplicación web desarrollada en Vue 3 y aplicaciones móviles nativas para iOS y Android.

La gestión de identidad se implementará mediante AWS Cognito utilizando OAuth 2.0, OpenID Connect y Authorization Code Flow con PKCE.

La exposición de funcionalidades se realizará mediante APIs REST protegidas y gobernadas por AWS API Gateway.

La comunicación entre componentes utilizará mecanismos síncronos basados en APIs REST y mecanismos asíncronos basados en Amazon EventBridge y Amazon SNS.

La solución será desplegada utilizando una estrategia híbrida basada en Amazon ECS Fargate y AWS Lambda, complementada con Amazon Aurora PostgreSQL para persistencia transaccional y Amazon ElastiCache Redis para optimización de consultas.

La arquitectura incorpora capacidades de observabilidad, auditoría, alta disponibilidad, recuperación ante desastres y cumplimiento normativo alineadas con los requerimientos del sector financiero.

---

# 2. Alcance y Supuestos

## 2.1 Alcance

La propuesta arquitectónica cubre los siguientes dominios funcionales:

- Gestión de clientes.
- Consulta de productos financieros.
- Consulta de movimientos.
- Transferencias.
- Notificaciones.
- Auditoría.
- Onboarding digital.
- Validación de identidad (KYC).

Asimismo, la propuesta incluye:

- Aplicación web para clientes.
- Aplicaciones móviles iOS y Android.
- Gestión de identidad y acceso.
- Integración con sistemas Core Banking.
- Observabilidad y monitoreo.
- Seguridad.
- Alta disponibilidad.
- Recuperación ante desastres.

## 2.2 Supuestos

Para el diseño de la solución se consideran los siguientes supuestos:

- La organización dispone de una estrategia cloud basada en Amazon Web Services (AWS).
- Los sistemas Core Banking existentes continuarán siendo la fuente principal de información transaccional.
- Los procesos de validación KYC serán realizados mediante un proveedor especializado.
- Las aplicaciones web y móviles consumirán APIs expuestas por la plataforma.
- La plataforma deberá soportar crecimiento funcional y operativo sin requerir rediseños estructurales significativos.

---

# 3. Arquitectura Propuesta

La solución adopta una arquitectura híbrida basada en servicios de dominio desplegada sobre Amazon Web Services (AWS).

Las capacidades de negocio se organizan mediante servicios especializados responsables de dominios funcionales claramente definidos, permitiendo desacoplamiento, mantenibilidad y evolución independiente.

La plataforma se compone de los siguientes dominios principales:

- Customer Service.
- Account Service.
- Movement Service.
- Transfer Service.
- Notification Service.
- Audit Service.
- Onboarding Service.

La interacción entre canales digitales y servicios de negocio se realiza mediante APIs REST protegidas mediante OAuth 2.0 y OpenID Connect.

La comunicación asíncrona entre componentes utiliza eventos de negocio distribuidos mediante Amazon EventBridge y Amazon SNS.

Los servicios son desplegados utilizando una estrategia híbrida basada en Amazon ECS Fargate y AWS Lambda, complementada con Amazon Aurora PostgreSQL para persistencia transaccional y Amazon ElastiCache Redis para mecanismos de caché.

Las siguientes secciones presentan la arquitectura mediante diagramas C4 y vistas complementarias que describen la estructura lógica y física de la solución.

---

# 4. Justificación de las Decisiones Arquitectónicas

La arquitectura propuesta fue diseñada considerando los requerimientos funcionales y no funcionales identificados para la Plataforma de Banca Digital BP, priorizando seguridad, mantenibilidad, escalabilidad, resiliencia operativa y cumplimiento normativo.

Las decisiones adoptadas buscan equilibrar complejidad técnica, capacidad de evolución futura y costos operativos, utilizando componentes y servicios ampliamente adoptados en la industria financiera.

## 4.1 Estrategia Cloud

Se seleccionó Amazon Web Services (AWS) como plataforma cloud principal debido a la amplitud de servicios administrados disponibles, su madurez operativa y su capacidad para soportar arquitecturas distribuidas de alta disponibilidad.

La utilización de servicios administrados permite reducir la complejidad operativa y concentrar los esfuerzos de desarrollo en las capacidades de negocio de la plataforma.

Entre los principales servicios utilizados se encuentran:

- AWS API Gateway.
- AWS Cognito.
- Amazon ECS Fargate.
- AWS Lambda.
- Amazon EventBridge.
- Amazon SNS.
- Amazon Aurora PostgreSQL.
- Amazon ElastiCache Redis.
- Amazon CloudWatch.
- AWS X-Ray.

## 4.2 Estilo Arquitectónico

La solución adopta una arquitectura basada en servicios de dominio.

Las capacidades funcionales se organizan mediante servicios especializados responsables de dominios claramente definidos, incluyendo gestión de clientes, productos financieros, movimientos, transferencias, onboarding, auditoría y notificaciones.

Este enfoque facilita la evolución independiente de cada capacidad, reduce el acoplamiento funcional y mejora la mantenibilidad general de la solución.

## 4.3 Gestión de Identidad y Seguridad

La autenticación y autorización de usuarios se implementa mediante OAuth 2.0, OpenID Connect y Authorization Code Flow con PKCE.

La gestión de identidad es centralizada mediante AWS Cognito, permitiendo soportar aplicaciones web y móviles utilizando mecanismos de autenticación modernos y alineados con estándares de la industria.

La protección de APIs se implementa mediante AWS API Gateway, JWT y comunicaciones cifradas utilizando HTTPS y TLS.

## 4.4 Estrategia de Integración

La integración con sistemas externos se realiza mediante una capa especializada de integración y adaptadores.

Este enfoque permite desacoplar la lógica de negocio de los contratos específicos de sistemas externos como Core Banking, proveedores KYC y plataformas de notificaciones.

La utilización de adaptadores facilita futuras sustituciones o incorporaciones de proveedores con impacto mínimo sobre el resto de la plataforma.

## 4.5 Estrategia de Comunicación

La comunicación síncrona entre clientes y servicios de negocio se implementa mediante APIs REST utilizando HTTPS y JSON.

La comunicación asíncrona se implementa mediante eventos de negocio distribuidos utilizando Amazon EventBridge y Amazon SNS.

La combinación de ambos mecanismos permite equilibrar simplicidad de integración, desacoplamiento, resiliencia y capacidad de evolución futura.

## 4.6 Persistencia y Gestión de Datos

La persistencia transaccional se implementa mediante Amazon Aurora PostgreSQL utilizando una estrategia de base de datos por servicio.

La optimización de consultas se realiza mediante Amazon ElastiCache Redis utilizando el patrón Cache Aside.

Este enfoque permite mantener consistencia transaccional, reducir tiempos de respuesta y mejorar la escalabilidad de la plataforma.

## 4.7 Disponibilidad y Resiliencia

La arquitectura incorpora mecanismos de alta disponibilidad mediante despliegues Multi-AZ, procesamiento desacoplado basado en eventos y una estrategia de recuperación ante desastres basada en Warm Standby.

Adicionalmente, la plataforma incorpora capacidades de monitoreo, observabilidad y auditoría que permiten detectar incidentes operativos, facilitar procesos de diagnóstico y cumplir requerimientos regulatorios asociados al sector financiero.

---

# 5. Diagrama C4 Nivel 1 – Contexto

El siguiente diagrama presenta una vista de alto nivel de la Plataforma de Banca Digital BP y su interacción con los actores y sistemas externos relevantes para la solución.

La plataforma constituye el sistema principal dentro del alcance de esta propuesta arquitectónica y actúa como punto central de acceso a los servicios financieros digitales ofrecidos por la organización.

Asimismo, la plataforma se integra con sistemas externos especializados responsables de proporcionar capacidades financieras, validación de identidad y distribución de notificaciones.

Esta vista permite identificar los límites de la solución y comprender las principales relaciones existentes entre la plataforma y su entorno.

```mermaid
flowchart LR

    Customer["Cliente

    [Person]

    Usuario de banca digital que consulta productos financieros, realiza transferencias y completa procesos de onboarding."]

    BP["Plataforma de Banca Digital BP

    [Software System]

    Plataforma bancaria digital que permite a los clientes acceder a servicios financieros mediante canales digitales."]

    Core["Core Banking

    [Software System]

    Sistema bancario central responsable de cuentas, movimientos, productos financieros y transacciones."]

    Jumio["Jumio

    [Software System]

    Proveedor especializado para validación de identidad y procesos KYC."]

    Notifications["Proveedor Externo de Notificaciones

    [Software System]

    Servicio utilizado para distribuir notificaciones hacia los clientes."]

    Customer -.->|Consulta información financiera y realiza transferencias| BP

    BP -.->|Obtiene información financiera y procesa operaciones| Core

    BP -.->|Valida identidad de clientes y procesos KYC| Jumio

    BP -.->|Envía notificaciones a clientes| Notifications
```

## Descripción

La Plataforma de Banca Digital BP representa el sistema principal dentro del alcance de la solución.

Los clientes interactúan con la plataforma para consultar información financiera, ejecutar transferencias, completar procesos de onboarding y recibir notificaciones relacionadas con sus operaciones.

Para soportar estas capacidades, la plataforma se integra con el sistema Core Banking, responsable de la gestión de información financiera y operaciones bancarias; con Jumio, utilizado para los procesos de validación de identidad y cumplimiento KYC; y con proveedores externos especializados para la distribución de notificaciones hacia los usuarios.

Esta vista presenta únicamente las relaciones externas de la solución. Los detalles internos de la plataforma se describen en los diagramas de niveles inferiores.

---

# 6. Diagrama C4 Nivel 2 – Contenedores

El siguiente diagrama presenta la descomposición de la Plataforma de Banca Digital BP en sus principales contenedores tecnológicos.

Esta vista permite identificar las aplicaciones, servicios, mecanismos de integración, componentes de persistencia y servicios de infraestructura que conforman la solución, así como las principales relaciones entre ellos.

A diferencia del diagrama de contexto, esta vista muestra la estructura interna de la plataforma y las responsabilidades de cada contenedor.

```mermaid
flowchart LR

    subgraph ClientDevices["Canales Digitales"]

        WebApp["Aplicación Web

        [Container: Vue 3 SPA]

        Aplicación web utilizada por los clientes para acceder a los servicios financieros de la plataforma."]

        MobileApp["Aplicación Móvil

        [Container: Native Mobile App]

        Aplicación móvil nativa para dispositivos iOS y Android."]
    end

    subgraph BPPlatform["Plataforma de Banca Digital BP"]

        ApiGateway["AWS API Gateway

        [Container]

        Punto único de entrada para APIs y control de acceso."]

        Cognito["AWS Cognito

        [Container]

        Gestión de identidad, autenticación y autorización."]

        subgraph DomainServices["Servicios de Dominio"]

            CustomerService["Customer Service

            [Container]

            Gestión de clientes."]

            AccountService["Account Service

            [Container]

            Gestión de productos financieros."]

            MovementService["Movement Service

            [Container]

            Consulta de movimientos."]

            TransferService["Transfer Service

            [Container]

            Gestión de transferencias."]

            NotificationService["Notification Service

            [Container]

            Gestión de notificaciones."]

            AuditService["Audit Service

            [Container]

            Gestión de auditoría."]

            OnboardingService["Onboarding Service

            [Container]

            Gestión de onboarding y validación de identidad."]
        end

        IntegrationLayer["Integration Layer

        [Container]

        Capa de integración y adaptadores hacia sistemas externos."]

        EventBridge["Amazon EventBridge

        [Container]

        Distribución de eventos de negocio."]

        SNS["Amazon SNS

        [Container]

        Distribución de mensajes y notificaciones."]

        Aurora["Amazon Aurora PostgreSQL

        [Container: Database]

        Persistencia transaccional."]

        Redis["Amazon ElastiCache Redis

        [Container: Cache]

        Caché distribuida para optimización de consultas."]
    end

    subgraph ExternalSystems["Sistemas Externos"]

        CoreBanking["Core Banking

        [Software System]

        Sistema bancario central."]

        Jumio["Jumio

        [Software System]

        Validación de identidad y KYC."]

        NotificationProvider["Proveedor Externo de Notificaciones

        [Software System]

        Distribución de correos, SMS y notificaciones."]
    end

    WebApp -->|Consume APIs REST| ApiGateway
    MobileApp -->|Consume APIs REST| ApiGateway

    WebApp -.->|Autentica usuarios mediante OAuth 2.0 / OIDC| Cognito
    MobileApp -.->|Autentica usuarios mediante OAuth 2.0 / OIDC| Cognito

    ApiGateway -->|Enruta solicitudes API| CustomerService
    ApiGateway -->|Enruta solicitudes API| AccountService
    ApiGateway -->|Enruta solicitudes API| MovementService
    ApiGateway -->|Enruta solicitudes API| TransferService
    ApiGateway -->|Enruta solicitudes API| NotificationService
    ApiGateway -->|Enruta solicitudes API| AuditService
    ApiGateway -->|Enruta solicitudes API| OnboardingService

    CustomerService -->|Lee y escribe información de clientes| Aurora
    AccountService -->|Lee y escribe información de productos financieros| Aurora
    MovementService -->|Consulta movimientos y transacciones| Aurora
    TransferService -->|Registra transferencias| Aurora
    NotificationService -->|Gestiona información de notificaciones| Aurora
    AuditService -->|Almacena eventos de auditoría| Aurora
    OnboardingService -->|Gestiona procesos de onboarding| Aurora

    CustomerService -->|Consulta información cacheada| Redis
    AccountService -->|Consulta información cacheada| Redis
    MovementService -->|Consulta información cacheada| Redis

    TransferService -.->|Publica eventos de transferencias| EventBridge
    OnboardingService -.->|Publica eventos de onboarding| EventBridge

    EventBridge -.->|Distribuye eventos de negocio| NotificationService
    EventBridge -.->|Distribuye eventos de auditoría| AuditService

    NotificationService -->|Publica mensajes| SNS
    SNS -->|Envía notificaciones| NotificationProvider

    CustomerService -->|Consume servicios externos| IntegrationLayer
    AccountService -->|Consume servicios externos| IntegrationLayer
    MovementService -->|Consume servicios externos| IntegrationLayer
    TransferService -->|Consume servicios externos| IntegrationLayer
    OnboardingService -->|Consume servicios externos| IntegrationLayer

    IntegrationLayer -->|Intercambia información financiera| CoreBanking

    OnboardingService -->|Realiza validación de identidad| Jumio
```

## Descripción

Los clientes interactúan con la plataforma mediante una aplicación web desarrollada en Vue 3 y aplicaciones móviles nativas para iOS y Android.

El acceso a las capacidades de negocio se realiza mediante AWS API Gateway, responsable de centralizar la exposición de APIs y aplicar controles de acceso. La autenticación y autorización de usuarios es gestionada mediante AWS Cognito utilizando OAuth 2.0 y OpenID Connect.

Las capacidades funcionales se encuentran organizadas en servicios de dominio independientes responsables de clientes, productos financieros, movimientos, transferencias, auditoría, notificaciones y onboarding.

La persistencia transaccional es gestionada mediante Amazon Aurora PostgreSQL, mientras que Amazon ElastiCache Redis se utiliza para optimizar consultas frecuentes mediante mecanismos de caché distribuida.

La comunicación asíncrona se implementa mediante Amazon EventBridge y Amazon SNS, permitiendo desacoplar servicios y distribuir eventos de negocio.

La integración con sistemas externos se realiza a través de una capa especializada de integración y adaptadores, minimizando el acoplamiento con plataformas externas como Core Banking, Jumio y proveedores de notificaciones.

---

# 7. Diagrama C4 Nivel 3 – Componentes

Esta sección presenta el modelo de componentes de la Plataforma de Banca Digital BP.

El objetivo de esta vista es describir con mayor detalle técnico la organización interna de la solución, destacando los microservicios principales, los patrones arquitectónicos utilizados, los protocolos de comunicación seguros y los componentes cloud que soportan la arquitectura.

A diferencia del diagrama de contenedores, esta vista profundiza en la interacción entre servicios de dominio, componentes de integración, mecanismos de autenticación, persistencia, mensajería, auditoría y monitoreo.

## 7.1 Patrones Arquitectónicos y Protocolos de Comunicación

La arquitectura propuesta combina múltiples patrones arquitectónicos y mecanismos de comunicación con el objetivo de proporcionar una solución segura, desacoplada, escalable y mantenible.

### 7.1.1 Patrones Arquitectónicos

| Patrón                                      | Uso en la Arquitectura                                                                                                                                                                                    |
| ------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Arquitectura basada en servicios de dominio | Organización de capacidades funcionales en servicios independientes como Customer Service, Account Service, Movement Service, Transfer Service, Notification Service, Audit Service y Onboarding Service. |
| Arquitectura orientada a eventos            | Publicación y consumo de eventos de negocio mediante Amazon EventBridge y Amazon SNS.                                                                                                                     |
| Integration Layer + Adapter Pattern         | Abstracción de integraciones con Core Banking, Jumio y proveedores externos de notificaciones.                                                                                                            |
| Cache Aside Pattern                         | Uso de Amazon ElastiCache Redis para optimizar consultas frecuentes.                                                                                                                                      |
| API Gateway Pattern                         | Centralización de exposición, seguridad y gobierno de APIs mediante AWS API Gateway.                                                                                                                      |
| Defensa en profundidad                      | Aplicación de controles de seguridad en identidad, APIs, transporte, datos, auditoría y monitoreo.                                                                                                        |

### 7.1.2 Protocolos de Comunicación

| Tipo de Comunicación          | Protocolo / Mecanismo             | Uso                                                                             |
| ----------------------------- | --------------------------------- | ------------------------------------------------------------------------------- |
| Comunicación cliente-servidor | HTTPS + REST + JSON               | Comunicación entre aplicaciones web/móviles y APIs expuestas por la plataforma. |
| Autenticación y autorización  | OAuth 2.0 + OpenID Connect + PKCE | Flujo de autenticación seguro para aplicaciones web y móviles.                  |
| Protección de APIs            | JWT Access Tokens                 | Validación de acceso a recursos protegidos.                                     |
| Comunicación asíncrona        | Eventos de negocio                | Desacoplamiento entre servicios mediante Amazon EventBridge.                    |
| Notificaciones                | Amazon SNS                        | Distribución de mensajes hacia proveedores externos de notificaciones.          |
| Integración externa           | HTTPS + REST / APIs externas      | Comunicación con Core Banking, Jumio y proveedores externos.                    |

### 7.1.3 Seguridad de las Comunicaciones

Las comunicaciones de la plataforma se protegen mediante:

- HTTPS.
- TLS 1.2 o superior.
- OAuth 2.0.
- OpenID Connect.
- Authorization Code Flow con PKCE.
- JSON Web Tokens.
- Validación centralizada mediante AWS API Gateway.
- Gestión de identidad mediante AWS Cognito.
- Auditoría de eventos relevantes mediante Audit Service.

Estos mecanismos permiten proteger la confidencialidad, integridad y trazabilidad de las interacciones entre usuarios, canales digitales, servicios internos y sistemas externos.

## 7.2 Diagrama General de Componentes

El siguiente diagrama presenta una vista general de los principales componentes técnicos de la plataforma.

Debido al tamaño potencial de la solución, el diagrama se enfoca en los elementos más relevantes para explicar la arquitectura: microservicios, seguridad, persistencia, caché, eventos, integración externa y componentes cloud.

```mermaid
flowchart LR

    WebApp["Aplicación Web<br/>[Aplicación Cliente]<br/>SPA utilizada por clientes para acceder a servicios financieros."]
    MobileApp["Aplicación Móvil<br/>[Aplicación Cliente]<br/>Aplicación móvil para iOS y Android."]

    ApiGateway["AWS API Gateway<br/>[Componente Cloud]<br/>Punto único de entrada para APIs REST seguras."]
    Cognito["AWS Cognito<br/>[Componente Cloud]<br/>Gestión de identidad, autenticación y autorización."]

    subgraph DomainServices["Microservicios de Dominio"]
        CustomerService["Servicio de Clientes<br/>[Microservicio]<br/>Gestiona información de clientes."]
        AccountService["Servicio de Productos Financieros<br/>[Microservicio]<br/>Gestiona productos financieros."]
        MovementService["Servicio de Movimientos<br/>[Microservicio]<br/>Consulta movimientos históricos."]
        TransferService["Servicio de Transferencias<br/>[Microservicio]<br/>Gestiona transferencias financieras."]
        NotificationService["Servicio de Notificaciones<br/>[Microservicio]<br/>Gestiona notificaciones."]
        AuditService["Servicio de Auditoría<br/>[Microservicio]<br/>Centraliza auditoría y trazabilidad."]
        OnboardingService["Servicio de Onboarding<br/>[Microservicio]<br/>Gestiona onboarding y validación de identidad."]
    end

    IntegrationLayer["Capa de Integración<br/>[Componente]<br/>Adaptadores hacia sistemas externos."]
    EventBridge["Amazon EventBridge<br/>[Componente Cloud]<br/>Distribución de eventos de negocio."]
    SNS["Amazon SNS<br/>[Componente Cloud]<br/>Distribución de mensajes y notificaciones."]
    Aurora["Amazon Aurora PostgreSQL<br/>[Base de Datos Cloud]<br/>Persistencia transaccional."]
    Redis["Amazon ElastiCache Redis<br/>[Caché Cloud]<br/>Caché distribuida."]

    CoreBanking["Core Banking<br/>[Sistema Externo]<br/>Sistema bancario central."]
    CustomerInfoSystem["Sistema Complementario de Clientes<br/>[Sistema Externo]<br/>Complementa información del cliente."]
    Jumio["Jumio<br/>[Sistema Externo]<br/>Validación de identidad y KYC."]
    NotificationProviderA["Proveedor de Notificaciones A<br/>[Sistema Externo]<br/>Canal externo de notificaciones."]
    NotificationProviderB["Proveedor de Notificaciones B<br/>[Sistema Externo]<br/>Canal alternativo de notificaciones."]

    WebApp -->|HTTPS + REST + JSON| ApiGateway
    MobileApp -->|HTTPS + REST + JSON| ApiGateway

    WebApp -.->|OAuth 2.0 / OIDC + PKCE| Cognito
    MobileApp -.->|OAuth 2.0 / OIDC + PKCE| Cognito

    ApiGateway -->|JWT validado| CustomerService
    ApiGateway -->|JWT validado| AccountService
    ApiGateway -->|JWT validado| MovementService
    ApiGateway -->|JWT validado| TransferService
    ApiGateway -->|JWT validado| OnboardingService

    CustomerService -->|Lee/escribe datos| Aurora
    AccountService -->|Lee/escribe datos| Aurora
    MovementService -->|Consulta datos| Aurora
    TransferService -->|Registra transferencias| Aurora
    AuditService -->|Registra auditoría| Aurora
    OnboardingService -->|Registra onboarding| Aurora
    NotificationService -->|Registra notificaciones| Aurora

    CustomerService -->|Cachea datos frecuentes| Redis
    AccountService -->|Cachea productos| Redis
    MovementService -->|Cachea consultas| Redis

    CustomerService -->|Consulta clientes| IntegrationLayer
    AccountService -->|Consulta productos| IntegrationLayer
    MovementService -->|Consulta movimientos| IntegrationLayer
    TransferService -->|Ejecuta operación financiera| IntegrationLayer
    OnboardingService -->|Valida identidad| IntegrationLayer

    IntegrationLayer -->|HTTPS + REST| CoreBanking
    IntegrationLayer -->|HTTPS + REST| CustomerInfoSystem
    IntegrationLayer -->|HTTPS + REST| Jumio

    TransferService -.->|TransferCompleted / TransferRejected| EventBridge
    OnboardingService -.->|CustomerOnboarded| EventBridge
    ApiGateway -.->|LoginSucceeded / LoginFailed| EventBridge

    EventBridge -.->|Eventos de negocio| NotificationService
    EventBridge -.->|Eventos de auditoría| AuditService

    NotificationService -->|Publica mensajes| SNS
    SNS -->|Envía notificación| NotificationProviderA
    SNS -->|Envía notificación| NotificationProviderB
```

---

# 8. Consideraciones Operacionales

La operación de una plataforma bancaria digital requiere mecanismos que permitan garantizar continuidad operativa, resiliencia, observabilidad y sostenibilidad financiera.

La arquitectura propuesta incorpora capacidades específicas para soportar escenarios de crecimiento, fallos de infraestructura, incidentes operativos y requerimientos regulatorios propios del sector financiero.

## 8.1 Alta Disponibilidad

La plataforma ha sido diseñada para minimizar interrupciones del servicio mediante el uso de componentes distribuidos y servicios administrados desplegados sobre múltiples zonas de disponibilidad de AWS.

Los principales mecanismos de alta disponibilidad incluyen:

- Despliegue Multi-AZ para componentes críticos.
- Amazon Aurora PostgreSQL con capacidades de alta disponibilidad.
- Amazon ElastiCache Redis con mecanismos de redundancia.
- Amazon ECS Fargate distribuido en múltiples zonas de disponibilidad.
- AWS API Gateway como punto de entrada altamente disponible.
- AWS Cognito como servicio administrado para gestión de identidad.

Este enfoque reduce la probabilidad de indisponibilidad causada por fallos de infraestructura dentro de una única zona de disponibilidad.

## 8.2 Tolerancia a Fallos

La arquitectura incorpora mecanismos orientados a minimizar el impacto de fallos parciales y evitar dependencias excesivas entre componentes.

Entre las principales estrategias utilizadas se encuentran:

- Desacoplamiento mediante eventos de negocio.
- Comunicación asíncrona utilizando Amazon EventBridge.
- Distribución de mensajes mediante Amazon SNS.
- Separación de responsabilidades por dominio funcional.
- Integración con sistemas externos mediante adaptadores especializados.
- Aislamiento de fallos entre servicios de dominio.

La utilización de eventos permite que determinados procesos continúen operando incluso cuando componentes consumidores específicos no se encuentren disponibles temporalmente.

Asimismo, el uso de adaptadores reduce el impacto de cambios o fallos asociados a sistemas externos.

## 8.3 Recuperación ante Desastres

La estrategia de recuperación ante desastres se basa en un enfoque Warm Standby.

La solución contempla la existencia de infraestructura secundaria preparada para asumir la operación en caso de indisponibilidad prolongada de la infraestructura principal.

Los principales mecanismos considerados incluyen:

- Replicación de datos críticos.
- Backups automatizados.
- Infraestructura preparada para activación controlada.
- Procedimientos de recuperación documentados.
- Monitoreo continuo de la plataforma.

Este enfoque proporciona un equilibrio adecuado entre tiempos de recuperación, complejidad operativa y costos.

## 8.4 Observabilidad y Monitoreo

La observabilidad de la plataforma se implementa mediante servicios administrados que permiten monitorear componentes de aplicación, infraestructura e integraciones externas.

Las capacidades principales incluyen:

- Recolección centralizada de logs.
- Monitoreo de métricas operativas.
- Alarmas automáticas.
- Dashboards operativos.
- Trazabilidad distribuida de solicitudes.
- Seguimiento de eventos de negocio.

La solución utiliza:

- Amazon CloudWatch.
- AWS X-Ray.

Estos servicios permiten reducir los tiempos de detección y diagnóstico de incidentes operativos, facilitando actividades de soporte y mantenimiento.

## 8.5 Gestión de Costos

La optimización de costos forma parte de la estrategia operativa de la plataforma y se aborda mediante principios FinOps y gobierno continuo de recursos cloud.

Entre las principales medidas consideradas se encuentran:

- Uso de servicios administrados.
- Escalamiento automático de componentes.
- Uso de AWS Lambda para cargas esporádicas.
- Utilización de mecanismos de caché para reducir consultas repetitivas.
- Monitoreo continuo del consumo de recursos.
- Identificación de recursos infrautilizados.
- Etiquetado y clasificación de recursos.
- Optimización de almacenamiento y transferencia de datos.

Este enfoque permite mantener un equilibrio adecuado entre disponibilidad, rendimiento, seguridad y sostenibilidad financiera de la solución.

---

# 9. Referencia al Registro de Decisiones Arquitectónicas

La presente propuesta arquitectónica describe la solución propuesta para la Plataforma de Banca Digital BP mediante vistas arquitectónicas basadas en el modelo C4, patrones arquitectónicos, protocolos de comunicación y consideraciones operacionales.

Las decisiones arquitectónicas que sustentan esta propuesta se encuentran documentadas de forma detallada en el documento complementario **Registro de Decisiones Arquitectónicas (ADR)**.

Dicho documento incluye la evaluación de alternativas, criterios de selección, justificación técnica y compromisos asumidos para cada una de las decisiones relevantes relacionadas con:

- Estrategia cloud.
- Estilo arquitectónico.
- Gestión de identidad y acceso.
- Integración con sistemas externos.
- Comunicación síncrona y asíncrona.
- Persistencia y caché.
- Auditoría y notificaciones.
- Onboarding y validación KYC.
- Observabilidad.
- Alta disponibilidad.
- Recuperación ante desastres.
- Optimización de costos.
- Cumplimiento normativo.

Ambos documentos deben considerarse complementarios y formar parte del mismo entregable arquitectónico.

---

# 10. Conclusiones

## 10.1 Resumen de la Arquitectura

La propuesta presentada para la Plataforma de Banca Digital BP adopta una arquitectura moderna basada en servicios de dominio desplegada sobre Amazon Web Services (AWS).

La solución incorpora canales web y móviles, mecanismos centralizados de identidad y acceso, integración desacoplada con sistemas externos, comunicación basada en APIs REST y eventos de negocio, así como capacidades de persistencia, auditoría, monitoreo y recuperación ante desastres.

La arquitectura fue diseñada considerando los requerimientos funcionales y no funcionales identificados para la solución, priorizando seguridad, escalabilidad, mantenibilidad, resiliencia operativa y cumplimiento normativo.

Las capacidades de negocio se encuentran organizadas mediante servicios especializados que permiten una evolución independiente de los distintos dominios funcionales y reducen el acoplamiento entre componentes.

Asimismo, la utilización de servicios administrados de AWS permite simplificar la operación de la plataforma y concentrar los esfuerzos de desarrollo en la implementación de capacidades de negocio.

## 10.2 Beneficios de la Solución Propuesta

La arquitectura propuesta proporciona los siguientes beneficios principales:

- Escalabilidad mediante servicios desacoplados y componentes cloud administrados.
- Alta disponibilidad utilizando despliegues Multi-AZ y servicios resilientes.
- Integración segura mediante OAuth 2.0, OpenID Connect, PKCE y AWS Cognito.
- Comunicación desacoplada mediante eventos de negocio distribuidos utilizando Amazon EventBridge y Amazon SNS.
- Mantenibilidad mediante una arquitectura basada en servicios de dominio claramente definidos.
- Flexibilidad para integrar o reemplazar sistemas externos mediante una capa especializada de integración y adaptadores.
- Observabilidad mediante monitoreo centralizado, trazabilidad distribuida y auditoría de eventos.
- Capacidad de recuperación ante desastres mediante una estrategia Warm Standby.
- Optimización de costos mediante el uso de servicios administrados, escalamiento automático y principios FinOps.

En conjunto, estas características permiten construir una plataforma bancaria digital alineada con las necesidades actuales de negocio y preparada para soportar futuras capacidades funcionales, crecimiento operativo y requerimientos regulatorios del sector financiero.
