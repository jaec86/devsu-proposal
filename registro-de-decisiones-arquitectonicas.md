# Registro de Decisiones Arquitectónicas

## Plataforma de Banca Digital BP

**Autor:** Javier Estupiñán  
**Versión:** 1.0  
**Fecha:** 09/06/2026

---

# 1. Introducción

## 1.1. Objetivo

El presente documento tiene como objetivo registrar y justificar las decisiones arquitectónicas durante el diseño de la Plataforma de Banca Digital BP.

Cada decisión documentada surge como resultado del análisis de los requerimientos funcionales y no funcionales establecidos para la solución, considerando aspectos relacionados con seguridad, disponibilidad, escalabilidad, mantenibilidad, complejidad operativa, costos y cumplimiento normativo.

Este documento complementa la propuesta arquitectónica principal y proporciona trazabilidad sobre el proceso de evaluación realizado para cada decisión relevante de la arquitectura.

## 1.2. Alcance

Las decisiones documentadas cubren los principales dominios arquitectónicos de la solución propuesta, incluyendo:

- Arquitectura de canales digitales.
- Gestión de identidad y acceso.
- Exposición y gobierno de APIs.
- Integración con sistemas externos.
- Arquitectura de datos.
- Persistencia y estrategias de caché.
- Comunicación orientada a eventos.
- Servicios de negocio.
- Seguridad.
- Observabilidad.
- Alta disponibilidad.
- Recuperación ante desastres.
- Optimización de costos.
- Cumplimiento normativo.

Las decisiones registradas corresponden exclusivamente al alcance definido para la Plataforma de Banca Digital BP y no contemplan procesos internos de operación bancaria fuera del objeto de este análisis.

## 1.3. Metodología de Evaluación

Cada decisión arquitectónica fue evaluada considerando múltiples alternativas tecnológicas y de diseño.

Las alternativas fueron comparadas utilizando los siguientes criterios:

- Seguridad.
- Escalabilidad.
- Disponibilidad.
- Resiliencia.
- Mantenibilidad.
- Complejidad operativa.
- Costos.
- Cumplimiento normativo.
- Alineación con estándares de la industria.

La alternativa seleccionada en cada caso corresponde a la opción que ofrece el mejor equilibrio entre los requerimientos funcionales, los requerimientos no funcionales y los objetivos de negocio definidos para la solución.

## 1.4. Estructura de las Decisiones

Cada decisión arquitectónica documentada en este registro presenta la siguiente estructura:

- Contexto: describe la necesidad o problema arquitectónico que motiva la decisión.
- Opciones Evaluadas: presenta las alternativas consideradas durante el análisis.
- Decisión: identifica la alternativa seleccionada.
- Justificación: describe las razones técnicas y de negocio que respaldan la decisión adoptada.
- Compromisos Asumidos: documenta las limitaciones o consecuencias derivadas de la decisión seleccionada.

## 1.5. Marcos de Referencia Utilizados

| Marco de Referencia             | Objetivo                                          |
| ------------------------------- | ------------------------------------------------- |
| C4 Model                        | Modelado y comunicación de la arquitectura        |
| AWS Well-Architected Framework  | Evaluación de decisiones cloud                    |
| OAuth 2.0                       | Autorización y protección de APIs                 |
| OpenID Connect                  | Gestión de identidad y autenticación              |
| OWASP ASVS                      | Controles de seguridad para aplicaciones web      |
| OWASP MASVS                     | Controles de seguridad para aplicaciones móviles  |
| NIST SP 800-63                  | Lineamientos para identidad digital               |
| PCI DSS                         | Seguridad para plataformas financieras y de pagos |
| ISO 27001                       | Gestión de seguridad de la información            |
| FATF Recommendations            | Lineamientos KYC y AML                            |
| Enterprise Integration Patterns | Patrones de integración empresarial               |
| Microservices Patterns          | Diseño y desacoplamiento de servicios             |

Estos marcos de referencia fueron utilizados como soporte teórico para la evaluación y selección de alternativas arquitectónicas propuestas.

---

# 2. Fundamentos Arquitectónicos

Las decisiones incluidas en esta sección establecen la base estructural de la solución. Estas decisiones definen el entorno tecnológico principal, el estilo arquitectónico adoptado y la forma en que las capacidades de negocio serán organizadas dentro de la plataforma.

# ADR-001 – Estrategia de Proveedor Cloud

## Contexto

La Plataforma de Banca Digital BP requiere una infraestructura cloud capaz de soportar los requerimientos funcionales y no funcionales definidos para la solución.

Entre los requerimientos identificados se encuentran:

- Alta disponibilidad.
- Recuperación de desastres.
- Escalabilidad horizontal.
- Observabilidad y monitoreo.
- Seguridad.
- Integración con servicios de identidad.
- Comunicación orientada a eventos.
- Optimización de costos operativos.
- Reducción de complejidad de infraestructura.

La selección del proveedor cloud constituye una de las decisiones fundamentales de la arquitectura, ya que condiciona las capacidades tecnológicas disponibles para la implementación de la solución y afecta directamente aspectos relacionados con seguridad, operación, costos y mantenibilidad.

## Opciones Evaluadas

| Opción                       | Ventajas                                                                                                                   | Desventajas                                                                                  |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| Amazon Web Services (AWS)    | Amplio catálogo de servicios administrados, integración nativa, soporte para eventos, HA y DR, amplia adopción financiera. | Dependencia tecnológica del proveedor y riesgo de vendor lock-in.                            |
| Microsoft Azure              | Amplias capacidades empresariales y servicios administrados equivalentes.                                                  | Menor alineación con las tecnologías seleccionadas.                                          |
| Arquitectura Cloud Agnóstica | Mayor portabilidad teórica entre proveedores.                                                                              | Mayor complejidad, menor aprovechamiento de servicios administrados y mayor costo operativo. |

## Decisión

Se selecciona Amazon Web Services (AWS) como proveedor cloud principal para la implementación de la Plataforma de Banca Digital BP.

## Justificación

AWS proporciona el mejor equilibrio entre capacidades técnicas, madurez operativa, escalabilidad y disponibilidad de servicios administrados.

La arquitectura propuesta se apoya directamente en servicios nativos de AWS previamente seleccionados durante el proceso de diseño, incluyendo Cognito, API Gateway, EventBridge, SNS, ECS Fargate, AWS Lambda, Aurora PostgreSQL, ElastiCache Redis, CloudWatch y X-Ray.

Adicionalmente, AWS proporciona el marco de referencia AWS Well-Architected Framework para evaluar decisiones relacionadas con seguridad, confiabilidad, excelencia operativa, rendimiento y optimización de costos.

## Compromisos Asumidos

La principal consecuencia de esta decisión es la dependencia tecnológica respecto al ecosistema AWS.

Sin embargo, este compromiso se considera aceptable debido a los beneficios obtenidos en términos de integración, automatización operativa, disponibilidad de servicios administrados y aceleración del proceso de implementación.

# ADR-002 – Estilo Arquitectónico

## Contexto

La Plataforma de Banca Digital BP debe soportar múltiples capacidades de negocio, incluyendo consulta de información de clientes, consulta de movimientos, transferencias, notificaciones, auditoría y procesos de onboarding.

Adicionalmente, la solución debe integrarse con múltiples sistemas externos, incluyendo plataformas Core Banking, sistemas complementarios de información de clientes, proveedores de notificaciones y servicios de verificación de identidad.

La arquitectura seleccionada debe facilitar la evolución futura de la plataforma, permitir la incorporación de nuevas capacidades de negocio y minimizar el impacto de cambios en componentes existentes.

## Opciones Evaluadas

