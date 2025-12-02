# User Stories - LTI CRM
**Proyecto:** LTI - Customer Relationship Management System
**Autor:** PG
**Fecha:** Diciembre 2025
**Versión:** 1.0

---

## Índice
1. [User Stories](#user-stories)
2. [Product Backlog Priorizado](#product-backlog-priorizado)
3. [Tickets de Trabajo - US-003](#tickets-de-trabajo---us-003)
4. [Estimación de Esfuerzo](#estimación-de-esfuerzo)

---

## User Stories

### US-001: Registro de Leads desde Formulario Web
**Como** ejecutivo de ventas
**Quiero** registrar nuevos leads capturados desde el sitio web de forma rápida
**Para** comenzar el proceso de calificación y seguimiento sin perder oportunidades

#### Criterios de Aceptación
- [ ] El sistema debe permitir crear un lead ingresando: nombre, apellido, email, teléfono, empresa, cargo, origen
- [ ] El campo email debe validarse con formato correcto y ser único en el sistema
- [ ] El sistema debe detectar automáticamente si existe un lead duplicado por email
- [ ] Al detectar duplicado, debe mostrar alerta y opción de fusionar o crear nuevo
- [ ] El sistema debe calcular automáticamente un score inicial (0-100) basado en criterios configurables
- [ ] El lead debe asignarse automáticamente según reglas de round-robin o territorio
- [ ] El sistema debe enviar notificación por email al vendedor asignado
- [ ] El tiempo de respuesta para crear un lead debe ser < 2 segundos
- [ ] Debe registrarse en el log la actividad de creación con timestamp y usuario

#### Prioridad
**Must Have** - Crítico para MVP

#### Estimación Inicial
**8 Story Points** (Fibonacci)

#### Dependencias
- Sistema de usuarios y autenticación
- Motor de reglas de asignación

#### Notas Técnicas
- Implementar validación de email en frontend y backend
- Algoritmo de scoring configurable por administrador
- Usar queue asíncrono para notificaciones

---

### US-002: Conversión de Lead a Oportunidad
**Como** ejecutivo de ventas
**Quiero** convertir un lead calificado en una oportunidad de venta
**Para** dar seguimiento formal en el pipeline y proyectar ingresos

#### Criterios de Aceptación
- [ ] El sistema debe mostrar botón "Convertir a Oportunidad" solo para leads con status "Qualified"
- [ ] Al convertir, debe crearse automáticamente: 1) Cliente/Empresa, 2) Contacto, 3) Oportunidad
- [ ] Si la empresa ya existe, debe permitir vincular a empresa existente
- [ ] Debe solicitar información adicional: nombre de oportunidad, monto estimado, fecha de cierre esperada, etapa inicial
- [ ] El sistema debe migrar todas las actividades y notas del lead a la oportunidad
- [ ] El lead debe marcarse como "Convertido" y no editable
- [ ] La oportunidad debe aparecer automáticamente en el pipeline del vendedor
- [ ] Debe enviar notificación al gerente sobre nueva oportunidad creada
- [ ] El proceso completo debe completarse en una sola transacción (rollback si falla)

#### Prioridad
**Must Have** - Crítico para MVP

#### Estimación Inicial
**13 Story Points** (Fibonacci)

#### Dependencias
- US-001 (Registro de Leads)
- Sistema de gestión de clientes y contactos

#### Notas Técnicas
- Implementar transacción ACID para garantizar consistencia
- Considerar wizard multi-step para mejor UX
- Validar permisos del usuario para crear oportunidades

---

### US-003: Visualización de Pipeline con Tablero Kanban
**Como** ejecutivo de ventas
**Quiero** visualizar mis oportunidades en un tablero Kanban por etapas
**Para** tener una vista clara de mi pipeline y mover oportunidades fácilmente

#### Criterios de Aceptación
- [ ] El tablero debe mostrar columnas correspondientes a cada etapa del pipeline: Prospecting, Qualification, Proposal, Negotiation, Closed Won, Closed Lost
- [ ] Cada tarjeta de oportunidad debe mostrar: nombre, cliente, monto, probabilidad, fecha de cierre, días en etapa actual
- [ ] Las tarjetas deben ser arrastrables entre columnas (drag & drop)
- [ ] Al mover una tarjeta, el sistema debe actualizar automáticamente la etapa y probabilidad
- [ ] Si la etapa requiere campos obligatorios, debe mostrar modal antes de permitir el cambio
- [ ] El tablero debe mostrar totales por columna: cantidad de oportunidades y valor total
- [ ] Debe incluir filtros: por vendedor (para gerentes), por rango de fechas, por rango de monto
- [ ] El tablero debe actualizarse en tiempo real si otro usuario modifica una oportunidad
- [ ] Debe cargar máximo 50 oportunidades por etapa con scroll infinito
- [ ] Debe ser responsive y funcionar en tablets

#### Prioridad
**Must Have** - Crítico para MVP

#### Estimación Inicial
**21 Story Points** (Fibonacci)

#### Dependencias
- US-002 (Conversión a Oportunidad)
- Sistema de oportunidades base

#### Notas Técnicas
- Usar librería de drag & drop (react-beautiful-dnd o similar)
- Implementar WebSockets para actualizaciones en tiempo real
- Optimizar queries con índices en campos de filtrado
- Implementar paginación/infinite scroll para performance

---

### US-004: Registro de Actividades en Timeline
**Como** ejecutivo de ventas
**Quiero** registrar todas mis interacciones con clientes en un timeline unificado
**Para** mantener historial completo y dar contexto a futuros seguimientos

#### Criterios de Aceptación
- [ ] El sistema debe permitir registrar actividades de tipo: Llamada, Email, Reunión, Tarea, Nota
- [ ] Cada actividad debe incluir: fecha/hora, tipo, asunto, descripción, resultado/outcome
- [ ] Las actividades deben mostrarse en orden cronológico inverso (más reciente primero)
- [ ] Debe permitir filtrar timeline por tipo de actividad y rango de fechas
- [ ] Las actividades futuras (tareas, reuniones programadas) deben destacarse visualmente
- [ ] Debe permitir marcar tareas como completadas directamente desde el timeline
- [ ] Al registrar llamada o reunión, debe solicitar resultado y próximos pasos
- [ ] Debe permitir adjuntar archivos a cualquier actividad (máx 10MB por archivo)
- [ ] Las actividades deben vincularse a: Lead, Contacto, Oportunidad o Cliente
- [ ] Debe enviar recordatorios 15 minutos antes de reuniones programadas

#### Prioridad
**Must Have** - Crítico para MVP

#### Estimación Inicial
**13 Story Points** (Fibonacci)

#### Dependencias
- Sistema de oportunidades y contactos
- Sistema de notificaciones

#### Notas Técnicas
- Implementar componente de timeline reutilizable
- Usar sistema de archivos o S3 para almacenamiento de adjuntos
- Implementar job scheduler para recordatorios

---

### US-005: Dashboard de KPIs para Gerente
**Como** gerente de ventas
**Quiero** visualizar KPIs clave de mi equipo en un dashboard
**Para** monitorear rendimiento y tomar decisiones basadas en datos

#### Criterios de Aceptación
- [ ] El dashboard debe mostrar métricas principales: Total pipeline value, Win rate, Avg deal size, Sales velocity, Conversion rate por etapa
- [ ] Debe permitir seleccionar período de análisis: Este mes, Último mes, Último trimestre, Año actual, Personalizado
- [ ] Debe mostrar comparativo con período anterior (% de cambio)
- [ ] Debe incluir gráfico de evolución del pipeline en el tiempo (line chart)
- [ ] Debe mostrar ranking de vendedores por: total vendido, número de deals cerrados, valor promedio de deal
- [ ] Debe incluir distribución de oportunidades por etapa (funnel chart)
- [ ] Debe mostrar forecast de ventas del mes/trimestre actual
- [ ] Cada métrica debe ser clickeable para profundizar en el detalle
- [ ] El dashboard debe ser exportable a PDF
- [ ] Debe actualizarse automáticamente cada 5 minutos

#### Prioridad
**Should Have** - Importante pero no crítico para MVP

#### Estimación Inicial
**21 Story Points** (Fibonacci)

#### Dependencias
- US-003 (Pipeline)
- Sistema de reportes base

#### Notas Técnicas
- Usar librería de charts (Chart.js, Recharts, D3)
- Implementar caché de métricas para performance
- Considerar materializar vistas para queries complejas

---

### US-006: Automatización de Asignación de Leads
**Como** gerente de ventas
**Quiero** configurar reglas automáticas de asignación de leads
**Para** distribuir equitativamente la carga de trabajo y optimizar conversión

#### Criterios de Aceptación
- [ ] El sistema debe permitir crear múltiples reglas de asignación con prioridades
- [ ] Cada regla debe permitir configurar condiciones: origen del lead, ubicación geográfica, industria, tamaño de empresa, score mínimo
- [ ] Debe soportar estrategias de asignación: Round-robin, Basado en carga actual, Basado en territorio, Basado en especialización
- [ ] Las reglas deben evaluarse en orden de prioridad hasta encontrar match
- [ ] Debe existir asignación por defecto si ninguna regla aplica
- [ ] El sistema debe permitir simular reglas antes de activarlas
- [ ] Debe mostrar estadísticas de asignación: leads por vendedor, tasa de conversión por origen
- [ ] Las reglas deben poder activarse/desactivarse sin eliminarlas
- [ ] Debe registrar en log cada asignación con la regla aplicada
- [ ] Debe permitir reasignación manual que sobrescriba regla automática

#### Prioridad
**Should Have** - Importante para optimización

#### Estimación Inicial
**13 Story Points** (Fibonacci)

#### Dependencias
- US-001 (Registro de Leads)
- Motor de reglas

#### Notas Técnicas
- Implementar motor de reglas flexible (Drools o similar)
- Considerar configuración via UI visual (no código)
- Implementar A/B testing de reglas para optimización

---

### US-007: Reportes Personalizables
**Como** gerente de ventas
**Quiero** crear reportes personalizados con filtros específicos
**Para** analizar datos según mis necesidades particulares

#### Criterios de Aceptación
- [ ] El sistema debe permitir seleccionar entidad base: Leads, Oportunidades, Clientes, Actividades
- [ ] Debe permitir elegir campos a mostrar de una lista disponible
- [ ] Debe permitir aplicar filtros múltiples con operadores: igual, diferente, mayor que, menor que, contiene, entre
- [ ] Debe permitir agrupar por campos (ej: por vendedor, por mes, por industria)
- [ ] Debe permitir agregar funciones: COUNT, SUM, AVG, MIN, MAX
- [ ] Los reportes deben visualizarse en tabla con opción de gráficos
- [ ] Debe permitir ordenar resultados por cualquier columna
- [ ] Debe permitir guardar configuración del reporte para reutilizarlo
- [ ] Debe permitir programar envío automático del reporte por email (diario, semanal, mensual)
- [ ] Debe permitir exportar resultados en: CSV, Excel, PDF

#### Prioridad
**Should Have** - Importante para análisis

#### Estimación Inicial
**21 Story Points** (Fibonacci)

#### Dependencias
- Todas las entidades principales del sistema

#### Notas Técnicas
- Implementar query builder dinámico
- Validar límites de resultados para evitar timeouts
- Usar job scheduler para reportes programados
- Implementar caché para reportes frecuentes

---

### US-008: Integración de Email Bidireccional
**Como** ejecutivo de ventas
**Quiero** enviar y recibir emails desde el CRM vinculados a contactos
**Para** mantener toda la comunicación centralizada y sin cambiar de herramienta

#### Criterios de Aceptación
- [ ] El sistema debe permitir conectar cuenta de email (Gmail, Outlook) mediante OAuth
- [ ] Debe permitir enviar emails directamente desde el perfil del contacto/lead/oportunidad
- [ ] Los emails enviados deben guardarse automáticamente como actividad
- [ ] Debe sincronizar emails recibidos y asociarlos automáticamente al contacto correcto
- [ ] Debe permitir usar templates de email predefinidos
- [ ] Debe soportar variables dinámicas en templates: {{nombre}}, {{empresa}}, etc.
- [ ] Debe permitir adjuntar archivos al email
- [ ] Debe mostrar historial completo de emails en el timeline
- [ ] Debe detectar respuestas y agruparlas en conversación (threading)
- [ ] Debe permitir desconectar la integración sin perder historial

#### Prioridad
**Could Have** - Deseable para v1.1

#### Estimación Inicial
**34 Story Points** (Fibonacci)

#### Dependencias
- US-004 (Timeline de actividades)
- APIs de Gmail/Outlook

#### Notas Técnicas
- Usar APIs oficiales: Gmail API, Microsoft Graph API
- Implementar sistema de sincronización incremental
- Considerar webhooks para notificaciones en tiempo real
- Implementar detección de spam/phishing

---

### US-009: Scoring Automático de Leads
**Como** gerente de ventas
**Quiero** que el sistema calcule automáticamente un score para cada lead
**Para** priorizar esfuerzos en leads con mayor probabilidad de conversión

#### Criterios de Aceptación
- [ ] El sistema debe permitir configurar criterios de scoring con pesos personalizados
- [ ] Criterios deben incluir: origen del lead, cargo del contacto, tamaño de empresa, industria, interacciones realizadas, página web visitada
- [ ] El score debe calcularse en escala 0-100
- [ ] El score debe actualizarse automáticamente cuando cambian los datos del lead
- [ ] Debe mostrar clasificación visual: Hot (80-100), Warm (50-79), Cold (0-49)
- [ ] Debe permitir ajustar score manualmente con justificación
- [ ] El historial de cambios de score debe registrarse
- [ ] Debe mostrar desglose de cómo se calculó el score (transparencia)
- [ ] Debe permitir exportar leads ordenados por score
- [ ] Debe enviar alerta cuando lead alcance umbral de "Hot"

#### Prioridad
**Could Have** - Deseable para optimización

#### Estimación Inicial
**13 Story Points** (Fibonacci)

#### Dependencias
- US-001 (Registro de Leads)
- US-004 (Actividades)

#### Notas Técnicas
- Implementar sistema de scoring configurable
- Considerar ML en futuro para scoring predictivo
- Optimizar recálculo para no impactar performance

---

### US-010: App Móvil para Consulta de Pipeline
**Como** ejecutivo de ventas
**Quiero** consultar mi pipeline desde mi smartphone
**Para** estar actualizado sobre mis oportunidades en cualquier momento

#### Criterios de Aceptación
- [ ] La app debe estar disponible para iOS y Android
- [ ] Debe permitir login con las mismas credenciales del sistema web
- [ ] Debe mostrar lista de oportunidades del usuario con búsqueda y filtros
- [ ] Debe permitir ver detalle completo de cada oportunidad
- [ ] Debe mostrar timeline de actividades
- [ ] Debe permitir registrar nuevas actividades (llamada, nota, tarea)
- [ ] Debe permitir actualizar etapa de oportunidad
- [ ] Debe enviar notificaciones push para: tareas vencidas, reuniones próximas, cambios en oportunidades asignadas
- [ ] Debe funcionar offline para consulta (solo lectura)
- [ ] Debe sincronizar automáticamente al recuperar conexión

#### Prioridad
**Won't Have** - Fuera de alcance v1.0 (planificado para v1.1)

#### Estimación Inicial
**34 Story Points** (Fibonacci)

#### Dependencias
- Backend API REST completo
- Sistema de notificaciones push

#### Notas Técnicas
- Considerar React Native o Flutter para desarrollo cross-platform
- Implementar sincronización inteligente para optimizar datos móviles
- Considerar versión PWA como alternativa más rápida

---

## Product Backlog Priorizado

### Metodología de Priorización: MoSCoW

Se ha utilizado la metodología **MoSCoW** para priorizar el backlog, considerando:
- **M**ust Have: Funcionalidades críticas para el MVP, sin las cuales el producto no funciona
- **S**hould Have: Funcionalidades importantes que agregan valor significativo
- **C**ould Have: Funcionalidades deseables que mejoran la experiencia
- **W**on't Have: Funcionalidades fuera del alcance de v1.0

### Factores de Priorización

1. **Valor para el usuario** (40%): Impacto directo en la productividad del equipo de ventas
2. **Dependencias técnicas** (25%): Funcionalidades base requeridas por otras
3. **Complejidad vs Valor** (20%): ROI del esfuerzo de desarrollo
4. **Riesgos** (15%): Incertidumbre técnica o de negocio

---

### Backlog Sprint 0-2 (MVP Core) - MUST HAVE

| ID | User Story | Prioridad | Story Points | Sprint | Justificación |
|----|-----------|-----------|--------------|--------|---------------|
| US-001 | Registro de Leads desde Formulario Web | P0 - Critical | 8 | Sprint 1 | Base fundamental del sistema. Sin leads no hay proceso de ventas. Dependencia de todas las funcionalidades posteriores. |
| US-002 | Conversión de Lead a Oportunidad | P0 - Critical | 13 | Sprint 1 | Transición crítica en el funnel de ventas. Permite monetizar los leads capturados. |
| US-004 | Registro de Actividades en Timeline | P0 - Critical | 13 | Sprint 2 | Core del seguimiento. Los vendedores necesitan registrar interacciones para dar contexto y continuidad. |
| US-003 | Visualización de Pipeline con Tablero Kanban | P0 - Critical | 21 | Sprint 2 | Vista principal del trabajo diario del vendedor. Sin esto, el sistema no cumple su propósito core. |

**Total Sprint 1-2:** 55 Story Points
**Objetivo:** Sistema funcional mínimo donde se pueden capturar leads, convertirlos en oportunidades, y darles seguimiento.

---

### Backlog Sprint 3-4 (Value Add) - SHOULD HAVE

| ID | User Story | Prioridad | Story Points | Sprint | Justificación |
|----|-----------|-----------|--------------|--------|---------------|
| US-005 | Dashboard de KPIs para Gerente | P1 - High | 21 | Sprint 3 | Visibilidad para gestión. Los gerentes necesitan métricas para dirigir equipos efectivamente. |
| US-006 | Automatización de Asignación de Leads | P1 - High | 13 | Sprint 3 | Optimiza distribución de trabajo. Ahorra tiempo administrativo y mejora conversión. |
| US-007 | Reportes Personalizables | P1 - High | 21 | Sprint 4 | Análisis profundo. Permite a cada usuario extraer insights específicos según su rol. |

**Total Sprint 3-4:** 55 Story Points
**Objetivo:** Sistema con capacidades de análisis, automatización y gestión que lo hace competitivo en el mercado.

---

### Backlog Sprint 5-6 (Enhanced Experience) - COULD HAVE

| ID | User Story | Prioridad | Story Points | Sprint | Justificación |
|----|-----------|-----------|--------------|--------|---------------|
| US-009 | Scoring Automático de Leads | P2 - Medium | 13 | Sprint 5 | Priorización inteligente. Ayuda a vendedores a enfocarse en leads con mayor probabilidad. |
| US-008 | Integración de Email Bidireccional | P2 - Medium | 34 | Sprint 6 | Conveniencia significativa. Reduce fricción al centralizar comunicación, pero sistema funciona sin ella. |

**Total Sprint 5-6:** 47 Story Points
**Objetivo:** Diferenciadores que mejoran significativamente la experiencia de usuario y eficiencia operativa.

---

### Backlog Futuro (v1.1) - WON'T HAVE (v1.0)

| ID | User Story | Prioridad | Story Points | Versión | Justificación |
|----|-----------|-----------|--------------|---------|---------------|
| US-010 | App Móvil para Consulta de Pipeline | P3 - Low | 34 | v1.1 | Nice-to-have. La versión web responsive cubre necesidades básicas móviles. Requiere esfuerzo significativo. |

**Total v1.1:** 34 Story Points
**Objetivo:** Expansión mobile-first para vendedores que trabajan mayormente en campo.

---

### Resumen Ejecutivo del Backlog

```
┌─────────────────────────────────────────────────────────────┐
│ PRODUCT BACKLOG OVERVIEW                                    │
├─────────────────────────────────────────────────────────────┤
│ Total User Stories:        10                               │
│ Total Story Points:        191                              │
│                                                              │
│ Must Have (MVP):          4 US  →  55 pts (29%)            │
│ Should Have:              3 US  →  55 pts (29%)            │
│ Could Have:               2 US  →  47 pts (25%)            │
│ Won't Have v1.0:          1 US  →  34 pts (18%)            │
├─────────────────────────────────────────────────────────────┤
│ Estimated MVP Duration:   6 sprints (12 semanas)            │
│ Velocity Assumption:      ~18-21 pts/sprint (team de 4)     │
└─────────────────────────────────────────────────────────────┘
```

### Riesgos del Backlog

1. **US-008 (Email Integration):** Alta complejidad técnica. APIs externas pueden cambiar. Considerar PoC temprano.
2. **US-003 (Kanban):** Updates en tiempo real pueden tener challenges de performance. Planear arquitectura escalable.
3. **US-007 (Reportes):** Query builder dinámico puede tener edge cases complejos. Iterar con usuarios reales.

---

## Tickets de Trabajo - US-003

**User Story Seleccionada:** US-003 - Visualización de Pipeline con Tablero Kanban
**Justificación de Selección:** Es la funcionalidad core del CRM que los vendedores usarán diariamente. Tiene complejidad técnica interesante (drag & drop, tiempo real) y valor de usuario muy alto.

---

### TICKET-001: Diseño e Implementación del Modelo de Datos de Pipeline

**Tipo:** Backend - Database
**Prioridad:** Critical
**Estimación:** 5 Story Points

#### Descripción Técnica
Crear el esquema de base de datos para soportar las etapas del pipeline, oportunidades y transiciones entre etapas. Debe permitir configuración flexible de etapas por tipo de pipeline.

#### Tareas Técnicas
1. **Crear tabla `pipeline_stages`**
   - Campos: `stage_id` (PK), `name`, `order`, `probability_default`, `is_closed_status`, `is_active`, `color_hex`
   - Poblar con etapas default: Prospecting (10%), Qualification (25%), Proposal (50%), Negotiation (75%), Closed Won (100%), Closed Lost (0%)

2. **Modificar tabla `opportunities`**
   - Agregar campos: `current_stage_id` (FK → pipeline_stages), `stage_changed_at`, `days_in_current_stage` (computed)
   - Agregar índices: `idx_stage_owner`, `idx_stage_closedate`

3. **Crear tabla `opportunity_stage_history`**
   - Campos: `history_id` (PK), `opportunity_id` (FK), `from_stage_id` (FK), `to_stage_id` (FK), `changed_by` (FK → User), `changed_at`, `duration_days`
   - Propósito: Auditoría y análisis de velocidad de ventas

4. **Crear stored procedures/functions**
   - `fn_calculate_days_in_stage()`: Calcular días en etapa actual
   - `sp_move_opportunity_stage()`: Mover oportunidad con validaciones y log

5. **Crear triggers**
   - `trg_opportunity_stage_change`: Registrar en history table al cambiar etapa
   - `trg_update_probability`: Actualizar probabilidad al cambiar etapa (si no se especifica manual)

#### Criterios de Aceptación Técnicos
- [ ] Todas las tablas creadas con constraints y FK correctas
- [ ] Índices creados para optimizar queries del tablero
- [ ] Datos seed de etapas default insertados
- [ ] Stored procedures probados con casos edge (etapa inválida, oportunidad cerrada)
- [ ] Triggers funcionando correctamente
- [ ] Migration scripts con rollback funcional
- [ ] Documentación del esquema actualizada

#### Definición de Done
- Código revisado por peer review
- Tests unitarios de stored procedures (100% coverage)
- Migration ejecutado en ambiente de desarrollo sin errores
- Performance test: Query de 10,000 oportunidades < 500ms
- Documentación técnica actualizada en Wiki

#### Notas Técnicas
- Usar PostgreSQL 14+ o MySQL 8+
- Considerar particionamiento de `opportunity_stage_history` si se espera alto volumen
- El campo `days_in_current_stage` debe recalcularse diariamente via job

---

### TICKET-002: API REST Endpoints para Pipeline

**Tipo:** Backend - API
**Prioridad:** Critical
**Estimación:** 8 Story Points

#### Descripción Técnica
Implementar endpoints RESTful para obtener datos del pipeline, mover oportunidades entre etapas, y obtener métricas agregadas. Debe soportar filtrado, paginación y autorización basada en roles.

#### Tareas Técnicas

1. **GET /api/v1/pipeline/board**
   - Query params: `owner_id`, `date_from`, `date_to`, `amount_min`, `amount_max`, `stage_ids[]`
   - Response: Oportunidades agrupadas por etapa
   ```json
   {
     "stages": [
       {
         "stage_id": 1,
         "name": "Prospecting",
         "opportunities": [...],
         "total_count": 15,
         "total_value": 150000,
         "avg_days_in_stage": 12
       }
     ]
   }
   ```
   - Optimización: Single query con JOIN, no N+1 queries
   - Paginación: 50 oportunidades por etapa max (lazy loading client-side)

2. **PATCH /api/v1/opportunities/{id}/stage**
   - Body: `{ "stage_id": 3, "notes": "Cliente solicitó propuesta" }`
   - Validaciones:
     - Oportunidad existe y usuario tiene permiso
     - Etapa destino es válida
     - Si etapa requiere campos obligatorios, validar
     - No permitir mover desde Closed Won/Lost
   - Response: Oportunidad actualizada + nueva etapa

3. **GET /api/v1/pipeline/metrics**
   - Query params: filtros similares a /board
   - Response: Métricas agregadas por etapa
   ```json
   {
     "total_pipeline_value": 500000,
     "total_opportunities": 45,
     "weighted_pipeline": 200000,
     "conversion_rate": 0.28,
     "avg_deal_size": 11111
   }
   ```

4. **GET /api/v1/pipeline/stages**
   - Response: Lista de todas las etapas configuradas
   - Incluir: metadata de colores, probabilidad, si es cerrado

5. **Middleware de autorización**
   - Vendedores solo ven sus oportunidades
   - Gerentes ven oportunidades de su equipo
   - Admins ven todo
   - Implementar con JWT y claims

#### Criterios de Aceptación Técnicos
- [ ] Todos los endpoints documentados con OpenAPI/Swagger
- [ ] Validación de input con JSON Schema
- [ ] Manejo de errores consistente (códigos HTTP apropiados)
- [ ] Rate limiting implementado (100 req/min por usuario)
- [ ] Logs estructurados (JSON) con request_id
- [ ] Respuestas cacheables donde aplique (Cache-Control headers)
- [ ] Tests de integración para cada endpoint

#### Performance Targets
- GET /pipeline/board: < 1.5 segundos (90th percentile)
- PATCH /stage: < 500ms (95th percentile)
- GET /metrics: < 2 segundos (90th percentile)

#### Definición de Done
- Código revisado (2 approvals)
- Tests unitarios (coverage > 85%)
- Tests de integración (happy path + error cases)
- Documentación Swagger generada
- Postman collection actualizada
- Performance test ejecutado satisfactoriamente
- Deployed en staging y validado por QA

#### Notas Técnicas
- Usar framework: Express.js (Node), FastAPI (Python), o Spring Boot (Java)
- Implementar caching con Redis para GET /pipeline/board (TTL: 5 min)
- Considerar GraphQL en futuro si queries se vuelven muy complejas
- Usar WebSockets para notificaciones de cambios (TICKET-005)

---

### TICKET-003: Componente Frontend de Tablero Kanban

**Tipo:** Frontend - React Component
**Prioridad:** Critical
**Estimación:** 13 Story Points

#### Descripción Técnica
Desarrollar componente React del tablero Kanban con funcionalidad drag & drop, tarjetas de oportunidades, y responsividad. Debe integrarse con API y gestionar estado eficientemente.

#### Tareas Técnicas

1. **Estructura de componentes**
   ```
   <PipelineBoard>
     ├── <BoardHeader> (filtros, métricas totales)
     ├── <PipelineStage> (columna) x N
     │   ├── <StageHeader> (nombre, count, total value)
     │   ├── <OpportunityCard> x N
     │   └── <InfiniteScroll>
     └── <OpportunityDetailModal>
   ```

2. **Implementar drag & drop**
   - Librería: `react-beautiful-dnd` o `@dnd-kit`
   - Permitir drag solo si usuario tiene permisos
   - Deshabilitar drop en etapas no válidas
   - Mostrar feedback visual durante drag (shadow, cursor)
   - Optimistic update: Actualizar UI inmediatamente, rollback si API falla

3. **OpportunityCard component**
   - Props: `opportunity`, `onDragStart`, `onDragEnd`, `onClick`
   - Mostrar:
     - Nombre (truncado a 40 chars)
     - Nombre del cliente
     - Monto (formateado con currency)
     - Probabilidad (badge con color: >75% verde, 50-74% amarillo, <50% rojo)
     - Fecha de cierre esperada (formato relativo: "En 5 días", "Vencida")
     - Días en etapa actual (badge)
   - Click en card abre modal de detalle
   - Diseño: Card con sombra, bordes redondeados, hover effect

4. **State management**
   - Usar Redux Toolkit o Zustand
   - State structure:
   ```javascript
   {
     pipeline: {
       stages: [],
       opportunitiesByStage: {
         "1": [...],
         "2": [...]
       },
       filters: { ownerId, dateRange, amountRange },
       metrics: { totalValue, count, ... },
       loading: boolean,
       error: null
     }
   }
   ```
   - Actions: `fetchPipeline`, `moveOpportunity`, `setFilters`, `loadMoreOpportunities`

5. **Filtros interactivos**
   - Dropdown de vendedor (solo para gerentes)
   - Date range picker (este mes, último mes, custom)
   - Slider de rango de monto
   - Aplicar filtros con debounce de 500ms

6. **Infinite scroll por columna**
   - Detectar scroll near bottom de columna
   - Cargar siguiente página de oportunidades
   - Mostrar skeleton loader durante carga

7. **Responsividad**
   - Desktop: Todas las columnas visibles horizontalmente con scroll
   - Tablet: 2-3 columnas visibles, scroll horizontal
   - Mobile: Vista de lista agrupada por etapa (no Kanban)

#### Criterios de Aceptación Técnicos
- [ ] Drag & drop funcionando suavemente (60 FPS)
- [ ] Tarjetas muestran toda la información requerida
- [ ] Filtros funcionan y persisten en URL params
- [ ] Infinite scroll carga más oportunidades sin duplicar
- [ ] Responsive en breakpoints: 1920px, 1366px, 768px, 375px
- [ ] Manejo de estados: loading, error, empty state
- [ ] Accesibilidad: keyboard navigation, ARIA labels
- [ ] Tests unitarios de componentes

#### Performance Targets
- First Contentful Paint: < 1.5s
- Time to Interactive: < 3s
- Re-render al mover card: < 16ms (60 FPS)
- Memoización de cards para evitar re-renders innecesarios

#### Definición de Done
- Código revisado (2 approvals)
- Tests unitarios con React Testing Library (coverage > 80%)
- Tests E2E con Cypress/Playwright para drag & drop
- Storybook stories para cada componente
- Responsive test en BrowserStack (Chrome, Safari, Firefox)
- Accessibility audit (Lighthouse score > 90)
- Deployed en staging y validado por UX designer

#### Notas Técnicas
- Usar TypeScript para type safety
- Implementar error boundaries para graceful degradation
- Lazy loading del modal de detalle
- Virtualizar columnas si hay > 10 etapas (performance)
- Considerar React.memo para OpportunityCard (evitar re-renders)

---

### TICKET-004: Modal de Validación al Cambiar Etapa

**Tipo:** Frontend - Feature
**Prioridad:** High
**Estimación:** 5 Story Points

#### Descripción Técnica
Implementar modal que aparece cuando se intenta mover una oportunidad a etapa que requiere campos obligatorios. Debe validar datos antes de permitir el cambio y mostrar errores claros.

#### Tareas Técnicas

1. **Componente StageChangeModal**
   - Props: `opportunity`, `targetStage`, `requiredFields`, `onConfirm`, `onCancel`
   - Mostrar:
     - Header: "Mover a {stageName}"
     - Info actual de oportunidad
     - Formulario dinámico basado en `requiredFields`
     - Botones: Cancelar, Confirmar

2. **Configuración de campos requeridos por etapa**
   - Prospecting → Qualification: Requiere `budget_confirmed`, `decision_maker_identified`
   - Qualification → Proposal: Requiere `requirements_documented`, `proposal_date`
   - Proposal → Negotiation: Requiere `proposal_sent`, `feedback_received`
   - Negotiation → Closed Won: Requiere `contract_signed`, `start_date`
   - Cualquier → Closed Lost: Requiere `loss_reason`, `competitor_name` (opcional)

3. **Validación de formulario**
   - Validar campos obligatorios antes de submit
   - Mostrar errores inline
   - Deshabilitar botón Confirmar hasta que formulario sea válido

4. **Integración con pipeline board**
   - Al hacer drop en nueva etapa:
     - Verificar si requiere campos adicionales
     - Si sí, abrir modal (no actualizar API aún)
     - Si no, actualizar directamente
   - Al confirmar modal, llamar API con datos adicionales
   - Manejar errores de API y mostrar en modal

5. **UX enhancements**
   - Animación de apertura/cierre de modal
   - Focus automático en primer campo
   - Enter para confirmar, Esc para cancelar
   - Loading state durante API call
   - Success toast notification al confirmar

#### Criterios de Aceptación Técnicos
- [ ] Modal aparece solo cuando etapa destino requiere campos
- [ ] Campos se renderizan dinámicamente según configuración
- [ ] Validación funciona correctamente (required, format)
- [ ] No se actualiza API hasta confirmar modal
- [ ] Errores de API se muestran en modal
- [ ] Modal es accesible (trap focus, ARIA)

#### Definición de Done
- Código revisado
- Tests unitarios del componente
- Tests de integración con pipeline board
- Documentación de campos requeridos por etapa
- QA validation en staging
- UX review aprobado

#### Notas Técnicas
- Usar librería de forms: React Hook Form o Formik
- Configuración de campos requeridos debe venir del backend
- Considerar validación asíncrona (ej: verificar que propuesta existe)

---

### TICKET-005: WebSocket para Actualizaciones en Tiempo Real

**Tipo:** Full Stack - Real-time
**Prioridad:** Medium
**Estimación:** 8 Story Points

#### Descripción Técnica
Implementar WebSocket server y client para que múltiples usuarios vean cambios en el pipeline en tiempo real. Cuando un usuario mueve una oportunidad, otros usuarios viendo el mismo pipeline deben ver la actualización automáticamente.

#### Tareas Técnicas

1. **Backend: WebSocket Server**
   - Librería: Socket.io (Node.js) o similar
   - Endpoint: `ws://api.lti.com/pipeline`
   - Eventos a emitir:
     - `opportunity:moved`: `{ opportunityId, fromStage, toStage, movedBy }`
     - `opportunity:updated`: `{ opportunityId, changes }`
     - `opportunity:created`: `{ opportunity }`

2. **Rooms/Namespaces por team**
   - Al conectar, asociar socket a room del team del usuario
   - Solo emitir eventos a usuarios del mismo team
   - Implementar autenticación del socket con JWT

3. **Backend: Integrar con API endpoints**
   - Modificar `PATCH /opportunities/{id}/stage` para emitir evento WS después de actualizar DB
   - Modificar otros endpoints relevantes (update, create, delete)

4. **Frontend: WebSocket Client**
   - Conectar al WS al montar PipelineBoard
   - Autenticar con token JWT
   - Suscribirse a eventos relevantes

5. **Frontend: Handlers de eventos**
   - `opportunity:moved`:
     - Actualizar Redux state
     - Mover card visualmente
     - Mostrar toast: "{User} movió {Opportunity} a {Stage}"
   - `opportunity:updated`:
     - Actualizar datos de la card
   - `opportunity:created`:
     - Agregar nueva card si cumple filtros activos

6. **Optimistic updates vs Real-time sync**
   - Al hacer drag local, update optimista inmediato
   - Al recibir evento WS de otro usuario, update sin toast
   - Resolver conflictos: Last write wins (timestamp)

7. **Reconexión automática**
   - Si se pierde conexión, intentar reconectar con exponential backoff
   - Al reconectar, refetch pipeline completo (evitar inconsistencias)
   - Mostrar banner: "Conexión perdida, intentando reconectar..."

#### Criterios de Aceptación Técnicos
- [ ] Múltiples usuarios ven cambios en < 1 segundo
- [ ] No hay duplicación de cards
- [ ] Reconexión funciona después de pérdida de red
- [ ] Autenticación de WS impide acceso no autorizado
- [ ] No hay memory leaks (cerrar conexiones al desmontar)
- [ ] Performance: Soportar 100 conexiones simultáneas

#### Performance & Scalability
- Considerar Redis Pub/Sub si se escala a múltiples servers
- Implementar rate limiting de eventos (prevenir flood)
- Monitorear active connections y memory usage

#### Definición de Done
- Código revisado
- Tests de integración (simular múltiples clientes)
- Load test con 100 conexiones concurrentes
- Documentación técnica de arquitectura WS
- Validado en staging con múltiples usuarios reales
- Monitoring dashboards creados (connections, latency)

#### Notas Técnicas
- Considerar Server-Sent Events (SSE) como alternativa más simple
- WebSocket debe ser opcional (fallback a polling si no soportado)
- Implementar heartbeat para detectar conexiones muertas

---

### TICKET-006: Pruebas E2E y Optimización de Performance

**Tipo:** QA - Testing & Optimization
**Prioridad:** High
**Estimación:** 5 Story Points

#### Descripción Técnica
Crear suite completa de pruebas end-to-end para el tablero Kanban y optimizar performance basándose en resultados de profiling. Garantizar que la funcionalidad completa funcione en escenarios reales.

#### Tareas Técnicas

1. **E2E Tests con Cypress/Playwright**
   ```
   Scenarios:
   1. Login → Navegar a Pipeline → Ver tablero cargado
   2. Drag & drop de oportunidad entre etapas
   3. Drag que requiere modal → Completar campos → Confirmar
   4. Aplicar filtros → Verificar oportunidades filtradas
   5. Scroll infinito → Cargar más oportunidades
   6. Multi-user: Usuario A mueve opp, Usuario B ve cambio
   7. Error handling: API down → Mensaje de error
   8. Offline → Online → Reconexión WS
   ```

2. **Performance Profiling**
   - Usar Chrome DevTools Performance
   - Identificar bottlenecks:
     - Re-renders innecesarios
     - Queries N+1 en backend
     - Payloads grandes
   - Generar Lighthouse report

3. **Optimizaciones Backend**
   - Agregar índices basados en slow query log
   - Implementar eager loading para reducir queries
   - Comprimir responses (gzip)
   - Implementar ETag para caching

4. **Optimizaciones Frontend**
   - Code splitting (lazy load modal, filtros)
   - Image optimization (si se agregan avatares)
   - Memoización de selectores Redux
   - Virtualización si hay muchas cards (react-window)
   - Reducir bundle size (tree shaking, remove unused deps)

5. **Load Testing**
   - K6 o JMeter
   - Simular 500 usuarios concurrentes viendo pipeline
   - Medir: Response time P50, P95, P99; Error rate; Throughput
   - Target: P95 < 2s, Error rate < 0.1%

6. **Smoke Tests en CI/CD**
   - Subset de E2E tests que corren en cada PR
   - Tests críticos: Login, Ver pipeline, Mover oportunidad
   - Tiempo de ejecución: < 5 minutos

#### Criterios de Aceptación Técnicos
- [ ] Suite de 8+ E2E tests pasando consistentemente
- [ ] Performance test alcanza targets definidos
- [ ] Lighthouse score: Performance > 85, Accessibility > 90
- [ ] No memory leaks detectados (heap snapshot)
- [ ] CI/CD pipeline incluye smoke tests

#### Definición de Done
- Tests E2E documentados y ejecutables con un comando
- Performance report generado y compartido con equipo
- Optimizaciones implementadas y medibles
- Load test results documentados
- CI/CD pipeline actualizado
- Sign-off de QA lead

#### Notas Técnicas
- Ejecutar E2E en paralelo para reducir tiempo
- Usar mocks de APIs externas para tests predecibles
- Configurar retry logic para tests flaky
- Monitorear real user metrics (RUM) en producción

---

## Estimación de Esfuerzo

### Metodología: Planning Poker con Fibonacci

**Secuencia de Fibonacci utilizada:** 1, 2, 3, 5, 8, 13, 21, 34, 55

**Significado de Story Points:**
- **1-2 puntos:** Tarea trivial, < 4 horas, sin incertidumbre
- **3-5 puntos:** Tarea simple, 1-2 días, baja incertidumbre
- **8-13 puntos:** Tarea compleja, 3-5 días, incertidumbre moderada
- **21-34 puntos:** Tarea muy compleja, 1-2 semanas, alta incertidumbre
- **55+ puntos:** Epic, debe dividirse en stories más pequeñas

---

### Resumen de Estimaciones - User Stories

| ID | User Story | Story Points | Esfuerzo Estimado | Riesgo |
|----|-----------|--------------|-------------------|--------|
| US-001 | Registro de Leads | 8 | 3-4 días | Bajo |
| US-002 | Conversión Lead → Oportunidad | 13 | 5-6 días | Medio |
| US-003 | Pipeline Kanban | 21 | 8-10 días | Medio-Alto |
| US-004 | Timeline de Actividades | 13 | 5-6 días | Bajo |
| US-005 | Dashboard de KPIs | 21 | 8-10 días | Medio |
| US-006 | Automatización Asignación | 13 | 5-6 días | Medio |
| US-007 | Reportes Personalizables | 21 | 8-10 días | Alto |
| US-008 | Integración Email | 34 | 12-15 días | Alto |
| US-009 | Scoring de Leads | 13 | 5-6 días | Medio |
| US-010 | App Móvil | 34 | 12-15 días | Alto |
| **TOTAL** | | **191 pts** | **72-88 días** | |

---

### Resumen de Estimaciones - Tickets de Trabajo (US-003)

| Ticket | Descripción | Story Points | Horas Estimadas | Rol Principal |
|--------|-------------|--------------|-----------------|---------------|
| TICKET-001 | Modelo de Datos Pipeline | 5 | 16-20h | Backend/DBA |
| TICKET-002 | API REST Endpoints | 8 | 24-32h | Backend |
| TICKET-003 | Componente Kanban Frontend | 13 | 40-52h | Frontend |
| TICKET-004 | Modal Validación Etapas | 5 | 16-20h | Frontend |
| TICKET-005 | WebSocket Tiempo Real | 8 | 24-32h | Full Stack |
| TICKET-006 | Testing E2E y Performance | 5 | 16-20h | QA/DevOps |
| **TOTAL US-003** | | **44 pts** | **136-176h** | |

**Nota:** El total de 44 puntos de tickets es mayor que los 21 puntos de la US porque los tickets incluyen tareas de testing, optimización y deuda técnica que no se contabilizan directamente en la estimación de la user story.

---

### Supuestos de la Estimación

1. **Velocidad del equipo:** 18-21 story points por sprint (2 semanas)
2. **Composición del equipo:**
   - 2 Backend developers (senior)
   - 2 Frontend developers (mid-level)
   - 1 Full Stack developer
   - 1 QA engineer
   - 1 UX designer (50% dedicación)
   - 1 Product Owner

3. **Horas por story point:** ~3-4 horas (basado en equipo de 4 devs)
4. **Buffer:** 20% adicional para imprevistos, bugs, y refactoring
5. **Disponibilidad:** 6 horas productivas por día por desarrollador

---

### Distribución de Esfuerzo por Rol (US-003)

```
Backend:         40% → ~70 horas  (TICKET-001, TICKET-002, parte de TICKET-005)
Frontend:        45% → ~80 horas  (TICKET-003, TICKET-004, parte de TICKET-005)
QA/Testing:      15% → ~25 horas  (TICKET-006)
```

---

### Riesgos que Afectan Estimación

| Riesgo | Impacto | Mitigación |
|--------|---------|------------|
| Librería drag & drop tiene bugs | +3-5 puntos | PoC temprano, tener plan B |
| WebSocket presenta challenges de escalabilidad | +5-8 puntos | Considerar SSE como fallback |
| Queries de pipeline muy lentas con gran volumen | +3-5 puntos | Profiling temprano, índices bien diseñados |
| Cambios en diseño UI durante desarrollo | +5-8 puntos | Validar diseños con usuarios antes de sprint |
| APIs externas (email) cambian/deprecan | +8-13 puntos | Capa de abstracción, monitorear changelogs |

---

### Planning Poker - Sesión de Estimación US-003

**Participantes:** Backend Lead (BL), Frontend Lead (FL), Full Stack (FS), QA (QA), PO

**Ronda 1:**
- BL: 21 pts → "La parte de WebSocket es compleja, APIs estándar pero queries de performance pueden ser tricky"
- FL: 34 pts → "Drag & drop con todas las validaciones y tiempo real es muy complejo, más el responsive"
- FS: 21 pts → "Es complejo pero manejable si usamos librerías buenas"
- QA: 21 pts → "Testing de drag & drop puede ser complicado pero viable"

**Discusión:**
- FL menciona que nunca implementaron drag & drop con tiempo real
- BL confirma que pueden usar librería madura (react-beautiful-dnd)
- Se acuerda hacer spike de 4 horas para validar approach técnico

**Ronda 2 (después de discusión):**
- BL: 21 pts
- FL: 21 pts (convencido por spike)
- FS: 21 pts
- QA: 21 pts

**Consenso: 21 Story Points** ✅

---

### Conclusión

El backlog está estimado con **191 story points totales**, de los cuales **110 puntos corresponden al MVP** (Must + Should Have). Con una velocidad estimada de 18-21 puntos por sprint, el **MVP se completaría en aproximadamente 6 sprints (12 semanas)**.

La **US-003 (Pipeline Kanban)** con sus **21 story points** representa aproximadamente **1 sprint completo** de trabajo para el equipo, desglosada en **6 tickets técnicos** que suman **136-176 horas** de esfuerzo total.

Las estimaciones consideran:
- Complejidad técnica de cada funcionalidad
- Dependencias entre componentes
- Incertidumbre y riesgos técnicos
- Tiempo de testing y QA
- Buffer para imprevistos

Se recomienda re-estimar después de cada sprint basándose en la velocidad real del equipo.
