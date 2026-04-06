# LTI ATS — Diseño de la primera versión (v1)

**Producto:** Applicant Tracking System (ATS) para la startup **LTI**  
**Alcance:** Investigación, casos de uso, modelo de datos, diseño de alto nivel y profundización C4  
**Idioma de entrega:** Español  

---

## 1. Investigación y análisis

### 1.1 Contexto y problema

Los departamentos de RR. HH. y el talento dedican gran parte del tiempo a tareas repetitivas (triaje de CV, coordinación de entrevistas, seguimiento del funnel) y a **fricción de comunicación** entre reclutadores y managers. Los ATS tradicionales cubren el registro de candidatos, pero suelen quedarse cortos en **colaboración en tiempo real**, **automatización accionable** y **asistencia de IA** integrada de forma segura y explicable.

### 1.2 Objetivos de producto (alineados con el brief)

| Pilar | Objetivo medible (orientativo v1) |
|--------|-----------------------------------|
| Eficiencia HR | Reducir tiempo de triaje inicial por vacante |
| Colaboración en tiempo real | Comentarios, @menciones y decisiones visibles sin salir del perfil del candidato |
| Automatizaciones | Reglas y disparadores (ej. cambio de etapa, notificaciones, tareas) |
| IA | Resúmenes, extracción estructurada, sugerencias de encaje y redacción asistida |

### 1.3 Hipótesis de valor

LTI puede diferenciarse si el ATS trata cada vacante como un **flujo colaborativo** (no solo un listado), con **presencia en tiempo real** y **IA como copiloto** (siempre con trazabilidad y control humano), más que como un "archivo de CVs".

---

## 2. Descripción breve del software LTI

**LTI ATS** es una plataforma cloud para gestionar el ciclo de contratación: creación de vacantes, captación de candidatos, pipeline por etapas, entrevistas, feedback e informes. Incorpora **salas de colaboración** por candidato o por vacante (comentarios en vivo, presencia, decisiones) y un **motor de automatizaciones** configurable. Un **módulo de IA** apoya la lectura de CVs, el matching frente al perfil del puesto y la generación de borradores (emails, descripciones), bajo políticas de privacidad y revisión humana.

### 2.1 Valor añadido

- **Menos herramientas paralelas:** comunicación y decisión dentro del mismo contexto del candidato.  
- **Automatización con gobernanza:** reglas explícitas, auditoría y permisos por rol.  
- **IA contextual:** entrena su utilidad en el texto del puesto, historial de la vacante y criterios definidos por la empresa.

### 2.2 Ventajas competitivas (mensaje para mercado)

1. **Colaboración en tiempo real nativa** frente a ATS centrados solo en almacenamiento.  
2. **Copiloto de IA acoplado al flujo** (triaje → entrevista → oferta), no como chat aislado.  
3. **Automatizaciones low-code** pensadas para equipos de HR sin dependencia de IT en cada cambio.  
4. **Experiencia unificada** para reclutador, hiring manager y, en medida controlada, candidato (portal).

---

## 3. Funciones principales

1. **Gestión de vacantes:** plantillas, descripción, equipo entrevistador, canales de publicación (enlaces, integraciones futuras).  
2. **Ingesta de candidatos:** formulario, CV (PDF/DOC), importación y deduplicación básica.  
3. **Pipeline kanban:** etapas configurables, arrastre, motivos de descarte, SLA por etapa (opcional v1+).  
4. **Perfil unificado del candidato:** timeline de eventos, adjuntos, notas privadas vs compartidas.  
5. **Colaboración en tiempo real:** comentarios, @menciones, indicadores de presencia, hilos por tema.  
6. **Entrevistas:** solicitud de disponibilidad, calendario integrado (integración externa en roadmap), guías de entrevista.  
7. **Automatizaciones:** triggers (nueva candidatura, cambio de etapa, inactividad), acciones (email, tarea, webhook).  
8. **IA:** resumen de CV, extracción de skills/experiencia, score de encaje explicado, borradores de mensajes.  
9. **Roles y permisos:** Admin HR, Reclutador, Hiring Manager, Entrevistador, Lector; permisos por vacante.  
10. **Informes:** embudo por vacante, tiempos por etapa, fuentes de candidatos.

---

## 4. Lean Canvas (modelo de negocio)

Representación en Mermaid como mapa de bloques (lectura: de izquierda a derecha, problema → solución → métricas / ventaja → canales / segmentos → costes / ingresos).