| Opción                                              | Ventajas                                                                                                                                                                                                                     | Desventajas                                                                                                                               |
| --------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Arquitectura Monolítica                             | Simplicidad de desarrollo inicial. Menor complejidad operativa. Menor cantidad de componentes.                                                                                                                               | Acoplamiento elevado entre funcionalidades. Escalabilidad limitada. Mayor dificultad para evolucionar capacidades de forma independiente. |
| Arquitectura de Microservicios                      | Máximo desacoplamiento. Escalado independiente por servicio. Despliegue independiente.                                                                                                                                       | Mayor complejidad operativa. Mayor complejidad de observabilidad. Incremento significativo en costos operativos y de mantenimiento.       |
| Arquitectura Híbrida Basada en Servicios de Dominio | Separación clara de responsabilidades. Menor complejidad que una arquitectura de microservicios completa. Facilita evolución y escalabilidad futura. Permite desacoplar capacidades críticas sin sobrecomplicar la solución. | Introduce mayor complejidad que un monolito tradicional. Requiere una adecuada definición de límites de dominio.                          |

## Decisión

Se selecciona una Arquitectura Híbrida Basada en Servicios de Dominio como estilo arquitectónico principal para la Plataforma de Banca Digital BP.

## Justificación

La arquitectura híbrida basada en servicios de dominio proporciona el mejor equilibrio entre desacoplamiento funcional, mantenibilidad y complejidad operativa.

La solución propuesta organiza las capacidades de negocio en servicios claramente definidos, alineados con los dominios funcionales identificados durante el análisis:

- Customer Service.
- Account Service.
- Movement Service.
- Transfer Service.
- Notification Service.
- Audit Service.
- Onboarding Service.

Este enfoque permite que cada dominio evolucione de forma independiente, manteniendo una separación clara de responsabilidades sin introducir la complejidad operativa asociada a una arquitectura de microservicios completa.

Adicionalmente, esta aproximación facilita la integración con sistemas externos, la implementación de controles de seguridad específicos por dominio y la incorporación futura de nuevas capacidades de negocio.

La decisión también se encuentra alineada con los requerimientos de escalabilidad, mantenibilidad y resiliencia identificados para la solución.

## Compromisos Asumidos

La arquitectura seleccionada introduce una complejidad superior a la de una arquitectura monolítica tradicional.

Será necesario establecer mecanismos adecuados de observabilidad, gobierno de APIs, comunicación entre servicios y monitoreo operacional para garantizar la correcta operación de la plataforma.

Sin embargo, este compromiso se considera aceptable debido a los beneficios obtenidos en términos de mantenibilidad, desacoplamiento funcional y capacidad de evolución futura de la solución.

# ADR-003 – Descomposición de Servicios de Dominio

## Contexto

La Plataforma de Banca Digital BP debe soportar múltiples capacidades funcionales que presentan diferentes niveles de criticidad, frecuencia de uso y evolución funcional.

Entre las capacidades identificadas se encuentran:

- Consulta de información de clientes.
- Consulta de productos financieros.
- Consulta de movimientos.
- Transferencias.
- Notificaciones.
- Auditoría.
- Onboarding y validación de identidad.

La arquitectura debe establecer límites claros de responsabilidad que permitan la evolución independiente de las distintas capacidades sin afectar innecesariamente al resto de la solución.

## Opciones Evaluadas

| Opción                                   | Ventajas                                                                                                                                           | Desventajas                                                                                                                      |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Servicios basados en capas técnicas      | Implementación inicial sencilla. Menor cantidad de componentes.                                                                                    | Mezcla responsabilidades de negocio. Mayor acoplamiento funcional. Menor claridad organizacional.                                |
| Tres servicios principales               | Menor complejidad operativa. Menor cantidad de componentes.                                                                                        | Concentración excesiva de responsabilidades. Mayor impacto ante cambios funcionales. Menor capacidad de evolución independiente. |
| Servicios basados en dominios de negocio | Separación clara de responsabilidades. Mejor mantenibilidad. Evolución independiente de capacidades. Mayor alineación con los procesos de negocio. | Mayor número de componentes. Requiere una adecuada definición de límites de dominio.                                             |

## Decisión

Se selecciona una descomposición basada en dominios de negocio para la organización de los servicios de la plataforma.

## Justificación

La descomposición basada en dominios permite alinear la arquitectura con las capacidades funcionales identificadas durante el análisis de requerimientos.

Cada servicio es responsable de un conjunto específico de funcionalidades y reglas de negocio, reduciendo el acoplamiento funcional y facilitando la evolución independiente de cada capacidad.

La solución estará compuesta por los siguientes servicios:

| Servicio             | Responsabilidad Principal                                         |
| -------------------- | ----------------------------------------------------------------- |
| Customer Service     | Gestión y consulta de información de clientes.                    |
| Account Service      | Gestión y consulta de productos financieros asociados al cliente. |
| Movement Service     | Consulta de movimientos y transacciones históricas.               |
| Transfer Service     | Gestión y ejecución de transferencias.                            |
| Notification Service | Gestión y distribución de notificaciones.                         |
| Audit Service        | Registro centralizado de eventos y trazabilidad.                  |
| Onboarding Service   | Gestión del proceso de incorporación y validación de identidad.   |

Esta organización facilita la implementación de controles específicos por dominio, mejora la mantenibilidad de la solución y reduce el impacto de cambios funcionales futuros.

Asimismo, la estructura propuesta se encuentra alineada con el estilo arquitectónico definido en ADR-002.

## Compromisos Asumidos

La solución incorpora un mayor número de componentes respecto a una arquitectura más centralizada.

Esto implica mayores necesidades de monitoreo, observabilidad y gobierno de APIs.

Sin embargo, este compromiso se considera aceptable debido a la mejora obtenida en términos de desacoplamiento funcional, mantenibilidad y capacidad de evolución de la plataforma.

---

# 3. Arquitectura de Canales

Esta sección presenta las decisiones relacionadas con los canales de interacción utilizados por los usuarios finales. Se evalúan las tecnologías seleccionadas para las aplicaciones web y móviles, considerando criterios de mantenibilidad, experiencia de usuario, seguridad y evolución futura.

# ADR-004 – Estrategia de Aplicación Web (SPA)

## Contexto

La Plataforma de Banca Digital BP requiere un canal web que permita a los clientes acceder a funcionalidades como consulta de información personal, consulta de productos financieros, consulta de movimientos, transferencias y gestión de su perfil.

La aplicación web constituye uno de los principales puntos de interacción entre los usuarios y la plataforma, por lo que la tecnología seleccionada debe facilitar la mantenibilidad, la evolución funcional, la seguridad y una experiencia de usuario consistente.

Adicionalmente, la solución debe integrarse adecuadamente con los mecanismos de autenticación seleccionados para la plataforma y permitir una evolución sostenible a largo plazo.

## Opciones Evaluadas

| Opción  | Ventajas                                                                                                                           | Desventajas                                                                                    |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| React   | Amplio ecosistema. Gran disponibilidad de desarrolladores. Amplia adopción empresarial.                                            | Mayor dependencia de librerías de terceros. Mayor variabilidad arquitectónica entre proyectos. |
| Angular | Framework completo. Convenciones claras. Amplia adopción empresarial.                                                              | Mayor complejidad. Curva de aprendizaje más pronunciada. Mayor cantidad de código boilerplate. |
| Vue 3   | Curva de aprendizaje reducida. Ecosistema oficial cohesivo. Menor complejidad arquitectónica. Excelente experiencia de desarrollo. | Menor disponibilidad de desarrolladores respecto a React en algunos mercados.                  |

## Decisión

Se selecciona **Vue 3** como framework principal para la implementación de la aplicación web de la Plataforma de Banca Digital BP.

## Justificación

Vue 3 proporciona el mejor equilibrio entre mantenibilidad, simplicidad, productividad y capacidad de evolución.

La solución se beneficia particularmente de la existencia de un ecosistema oficial cohesivo que incluye herramientas ampliamente utilizadas y mantenidas por el propio proyecto, tales como:

- Vue Router.
- Pinia.
- Vue DevTools.

