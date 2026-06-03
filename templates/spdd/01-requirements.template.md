# Requirements — <topic>

**Proyecto:** <subproyecto> — <descripción 1 línea de qué se modifica o crea>
**Fase:** 1 / Requirements
**Fecha:** <YYYY-MM-DD>
**Estado:** Pendiente de aprobación. NO avanzar a diseño sin OK explícito.

---

## Problema

<!-- Qué está roto/falta hoy. Concreto, con números si se puede. NO solución todavía.
     Listar consecuencias operativas si son relevantes (qué se rompe, a quién afecta).
     1-3 párrafos máximo. -->

---

## User Stories

<!-- Formato: "Como <rol>, quiero <X>, para <Y>."
     Cada US debe ser independiente y testeable. Mínimo 3, máximo ~6. -->

**US-1 — <título corto>.**
Como <rol>, quiero <qué>, para <por qué>.

**US-2 — <título corto>.**
...

---

## Acceptance Criteria

<!-- AC-N. Cada uno verificable con un test concreto (manual o automatizado).
     Thresholds numéricos cuando aplique. Sin ambigüedad. -->

### AC-1 — <título>

- <comportamiento esperado, paso por paso si hace falta>
- **Threshold:** <número concreto si aplica, ej "diff < 0.5%">
- **Fail mode:** <qué pasa si no se cumple — log, exit code, retry, etc.>
- **Verificación:** <comando o procedimiento para chequear que se cumple>

### AC-2 — <título>

...

---

## Fuera de scope

<!-- Listar EXPLÍCITO lo que NO se hace en este spec. Evita scope creep en design y plan.
     Incluir la razón si no es obvia ("X se mantiene porque Y"). -->

- **<cosa que NO se hace>.** <razón si no es obvia.>
- **<otra cosa que NO se hace>.**

---

## Notas para fase de diseño (no decidir acá)

<!-- Preguntas abiertas que se zanjan en design.md, NO en requirements.
     Sirve para que el design tenga una agenda clara al arrancar. -->

- ¿<pregunta 1>?
- ¿<pregunta 2>?

---

**Próximo paso:** revisar este doc. Si está OK, avanzar a `design.md` (fase 2). Si hay cambios, iterar acá antes.
