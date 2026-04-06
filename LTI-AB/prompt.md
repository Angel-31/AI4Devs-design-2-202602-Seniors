# Prompt — User stories LTI ATS (design-2)

## Contexto y fuentes

Este material se alinea con el brief del ejercicio en el módulo **AI4Devs-design-1-202602-Seniors**: LTI es una startup que construye el **ATS (Applicant Tracking System)** del futuro, priorizando **eficiencia de RR. HH.**, **colaboración en tiempo real entre reclutadores y managers**, **automatizaciones** y **asistencia de IA** en el flujo de contratación.

El diseño detallado (casos de uso, modelo de datos, arquitectura, C4 del orquestador IA) está en el documento hermano de esta carpeta:

- [LTI-AB.md](./LTI-AB.md)

Versión canónica del mismo diseño en el módulo anterior:

- `AI4Devs-design-1-202602-Seniors/LTI-AB/LTI-AB.md`

---

## User story 1 — Reclutador: triaje asistido por IA sin salir del pipeline

**Como** reclutador de talento,  
**quiero** publicar una vacante, recibir candidaturas con CV y ver en el perfil de cada candidatura un **resumen generado por IA**, un **score de encaje explicado** (factores visibles) y el **timeline auditable** de acciones,  
**para** reducir el tiempo de triaje inicial, decidir con criterio si avanzar o descartar, y mantener trazabilidad sin depender de hojas de cálculo ni herramientas paralelas.

**Criterios de aceptación (orientativos)**

1. Dado un usuario con rol **Reclutador**, puede crear/publicar una vacante y asociar un canal de captación (formulario/enlace) según lo definido en el producto.
2. Cuando un **Candidato** envía candidatura y CV, el sistema encola/procesa la **IA** y muestra al reclutador **resumen**, **match/score** y **explicación breve** (p. ej. skills alineadas vs lagunas), coherente con `AiInsight` y human-in-the-loop (la IA sugiere; el humano confirma movimientos o mensajes).
3. El reclutador puede **mover la aplicación en el pipeline** o **descartar con motivo**, y cada cambio queda registrado como evento en el **timeline** del candidato.
4. Las comunicaciones de estado al candidato (p. ej. email) son **configurables** según políticas de la organización, sin enviar datos innecesarios ni contradecir la revisión humana.

**Personas / necesidad cubierta:** Reclutador — eficiencia HR, IA integrada en el flujo (no chat aislado), gobernanza y auditoría.

---

## User story 2 — Hiring manager: alineación en vivo con el reclutador sobre un candidato

**Como** hiring manager asignado a una vacante,  
**quiero** abrir el **mismo perfil de candidato** que el reclutador, ver **presencia** (quién está revisando), participar en **comentarios en hilo**, usar **@menciones** al reclutador y registrar una **decisión** (aprobar siguiente paso, pedir más información),  
**para** alinear criterios en tiempo real, reducir idas y venidas por email y tomar decisiones visibles para todo el equipo en el contexto del candidato.

**Criterios de aceptación (orientativos)**

1. Dado un **Hiring Manager** con permisos de lectura/comentario sobre la vacante, puede abrir una **Application** con ver **perfil unificado**, **adjuntos** y **timeline**.
2. Si el reclutador y el manager están simultáneamente en el mismo candidato+vacante, el sistema muestra **indicadores de presencia** vía canal en tiempo real (p. ej. WebSocket), sin revelar más información de la necesaria.
3. El manager puede publicar **comentarios** con mención `@reclutador` (o usuario concreto); el receptor recibe **notificación en vivo** o según reglas de notificación.
4. Las decisiones explícitas (p. ej. “aprobar paso a entrevista”, “solicitar más datos”) quedan **persistidas en el timeline** y son visibles según **roles y permisos** (notas privadas vs compartidas cuando aplique).

**Personas / necesidad cubierta:** Hiring Manager (y en sinergia el Reclutador) — colaboración en tiempo real, menos fragmentación de herramientas, alineación reclutador–manager del brief.

---

## Prompt reutilizable (para asistente de IA)

Usa el fichero [LTI-AB.md](./LTI-AB.md) como fuente de verdad sobre dominio, entidades y casos de uso CU1–CU3. Partiendo del brief de LTI en **AI4Devs-design-1-202602-Seniors/ReadMe.md**, elabora o refina historias de usuario, criterios de aceptación y pruebas, respetando roles (Admin HR, Reclutador, Hiring Manager, Entrevistador, Lector, Candidato) y los pilares: eficiencia HR, colaboración en vivo, automatizaciones e IA con trazabilidad y control humano.