La utilización de componentes oficiales reduce la dependencia de librerías externas para funcionalidades fundamentales, disminuyendo la fragmentación tecnológica y facilitando el mantenimiento a largo plazo.

Adicionalmente, Vue 3 presenta una curva de aprendizaje más reducida que otras alternativas evaluadas, permitiendo acelerar la incorporación de nuevos desarrolladores y reducir la complejidad general de la solución.

La arquitectura propuesta prioriza la mantenibilidad y la consistencia tecnológica sobre la adopción masiva del mercado, haciendo de Vue 3 la alternativa más adecuada para el contexto de la plataforma.

## Compromisos Asumidos

La principal consecuencia de esta decisión es la disponibilidad de un mercado de talento potencialmente menor que el existente para React.

Sin embargo, este compromiso se considera aceptable debido a la simplicidad del framework, la rapidez de incorporación de nuevos desarrolladores y la reducción de deuda técnica derivada de un ecosistema más cohesivo.

# ADR-005 – Estrategia de Aplicación Móvil

## Contexto

La Plataforma de Banca Digital BP requiere una aplicación móvil que permita a los usuarios acceder a funcionalidades bancarias desde dispositivos iOS y Android.

Entre las capacidades identificadas para el canal móvil se encuentran:

- Autenticación de usuarios.
- Consulta de productos financieros.
- Consulta de movimientos.
- Transferencias.
- Recepción de notificaciones.
- Onboarding digital.
- Validación biométrica e identidad digital.

La naturaleza financiera de la solución exige una integración profunda con las capacidades de seguridad proporcionadas por cada plataforma móvil.

## Opciones Evaluadas

| Opción                               | Ventajas                                                                                                                                                               | Desventajas                                                                                                  |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Flutter                              | Base de código única. Menor costo de desarrollo. Experiencia consistente entre plataformas.                                                                            | Dependencia de capas de abstracción para funcionalidades específicas de seguridad.                           |
| React Native                         | Base de código única. Amplio ecosistema. Menor esfuerzo de desarrollo.                                                                                                 | Dependencia de módulos nativos para funcionalidades avanzadas. Mayor complejidad en integraciones sensibles. |
| Aplicaciones Nativas (iOS y Android) | Acceso directo a capacidades del sistema operativo. Mejor integración con biometría y mecanismos de seguridad. Mayor control sobre el comportamiento de la aplicación. | Mayor esfuerzo de desarrollo y mantenimiento al requerir dos bases de código.                                |

## Decisión

Se selecciona una estrategia basada en **aplicaciones nativas para iOS y Android**.

## Justificación

La plataforma incorpora capacidades críticas relacionadas con identidad digital, autenticación, onboarding y validación biométrica.

Las aplicaciones nativas permiten una integración directa con mecanismos de seguridad provistos por cada sistema operativo, incluyendo:

- Face ID.
- Touch ID.
- Secure Enclave.
- Android Keystore.
- BiometricPrompt.

La utilización de tecnologías nativas facilita la adopción temprana de nuevas capacidades de seguridad introducidas por Apple y Google, reduciendo dependencias de terceros para funcionalidades sensibles.

Asimismo, la decisión se encuentra alineada con la prioridad otorgada a la seguridad y confiabilidad de la solución frente a objetivos de reducción de costos de desarrollo.

## Compromisos Asumidos

La principal consecuencia de esta decisión es el incremento en el esfuerzo de desarrollo y mantenimiento derivado de la existencia de dos bases de código independientes.

Este compromiso se considera aceptable debido a la importancia estratégica de las capacidades de seguridad, identidad y autenticación dentro de una plataforma bancaria.

---

# 4. Gestión de Identidad y Acceso

Las decisiones de esta sección definen la estrategia de autenticación, autorización y gestión de identidad de la plataforma. Debido a la naturaleza financiera de la solución, estas capacidades constituyen uno de los pilares fundamentales de la arquitectura.

# ADR-006 – Protocolo de Autenticación y Autorización

## Contexto

La Plataforma de Banca Digital BP requiere proteger el acceso a funcionalidades críticas expuestas a través de canales web y móviles.

La solución debe permitir:

- Autenticación segura de usuarios.
- Protección de APIs.
- Integración con aplicaciones SPA.
- Integración con aplicaciones móviles.
- Soporte para mecanismos de autenticación multifactor.
- Escalabilidad y compatibilidad con estándares de la industria.

La estrategia seleccionada debe minimizar riesgos de seguridad y facilitar la interoperabilidad entre los distintos componentes de la arquitectura.

## Opciones Evaluadas

| Opción                            | Ventajas                                                                                                                                                                       | Desventajas                                                                                      |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| Autenticación basada en sesiones  | Implementación sencilla. Amplia adopción en aplicaciones tradicionales.                                                                                                        | Menor adecuación para arquitecturas distribuidas. Limitaciones para aplicaciones móviles y APIs. |
| Tokens propietarios               | Flexibilidad de implementación. Control total sobre el mecanismo de autenticación.                                                                                             | Mayor complejidad. Riesgo de errores de seguridad. Menor interoperabilidad.                      |
| OAuth 2.0 + OpenID Connect + PKCE | Estándar ampliamente adoptado. Compatibilidad con aplicaciones SPA y móviles. Amplio soporte por proveedores de identidad. Mejor alineación con buenas prácticas de seguridad. | Mayor complejidad inicial de configuración.                                                      |

## Decisión

Se selecciona **OAuth 2.0 junto con OpenID Connect (OIDC) y Authorization Code Flow con PKCE** como mecanismo principal de autenticación y autorización de la plataforma.

## Justificación

OAuth 2.0 constituye el estándar predominante para la protección de APIs y recursos distribuidos.

La incorporación de OpenID Connect permite complementar OAuth 2.0 con capacidades de autenticación e identidad, proporcionando un mecanismo estandarizado para la gestión de usuarios.

Adicionalmente, el uso de Authorization Code Flow con PKCE proporciona una capa adicional de protección para aplicaciones públicas, incluyendo aplicaciones SPA y móviles, mitigando riesgos asociados a la interceptación de códigos de autorización.

La combinación de OAuth 2.0, OpenID Connect y PKCE permite construir una arquitectura de identidad moderna, segura y alineada con las mejores prácticas actuales de la industria.

## Compromisos Asumidos

La solución introduce una complejidad superior respecto a mecanismos tradicionales basados en sesiones.

Será necesario gestionar adecuadamente tokens de acceso, tokens de actualización, scopes y políticas de autorización.

Sin embargo, este compromiso se considera aceptable debido a los beneficios obtenidos en términos de seguridad, interoperabilidad y escalabilidad.

# ADR-007 – Proveedor de Identidad

## Contexto

La estrategia de autenticación seleccionada requiere una plataforma especializada para gestionar usuarios, credenciales, autenticación multifactor, emisión de tokens y federación de identidad.

La solución debe reducir la complejidad operativa asociada a la gestión de identidad y proporcionar capacidades alineadas con los estándares definidos en ADR-006.

## Opciones Evaluadas

| Opción      | Ventajas                                                                                                            | Desventajas                                                                    |
| ----------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Keycloak    | Open source. Alta flexibilidad. Independencia tecnológica.                                                          | Mayor complejidad operativa. Requiere administración y mantenimiento continuo. |
| Auth0       | Plataforma madura. Excelente experiencia de desarrollo. Amplio soporte de funcionalidades.                          | Costos recurrentes. Dependencia de proveedor externo.                          |
| AWS Cognito | Servicio administrado. Integración nativa con AWS. Soporte para OAuth 2.0, OIDC y MFA. Menor complejidad operativa. | Dependencia tecnológica del ecosistema AWS.                                    |

## Decisión

Se selecciona **AWS Cognito** como proveedor principal de identidad para la Plataforma de Banca Digital BP.

## Justificación

AWS Cognito proporciona las capacidades necesarias para soportar la estrategia de autenticación definida en ADR-006.

Entre las capacidades relevantes se encuentran:

