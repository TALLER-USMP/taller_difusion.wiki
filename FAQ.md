# Preguntas Frecuentes

## ¿Qué problema resuelve el sistema?

El sistema automatiza la gestión académica eliminando la redundancia, errores humanos y múltiples versiones desactualizadas de documentos. Centraliza toda la información académica en una única base de datos (Single Source of Truth).

Basado en el análisis AS IS completado en las semanas 3-4, identificamos que los procesos manuales actuales generan trabajo duplicado y alto riesgo de inconsistencias.

## ¿En qué fase está el proyecto actualmente?
**Semana 9 de 16** - En plena Fase 5: Desarrollo Activo.

**Fases completadas:**
- ✅ Fase 1: Capacitación y Planificación (Semanas 1-2)
- ✅ Fase 2: Arquitectura y Análisis (Semanas 3-4)
- ✅ Fase 3: Diseño UX/UI y Preparación (Semanas 5-6)
- ✅ Fase 4: Pausa Académica y Retorno (Semanas 7-9)

**En progreso:**
- 🚧 Fase 5: Desarrollo Activo (Semana 10+)

Durante las semanas 7-8 hubo pausa por exámenes académicos. En la Semana 9 se retomaron actividades con implementación exitosa de Slack, procesos DevSecOps y estándares QA.

## ¿Qué documentos se generan automáticamente?

**Todos los documentos académicos** se generarán automáticamente desde la base de datos única:

- Sílabos individuales en formato PDF con información actualizada
- Catálogo de sílabos con sumillas sincronizadas automáticamente
- Esquemas de evaluación con fórmulas y ponderaciones
- Planes de estudio en múltiples formatos (SUNEDU, Calidad, Acreditación)
- Malla curricular visual con prerrequisitos y créditos
- Reportes de seguimiento y estadísticas académicas

## ¿Cómo funciona la "Single Source of Truth"?

Una base de datos única contiene toda la información académica. Cualquier cambio se realiza una sola vez y se propaga automáticamente a todos los documentos.

**Ejemplo**: Si cambia un docente, se actualiza automáticamente en el sílabo, reportes y documentos oficiales.

Este concepto fue validado durante el análisis TO BE y elimina la redundancia identificada en procesos AS IS.

## ¿Qué tecnologías se confirmaron para el desarrollo?

**Stack tecnológico evaluado y confirmado:**

- **Frontend**: React v18 con JavaScript ES6+ y Tailwind CSS
- **Backend**: Node.js con arquitectura serverless en Azure Functions  
- **Base de Datos**: Azure Cosmos DB para escalabilidad
- **Testing**: SonarQube (seleccionado en Semana 6)
- **Diseño**: Figma para prototipos UX/UI
- **Cloud**: Microsoft Azure con costeo completo realizado

## ¿Cómo se organizó el equipo para el desarrollo?

**12+ miembros organizados en 6 áreas especializadas:**

- Líderes Frontend y Backend realizaron Planning Poker (Semana 6)
- Equipos fullstack organizados por especialidad
- Roles claramente definidos desde la Semana 1
- Metodología Scrum implementada exitosamente
- Comunicación fluida entre áreas especializadas

## ¿Cuándo estará listo el sistema?

**Cronograma de 16 semanas** (Agosto - Noviembre 2025):
- **Semanas 10-12**: Desarrollo e implementación de módulos
- **Semanas 13-14**: Testing completo con SonarQube e integración
- **Semanas 15-16**: Entrega final y documentación
- **Nota**: Semanas 7-8 fueron pausa académica por exámenes

## ¿Qué módulos incluye el sistema?

**6 módulos principales validados:**

- **Módulo de Cursos y Docentes**: Gestión automatizada por semestre
- **Módulo de Sílabos**: CRUD completo con generación PDF automática
- **Módulo de Catálogo**: Auto-sincronización de sumillas
- **Módulo de Esquemas de Evaluación**: Fórmulas y ponderaciones
- **Módulo de Plan de Estudios**: Exportación multi-formato
- **Módulo de Malla Curricular**: Visualización interactiva

## ¿Cómo se validaron los procesos?

**Proceso riguroso de validación:**

1. **División del equipo** en grupos AS IS y TO BE (Semana 4)
2. **Análisis paralelo** de procesos actuales vs objetivos
3. **Múltiples iteraciones** de refinamiento (Semana 5)
4. **Aprobación formal** por todo el equipo
5. **Definición de criterios** de aceptación para desarrollo

Este proceso aseguró que los procesos estén completamente validados antes del desarrollo.

[← Volver al Home](Home)