---
name: council
description: >-
  Conducts multi-perspective technical deliberations directly inside Antigravity
  by dispatching independent parallel subagents with distinct roles or models on
  architecture, debugging, or design decisions, and synthesizing Consensus,
  Divergence, and a calibrated Recommendation without external CLIs.
---

# Council (Deliberación Multi-Perspectiva en Antigravity)

Ejecuta consultas en paralelo con múltiples perspectivas independientes usando las herramientas nativas de Antigravity (`invoke_subagent` o `swarm`), para contrastar decisiones técnicas complejas y producir una síntesis calibrada sin depender de CLIs ni configuraciones externas.

## Cuándo usarla

- **Decisiones de arquitectura o diseño** con *trade-offs* reales (ej. SQL vs NoSQL, JWT vs sesiones, monolito vs servicios, *build vs buy*).
- **Bugs complejos o bloqueos** donde la primera hipótesis no explica todos los síntomas.
- **Revisiones de alto riesgo** (migraciones, seguridad, rendimiento crítico) donde conviene contrastar opiniones independientes antes de editar código.

---

## Flujo de Trabajo (4 Pasos)

### 1. Enmarcar la consulta con hechos
Antes de convocar al consejo, separa claramente:
- **Hechos observados:** código leído, logs, errores y restricciones reales del proyecto.
- **Suposiciones o incógnitas:** lo que aún no se ha verificado en ejecución o documentación.

### 2. Convocar el Consejo en paralelo (`invoke_subagent`)
Lanza de 2 a 3 subagentes independientes en paralelo con roles complementarios (sin que vean las respuestas de los demás en la primera ronda):
- **Arquitecto / Diseño:** evalúa escalabilidad, mantenibilidad, límites de módulos y acoplamiento.
- **Crítico Adversarial / Seguridad:** busca fallos ocultos, *edge cases*, deuda técnica y riesgos de seguridad.
- **Ingeniero Pragmático:** prioriza simplicidad, menor superficie de cambio y tiempo de entrega.

Si aporta diversidad, combina modelos disponibles (`pro`, `inherit`, `flash`) según la complejidad del rol.

### 3. Ronda de contraste (solo si hay divergencia crítica)
Si los subagentes llegan a conclusiones opuestas que cambian la implementación, envía una ronda breve de contraste pidiendo a cada uno refutar o validar la postura contraria con evidencia concreta del repositorio.

### 4. Síntesis Calibrada
Presenta el resultado final bajo esta estructura:

- **Consenso:** puntos donde coinciden las perspectivas.
- **Divergencia:** únicamente los desacuerdos que cambian la decisión técnica (ignora diferencias de estilo o redacción).
- **Recomendación:** una única recomendación clara y accionable, indicando qué verificar primero.

#### Reglas de calibración obligatorias
1. **Cautela ante unanimidad:** si todas las perspectivas coinciden, señálalo explícitamente y nombra la suposición principal sobre la que descansa el acuerdo (y que nadie verificó todavía en el sistema real).
2. **Sin falsa corroboración:** si dos roles usaron el mismo modelo base y coincidieron sin aportar evidencia nueva del código, trátalo como una sola línea de razonamiento, no como confirmación independiente.
3. **Transparencia de fallos:** si algún subagente falló o devolvió análisis incompleto, exclúyelo del consenso y repórtalo.