- Gestión de usuarios.
- Autenticación multifactor.
- Emisión y validación de tokens.
- Integración con OpenID Connect.
- Integración con OAuth 2.0.
- Integración nativa con otros servicios AWS.

La utilización de un servicio administrado permite reducir significativamente la complejidad operativa asociada a la gestión de identidad, permitiendo concentrar los esfuerzos de desarrollo en las capacidades de negocio de la plataforma.

La decisión se encuentra alineada con la estrategia cloud definida en ADR-001.

## Compromisos Asumidos

La principal consecuencia de esta decisión es la dependencia tecnológica respecto al ecosistema AWS.

Sin embargo, este compromiso se considera aceptable debido a los beneficios obtenidos en términos de integración, operación simplificada y reducción de riesgos asociados a la gestión de identidad.

# ADR-008 – Estrategia de Exposición de APIs

## Contexto

La Plataforma de Banca Digital BP debe exponer funcionalidades a través de canales web y móviles, así como gestionar el acceso a múltiples servicios internos.

La solución requiere un mecanismo centralizado para:

- Controlar el acceso a las APIs.
- Aplicar políticas de seguridad.
- Gestionar autenticación y autorización.
- Centralizar monitoreo y observabilidad.
- Simplificar el consumo de servicios por parte de los clientes.

## Opciones Evaluadas

| Opción                     | Ventajas                                                                                                  | Desventajas                                                                    |
| -------------------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Acceso directo a servicios | Menor cantidad de componentes. Implementación sencilla.                                                   | Acoplamiento elevado. Duplicación de controles de seguridad. Menor gobernanza. |
| Kong API Gateway           | Amplias capacidades de gestión de APIs. Flexibilidad.                                                     | Mayor complejidad operativa. Requiere administración adicional.                |
| Apigee                     | Plataforma madura para gobierno de APIs. Amplias capacidades empresariales.                               | Incremento de costos. Mayor complejidad de integración.                        |
| AWS API Gateway            | Servicio administrado. Integración nativa con Cognito. Soporte para monitoreo, seguridad y escalabilidad. | Dependencia tecnológica del ecosistema AWS.                                    |

## Decisión

Se selecciona **AWS API Gateway** como mecanismo principal de exposición y gobierno de APIs para la Plataforma de Banca Digital BP.

## Justificación

AWS API Gateway proporciona un punto único de entrada para las aplicaciones web y móviles de la plataforma.

La solución permite centralizar:

- Autenticación.
- Autorización.
- Control de tráfico.
- Observabilidad.
- Versionamiento de APIs.
- Políticas de seguridad.

La integración nativa con AWS Cognito simplifica significativamente la implementación de los mecanismos de autenticación definidos previamente.

Adicionalmente, la naturaleza administrada del servicio reduce la complejidad operativa y se encuentra alineada con la estrategia cloud definida para la solución.

## Compromisos Asumidos

La principal consecuencia de esta decisión es la dependencia tecnológica respecto a AWS.

Sin embargo, este compromiso se considera aceptable debido a los beneficios obtenidos en términos de seguridad, simplicidad operativa, escalabilidad y gobierno centralizado de APIs.

---

# 5. Arquitectura de Comunicación

Esta sección describe los mecanismos utilizados para la comunicación síncrona y asíncrona entre componentes internos y sistemas externos. Las decisiones aquí documentadas buscan maximizar el desacoplamiento, la resiliencia y la mantenibilidad de la solución.

# ADR-009 – Estrategia de Diseño de APIs

## Contexto

La Plataforma de Banca Digital BP debe exponer funcionalidades a través de aplicaciones web, aplicaciones móviles y servicios internos.

La estrategia de diseño de APIs debe proporcionar un mecanismo consistente para el intercambio de información entre consumidores y proveedores de servicios, facilitando la interoperabilidad, la seguridad y la mantenibilidad de la solución.

Adicionalmente, la estrategia seleccionada debe integrarse adecuadamente con los mecanismos de autenticación definidos para la plataforma y permitir una evolución controlada de los contratos expuestos.

## Opciones Evaluadas

| Opción  | Ventajas                                                                                                                         | Desventajas                                                                           |
| ------- | -------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| REST    | Amplia adopción. Simplicidad. Excelente soporte en herramientas y plataformas. Fácil integración con aplicaciones web y móviles. | Puede requerir múltiples llamadas para escenarios complejos.                          |
| GraphQL | Flexibilidad para consultas complejas. Reducción de sobrecarga de datos.                                                         | Mayor complejidad operativa. Mayor complejidad de autorización, monitoreo y caché.    |
| gRPC    | Alto rendimiento. Contratos fuertemente tipados. Comunicación eficiente entre servicios.                                         | Mayor complejidad. Menor compatibilidad con clientes web y ecosistemas tradicionales. |

## Decisión

Se selecciona **REST** como estrategia principal para el diseño de APIs de la Plataforma de Banca Digital BP.

## Justificación

REST constituye el estándar más ampliamente adoptado para la exposición de APIs en arquitecturas empresariales modernas.

La utilización de REST facilita la interoperabilidad entre aplicaciones web, aplicaciones móviles y servicios internos, permitiendo una integración sencilla con herramientas de monitoreo, documentación y seguridad.

Adicionalmente, REST se integra de forma natural con AWS API Gateway y con los mecanismos de autenticación y autorización definidos previamente para la plataforma.

La simplicidad del modelo reduce la complejidad operativa y facilita el mantenimiento de contratos estables a largo plazo.

## Compromisos Asumidos

La utilización de REST puede requerir múltiples solicitudes para la construcción de determinadas vistas complejas.

Sin embargo, este compromiso se considera aceptable debido a los beneficios obtenidos en términos de simplicidad, mantenibilidad, interoperabilidad y gobierno de APIs.

# ADR-010 – Estrategia de Integración Externa

## Contexto

La Plataforma de Banca Digital BP debe integrarse con múltiples sistemas externos, incluyendo:

- Core Banking.
- Sistemas de información complementarios de clientes.
- Proveedores de notificaciones.
- Proveedores de validación de identidad.
- Sistemas futuros que puedan incorporarse a la solución.

La arquitectura debe minimizar el acoplamiento entre los servicios internos y los sistemas externos, permitiendo reemplazar o modificar integraciones con el menor impacto posible sobre la plataforma.

## Opciones Evaluadas

| Opción                                  | Ventajas                                                                                                                                             | Desventajas                                                                                   |
| --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Integración directa desde cada servicio | Implementación inicial sencilla. Menor cantidad de componentes.                                                                                      | Alto acoplamiento. Duplicación de lógica de integración. Mayor impacto ante cambios externos. |
| Enterprise Service Bus (ESB)            | Amplias capacidades de integración. Gobierno centralizado.                                                                                           | Mayor complejidad. Riesgo de dependencia excesiva de un componente central.                   |
| Integration Layer + Adapter Pattern     | Desacoplamiento entre servicios internos y sistemas externos. Facilita sustitución de proveedores. Centraliza transformaciones y contratos externos. | Introduce componentes adicionales.                                                            |

## Decisión

Se selecciona una estrategia basada en **Integration Layer + Adapter Pattern** para la integración con sistemas externos.

## Justificación

La utilización de una capa de integración permite aislar la lógica de negocio de los contratos específicos de los sistemas externos.

Cada sistema externo será accedido a través de un adaptador especializado responsable de:

- Transformación de datos.
- Traducción de contratos.
- Manejo de errores.
- Gestión de autenticación específica.
- Abstracción de detalles de implementación.

Este enfoque reduce significativamente el impacto de cambios en sistemas externos y facilita la incorporación de nuevos proveedores o plataformas en el futuro.

Asimismo, la estrategia se encuentra alineada con los principios de desacoplamiento y mantenibilidad definidos para la arquitectura.

## Compromisos Asumidos

La arquitectura incorpora una capa adicional de componentes y contratos.