```mermaid
flowchart TB
  subgraph PROBLEMA["Problema"]
    P1["Triaje lento y manual"]
    P2["Falta de alineación reclutador–manager"]
    P3["Herramientas fragmentadas"]
  end

  subgraph SOLUCION["Solución"]
    S1["ATS con pipeline + colaboración en vivo"]
    S2["Automatizaciones configurables"]
    S3["IA copiloto con trazabilidad"]
  end

  subgraph METRICAS["Métricas clave"]
    M1["Tiempo hasta primera decisión"]
    M2["Tasa de respuesta manager"]
    M3["Adopción diaria activa"]
  end

  subgraph UVU["Propuesta de valor única"]
    U1["Contratar más rápido y alineado, con menos fricción"]
  end

  subgraph VENTAJA["Ventaja injusta (a construir)"]
    V1["Datos de uso + modelos de flujo HR"]
    V2["Integraciones y tiempo de valor"]
  end

  subgraph CANALES["Canales"]
    C1["Ventas B2B / partners"]
    C2["Contenido / demos"]
    C3["Outbound a mid-market"]
  end

  subgraph SEGMENTOS["Segmentos de clientes"]
    G1["Empresas 50–500 empleados"]
    G2["Equipos con hiring frecuente"]
  end

  subgraph COSTES["Estructura de costes"]
    K1["Infra cloud + IA"]
    K2["Producto e ingeniería"]
    K3["Soporte y éxito cliente"]
  end

  subgraph INGRESOS["Fuentes de ingresos"]
    R1["SaaS por asiento / módulos"]
    R2["Planes con IA usage-based"]
  end

  PROBLEMA --> SOLUCION
  SOLUCION --> UVU
  UVU --> SEGMENTOS
  CANALES --> SEGMENTOS
  METRICAS --> SOLUCION
  VENTAJA --> UVU
  COSTES --> INGRESOS
```

---

## 5. Tres casos de uso principales

### CU1 — Publicar vacante y gestionar candidaturas hasta el triaje inicial

**Actor principal:** Reclutador. **Actores secundarios:** Candidato (portal), Sistema (notificaciones).  
**Precondiciones:** Usuario con rol reclutador; empresa configurada.  
**Flujo principal:** Crear vacante → publicar/enlazar formulario → recibir candidaturas → IA genera resumen y score → reclutador mueve a etapa o descarta.  
**Postcondición:** Candidatos en pipeline con eventos auditables.

```mermaid
sequenceDiagram
  participant R as Reclutador
  participant S as LTI ATS
  participant C as Candidato
  participant AI as Servicio IA

  R->>S: Crear y publicar vacante
  C->>S: Enviar candidatura y CV
  S->>AI: Solicitar resumen y match
  AI-->>S: Resumen + score + factores
  S-->>R: Notificación nueva candidatura
  R->>S: Revisar perfil y mover etapa / descartar
  S-->>C: Email estado (configurable)
```

---

### CU2 — Colaboración en tiempo real entre reclutador y hiring manager

**Actor principal:** Reclutador. **Actor secundario:** Hiring Manager.  
**Precondiciones:** Manager asignado a la vacante; permisos de lectura/comentario.  
**Flujo principal:** Manager abre perfil del candidato → ve presencia del reclutador → comentarios en hilo → @mención → decisión (aprobar siguiente paso / solicitar más info).  
**Postcondición:** Decisión registrada en timeline; notificaciones entregadas.

```mermaid
sequenceDiagram
  participant HR as Reclutador
  participant M as Hiring Manager
  participant S as LTI ATS
  participant RT as Tiempo real (WS)

  HR->>S: Abrir candidato en vacante V
  M->>S: Abrir mismo candidato
  S-->>RT: Suscribir sala candidato+V
  RT-->>HR: Presencia de M
  RT-->>M: Presencia de HR
  M->>S: Comentario + @HR
  S->>RT: Propagar evento
  RT-->>HR: Notificación en vivo
  HR->>S: Marcar decisión (siguiente etapa)
  S-->>M: Actualización timeline
```

---

### CU3 — Automatización disparada por cambio de etapa

**Actor principal:** Administrador HR / Reclutador (según permiso). **Sistema:** Motor de automatización.  
**Precondiciones:** Regla activa para la vacante o plantilla global.  
**Flujo principal:** Definir regla "Si etapa = Entrevista técnica → crear tarea a Tech Lead + email candidato" → al mover tarjeta se ejecuta acción → registro en log de automatización.  
**Postcondición:** Tareas creadas y comunicaciones enviadas sin intervención manual repetitiva.

```mermaid
flowchart LR
  A["Cambio de etapa"] --> B{"¿Regla coincide?"}
  B -->|No| Z["Fin"]
  B -->|Sí| C["Evaluar condiciones extra"]
  C --> D["Encolar acciones"]
  D --> E["Email / Tarea / Webhook"]
  E --> F["Registrar auditoría"]
  F --> Z
```

