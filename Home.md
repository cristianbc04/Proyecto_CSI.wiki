# 🧾 Plan de Proyecto — Proyecto_CSI
API para operadores de mutación y análisis de tráfico

---

## 👥 Integrantes del Proyecto

| Rol / Cargo | Nombre |
|-------------|--------|
| Desarrollador Principal | Cristian Berrocal Carrera |
| Testing y Validación | Cristian Berrocal Carrera |
| Diseño de Arquitectura | Cristian Berrocal Carrera |

> Proyecto desarrollado de forma individual. Todas las fases de desarrollo, testing, documentación y validación son realizadas por el mismo integrante.

---

## ⚙️ Metodología de Desarrollo

**Metodología empleada: Incremental / Ágil**

El proyecto se desarrolla de forma incremental, incorporando operadores y funcionalidades de manera progresiva.  
Cada módulo se implementa de forma independiente, se prueba de manera aislada y posteriormente se integra en la API global.

Se prioriza:
- Modularidad
- Claridad del código
- Facilidad de despliegue
- Enfoque didáctico y educativo

---

## 🗂️ Gestión y Control del Proyecto

| Elemento | Herramienta / Plataforma |
|--------|---------------------------|
| Control de versiones | GitHub |
| Seguimiento del desarrollo | Commits |
| Comunicación | Documentación interna |
| Entorno de desarrollo (IDE) | Visual Studio Code |
| Entorno de ejecución | Python Virtual Environment |
| Sistema operativo | Windows / WSL / Linux |

---

## 🎨 Herramientas y Tecnologías Utilizadas

| Área | Tecnología |
|-----|------------|
| Lenguaje | Python 3.11 |
| Framework backend | FastAPI |
| Análisis de tráfico | Scapy |
| Servidor ASGI | Uvicorn |
| Interfaz web | HTML + CSS |
| Control de dependencias | pip + venv |
| Documentación API | Swagger (OpenAPI) |

---

## ✅ Criterios de Finalización de un Issue

Una tarea o issue se considera finalizada únicamente cuando se cumplen **todas** las siguientes condiciones:

- La funcionalidad ha sido desarrollada en **Python**, siguiendo la arquitectura establecida del proyecto.
- El operador o endpoint ha sido probado de forma exhaustiva por el desarrollador responsable.
- Se ha verificado el correcto funcionamiento tanto desde la **interfaz HTML** como desde la **API**.
- El código ha sido subido a **GitHub**, acompañado de un commit con un mensaje descriptivo que indique claramente la funcionalidad implementada o modificada.
- La funcionalidad está correctamente integrada en la aplicación global sin romper otros operadores.
- Se ha comprobado que el sistema arranca correctamente y que la documentación Swagger refleja los cambios.

---

## 📆 Hitos del Proyecto

| Hito | Descripción | Fecha |
|-----|------------|-------|
| Hito 0 | Entrega del Plan de Proyecto y definición de la arquitectura base | Por definir |
| Hito 1 | Implementación de operadores principales (DoS, DDoS, Port Scan) | Por definir |
| Hito 2 | Integración de interfaz HTML y validación de endpoints | Por definir |
| Hito N | Ampliación con nuevos operadores y mejoras internas | A definir |
| Hito Final | Proyecto completo, documentado y funcional | Por definir |

---

## 🎯 Objetivos del Sistema

### 🔹 Sistema de Análisis y Simulación de Tráfico

#### Operadores (funcionalidades principales)
- Simulación y análisis de tráfico de red mediante archivos PCAP.
- Ejecución controlada de operadores de red con fines educativos.
- Generación de nuevos PCAP a partir de capturas existentes.
- Visualización y validación de resultados desde interfaz web.

#### Gestión y análisis
- Análisis de tráfico capturado.
- Identificación de IPs, puertos y patrones de comunicación.
- Modularidad para añadir nuevos operadores sin afectar al sistema base.

---

## ⚙️ Stack Tecnológico

| Componente | Tecnología |
|-----------|------------|
| Lenguaje | Python 3.11 |
| Framework backend | FastAPI |
| Librería de red | Scapy |
| Servidor ASGI | Uvicorn |
| Interfaz frontend | HTML + CSS |
| Documentación API | Swagger (OpenAPI) |
| Control de versiones | GitHub |
| Entorno de desarrollo | Visual Studio Code |
| Sistema operativo | Windows / WSL / Linux |

---

## 📅 Resumen del Flujo de Trabajo

- **Planificación**: Definición del operador o funcionalidad a implementar.
- **Desarrollo**: Implementación del router y la lógica asociada.
- **Testing**: Pruebas manuales desde interfaz web y API.
- **Integración**: Incorporación del código al proyecto principal.
- **Validación**: Verificación del funcionamiento global.
- **Documentación**: Actualización del README y/o Wiki.

---

## 🧠 Objetivo General del Proyecto

Desarrollar una **API modular y extensible** orientada al **análisis de tráfico de red y la simulación controlada de operadores**, proporcionando un entorno claro y organizado para el aprendizaje de conceptos de ciberseguridad, análisis de paquetes y desarrollo de APIs.

El proyecto prioriza:
- Enfoque educativo y formativo
- Modularidad y escalabilidad
- Claridad del código
- Facilidad de despliegue y uso