Esto incrementa ligeramente la complejidad inicial de implementación.

Sin embargo, este compromiso se considera aceptable debido a la mejora obtenida en términos de mantenibilidad, flexibilidad y reducción de acoplamiento.

# ADR-011 – Comunicación Orientada a Eventos

## Contexto

La Plataforma de Banca Digital BP requiere mecanismos de comunicación asíncrona para soportar capacidades como:

- Notificaciones.
- Auditoría.
- Procesos de onboarding.
- Integraciones futuras.
- Procesamiento desacoplado de eventos de negocio.

La arquitectura debe minimizar dependencias directas entre servicios y permitir la incorporación de nuevos consumidores sin modificar los productores de eventos.

## Opciones Evaluadas

| Opción                              | Ventajas                                                                                        | Desventajas                                                         |
| ----------------------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| Comunicación síncrona mediante APIs | Simplicidad conceptual. Fácil trazabilidad inicial.                                             | Mayor acoplamiento. Riesgo de fallos en cascada. Menor resiliencia. |
| Apache Kafka                        | Plataforma madura para eventos. Alto rendimiento. Amplias capacidades de streaming.             | Mayor complejidad operativa. Mayor esfuerzo de administración.      |
| Amazon EventBridge + Amazon SNS     | Servicios administrados. Integración nativa con AWS. Facilitan desacoplamiento y escalabilidad. | Dependencia tecnológica del ecosistema AWS.                         |

## Decisión

Se selecciona una estrategia de comunicación orientada a eventos basada en **Amazon EventBridge y Amazon SNS**.

## Justificación

Amazon EventBridge será utilizado como mecanismo principal para la distribución de eventos de negocio entre servicios de la plataforma.

Entre los eventos considerados se encuentran:

- CustomerOnboarded.
- TransferCompleted.
- TransferRejected.
- LoginSucceeded.
- LoginFailed.
- NotificationSent.

Amazon SNS será utilizado para la distribución de notificaciones hacia múltiples canales cuando sea necesario.

La combinación de EventBridge y SNS permite construir una arquitectura desacoplada, resiliente y fácilmente extensible, alineada con los principios definidos para la solución.

Adicionalmente, la naturaleza administrada de ambos servicios reduce significativamente la complejidad operativa respecto a alternativas autogestionadas.

## Compromisos Asumidos

La arquitectura introduce consistencia eventual en determinados procesos y requiere mecanismos adecuados de monitoreo y trazabilidad de eventos.

Sin embargo, este compromiso se considera aceptable debido a la mejora obtenida en términos de resiliencia, escalabilidad y desacoplamiento entre componentes.

---

# 6. Arquitectura de Ejecución

Las decisiones de esta sección definen la estrategia de despliegue y ejecución de los componentes de la plataforma. El objetivo es garantizar escalabilidad, eficiencia operativa y una adecuada separación de responsabilidades entre los distintos tipos de carga de trabajo.

# ADR-012 – Estrategia de Runtime

## Contexto

La Plataforma de Banca Digital BP está compuesta por múltiples servicios de negocio, procesos asíncronos, integraciones externas y componentes operacionales.

La arquitectura debe proporcionar mecanismos adecuados para ejecutar distintos tipos de cargas de trabajo, incluyendo:

- Servicios expuestos mediante APIs.
- Procesamiento de eventos.
- Tareas programadas.
- Procesos de integración.
- Funcionalidades de auditoría.
- Distribución de notificaciones.

La estrategia seleccionada debe equilibrar simplicidad operativa, escalabilidad, observabilidad y costos.

## Opciones Evaluadas

| Opción                                      | Ventajas                                                                                                                             | Desventajas                                                                           |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| AWS Lambda como estrategia principal        | Operación simplificada. Escalabilidad automática. Modelo serverless.                                                                 | Riesgo de fragmentación funcional. Limitaciones para servicios de larga duración.     |
| Amazon ECS Fargate como estrategia única    | Modelo consistente para todos los componentes. Control completo sobre los servicios.                                                 | Mayor costo para cargas esporádicas. Menor aprovechamiento de capacidades serverless. |
| Estrategia híbrida ECS Fargate + AWS Lambda | Permite utilizar el mecanismo más adecuado según el tipo de carga de trabajo. Equilibrio entre flexibilidad y simplicidad operativa. | Requiere gestionar dos modelos de ejecución diferentes.                               |

## Decisión

Se selecciona una estrategia híbrida basada en **Amazon ECS Fargate y AWS Lambda**.

## Justificación

La plataforma presenta distintos tipos de cargas de trabajo con necesidades operativas diferentes.

Los servicios de dominio que exponen APIs y coordinan capacidades de negocio serán ejecutados sobre Amazon ECS Fargate.

Entre ellos:

- Customer Service.
- Account Service.
- Movement Service.
- Transfer Service.
- Notification Service.
- Onboarding Service.
- Audit Service.
- Adaptadores de integración.

Por otro lado, AWS Lambda será utilizado para procesos orientados a eventos y tareas de soporte operacional, incluyendo:

- Consumidores de eventos.
- Procesos de reconciliación.
- Reintentos automáticos.
- Tareas programadas.
- Procesos de exportación.
- Automatizaciones operativas.

Esta estrategia permite mantener límites claros de responsabilidad para los servicios de negocio mientras aprovecha las ventajas operativas del modelo serverless para cargas de trabajo específicas.

## Compromisos Asumidos

La solución incorpora dos modelos de ejecución distintos, lo que incrementa ligeramente la complejidad operativa.

Sin embargo, este compromiso se considera aceptable debido a la flexibilidad obtenida y a la capacidad de asignar el entorno de ejecución más adecuado para cada tipo de carga de trabajo.

---

# 7. Arquitectura de Datos

Esta sección aborda las decisiones relacionadas con la persistencia de información, estrategias de caché y gestión de datos dentro de la plataforma. Las alternativas evaluadas consideran consistencia, escalabilidad, rendimiento y gobernanza de la información.

# ADR-013 – Estrategia de Persistencia

## Contexto

La Plataforma de Banca Digital BP debe gestionar información relacionada con clientes, productos financieros, movimientos, transferencias, auditoría y procesos de onboarding.

La estrategia de persistencia seleccionada debe garantizar:

- Consistencia transaccional.
- Escalabilidad.
- Independencia entre dominios funcionales.
- Trazabilidad.
- Evolución futura de la solución.

Adicionalmente, la arquitectura debe minimizar el acoplamiento entre servicios y evitar dependencias innecesarias sobre esquemas de datos compartidos.

## Opciones Evaluadas

| Opción                     | Ventajas                                                                                                 | Desventajas                                                                       |
| -------------------------- | -------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Base de datos compartida   | Implementación sencilla. Menor complejidad inicial.                                                      | Alto acoplamiento entre servicios. Dificulta evolución independiente de dominios. |
| Base de datos por servicio | Desacoplamiento de dominios. Evolución independiente. Mayor alineación con la arquitectura seleccionada. | Mayor complejidad de gestión y gobierno de datos.                                 |
| Event Sourcing completo    | Trazabilidad total de cambios. Alto nivel de auditabilidad.                                              | Complejidad significativamente superior. Mayor curva de aprendizaje.              |

## Decisión

Se selecciona una estrategia basada en **Base de Datos por Servicio** utilizando **Amazon Aurora PostgreSQL** como plataforma principal de persistencia transaccional.

## Justificación

La estrategia de base de datos por servicio se encuentra alineada con la descomposición de dominios definida previamente en la arquitectura.

Cada servicio será propietario de sus datos y responsable de su evolución, reduciendo el acoplamiento entre dominios funcionales y facilitando cambios futuros sin afectar otros componentes de la solución.

Amazon Aurora PostgreSQL proporciona:

- Consistencia transaccional.
- Alta disponibilidad.
- Escalabilidad.
- Integración con el ecosistema AWS.
- Compatibilidad con estándares ampliamente adoptados.

