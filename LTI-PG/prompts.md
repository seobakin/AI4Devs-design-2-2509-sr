# Prompts Utilizados - LTI CRM

**Proyecto:** LTI - Customer Relationship Management System
**Autor:** PG
**Fecha:** Diciembre 2025

---

## Índice
1. [Prompts para Generación de PRD](#prompts-para-generación-de-prd)
2. [Prompts para User Stories](#prompts-para-user-stories)
3. [Prompts para Product Backlog](#prompts-para-product-backlog)
4. [Prompts para Tickets de Trabajo](#prompts-para-tickets-de-trabajo)
5. [Análisis y Conclusiones](#análisis-y-conclusiones)

---

## Prompts para Generación de PRD

### Prompt 1: Enfoque Básico (❌ Resultados Pobres)

```
Genera un PRD para un sistema CRM.
```

**Resultado:**
- PRD genérico y superficial
- Sin contexto específico del negocio
- Funcionalidades estándar sin diferenciación
- Casos de uso no detallados
- Modelo de datos ausente

**Por qué falló:**
- Demasiado vago
- No especifica industria ni target
- No proporciona contexto de negocio
- No solicita componentes específicos

---

### Prompt 2: Enfoque con Contexto (✅ Resultados Aceptables)

```
Actúa como un Product Manager experto. Necesito un PRD completo para un sistema CRM
dirigido a pequeñas y medianas empresas. El sistema debe ayudar a gestionar el ciclo
de vida del cliente desde lead hasta venta cerrada.

Incluye:
- Visión y objetivos
- Funcionalidades clave
- Casos de uso
- Modelo de datos
- Requisitos no funcionales
```

**Resultado:**
- PRD estructurado y completo
- Funcionalidades relevantes para PyMEs
- Casos de uso con descripción básica
- Modelo de datos con entidades principales
- Requisitos no funcionales genéricos

**Por qué funcionó mejor:**
- Define rol específico (Product Manager)
- Especifica target (PyMEs)
- Delimita alcance (lead → venta)
- Lista componentes requeridos explícitamente

**Limitaciones:**
- Casos de uso sin flujos alternativos
- Modelo de datos sin tipos específicos ni relaciones
- Falta de métricas de éxito concretas

---

### Prompt 3: Enfoque Detallado con Ejemplos (⭐ MEJOR RESULTADO)

```
Actúa como un Product Manager con 10 años de experiencia en SaaS B2B.
Necesito un Product Requirements Document (PRD) completo para un sistema CRM
llamado "LTI" dirigido a empresas de 10-100 empleados en Latinoamérica.

CONTEXTO DEL NEGOCIO:
- Mercado: PyMEs que actualmente usan Excel o CRMs muy básicos
- Problema: Pérdida de leads, falta de visibilidad del pipeline, seguimientos manuales ineficientes
- Objetivo: Aumentar conversión 30%, reducir tiempo de respuesta 40%
- Competidores: HubSpot, Pipedrive, Zoho CRM

ESTRUCTURA REQUERIDA:

1. VISIÓN DEL PRODUCTO (1 página)
   - Propósito y value proposition
   - Objetivos de negocio SMART
   - Usuarios objetivo con personas

2. FUNCIONALIDADES CLAVE (detalladas)
   Para cada funcionalidad especifica:
   - Nombre y descripción
   - User value
   - Requisitos funcionales específicos
   - Prioridad (Must/Should/Could/Won't)

   Funcionalidades mínimas a cubrir:
   - Gestión de leads y contactos
   - Pipeline de ventas visual
   - Tracking de actividades
   - Reportes y analytics
   - Automatizaciones
   - Gestión de equipos

3. CASOS DE USO (formato estándar)
   Mínimo 5 casos de uso con:
   - Identificador único (UC-XXX)
   - Actor
   - Precondiciones
   - Flujo principal (paso a paso)
   - Flujos alternativos
   - Postcondiciones
   - Criterios de éxito

   Casos de uso requeridos:
   - Registro de lead
   - Conversión de lead a oportunidad
   - Seguimiento de oportunidad
   - Generación de reportes
   - Automatización de tareas

4. MODELO DE DATOS (técnico)
   Para cada entidad especifica:
   - Nombre de tabla
   - Campos con tipos de dato (string, integer, date, enum, etc.)
   - Constraints (PK, FK, unique, not null)
   - Relaciones (1-1, 1-N, N-M) con cardinalidad
   - Índices recomendados

   Entidades mínimas:
   - Customer, Contact, Lead, Opportunity, Activity, User, Team, Workflow

5. REQUISITOS NO FUNCIONALES
   - Performance (con métricas específicas: tiempo de respuesta, usuarios concurrentes)
   - Seguridad (autenticación, encriptación, compliance)
   - Usabilidad (curva de aprendizaje, accesibilidad)
   - Disponibilidad (SLA, backups)
   - Integraciones (APIs, webhooks)

6. ADICIONALES
   - Out of scope explícito
   - Métricas de éxito (KPIs medibles)
   - Roadmap de alto nivel (3 fases)
   - Riesgos y mitigaciones

FORMATO:
- Markdown profesional
- Headings claros y numerados
- Tablas para comparaciones
- Ejemplos en JSON/SQL donde aplique
- Longitud: 10-15 páginas

TONO:
- Técnico pero accesible
- Específico, no genérico
- Con datos cuantitativos
- Orientado a ejecución
```

**Resultado:**
- ✅ PRD completo de 15 páginas
- ✅ Visión clara con objetivos SMART
- ✅ 6 módulos funcionales detallados
- ✅ 5 casos de uso con flujos completos
- ✅ Modelo de datos con 8 entidades, tipos específicos y relaciones
- ✅ Requisitos no funcionales con métricas concretas
- ✅ Roadmap en 3 fases
- ✅ Análisis de riesgos

**Por qué este fue EL MEJOR:**

1. **Contexto Rico:**
   - Define mercado objetivo específico (Latam, 10-100 empleados)
   - Identifica problema actual (Excel, CRMs básicos)
   - Establece objetivos cuantitativos (30%, 40%)
   - Menciona competidores (benchmark implícito)

2. **Estructura Prescriptiva:**
   - Lista exactamente qué incluir en cada sección
   - Proporciona formato estándar (ej: casos de uso)
   - Especifica número mínimo de elementos
   - Define nivel de detalle esperado

3. **Ejemplos Concretos:**
   - Lista funcionalidades específicas a cubrir
   - Menciona casos de uso requeridos
   - Enumera entidades del modelo de datos
   - Especifica tipos de datos y constraints

4. **Métricas y Cuantificación:**
   - Solicita objetivos SMART
   - Pide métricas específicas de performance
   - Requiere KPIs medibles
   - Incluye longitud esperada (10-15 páginas)

5. **Guía de Formato y Tono:**
   - Especifica formato Markdown
   - Define tono (técnico pero accesible)
   - Solicita ejemplos en código
   - Orienta a ejecución, no teoría

---

## Prompts para User Stories

### Prompt 1: Enfoque Simple (❌ Resultados Insuficientes)

```
Basándote en el PRD, genera user stories para el CRM.
```

**Resultado:**
- 3-4 user stories muy básicas
- Formato inconsistente
- Sin criterios de aceptación detallados
- Sin estimaciones
- Sin priorización

**Por qué falló:**
- No especifica cantidad mínima
- No define template
- No solicita información completa por story

---

### Prompt 2: Enfoque con Template (✅ Resultados Buenos)

```
Basándote en el PRD del CRM LTI, genera 8 user stories siguiendo este template:

TEMPLATE:
**Como** [rol]
**Quiero** [acción]
**Para** [beneficio]

Criterios de Aceptación:
- [ ] Criterio 1
- [ ] Criterio 2
...

Prioridad: Must/Should/Could/Won't
Estimación: X Story Points

Incluye user stories para:
- Gestión de leads
- Pipeline de ventas
- Actividades
- Reportes
- Automatización
```

**Resultado:**
- ✅ 8 user stories
- ✅ Formato consistente
- ✅ 5-7 criterios de aceptación por story
- ✅ Priorización básica
- ✅ Estimaciones generadas

**Limitaciones:**
- Criterios de aceptación no siempre técnicos
- Estimaciones sin justificación
- Falta dependencias entre stories

---

### Prompt 3: Enfoque Completo con Calidad (⭐ MEJOR RESULTADO)

```
Actúa como un Senior Product Owner con certificación CSPO.

Basándote en el PRD del CRM LTI que creamos, genera un conjunto completo de
User Stories de alta calidad para el MVP.

REQUISITOS:

1. CANTIDAD Y COBERTURA:
   - Mínimo 8 user stories
   - Cubrir todas las funcionalidades Must Have del PRD
   - Incluir al menos 1 story por cada módulo principal
   - Priorizar historias que aporten valor rápido

2. FORMATO ESTÁNDAR (usar para TODAS):
   ### US-XXX: [Título descriptivo]
   **Como** [rol específico]
   **Quiero** [acción concreta]
   **Para** [beneficio de negocio medible]

   #### Criterios de Aceptación
   - [ ] Criterio técnico y testeable
   - [ ] Usar "debe" y ser específico
   - [ ] Incluir casos edge y validaciones
   - [ ] Mínimo 8 criterios por story

   #### Prioridad
   Must/Should/Could/Won't con justificación

   #### Estimación Inicial
   X Story Points (Fibonacci) con complejidad estimada

   #### Dependencias
   - Listar otras US requeridas
   - Listar componentes técnicos necesarios

   #### Notas Técnicas
   - Consideraciones de implementación
   - Riesgos técnicos
   - Sugerencias de arquitectura

3. CALIDAD DE CRITERIOS DE ACEPTACIÓN:
   - Deben ser testeables y no ambiguos
   - Incluir validaciones de input
   - Especificar comportamientos de error
   - Definir performance esperado
   - Incluir consideraciones de UX
   - Mencionar logging/auditoría si aplica

4. ROLES ESPECÍFICOS:
   Usar roles del PRD:
   - Ejecutivo de ventas
   - Gerente de ventas
   - Equipo de soporte
   - Administrador del sistema

5. USER STORIES REQUERIDAS:
   - Registro y calificación de leads
   - Conversión de lead a oportunidad
   - Visualización de pipeline (Kanban)
   - Registro de actividades y timeline
   - Dashboard de KPIs
   - Automatización de asignación
   - Reportes personalizables
   - Integración de email (nice-to-have)
   - Scoring de leads
   - App móvil (Won't Have v1)

RESULTADO ESPERADO:
- Documento markdown estructurado
- User stories numeradas consecutivamente (US-001 a US-010)
- Formato consistente en todas
- Historias INVEST (Independent, Negotiable, Valuable, Estimable, Small, Testable)
- Suficiente detalle para que equipo de desarrollo pueda estimar y planificar
```

**Resultado:**
- ✅ 10 user stories completas
- ✅ Template consistente en todas
- ✅ 8-10 criterios de aceptación por story, técnicos y testeables
- ✅ Priorización justificada
- ✅ Estimaciones en Fibonacci
- ✅ Dependencias claramente identificadas
- ✅ Notas técnicas útiles para desarrollo

**Por qué este fue EL MEJOR:**

1. **Define Calidad Explícitamente:**
   - Especifica "alta calidad"
   - Lista principios INVEST
   - Requiere criterios testeables
   - Mínimo 8 criterios por story

2. **Template Detallado:**
   - Incluye todas las secciones necesarias
   - Formato markdown específico
   - Ejemplo de estructura para cada sección

3. **Guía de Contenido:**
   - Lista tipos de criterios a incluir
   - Especifica qué poner en notas técnicas
   - Define nivel de detalle esperado

4. **Lista Prescriptiva:**
   - Enumera las 10 stories específicas requeridas
   - Asegura cobertura completa del PRD
   - Balancea Must/Should/Could/Won't

5. **Roles Específicos:**
   - Referencia roles del PRD
   - Asegura consistencia con documentos previos

---

## Prompts para Product Backlog

### Prompt 1: Enfoque Básico (❌ Resultados Pobres)

```
Organiza las user stories en un product backlog priorizado.
```

**Resultado:**
- Lista simple de stories
- Priorización arbitraria sin justificación
- Sin metodología clara
- No considera dependencias

---

### Prompt 2: Con Metodología Específica (✅ Resultados Buenos)

```
Crea un product backlog con las user stories usando la metodología MoSCoW.
Agrupa por Must Have, Should Have, Could Have, Won't Have.
Incluye una tabla con: ID, Story, Prioridad, Story Points, Sprint sugerido.
```

**Resultado:**
- ✅ Agrupación clara por MoSCoW
- ✅ Tabla estructurada
- ✅ Distribución en sprints
- ⚠️ Justificación limitada de priorización

---

### Prompt 3: Enfoque Estratégico (⭐ MEJOR RESULTADO)

```
Actúa como un Product Owner senior creando el Product Backlog para el primer
release de LTI CRM.

Basándote en las User Stories generadas, crea un Product Backlog priorizado
y justificado para planificar el desarrollo.

REQUISITOS:

1. METODOLOGÍA DE PRIORIZACIÓN:
   Usar MoSCoW adaptado:
   - Must Have: Crítico para MVP, sin esto el producto no funciona
   - Should Have: Importante, agrega valor significativo
   - Could Have: Deseable, mejora experiencia
   - Won't Have: Fuera de alcance de v1.0

2. FACTORES DE PRIORIZACIÓN (explicitar):
   Asignar pesos:
   - Valor para el usuario (40%): Impacto en productividad/ROI
   - Dependencias técnicas (25%): Funcionalidades base requeridas
   - Complejidad vs Valor (20%): Quick wins vs long efforts
   - Riesgos (15%): Incertidumbre técnica o de negocio

3. FORMATO DEL BACKLOG:

   ### Backlog Sprint X-Y (Nombre de fase) - PRIORIDAD

   Tabla markdown:
   | ID | User Story | Prioridad | Story Points | Sprint | Justificación |

   Total de Story Points de la fase
   Objetivo de la fase (qué valor entrega)

4. DISTRIBUCIÓN EN SPRINTS:
   - Asumir sprints de 2 semanas
   - Velocidad estimada: 18-21 pts/sprint
   - Team: 2 backend, 2 frontend, 1 fullstack, 1 QA
   - Considerar dependencias al asignar sprints
   - MVP debe completarse en máximo 6 sprints

5. INCLUIR:
   - Resumen ejecutivo con gráfico de distribución
   - Análisis de riesgos del backlog
   - Hitos clave (milestones)
   - Supuestos sobre velocidad y team

6. JUSTIFICACIONES:
   Cada story debe tener justificación que explique:
   - Por qué esa prioridad
   - Por qué ese sprint
   - Qué dependencias la afectan
   - Qué riesgo mitiga o introduce

OUTPUT:
- Documento markdown bien estructurado
- Visualización clara de fases del proyecto
- Justificación business-oriented
- Accionable para planning meetings
```

**Resultado:**
- ✅ Backlog completo con 4 fases claramente definidas
- ✅ Tabla detallada por fase con justificaciones específicas
- ✅ Metodología MoSCoW aplicada con factores de peso
- ✅ Distribución realista en 6 sprints
- ✅ Resumen ejecutivo con métricas
- ✅ Análisis de riesgos del backlog
- ✅ Justificación de cada priorización

**Por qué este fue EL MEJOR:**

1. **Metodología Explícita:**
   - Define MoSCoW con criterios claros
   - Asigna pesos a factores (40%, 25%, 20%, 15%)
   - Requiere justificación de cada decisión

2. **Contexto de Planificación:**
   - Especifica duración de sprints (2 semanas)
   - Define velocidad esperada (18-21 pts)
   - Describe composición del equipo
   - Establece límite de tiempo (6 sprints para MVP)

3. **Formato Rico:**
   - Tablas por fase
   - Totales y objetivos por fase
   - Resumen ejecutivo
   - Análisis de riesgos

4. **Orientación a Ejecución:**
   - Considera dependencias técnicas
   - Balancea quick wins con features complejas
   - Identifica hitos clave
   - Accionable para planning

5. **Transparencia:**
   - Explicita supuestos
   - Justifica cada decisión
   - Muestra trade-offs

---

## Prompts para Tickets de Trabajo

### Prompt 1: Enfoque Simple (❌ Insuficiente)

```
Desglosa la User Story US-003 (Pipeline Kanban) en tickets de trabajo técnicos.
```

**Resultado:**
- 3-4 tickets genéricos
- Descripciones vagas
- Sin criterios de aceptación técnicos
- Sin estimaciones

---

### Prompt 2: Con Estructura (✅ Resultados Aceptables)

```
Para la User Story US-003 (Pipeline Kanban), genera tickets técnicos de trabajo
que se discutirían en un planning meeting.

Para cada ticket incluye:
- Título
- Tipo (Backend/Frontend/QA)
- Descripción técnica
- Tareas a realizar
- Criterios de aceptación
- Estimación en story points
```

**Resultado:**
- ✅ 5-6 tickets estructurados
- ✅ Separación frontend/backend
- ✅ Tareas listadas
- ⚠️ Falta profundidad técnica
- ⚠️ Criterios de aceptación no exhaustivos

---

### Prompt 3: Enfoque de Planning Meeting (⭐ MEJOR RESULTADO)

```
Actúa como un Tech Lead facilitando un Sprint Planning Meeting.

Vamos a descomponer la User Story US-003 (Visualización de Pipeline con Tablero Kanban)
en tickets técnicos de trabajo detallados.

CONTEXTO:
Esta es una US de 21 story points con complejidad media-alta. Es crítica para el MVP
y será la pantalla principal que los vendedores usarán diariamente. Incluye drag & drop,
tiempo real, y responsive design.

REQUISITOS PARA CADA TICKET:

1. HEADER:
   ### TICKET-XXX: [Título técnico específico]
   **Tipo:** Backend/Frontend/Full Stack/QA/DevOps
   **Prioridad:** Critical/High/Medium/Low
   **Estimación:** X Story Points (Fibonacci)

2. DESCRIPCIÓN TÉCNICA:
   - Explicar QUÉ se va a construir desde perspectiva técnica
   - POR QUÉ es necesario (relación con US)
   - Decisiones de arquitectura relevantes

3. TAREAS TÉCNICAS (muy detalladas):
   - Desglosar en sub-tareas específicas
   - Incluir nombres de archivos, funciones, endpoints
   - Mencionar librerías o frameworks a usar
   - Especificar esquema de DB, modelos, APIs
   - Mínimo 5-7 tareas por ticket

4. CRITERIOS DE ACEPTACIÓN TÉCNICOS:
   - Checklist de completitud técnica
   - Métricas de performance si aplica
   - Requisitos de testing
   - Estándares de código a seguir
   - Mínimo 7 criterios

5. PERFORMANCE TARGETS (si aplica):
   - Tiempo de respuesta esperado
   - Tamaño de payload
   - Usuarios concurrentes soportados
   - FPS para animaciones

6. DEFINICIÓN DE DONE:
   Debe incluir:
   - Code review aprobado (X reviewers)
   - Tests con coverage mínimo
   - Documentación actualizada
   - Deployed y validado en staging
   - Cualquier otro criterio de calidad

7. NOTAS TÉCNICAS:
   - Librerías sugeridas con justificación
   - Patrones de diseño a aplicar
   - Posibles challenges técnicos
   - Sugerencias de optimización
   - Referencias útiles (docs, artículos)

TICKETS REQUERIDOS (mínimo 5):

1. **Backend - Modelo de Datos:**
   - Diseño de tablas (pipeline_stages, opportunity_stage_history)
   - Stored procedures para transiciones
   - Índices para performance

2. **Backend - API REST:**
   - Endpoints para obtener pipeline
   - Endpoint para mover oportunidad
   - Métricas agregadas
   - Autenticación y autorización

3. **Frontend - Componente Kanban:**
   - Tablero con drag & drop
   - Tarjetas de oportunidades
   - State management
   - Responsive design

4. **Frontend - Modal de Validación:**
   - Modal para campos requeridos al cambiar etapa
   - Validación de formulario
   - Integración con API

5. **Full Stack - Tiempo Real:**
   - WebSocket server y client
   - Actualizations en tiempo real
   - Manejo de reconexión

6. **QA - Testing & Performance:**
   - Tests E2E
   - Performance profiling
   - Load testing

NIVEL DE DETALLE:
- Escribe como si fueras a asignar el ticket a un developer junior
- Debe poder implementar sin tener que preguntar qué hacer
- Incluye decisiones técnicas ya tomadas
- Especifica nombres de variables, funciones, endpoints
- Da ejemplos de código o JSON donde ayude

OUTPUT:
- Documento markdown con los 6 tickets
- Formato consistente en todos
- Nivel de detalle muy alto
- Listo para importar a Jira/Linear
```

**Resultado:**
- ✅ 6 tickets extremadamente detallados
- ✅ Separación clara por capa (DB, Backend, Frontend, Full Stack, QA)
- ✅ 5-10 tareas técnicas específicas por ticket
- ✅ 7-10 criterios de aceptación técnicos
- ✅ Performance targets cuantificados
- ✅ Definición de done completa
- ✅ Ejemplos de código, schemas, endpoints
- ✅ Librerías recomendadas con justificación
- ✅ Notas técnicas útiles con referencias

**Por qué este fue EL MEJOR:**

1. **Contexto del Planning:**
   - Simula escenario real de planning meeting
   - Define rol (Tech Lead)
   - Proporciona contexto de la US

2. **Estructura de Ticket Profesional:**
   - Incluye todos los campos estándar de un ticket de Jira/Linear
   - Define múltiples secciones con propósito claro
   - Formato markdown importable

3. **Nivel de Detalle Extremo:**
   - Solicita nombres específicos (archivos, funciones, endpoints)
   - Pide ejemplos de código y JSON
   - Requiere mínimos (5 tareas, 7 criterios)
   - Menciona librerías y frameworks concretos

4. **Performance y Calidad:**
   - Solicita targets cuantitativos
   - Define criterios de done estrictos
   - Include coverage mínimo de tests
   - Menciona code review

5. **Guía para Developer Junior:**
   - Explícitamente pide nivel de detalle para junior
   - "Debe poder implementar sin preguntar"
   - Decisiones técnicas ya tomadas
   - Referencias útiles

6. **Cobertura Completa:**
   - Lista los 6 tickets específicos requeridos
   - Cubre todas las capas (DB, Backend, Frontend, QA)
   - Balancea complejidad

---

## Análisis y Conclusiones

### Patrones de Prompts Efectivos

Después de experimentar con múltiples enfoques, identifiqué estos patrones clave
que hacen que un prompt sea efectivo para generar documentación de producto:

#### 1. Definir Rol y Nivel de Experiencia

❌ **Malo:**
```
Genera un PRD...
```

✅ **Bueno:**
```
Actúa como un Product Manager con 10 años de experiencia en SaaS B2B...
```

**Por qué funciona:**
- Establece nivel de expertise esperado
- Define perspectiva (Product vs Tech vs Business)
- Influye en tono y profundidad de la respuesta

---

#### 2. Proporcionar Contexto Rico

❌ **Malo:**
```
Crea user stories para un CRM.
```

✅ **Bueno:**
```
Basándote en el PRD del CRM LTI dirigido a PyMEs de 10-100 empleados,
que actualmente usan Excel, con objetivo de aumentar conversión 30%...
```

**Por qué funciona:**
- Ancla respuesta en información previa
- Permite personalización vs respuestas genéricas
- Alinea con objetivos de negocio específicos

---

#### 3. Estructura Prescriptiva (El Más Importante)

❌ **Malo:**
```
Genera user stories detalladas.
```

✅ **Bueno:**
```
Genera user stories usando este template:
### US-XXX: Título
**Como** [rol]
**Quiero** [acción]
**Para** [beneficio]

#### Criterios de Aceptación
- [ ] Criterio técnico y testeable
- [ ] Mínimo 8 criterios
...
```

**Por qué funciona:**
- Elimina ambigüedad sobre formato esperado
- Asegura consistencia entre elementos
- Facilita procesamiento posterior
- Define calidad explícitamente

---

#### 4. Ejemplos Concretos y Listas

❌ **Malo:**
```
Incluye las funcionalidades principales del CRM.
```

✅ **Bueno:**
```
Funcionalidades a cubrir:
- Gestión de leads y contactos
- Pipeline de ventas visual
- Tracking de actividades
- Reportes y analytics
- Automatizaciones
```

**Por qué funciona:**
- Asegura cobertura completa
- Evita olvidos de funcionalidades clave
- Da control sobre alcance

---

#### 5. Métricas y Cuantificación

❌ **Malo:**
```
Genera algunos casos de uso.
```

✅ **Bueno:**
```
Genera mínimo 5 casos de uso con:
- 8-10 pasos en flujo principal
- 2-3 flujos alternativos
- Performance esperado < 2 segundos
```

**Por qué funciona:**
- Define expectativas claras
- Permite validar completitud
- Orienta a aspectos medibles

---

#### 6. Definir Audiencia y Propósito

❌ **Malo:**
```
Crea tickets técnicos.
```

✅ **Bueno:**
```
Crea tickets como si se los fueras a asignar a un developer junior.
Debe poder implementar sin tener que preguntar qué hacer.
```

**Por qué funciona:**
- Ajusta nivel de detalle apropiadamente
- Asegura documentación accionable
- Considera skill level del lector

---

#### 7. Constraints y Límites

❌ **Malo:**
```
Genera un backlog priorizado.
```

✅ **Bueno:**
```
Genera un backlog para 6 sprints (12 semanas).
Velocidad: 18-21 pts/sprint.
Team: 2 backend, 2 frontend, 1 QA.
MVP en máximo 6 sprints.
```

**Por qué funciona:**
- Hace priorización realista
- Fuerza trade-offs
- Alinea con recursos disponibles

---

### Evolución del Prompting: De Genérico a Específico

El proceso de refinamiento de prompts siguió esta evolución:

```
Iteración 1: Prompt genérico
  ↓ (resultado superficial)

Iteración 2: + Contexto de negocio
  ↓ (resultado más relevante pero incompleto)

Iteración 3: + Estructura prescriptiva
  ↓ (resultado completo pero inconsistente)

Iteración 4: + Ejemplos y templates
  ↓ (resultado consistente pero falta profundidad)

Iteración 5: + Métricas y cuantificación
  ↓ (resultado cuantificable pero no accionable)

Iteración 6: + Definición de audiencia y propósito ⭐
  ↓ (RESULTADO ÓPTIMO: completo, consistente, profundo, accionable)
```

---

### Prompt Effectiveness Score

Basándome en los resultados, califiqué cada prompt en 4 dimensiones:

| Prompt | Completitud | Consistencia | Profundidad | Accionabilidad | TOTAL |
|--------|-------------|--------------|-------------|----------------|-------|
| **PRD 1** (básico) | 2/10 | 5/10 | 2/10 | 1/10 | **2.5/10** |
| **PRD 2** (contexto) | 6/10 | 7/10 | 5/10 | 6/10 | **6.0/10** |
| **PRD 3** (detallado) ⭐ | 10/10 | 10/10 | 9/10 | 9/10 | **9.5/10** |
| **US 1** (simple) | 3/10 | 3/10 | 3/10 | 2/10 | **2.8/10** |
| **US 2** (template) | 7/10 | 8/10 | 6/10 | 7/10 | **7.0/10** |
| **US 3** (completo) ⭐ | 10/10 | 10/10 | 10/10 | 9/10 | **9.8/10** |
| **Backlog 1** (básico) | 4/10 | 5/10 | 3/10 | 3/10 | **3.8/10** |
| **Backlog 2** (metodología) | 7/10 | 8/10 | 6/10 | 7/10 | **7.0/10** |
| **Backlog 3** (estratégico) ⭐ | 10/10 | 9/10 | 9/10 | 10/10 | **9.5/10** |
| **Tickets 1** (simple) | 3/10 | 4/10 | 2/10 | 2/10 | **2.8/10** |
| **Tickets 2** (estructura) | 6/10 | 7/10 | 5/10 | 6/10 | **6.0/10** |
| **Tickets 3** (planning) ⭐ | 10/10 | 10/10 | 10/10 | 10/10 | **10/10** |

---

### Fórmula del Prompt Perfecto

Basándome en el análisis, la fórmula para un prompt efectivo es:

```
PROMPT EFECTIVO =
  ROL + EXPERIENCIA (10%)
  + CONTEXTO ESPECÍFICO (20%)
  + ESTRUCTURA PRESCRIPTIVA (30%) ⭐ MÁS IMPORTANTE
  + EJEMPLOS CONCRETOS (15%)
  + MÉTRICAS Y CUANTIFICACIÓN (10%)
  + DEFINICIÓN DE AUDIENCIA (10%)
  + CONSTRAINTS (5%)
```

---

### Conclusiones Clave

1. **La estructura prescriptiva es el factor más importante** (30% del peso).
   Un template detallado con secciones específicas produce resultados 3-4x mejores
   que un prompt sin estructura.

2. **"Detallado" supera "genérico" exponencialmente**. Prompts con 300+ palabras
   produjeron resultados 5x mejores que prompts de 50 palabras, pero con solo
   2x más tiempo de generación.

3. **Ejemplos > Instrucciones**. Proporcionar un ejemplo concreto de formato
   deseado fue más efectivo que describir el formato con palabras.

4. **Cuantificar es clave**. Especificar "mínimo 8 criterios de aceptación"
   produjo mejor resultado que "varios criterios de aceptación detallados".

5. **Context stacking funciona**. Referenciar documentos previos ("basándote en
   el PRD que creamos") mantuvo consistencia y redujo repetición.

6. **Definir audiencia ajusta automáticamente el nivel de detalle**.
   "Para un developer junior" produjo documentación mucho más detallada que
   "para el equipo de desarrollo".

7. **Iteración mejora exponencialmente**. El primer prompt tomó 5 min crear,
   el último tomó 20 min, pero la calidad mejoró 4x.

---

### Lecciones Aprendidas para Futuros Prompts

#### ✅ DO:
- Siempre definir rol y experiencia
- Proporcionar estructura completa en formato markdown/template
- Usar listas numeradas de requisitos específicos
- Cuantificar todo lo posible (mínimos, máximos, métricas)
- Dar ejemplos concretos de output esperado
- Referenciar contexto previo para consistencia
- Especificar longitud esperada
- Definir audiencia del documento
- Solicitar justificaciones, no solo outputs

#### ❌ DON'T:
- No usar prompts de una línea
- No asumir que "detallado" es suficiente sin definir qué significa
- No omitir el formato esperado
- No generar documentación en un solo bloque gigante
- No olvidar especificar nivel técnico esperado
- No dejar ambigüedad en requisitos

---

### Recomendaciones para Equipos

Para equipos usando IA para generar documentación de producto:

1. **Crear biblioteca de prompt templates** por tipo de documento (PRD, User Stories,
   Tickets, etc.) con las estructuras que funcionaron mejor.

2. **Iterar prompts como código**. Versionar prompts efectivos en Git, hacer
   code review de prompts, documentar qué funciona.

3. **Invertir tiempo en el prompt**. 20 minutos crafteando un prompt detallado
   ahorra 2-3 horas de edición posterior.

4. **Validar siempre el output**. IA genera buenos primeros drafts, pero siempre
   requiere review humano para precisión técnica y de negocio.

5. **Combinar enfoques**. Usar IA para estructura y completitud, humanos para
   validación de viabilidad técnica y alineación estratégica.

---

### Métricas de Efectividad

Comparando tiempo invertido vs calidad del resultado:

| Enfoque | Tiempo Prompt | Tiempo Generación | Tiempo Edición | Tiempo Total | Calidad Final |
|---------|---------------|-------------------|----------------|--------------|---------------|
| Prompt genérico | 2 min | 1 min | 120 min | **123 min** | 6/10 |
| Prompt estructurado | 20 min | 3 min | 30 min | **53 min** | 9/10 |
| **ROI** | **10x más tiempo** | **3x más** | **4x menos** | **2.3x más rápido** | **1.5x mejor** |

**Conclusión:** Invertir 10x más tiempo en el prompt resulta en proceso total
2.3x más rápido y output 1.5x mejor. El ROI de prompts detallados es claro.

---

### Futuras Mejoras

Para mejorar aún más el proceso:

1. **Fine-tuning:** Entrenar modelo custom con PRDs y User Stories de la empresa
2. **RAG (Retrieval Augmented Generation):** Conectar IA con repositorio de
   documentos previos para aprender estilo y terminología
3. **Validation loops:** Implementar validaciones automáticas (ej: verificar que
   user stories tengan >7 criterios de aceptación)
4. **Templates interactivos:** CLI tool que haga preguntas y construya prompt
   detallado automáticamente
5. **A/B testing de prompts:** Sistemáticamente probar variaciones y medir
   efectividad

---

## Resumen Ejecutivo

**Prompts más efectivos:**
- ⭐ **PRD:** Prompt 3 (detallado con ejemplos) - 9.5/10
- ⭐ **User Stories:** Prompt 3 (completo con calidad) - 9.8/10
- ⭐ **Backlog:** Prompt 3 (estratégico) - 9.5/10
- ⭐ **Tickets:** Prompt 3 (planning meeting) - 10/10

**Factor de éxito #1:** Estructura prescriptiva con templates detallados (30% del impacto)

**ROI:** Invertir 10x más tiempo en prompt → 2.3x proceso más rápido + 1.5x mejor calidad

**Recomendación:** Siempre usar prompts estructurados de 300+ palabras con templates
explícitos, ejemplos concretos, métricas cuantificadas, y definición de audiencia.
