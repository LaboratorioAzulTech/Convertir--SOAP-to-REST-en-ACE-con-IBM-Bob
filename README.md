# IBM Bob + IBM App Connect Enterprise
## Modernizing SOAP Services to REST APIs | Modernización de Servicios SOAP a APIs REST

---

## 📌 Overview | Descripción General

This repository contains the resources used in a demonstration of how **IBM Bob** can accelerate the modernization of existing IBM App Connect Enterprise (ACE) integrations by transforming a SOAP-based service into a REST API.

The scenario starts with an existing ACE integration flow that exposes a business service through SOAP. IBM Bob analyzes the original implementation, understands its processing logic, and generates a new integration flow that provides equivalent business functionality through a REST interface.

Unlike a REST facade, the new implementation does not depend on invoking the original SOAP service. Instead, it reproduces the existing business logic in a new REST-based integration flow.

The objective is to demonstrate a practical modernization and service replacement scenario while preserving the original business behavior.


Este repositorio contiene los recursos utilizados en una demostración de cómo **IBM Bob** puede acelerar la modernización de integraciones existentes de IBM App Connect Enterprise (ACE), transformando un servicio basado en SOAP en un API REST.

El escenario parte de un flujo de integración existente en ACE que expone un servicio de negocio mediante SOAP. IBM Bob analiza la implementación original, comprende su lógica de procesamiento y genera un nuevo flujo de integración que proporciona una funcionalidad de negocio equivalente mediante una interfaz REST.

A diferencia de una fachada REST, la nueva implementación no depende de invocar el servicio SOAP original. En su lugar, reproduce la lógica de negocio existente en un nuevo flujo de integración basado en REST.

El objetivo es demostrar un escenario práctico de modernización y sustitución de servicios, preservando el comportamiento original del negocio.

---

## 🎥 Video Demonstration | Video Demostrativo

Watch the demonstration to see how IBM Bob analyzes an existing SOAP-based integration flow and creates a new REST implementation with equivalent business functionality.

En el video se muestra cómo IBM Bob analiza un flujo de integración SOAP existente y crea una nueva implementación REST con una funcionalidad de negocio equivalente.

[▶ Ver el video](ADD_VIDEO_LINK)

---

## 🎯 Lab Objective | Objetivo del Laboratorio

Modernize an existing SOAP-based integration service by using IBM Bob to generate a new REST-based implementation that reproduces the original business logic.

The objective is to demonstrate how AI-assisted development can support service modernization, protocol migration, and replacement of legacy interfaces without requiring developers to manually rebuild the entire integration.

Modernizar un servicio de integración existente basado en SOAP utilizando IBM Bob para generar una nueva implementación basada en REST que reproduzca la lógica de negocio original.

El objetivo es demostrar cómo el desarrollo asistido por inteligencia artificial puede apoyar la modernización de servicios, la migración de protocolos y la sustitución de interfaces heredadas sin necesidad de reconstruir manualmente toda la integración.

---

## Demonstration Scenario | Escenario de Demostración

**English**

The demonstration follows this modernization scenario:

1. An existing ACE application exposes a business service through SOAP.
2. IBM Bob analyzes the original project, service contract, and processing logic.
3. Bob identifies the business rules and transformations implemented by the original flow.
4. Bob generates a new integration flow that exposes the same functionality through REST.
5. The new REST implementation reproduces the original business processing without depending on the SOAP service.
6. Both implementations are tested to compare their functional behavior.

**Español**

La demostración presenta el siguiente escenario de modernización:

1. Una aplicación existente de ACE expone un servicio de negocio mediante SOAP.
2. IBM Bob analiza el proyecto original, el contrato del servicio y la lógica de procesamiento.
3. Bob identifica las reglas de negocio y las transformaciones implementadas en el flujo original.
4. Bob genera un nuevo flujo de integración que expone la misma funcionalidad mediante REST.
5. La nueva implementación REST reproduce el procesamiento original sin depender del servicio SOAP.
6. Ambas implementaciones se someten a pruebas para comparar su comportamiento funcional.

---

## Solution Architecture | Arquitectura de la Solución

**English**

The modernization process replaces the SOAP interface with a new REST implementation.

**Original implementation:**

SOAP Client → SOAP Service (IBM ACE) → Business Processing

**Modernized implementation:**

REST Client → REST API (IBM ACE) → Equivalent Business Processing

The new REST flow implements the required business logic independently of the original SOAP flow. Once validated, it can become the replacement interface for REST consumers.

**Español**

El proceso de modernización sustituye la interfaz SOAP por una nueva implementación REST.

**Implementación original:**

Cliente SOAP → Servicio SOAP (IBM ACE) → Procesamiento de Negocio

**Implementación modernizada:**

Cliente REST → API REST (IBM ACE) → Procesamiento de Negocio Equivalente

El nuevo flujo REST implementa la lógica de negocio requerida de manera independiente del flujo SOAP original. Una vez validado, puede convertirse en la interfaz de sustitución para los consumidores REST.

---

## Demonstration Steps | Pasos de la Demostración

**English**

1. Open the existing IBM ACE project containing the SOAP service.
2. Provide IBM Bob with the original project and modernization requirements.
3. Ask Bob to analyze the SOAP service contract and existing business logic.
4. Request a new REST API implementation with equivalent functionality.
5. Review the proposed implementation plan and generated resources.
6. Import or refresh the new project in IBM App Connect Toolkit.
7. Review the REST API, integration flow, and processing logic.
8. Deploy the new REST application to an Integration Server.
9. Test both SOAP and REST implementations.
10. Compare the responses and validate that the new REST implementation preserves the original business behavior.

**Español**

1. Abrir el proyecto existente de IBM ACE que contiene el servicio SOAP.
2. Proporcionar a IBM Bob el proyecto original y los requerimientos de modernización.
3. Solicitar a Bob que analice el contrato del servicio SOAP y la lógica de negocio existente.
4. Solicitar una nueva implementación REST con funcionalidad equivalente.
5. Revisar el plan de implementación propuesto y los recursos generados.
6. Importar o actualizar el nuevo proyecto en IBM App Connect Toolkit.
7. Revisar el API REST, el flujo de integración y la lógica de procesamiento.
8. Desplegar la nueva aplicación REST en un Integration Server.
9. Probar ambas implementaciones, SOAP y REST.
10. Comparar las respuestas y validar que la nueva implementación REST preserve el comportamiento original del negocio.

---

## Technologies and Tools | Tecnologías y Herramientas

**English**

- **IBM Bob:** AI-assisted development environment.
- **IBM App Connect Enterprise:** Enterprise integration platform.
- **SOAP Web Services:** Original service implementation.
- **REST API:** Modernized service interface.
- **IBM App Connect Toolkit:** Project review, compilation, and deployment.
- **Integration Server:** Runtime environment.
- **Postman:** API testing and response validation.

**Español**

- **IBM Bob:** Entorno de desarrollo asistido por inteligencia artificial.
- **IBM App Connect Enterprise:** Plataforma de integración empresarial.
- **Servicios Web SOAP:** Implementación original del servicio.
- **API REST:** Interfaz modernizada del servicio.
- **IBM App Connect Toolkit:** Revisión, compilación y despliegue del proyecto.
- **Integration Server:** Entorno de ejecución.
- **Postman:** Pruebas del API y validación de respuestas.

---

---

**IBM Bob + IBM App Connect Enterprise | AI-Assisted Integration Modernization | Modernización de Integraciones Asistida por IA**