La combinación de ambos enfoques permite equilibrar mantenibilidad, consistencia y capacidad de evolución.

## Compromisos Asumidos

La estrategia seleccionada introduce una mayor complejidad en escenarios donde múltiples servicios requieren acceso a información relacionada.

Será necesario implementar mecanismos adecuados de integración y sincronización entre dominios cuando sea necesario.

Sin embargo, este compromiso se considera aceptable debido a la mejora obtenida en términos de desacoplamiento, mantenibilidad y escalabilidad.

# ADR-014 – Estrategia de Caché

## Contexto

La Plataforma de Banca Digital BP debe proporcionar tiempos de respuesta adecuados para consultas frecuentes realizadas por aplicaciones web y móviles.

Entre las cargas de trabajo identificadas se encuentran:

- Consulta de información de clientes.
- Consulta de productos financieros.
- Consulta de movimientos recientes.
- Información de configuración.
- Datos utilizados repetidamente por múltiples servicios.

La estrategia seleccionada debe reducir la latencia y minimizar la carga sobre los sistemas transaccionales.

## Opciones Evaluadas

| Opción                   | Ventajas                                                                                 | Desventajas                                                 |
| ------------------------ | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| Sin caché                | Simplicidad operativa. Datos siempre actualizados.                                       | Mayor carga sobre sistemas transaccionales. Mayor latencia. |
| Caché local por servicio | Implementación sencilla. Baja latencia.                                                  | Dificultad de sincronización. Duplicación de información.   |
| Redis + Cache Aside      | Amplia adopción. Bajo tiempo de respuesta. Fácil integración con servicios distribuidos. | Requiere mecanismos de invalidación y actualización.        |

## Decisión

Se selecciona **Amazon ElastiCache Redis** utilizando el patrón **Cache Aside**.

## Justificación

Redis constituye una de las soluciones más ampliamente utilizadas para mecanismos de caché distribuidos.

El patrón Cache Aside permite que cada servicio controle explícitamente cuándo consultar, almacenar o invalidar información cacheada.

La utilización de Amazon ElastiCache Redis proporciona:

- Baja latencia.
- Escalabilidad.
- Integración con AWS.
- Alta disponibilidad.

La solución permite mejorar significativamente los tiempos de respuesta sin comprometer la consistencia de los sistemas transaccionales.

## Compromisos Asumidos

La arquitectura introduce complejidad adicional relacionada con invalidación y actualización de datos cacheados.

Será necesario definir políticas adecuadas para garantizar que la información almacenada en caché mantenga niveles aceptables de consistencia.

Sin embargo, este compromiso se considera aceptable debido a las mejoras obtenidas en rendimiento y escalabilidad.

---

# 8. Capacidades de Negocio

Las decisiones incluidas en esta sección corresponden a capacidades funcionales específicas de la solución, tales como auditoría, notificaciones y procesos de incorporación de clientes. Estas capacidades representan componentes clave para el cumplimiento de los objetivos de negocio y regulatorios de la plataforma.

# ADR-015 – Estrategia de Auditoría

## Contexto

La Plataforma de Banca Digital BP debe mantener trazabilidad completa sobre las acciones realizadas por usuarios, sistemas internos e integraciones externas.

La solución debe registrar eventos relevantes relacionados con:

- Autenticación y autorización.
- Transferencias.
- Modificaciones de información de clientes.
- Procesos de onboarding.
- Eventos de seguridad.
- Actividades administrativas.

La estrategia seleccionada debe facilitar auditorías futuras, investigaciones de incidentes y cumplimiento de requerimientos regulatorios.

## Opciones Evaluadas

| Opción                                           | Ventajas                                                                                          | Desventajas                                                               |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Auditoría distribuida por servicio               | Implementación sencilla. Cada servicio controla sus registros.                                    | Dificulta la trazabilidad global. Incrementa la complejidad de auditoría. |
| Centralización mediante base de datos compartida | Vista unificada de eventos. Simplifica consultas.                                                 | Incrementa el acoplamiento entre servicios.                               |
| Servicio Centralizado de Auditoría               | Separación clara de responsabilidades. Visibilidad centralizada. Facilita cumplimiento normativo. | Introduce un componente adicional en la arquitectura.                     |

## Decisión

Se selecciona un **Servicio Centralizado de Auditoría** para la gestión de eventos de auditoría de la plataforma.

## Justificación

La auditoría constituye una capacidad transversal utilizada por múltiples dominios de negocio.

Centralizar esta responsabilidad permite:

- Consolidar eventos provenientes de distintos servicios.
- Facilitar investigaciones de incidentes.
- Simplificar requerimientos regulatorios.
- Mantener una visión unificada de la actividad de la plataforma.

Los servicios de negocio publicarán eventos de auditoría que serán procesados y almacenados por el Servicio de Auditoría.

Este enfoque mantiene desacoplados los dominios funcionales mientras garantiza trazabilidad centralizada.

## Compromisos Asumidos

La arquitectura incorpora un componente adicional responsable de almacenar y consultar eventos de auditoría.

Sin embargo, este compromiso se considera aceptable debido a los beneficios obtenidos en términos de cumplimiento normativo, trazabilidad y gobernanza de la información.

# ADR-016 – Estrategia de Notificaciones

## Contexto

La Plataforma de Banca Digital BP debe informar a los usuarios sobre eventos relevantes relacionados con sus productos y operaciones.

Entre los casos identificados se encuentran:

- Confirmación de transferencias.
- Eventos de seguridad.
- Recuperación de credenciales.
- Actualizaciones de onboarding.
- Comunicaciones operativas.

La solución debe permitir la incorporación futura de nuevos canales de comunicación sin afectar la lógica de negocio de los servicios consumidores.

## Opciones Evaluadas

| Opción                                   | Ventajas                                                                             | Desventajas                                                        |
| ---------------------------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| Envío directo desde cada servicio        | Implementación sencilla. Menor cantidad de componentes.                              | Duplicación de lógica. Alto acoplamiento con proveedores externos. |
| Plataforma externa única                 | Menor esfuerzo de implementación.                                                    | Dependencia total de un proveedor específico.                      |
| Servicio de Notificaciones + Adaptadores | Desacoplamiento. Facilidad para cambiar proveedores. Soporte para múltiples canales. | Introduce componentes adicionales.                                 |

## Decisión

Se selecciona una estrategia basada en un **Servicio de Notificaciones** utilizando el patrón **Adapter** para la integración con proveedores externos.

## Justificación

La utilización de un servicio especializado permite centralizar:

- Gestión de plantillas.
- Reglas de distribución.
- Selección de proveedores.
- Monitoreo de entregas.
- Gestión de errores.

Los adaptadores permiten abstraer los detalles específicos de cada proveedor y facilitan la sustitución o incorporación de nuevos canales en el futuro.

Este enfoque reduce el acoplamiento entre los servicios de negocio y los mecanismos de comunicación externos.

## Compromisos Asumidos

La arquitectura incorpora un componente adicional responsable de gestionar la distribución de notificaciones.

Sin embargo, este compromiso se considera aceptable debido a la flexibilidad obtenida y a la reducción del acoplamiento con proveedores externos.

# ADR-017 – Estrategia de Onboarding

## Contexto

La Plataforma de Banca Digital BP debe permitir la incorporación digital de nuevos clientes mediante procesos de validación de identidad, captura de información y cumplimiento de requerimientos regulatorios.

El proceso de onboarding debe estar disponible para múltiples canales, incluyendo aplicaciones web y móviles, manteniendo una experiencia consistente para los usuarios independientemente del punto de acceso utilizado.

La arquitectura debe garantizar que las reglas de negocio, validaciones y flujos regulatorios sean implementados de forma uniforme y puedan evolucionar sin generar duplicación de lógica entre canales.

## Opciones Evaluadas

