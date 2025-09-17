# Arquitectura del Sistema

## Diseño Refinado del Sistema de Gestión Académica

> **Diagramas completos**: Para ver diagramas técnicos detallados, visita `/arquitectura` en la aplicación web → pestaña "Arquitectura Software"

## Refinamiento Arquitectónico (Semana 3)

La arquitectura inicial fue completamente revisada y refinada por el Arquitecto del equipo. Se identificaron desalineamientos con los objetivos del proyecto y se corrigieron, estableciendo una nueva estructura arquitectónica aprobada por todo el equipo.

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

## Stack Tecnológico de la Arquitectura

### Frontend
- React v18 con arquitectura de componentes
- Tailwind CSS para diseño responsive
- React Router para navegación

### Backend
- Node.js con Azure Functions (serverless)
- API Gateway para gestión de endpoints
- Patrones de diseño definidos por el Arquitecto

### Base de Datos
- Azure Cosmos DB como Single Source of Truth
- Esquema JSON flexible para adaptabilidad

## Patrones de Desarrollo Implementados

- **Single Source of Truth**: Una base de datos única elimina redundancia
- **Microservicios**: Azure Functions para escalabilidad
- **Separación de responsabilidades**: Frontend/Backend claramente definidos

[← Volver al Home](Home)