# Design — <topic>

**Proyecto:** <subproyecto> — <descripción 1 línea>
**Fase:** 2 / Design
**Predecesor:** [requirements.md](./requirements.md) (aprobado)
**Fecha:** <YYYY-MM-DD>
**Estado:** Pendiente de aprobación. NO escribir código sin OK explícito.

---

## Alcance de este doc

<!-- Listar las áreas/decisiones que cubre el design. Y las que NO (out of scope, se ven en plan).
     Ayuda al revisor a saber qué esperar y qué no esperar. -->

Cubre:

1. <área 1>
2. <área 2>
3. ...

NO cubre (out of scope para este doc; se decide en fase 3 / plan):

- <cosa 1>
- <cosa 2>

---

## 1. <Área 1>

<!-- Por cada área del diseño, repetir el patrón:
     - Problema concreto (qué hay que resolver)
     - Decisión + algoritmo / pipeline (qué se propone)
     - Trade-offs considerados (tabla con alternativas y razones de descarte)
     - Decisión final + razón resumida -->

### 1.1 Problema concreto

<!-- Una o dos frases que ancla el problema técnico. -->

### 1.2 Decisión propuesta

<!-- El diseño en sí. Diagramas ASCII si ayuda. Pseudocódigo si hace falta.
     Mantener el foco en la decisión, no en la implementación línea por línea. -->

### 1.3 Trade-offs considerados

| Opción | Pros | Contras |
|---|---|---|
| **<Opción elegida>** | ... | ... |
| <Alternativa descartada> | ... | ... |

### 1.4 Decisión final

<!-- 1-2 frases. Linkea a la tabla de decisiones del final del doc (D1, D2, ...). -->

---

## 2. <Área 2>

...

---

## Decisiones tomadas (resumen ejecutivo)

<!-- Tabla con todas las decisiones que tomaste en este design. Cada una con link a la sección.
     Sirve para revisión rápida y para que plan.md las pueda referenciar sin re-leer todo. -->

| # | Decisión | Sección |
|---|---|---|
| D1 | <decisión en 1 línea> | §1.4 |
| D2 | <decisión en 1 línea> | §2.4 |

---

## Preguntas abiertas para fase de plan

<!-- No bloquean este design. Se zanjan en plan.md. Listar acá lo que quedó sin decidir
     pero que afecta cómo se implementa. -->

1. <pregunta 1 que se decide en plan>
2. <pregunta 2>

---

**Próximo paso:** si el design está OK, avanzar a `plan.md` (fase 3). Si hay cambios, los itero acá antes.