| Opción                                                      | Ventajas                                                                                                                          | Desventajas                                                                                                              |
| ----------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Onboarding implementado por canal                           | Implementación independiente para cada canal. Flexibilidad de personalización por plataforma.                                     | Duplicación de lógica de negocio. Mayor esfuerzo de mantenimiento. Riesgo de inconsistencias funcionales y regulatorias. |
| Servicio de Onboarding Compartido e Independiente del Canal | Lógica centralizada. Consistencia funcional. Reutilización entre canales. Simplifica cumplimiento regulatorio y evolución futura. | Requiere una adecuada separación entre presentación y lógica de negocio.                                                 |
| Plataforma Externa de Onboarding                            | Menor esfuerzo de implementación inicial. Funcionalidades listas para utilizar.                                                   | Dependencia elevada de terceros. Menor flexibilidad para adaptar procesos de negocio específicos.                        |

## Decisión

Se selecciona un **Servicio de Onboarding Compartido e Independiente del Canal**.

## Justificación

El onboarding constituye una capacidad de negocio transversal que debe comportarse de forma consistente independientemente del canal utilizado por el usuario.

Centralizar esta responsabilidad permite:

- Mantener una única implementación de las reglas de negocio.
- Garantizar consistencia en los procesos regulatorios.
- Reducir duplicación de lógica.
- Simplificar mantenimiento y evolución futura.
- Facilitar la incorporación de nuevos canales.

Las aplicaciones web y móviles consumirán el mismo servicio de onboarding, asegurando una experiencia homogénea y una única fuente de verdad para el proceso de incorporación de clientes.

Esta aproximación también facilita la integración con proveedores externos de validación de identidad y mantiene desacopladas las capacidades de negocio de los canales de presentación.

## Compromisos Asumidos

La arquitectura incorpora un componente especializado responsable de gestionar el proceso de incorporación de clientes.

Asimismo, será necesario definir contratos claros entre los canales consumidores y el servicio de onboarding.

Sin embargo, este compromiso se considera aceptable debido a los beneficios obtenidos en términos de mantenibilidad, consistencia funcional, reutilización y cumplimiento normativo.

# ADR-018 – Selección de Proveedor KYC

## Contexto

El proceso de onboarding requiere validar la identidad de los usuarios mediante mecanismos de verificación documental y biométrica.

La solución debe cumplir con requerimientos regulatorios relacionados con procesos KYC (Know Your Customer) y proporcionar una experiencia adecuada para los usuarios.

## Opciones Evaluadas

| Opción             | Ventajas                                                                                                         | Desventajas                                                               |
| ------------------ | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Desarrollo interno | Control completo sobre el proceso.                                                                               | Elevado costo de implementación y mantenimiento. Alto riesgo regulatorio. |
| Onfido             | Plataforma madura. Amplias capacidades de validación.                                                            | Dependencia de proveedor externo.                                         |
| Jumio              | Amplia adopción en servicios financieros. Capacidades biométricas avanzadas. Soporte para validación documental. | Dependencia de proveedor externo.                                         |

## Decisión

Se selecciona **Jumio** como proveedor principal para los procesos de validación KYC.

## Justificación

Jumio proporciona capacidades especializadas para:

- Verificación documental.
- Validación biométrica.
- Detección de fraude.
- Procesos de identidad digital.

La solución permite acelerar la implementación de capacidades regulatorias complejas sin asumir los riesgos asociados al desarrollo interno de este tipo de funcionalidades.

Adicionalmente, Jumio presenta una amplia adopción en el sector financiero y una integración adecuada con la arquitectura propuesta.

## Compromisos Asumidos

La principal consecuencia de esta decisión es la dependencia de un proveedor especializado para los procesos de validación de identidad.

Sin embargo, este compromiso se considera aceptable debido a la reducción de riesgos regulatorios, la rapidez de implementación y la madurez de la solución seleccionada.

---

# 9. Arquitectura Operacional

Esta sección reúne las decisiones necesarias para garantizar la operación continua de la plataforma en entornos productivos. Se incluyen aspectos relacionados con observabilidad, disponibilidad, recuperación ante desastres y controles de seguridad.

# ADR-019 – Estrategia de Observabilidad y Monitoreo

## Contexto

La Plataforma de Banca Digital BP está compuesta por múltiples servicios, integraciones externas, procesos asíncronos y componentes de infraestructura distribuidos.

La arquitectura debe proporcionar mecanismos que permitan:

- Monitorear el estado de los servicios.
- Detectar incidentes operativos.
- Analizar errores.
- Trazar transacciones entre componentes.
- Facilitar actividades de soporte y diagnóstico.

La estrategia seleccionada debe proporcionar visibilidad integral sobre la plataforma y reducir el tiempo necesario para identificar y resolver incidentes.

## Opciones Evaluadas

| Opción                                                              | Ventajas                                                                                                | Desventajas                                                               |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Monitoreo básico mediante logs                                      | Implementación sencilla. Menor costo inicial.                                                           | Capacidad limitada de diagnóstico. Escasa trazabilidad entre componentes. |
| Stack observabilidad autogestionado (Prometheus + Grafana + Jaeger) | Alta flexibilidad. Amplias capacidades de monitoreo.                                                    | Mayor complejidad operativa. Mayor esfuerzo de mantenimiento.             |
| Amazon CloudWatch + AWS X-Ray                                       | Servicios administrados. Integración nativa con AWS. Monitoreo centralizado y trazabilidad distribuida. | Dependencia tecnológica del ecosistema AWS.                               |

## Decisión

Se selecciona una estrategia basada en **Amazon CloudWatch y AWS X-Ray**.

## Justificación

Amazon CloudWatch permitirá centralizar:

- Métricas.
- Logs.
- Alarmas.
- Dashboards operativos.

AWS X-Ray proporcionará capacidades de trazabilidad distribuida para analizar el recorrido de solicitudes a través de los distintos componentes de la plataforma.

La combinación de ambos servicios proporciona una solución integral de observabilidad alineada con la estrategia cloud definida para la arquitectura.

Asimismo, la naturaleza administrada de estos servicios reduce significativamente la complejidad operativa frente a alternativas autogestionadas.

## Compromisos Asumidos

La principal consecuencia de esta decisión es la dependencia tecnológica respecto al ecosistema AWS.

Sin embargo, este compromiso se considera aceptable debido a la simplificación operativa y a la integración obtenida con el resto de la plataforma.

# ADR-020 – Estrategia de Alta Disponibilidad

## Contexto

La Plataforma de Banca Digital BP soportará procesos críticos relacionados con operaciones financieras, autenticación, onboarding y acceso a información de clientes.

La solución debe minimizar interrupciones del servicio y garantizar continuidad operativa ante fallos de infraestructura.

## Opciones Evaluadas

| Opción                                         | Ventajas                                                                                           | Desventajas                                               |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| Despliegue en una única zona de disponibilidad | Menor costo. Implementación sencilla.                                                              | Punto único de falla. Menor resiliencia.                  |
| Multi-AZ                                       | Alta disponibilidad. Tolerancia a fallos de infraestructura. Integración nativa con servicios AWS. | Incremento de costos.                                     |
| Multi-Región Activo-Activo                     | Máxima disponibilidad.                                                                             | Complejidad significativamente superior. Costos elevados. |

## Decisión

Se selecciona una estrategia de **Alta Disponibilidad Multi-AZ**.

## Justificación

La utilización de múltiples zonas de disponibilidad permite mitigar fallos asociados a infraestructura física dentro de una misma región.

Los servicios críticos de la plataforma serán desplegados sobre múltiples Availability Zones utilizando las capacidades nativas de alta disponibilidad proporcionadas por AWS.

Esta aproximación proporciona un equilibrio adecuado entre disponibilidad, complejidad operativa y costos.

## Compromisos Asumidos

La arquitectura incrementa el consumo de recursos respecto a un despliegue de zona única.

Sin embargo, este compromiso se considera aceptable debido a la importancia de garantizar continuidad operativa para una plataforma bancaria.