---

## 6. Modelo de datos

### 6.1 Entidades, atributos y tipos (resumen v1)

| Entidad | Atributos (nombre : tipo) |
|---------|-----------------------------|
| **Organization** | id : UUID, name : string, plan_tier : enum, created_at : timestamp |
| **User** | id : UUID, org_id : UUID (FK), email : string, name : string, role : enum, status : enum |
| **Job** | id : UUID, org_id : UUID, title : string, description_md : text, status : enum, owner_user_id : UUID, created_at : timestamp |
| **PipelineStage** | id : UUID, job_id : UUID, name : string, position : int, is_terminal : boolean |
| **Candidate** | id : UUID, org_id : UUID, full_name : string, email : string, phone : string (nullable), source : string |
| **Application** | id : UUID, job_id : UUID, candidate_id : UUID, current_stage_id : UUID, status : enum, applied_at : timestamp |
| **ApplicationEvent** | id : UUID, application_id : UUID, type : enum, payload_json : jsonb, actor_user_id : UUID (nullable), created_at : timestamp |
| **Attachment** | id : UUID, application_id : UUID, file_url : string, mime_type : string, uploaded_at : timestamp |
| **Comment** | id : UUID, application_id : UUID, author_user_id : UUID, body_md : text, created_at : timestamp |
| **CommentMention** | comment_id : UUID, mentioned_user_id : UUID |
| **AutomationRule** | id : UUID, org_id : UUID, job_id : UUID (nullable), trigger : enum, conditions_json : jsonb, actions_json : jsonb, enabled : boolean |
| **AiInsight** | id : UUID, application_id : UUID, kind : enum, content_json : jsonb, model_version : string, created_at : timestamp |
| **Interview** | id : UUID, application_id : UUID, starts_at : timestamp, ends_at : timestamp, location_url : string, status : enum |

### 6.2 Relaciones (cardinalidad)

- Organization **1—N** User  
- Organization **1—N** Job, Candidate  
- Job **1—N** PipelineStage, Application  
- Candidate **1—N** Application (misma org; unique parcial job+candidate según regla de negocio)  
- Application **1—N** ApplicationEvent, Attachment, Comment, AiInsight, Interview  
- Comment **1—N** CommentMention  
- AutomationRule asociada a **Organization** y opcionalmente a **Job**

```mermaid
erDiagram
  ORGANIZATION ||--o{ USER : employs
  ORGANIZATION ||--o{ JOB : offers
  ORGANIZATION ||--o{ CANDIDATE : owns
  ORGANIZATION ||--o{ AUTOMATION_RULE : defines
  JOB ||--o{ PIPELINE_STAGE : contains
  JOB ||--o{ APPLICATION : receives
  CANDIDATE ||--o{ APPLICATION : submits
  APPLICATION }o--|| PIPELINE_STAGE : "current stage"
  APPLICATION ||--o{ APPLICATION_EVENT : logs
  APPLICATION ||--o{ ATTACHMENT : has
  APPLICATION ||--o{ COMMENT : has
  APPLICATION ||--o{ AI_INSIGHT : has
  APPLICATION ||--o{ INTERVIEW : schedules
  COMMENT ||--o{ COMMENT_MENTION : mentions
  USER ||--o{ COMMENT : writes
  JOB ||--o{ AUTOMATION_RULE : "optional scope"
```

---

## 7. Diseño de sistema de alto nivel

### 7.1 Visión arquitectónica

- **Cliente web** (SPA) para reclutadores y managers; **API REST/GraphQL** detrás de API Gateway con autenticación (OIDC/JWT).  
- **Servicios de dominio:** Vacantes y candidatos, Colaboración (comentarios + presencia), Automatizaciones (worker), **IA** (orquestación, prompts, límites de tokens), Notificaciones (email, in-app).  
- **Datos:** base relacional transaccional; almacenamiento de objetos para CVs; cola de mensajes para trabajos asíncronos (IA, emails, webhooks).  
- **Tiempo real:** WebSockets o servicio gestionado (ej. canal por `application_id`).  
- **Observabilidad:** trazas, métricas, logs de automatización y de llamadas a IA (sin almacenar datos sensibles innecesarios).

