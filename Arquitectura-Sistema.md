# Arquitectura del Sistema

## Diseño Refinado del Sistema de Gestión Académica

> **Diagramas completos**: Para ver diagramas técnicos detallados e interactivos, visita `/arquitectura` en la aplicación web

## Evolución Arquitectónica del Proyecto

### Refinamiento Inicial (Semana 3)
La arquitectura inicial fue completamente revisada y refinada por el Arquitecto del equipo. Se identificaron desalineamientos con los objetivos del proyecto y se corrigieron, estableciendo una nueva estructura arquitectónica aprobada por todo el equipo.

### Consolidación y Ajustes (Semana 9)
Durante el retorno de la pausa académica, se implementaron mejoras en procesos DevSecOps y se establecieron flujos de trabajo robustos. Los ajustes arquitectónicos finales se alinearon con las herramientas de comunicación (Slack) y calidad (SonarQube) implementadas.

## Flujos del Sistema

### Flujo 1: Creación de Sílabo
Usuario → Interfaz Web → API Gateway → Validación → Azure Cosmos DB → Generación PDF → Almacenamiento

### Flujo 2: Sincronización Automática
Cambio en Docente → Trigger DB → Actualización Sílabos → Regeneración PDFs → Notificación Usuario

### Flujo 3: Exportación Multi-formato
Solicitud Exportación → Procesador → Formato SUNEDU/Calidad → Generación Documento → Descarga

## Módulos del Sistema Validados

- **Módulo de Cursos y Docentes**: Gestión semestral automatizada
- **Módulo de Sílabos**: CRUD con generación PDF automática
- **Módulo de Catálogo de Sílabos**: Auto-sincronización de sumillas
- **Módulo de Esquemas de Evaluación**: Fórmulas y ponderaciones
- **Módulo de Plan de Estudios**: Exportación multi-formato
- **Módulo de Malla Curricular**: Visualización interactiva

## Diagramas Arquitectónicos Disponibles

La aplicación web incluye diagramas interactivos detallados construidos con React Flow:

### Arquitectura Técnica del Sistema
- **Frontend Flow**: Estructura de componentes React, routing, gestión de estado y UI
- **Backend Flow**: APIs REST, Azure Functions, lógica de negocio y servicios
- **DevSecOps Flow**: Pipelines CI/CD, GitHub Actions, SonarQube y seguridad
- **Infraestructura Flow**: Servicios Azure, redes, almacenamiento y escalabilidad

### Arquitectura Organizacional
- **Mapa de Roles**: Organigrama del equipo y responsabilidades
- **Metodología Scrum**: Ceremonias, sprints y flujo de trabajo ágil
- **Full Stack Flow**: Capacidades técnicas del equipo de desarrollo (frontend + backend combinados)

> **Nota**: Los diagramas de Frontend, Backend, DevSecOps e Infraestructura representan componentes reales del sistema. El diagrama Full Stack muestra las competencias del equipo, no un componente arquitectónico.

**Para explorar estos diagramas**: Visita `/arquitectura` en la aplicación web y navega por las diferentes pestañas.

## Stack Tecnológico de la Arquitectura

### Frontend
- React v18 con arquitectura de componentes
- Tailwind CSS para diseño responsive
- React Router para navegación
- React Flow para diagramas interactivos

### Backend
- Node.js con Azure Functions (serverless)
- API Gateway para gestión de endpoints
- Patrones de diseño definidos por el Arquitecto

### Base de Datos
- Azure Cosmos DB como Single Source of Truth
- Esquema JSON flexible para adaptabilidad

### DevSecOps y Calidad
- GitHub para control de versiones
- Slack para comunicación (implementado Semana 9)
- SonarQube para análisis de calidad de código
- Azure DevOps para pipelines CI/CD

## Patrones de Desarrollo Implementados

- **Single Source of Truth**: Una base de datos única elimina redundancia
- **Microservicios**: Azure Functions para escalabilidad
- **Separación de responsabilidades**: Frontend/Backend claramente definidos
- **Aprobaciones obligatorias**: Procesos DevSecOps y QA establecidos (Semana 9)
- **Integración continua**: GitHub-Slack para notificaciones automáticas

---

[← Volver al Home](Home)