# ADR-021 – Estrategia de Recuperación ante Desastres

## Contexto

La Plataforma de Banca Digital BP debe disponer de mecanismos que permitan recuperar la operación ante eventos de desastre que afecten una región completa o provoquen indisponibilidad prolongada de los servicios principales.

La estrategia seleccionada debe equilibrar tiempos de recuperación, complejidad operativa y costos.

## Opciones Evaluadas

| Opción                     | Ventajas                                                                      | Desventajas                                                             |
| -------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Backup y restauración      | Menor costo. Implementación sencilla.                                         | Tiempos de recuperación elevados.                                       |
| Warm Standby               | Buen equilibrio entre recuperación y costos. Menores tiempos de recuperación. | Costos superiores respecto a estrategias basadas únicamente en backups. |
| Activo-Activo Multi-Región | Máxima disponibilidad y recuperación inmediata.                               | Complejidad y costos significativamente superiores.                     |

## Decisión

Se selecciona una estrategia de recuperación ante desastres basada en **Warm Standby**.

## Justificación

La estrategia Warm Standby proporciona un equilibrio adecuado entre capacidad de recuperación, complejidad operativa y costos.

La solución mantendrá una infraestructura secundaria preparada para asumir la operación en caso de desastre, reduciendo significativamente los tiempos de recuperación respecto a estrategias basadas únicamente en restauración desde backups.

Esta aproximación se encuentra alineada con los requerimientos de continuidad operativa identificados para la plataforma.

## Compromisos Asumidos

La solución requiere mantener infraestructura adicional preparada para escenarios de recuperación.

Sin embargo, este compromiso se considera aceptable debido a la reducción significativa de los tiempos de recuperación obtenida.

# ADR-022 – Estrategia de Seguridad

## Contexto

La Plataforma de Banca Digital BP procesará información financiera, datos personales y procesos de autenticación críticos.

La arquitectura debe implementar controles que permitan proteger la confidencialidad, integridad y disponibilidad de la información.

## Opciones Evaluadas

| Opción                                | Ventajas                                                                                                | Desventajas                                              |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| Seguridad implementada por componente | Flexibilidad de implementación.                                                                         | Inconsistencia de controles. Mayor riesgo operativo.     |
| Seguridad perimetral únicamente       | Implementación sencilla.                                                                                | Protección insuficiente para arquitecturas distribuidas. |
| Defensa en Profundidad                | Múltiples capas de protección. Reducción de riesgo. Mejor alineación con buenas prácticas de seguridad. | Incremento de complejidad y esfuerzo de implementación.  |

## Decisión

Se selecciona una estrategia de **Defensa en Profundidad**.

## Justificación

La seguridad será implementada mediante múltiples capas complementarias que incluyen:

- Gestión de identidad y acceso.
- Protección de APIs.
- Cifrado en tránsito.
- Cifrado en reposo.
- Gestión de secretos.
- Monitoreo de seguridad.
- Segmentación de red.
- Auditoría de eventos.

Este enfoque reduce el riesgo asociado a fallos individuales de seguridad y se encuentra alineado con las mejores prácticas de la industria financiera.

## Compromisos Asumidos

La estrategia seleccionada introduce una complejidad superior respecto a enfoques más simples de seguridad.

Sin embargo, este compromiso se considera aceptable debido a la criticidad de la información gestionada por la plataforma y a los requerimientos regulatorios asociados.

---

# 10. Costos y Cumplimiento

Las decisiones documentadas en esta sección tienen como objetivo optimizar el uso de recursos tecnológicos y asegurar el cumplimiento de los requerimientos regulatorios aplicables al sector financiero. Se consideran aspectos relacionados con eficiencia económica, retención de información, auditoría y cumplimiento normativo.

# ADR-023 – Estrategia de Optimización de Costos

## Contexto

La Plataforma de Banca Digital BP será desplegada sobre infraestructura cloud utilizando múltiples servicios administrados.

La solución debe equilibrar disponibilidad, seguridad, rendimiento y escalabilidad sin generar costos operativos innecesarios.

La estrategia seleccionada debe permitir un crecimiento sostenible de la plataforma y facilitar el control de gastos operativos a largo plazo.

## Opciones Evaluadas

| Opción                                              | Ventajas                                                                      | Desventajas                                                                 |
| --------------------------------------------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Optimización reactiva                               | Menor esfuerzo inicial.                                                       | Riesgo de crecimiento descontrolado de costos. Baja visibilidad financiera. |
| Optimización agresiva orientada únicamente a costos | Reducción significativa del gasto.                                            | Riesgo de afectar disponibilidad, rendimiento o seguridad.                  |
| Optimización continua basada en gobierno cloud      | Equilibrio entre costo y calidad operativa. Visibilidad continua del consumo. | Requiere monitoreo y disciplina operativa permanentes.                      |

## Decisión

Se selecciona una estrategia de **Optimización Continua basada en Gobierno Cloud y principios FinOps**.

## Justificación

La optimización de costos será tratada como una capacidad continua y no como una actividad puntual.

La solución incorporará prácticas orientadas a:

- Monitoreo permanente del consumo.
- Etiquetado de recursos.
- Identificación de recursos infrautilizados.
- Automatización de apagado de ambientes no productivos.
- Selección adecuada de modelos de consumo.
- Optimización de almacenamiento y transferencia de datos.

Esta aproximación permite mantener un equilibrio adecuado entre eficiencia económica y cumplimiento de los requerimientos no funcionales de la plataforma.

Asimismo, la estrategia se encuentra alineada con el pilar de Cost Optimization del AWS Well-Architected Framework.

## Compromisos Asumidos

La organización deberá mantener procesos permanentes de monitoreo y revisión del consumo cloud.

Sin embargo, este compromiso se considera aceptable debido a la reducción de desperdicio operativo y a la mejora obtenida en la gestión financiera de la plataforma.

# ADR-024 – Estrategia de Cumplimiento Normativo y Retención de Datos

## Contexto

La Plataforma de Banca Digital BP gestionará información financiera, datos personales, eventos de auditoría y evidencias asociadas a procesos regulatorios.

La solución debe garantizar que la información sea almacenada, protegida y retenida de acuerdo con las obligaciones regulatorias aplicables.

Asimismo, la arquitectura debe facilitar procesos de auditoría e investigación cuando sea requerido.

## Opciones Evaluadas

| Opción                                                        | Ventajas                                            | Desventajas                                                |
| ------------------------------------------------------------- | --------------------------------------------------- | ---------------------------------------------------------- |
| Retención mínima operativa                                    | Menor consumo de almacenamiento.                    | Riesgo de incumplimiento regulatorio.                      |
| Retención indefinida                                          | Máxima disponibilidad histórica.                    | Incremento continuo de costos y complejidad de gestión.    |
| Retención basada en políticas de ciclo de vida y cumplimiento | Equilibrio entre cumplimiento, costos y gobernanza. | Requiere definición y mantenimiento de políticas formales. |

## Decisión

Se selecciona una estrategia basada en **políticas formales de retención, clasificación y ciclo de vida de la información**.

## Justificación

La solución implementará mecanismos que permitan:

- Clasificar la información según su criticidad.
- Aplicar políticas diferenciadas de retención.
- Proteger información sensible mediante controles de acceso y cifrado.
- Mantener evidencias de auditoría durante los períodos requeridos.
- Automatizar procesos de archivado y eliminación cuando corresponda.

Esta aproximación permite equilibrar cumplimiento normativo, gobernanza de la información y eficiencia operativa.

Asimismo, la estrategia se encuentra alineada con los principios de seguridad, auditoría y cumplimiento definidos previamente en la arquitectura.

## Compromisos Asumidos

La organización deberá mantener y revisar periódicamente las políticas de clasificación y retención de información.

Sin embargo, este compromiso se considera aceptable debido a la necesidad de garantizar cumplimiento regulatorio y trazabilidad sobre la información gestionada por la plataforma.