```mermaid
flowchart TB
  subgraph Clients["Clientes"]
    WEB["Web SPA"]
  end

  subgraph Edge["Borde"]
    GW["API Gateway + Auth"]
  end

  subgraph Core["Servicios núcleo"]
    JOBS["Vacantes y pipeline"]
    CAND["Candidatos y aplicaciones"]
    COLLAB["Colaboración y tiempo real"]
    AUTO["Motor de automatizaciones"]
    NOTIF["Notificaciones"]
    AI["Orquestador IA"]
  end

  subgraph Data["Datos y mensajería"]
    DB[(PostgreSQL)]
    OBJ[(Object storage CVs)]
    QUEUE[[Cola de trabajos]]
  end

  WEB --> GW
  GW --> JOBS
  GW --> CAND
  GW --> COLLAB
  GW --> AUTO
  GW --> NOTIF
  GW --> AI
  JOBS --> DB
  CAND --> DB
  CAND --> OBJ
  COLLAB --> DB
  AUTO --> QUEUE
  AI --> QUEUE
  NOTIF --> QUEUE
  QUEUE --> NOTIF
  QUEUE --> AI
```

---

## 8. Diagrama C4 — Profundidad en el componente **Orquestador IA**

Se elige el **Orquestador IA** porque concentra riesgos (privacidad, calidad, coste) y dependencias (modelos, colas, almacenamiento de insights).

### 8.1 C4 Container (recorte del sistema)

```mermaid
C4Container
  title Contenedores LTI ATS — foco en IA
  Person(hr, "Reclutador", "Gestiona vacantes y candidatos")
  System_Boundary(sys, "LTI ATS") {
    Container(web, "Web App", "SPA", "UI pipeline y perfil")
    Container(api, "API Core", "Servicio", "Dominio vacantes/candidatos")
    Container(ai, "Orquestador IA", "Servicio", "Resúmenes, match, borradores")
    ContainerDb(db, "Base de datos", "PostgreSQL", "Datos transaccionales")
    ContainerQueue(q, "Cola", "Message broker", "Jobs asíncronos")
  }
  System_Ext(llm, "Proveedor LLM", "API de modelo de lenguaje")
  Rel(hr, web, "Usa")
  Rel(web, api, "HTTPS/JSON")
  Rel(api, ai, "Solicita insights / jobs")
  Rel(ai, q, "Publica/consume")
  Rel(ai, db, "Lee/escribe AiInsight")
  Rel(ai, llm, "Prompts con PII minimizada")
```

### 8.2 C4 Component (interior del Orquestador IA)

```mermaid
C4Component
  title Componentes — Orquestador IA
  Container_Boundary(ai, "Orquestador IA") {
    Component(api_ia, "API interna IA", "REST/gRPC", "Endpoints para encolar y consultar estado")
    Component(orch, "Job orchestrator", "Código", "Ensambla contexto y políticas")
    Component(redact, "PII redaction", "Código", "Minimiza datos al LLM")
    Component(prompt, "Prompt templates", "Código", "Versionado de prompts")
    Component(cache, "Result cache", "Código/Redis", "Evita recomputar mismos inputs")
    Component(audit, "Audit logger", "Código", "Registro de uso y errores")
  }
  ContainerDb(db, "PostgreSQL", "SQL", "AiInsight, metadatos")
  ContainerQueue(q, "Message broker", "Queue", "Jobs")
  System_Ext(llm, "LLM API", "HTTPS")
  Rel(api_ia, orch, "Invoca")
  Rel(orch, redact, "Usa")
  Rel(orch, prompt, "Usa")
  Rel(orch, cache, "Lee/Escribe")
  Rel(orch, q, "Encola inferencia")
  Rel(orch, llm, "Inferencia")
  Rel(orch, db, "Persiste AiInsight")
  Rel(orch, audit, "Registra")
```

### 8.3 Notas de implementación (para el equipo)

- **Minimización de PII:** enviar al modelo solo fragmentos necesarios (p. ej. texto extraído del CV, no metadatos personales irrelevantes).  
- **Explicabilidad:** guardar en `AiInsight.content_json` factores del score (skills coincidentes, lagunas).  
- **Human-in-the-loop:** la IA sugiere; el reclutador confirma cambios de etapa o mensajes al candidato.  
- **Coste y límites:** cola con prioridad, rate limiting por organización, caché por hash de documento.

---

## 9. Roadmap sugerido (fuera del alcance estricto del ejercicio)

1. **MVP:** vacantes, aplicaciones, pipeline, comentarios, emails básicos, IA solo resumen.  
2. **v1.1:** presencia en tiempo real, menciones, automatizaciones simples.  
3. **v1.2:** webhooks, informes avanzados, integraciones calendario.

---

## 10. Referencias internas

- Brief y fases del ejercicio: `ReadMe.md` del repositorio del módulo **AI4Devs-design-1-202602-Seniors**.
