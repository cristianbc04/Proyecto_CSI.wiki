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

## 📁 Estructura del Proyecto
Proyecto_CSI/
├── app/
│ ├── routers/ # Endpoints de cada operador
│ ├── templates/ # Interfaz HTML
│ ├── static/ # Recursos estáticos
│ ├── main.py # Entrada de la API
│ └── init.py
└── README.md



