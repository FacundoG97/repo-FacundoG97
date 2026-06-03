# Plan — <topic>

**Proyecto:** <subproyecto> — <descripción 1 línea>
**Fase:** 3 / Plan
**Predecesor:** [design.md](./design.md) (aprobado)
**Fecha:** <YYYY-MM-DD>
**Estado:** Pendiente de aprobación. NO ejecutar sin OK explícito.

---

## Resumen de implementación

<!-- 3-5 líneas: qué se va a tocar, qué orden, cuánto estimás (horas o días).
     Lectura de 30 segundos para entender el alcance. -->

---

## Pre-requisitos

<!-- Decisiones abiertas que vienen de design.md §"Preguntas abiertas" y que SÍ se zanjan acá.
     Validaciones manuales (muestreos, exports faltantes, credenciales) que hay que hacer ANTES de codear. -->

- [ ] Decisión sobre <X>: <opción elegida y razón>.
- [ ] Validación con muestreo: <qué se muestreó, qué confirmó>.
- [ ] <otra precondición>.

---

## Tareas (ordenadas)

<!-- Cada tarea: qué se hace, qué AC cubre, qué archivos toca, qué test agrega.
     Granularidad ~1-3 horas. Si una tarea es más grande, partirla en sub-tareas. -->

### T1 — <título>

- **Cubre AC:** AC-1, AC-11
- **Archivos:** `<subproyecto>/<archivo.py>`
- **Cambios:**
  - <bullet de qué se modifica>
  - <otro bullet>
- **Test nuevo:** `test_ac1_<descripcion>` en `<archivo_test.py>`
- **Verificación manual:** `<comando que confirma que anduvo>`

### T2 — <título>

- **Cubre AC:** AC-2
- **Archivos:** ...
- ...

---

## Matriz de cobertura AC → tareas

<!-- Para confirmar que cada AC tiene al menos una tarea que lo implementa.
     Si un AC quedó sin tarea, hay que agregar tarea o explicar por qué no aplica (gap). -->

| AC | Tareas | Test(s) | Estado |
|---|---|---|---|
| AC-1 | T1, T3 | test_ac1_* | ⏳ pendiente |
| AC-2 | T4 | test_ac2_* | ⏳ pendiente |
| AC-3 | T5 | test_ac3_* | ⏳ pendiente |
| AC-4 | T6 | (sin test — gap, ver justificación) | ⏳ pendiente |

<!-- Estados: ⏳ pendiente | 🟡 parcial | ✅ completo | ❌ bloqueado -->

---

## Riesgos y mitigaciones

<!-- Qué puede salir mal en la ejecución y cómo lo evitás o detectás antes. -->

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| <riesgo 1> | Baja/Media/Alta | Bajo/Medio/Alto | <qué hacés para mitigar> |

---

**Próximo paso:** si el plan está OK, empezar T1. Reportar al completar cada tarea (no en batch). Actualizar la matriz de cobertura a medida que cada tarea se completa.
