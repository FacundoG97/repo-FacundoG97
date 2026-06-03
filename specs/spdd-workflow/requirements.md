# Requirements — SPDD Workflow

**Proyecto:** repo-FacundoG97 — crear workflow de Spec-Driven Development reutilizable a nivel repo madre
**Fase:** 1 / Requirements
**Fecha:** 2026-06-03
**Estado:** Pendiente de aprobación. NO avanzar a diseño sin OK explícito.

---

## Problema

Hoy `coquitos/specs/scraper-hardening/` demostró que el approach Spec-Driven Development (SPDD) funciona: el spec del scraper tiene problema claro, user stories, AC con thresholds numéricos, decisiones numeradas, trade-offs explícitos. Pero ese workflow vive solo dentro de Coquitos como práctica ad-hoc, sin formalización.

Resultado:

1. **El próximo sub-proyecto del repo (dashboards, otro scraper, agente, lo que sea) arranca de cero.** No hay template, no hay convención de naming, no hay reglas explícitas de cuándo aplicar SPDD vs prompt directo. Cada vez se reinventa.
2. **La trazabilidad AC ↔ código ↔ test es implícita.** Cuando se implemente scraper-hardening, no hay forma definida de saber qué función cumple qué AC, o qué test cubre qué requisito. Auditoría = leer el código y deducir.
3. **No hay regla escrita sobre cuándo escribir spec vs ir directo.** El criterio vive en mi cabeza. Si lo automatizo o lo delego a Claude, tengo que externalizarlo.

El artículo "Prompt Engineering vs Spec Engineering" (Fran Soto, ago 2025) formaliza estos principios: specs como artefactos versionados junto al código, traceability links entre tasks/commits/tests, decisión consciente de cuándo aplicar cada approach. Este workflow toma esos principios y los aterriza al repo personal.

---

## User Stories

**US-1 — Arrancar specs nuevos sin reinventar estructura.**
Como Facu (dueño del repo), quiero que al empezar un proyecto nuevo dentro del repo madre tenga templates listos para `requirements.md`, `design.md` y `plan.md`, para no reinventar la estructura cada vez ni perder consistencia entre proyectos.

**US-2 — Reglas escritas y descubribles sobre cuándo aplicar SPDD.**
Como Facu (y como Claude trabajando en este repo), quiero un doc canónico (`SPDD.md`) que diga cuándo escribir spec primero, cuándo ir directo a código, dónde viven los specs, cómo se nombran. Para que la decisión no dependa de mi memoria ni quede a interpretación.

**US-3 — Trazabilidad inversa AC ↔ código ↔ test con grep.**
Como auditor (yo mismo dentro de 6 meses, o Claude haciendo cambios), quiero poder ejecutar `grep -rn "AC-1" <subproyecto>/` y encontrar en un solo comando: el AC en el spec, las funciones que lo implementan, los tests que lo cubren, las tareas del plan que lo referencian. Sin matrices manuales que se desincronizan.

**US-4 — Claude lee las reglas automáticamente.**
Como usuario de Claude Code en este repo, quiero que el CLAUDE.md raíz mencione el workflow SPDD y dónde está `SPDD.md`, para que Claude lo lea sin que yo se lo recuerde en cada sesión.

**US-5 — El workflow es opcional para tareas chicas.**
Como Facu, quiero que SPDD aplique solo a trabajo no-trivial (features nuevas, refactors >100 líneas, scrapers, APIs). Para bugs puntuales, ajustes cosméticos, exploración, ir directo sin spec. La regla tiene que estar escrita para no caer en overengineering.

---

## Acceptance Criteria

### AC-1 — Estructura de archivos creada

Después de implementar este workflow, existen estos archivos en `repo-FacundoG97/`:

- `SPDD.md` — reglas del workflow (~150-200 líneas)
- `templates/spdd/README.md` — explica que son templates, no docs activos
- `templates/spdd/01-requirements.template.md`
- `templates/spdd/02-design.template.md`
- `templates/spdd/03-plan.template.md`
- `CLAUDE.md` — editado con 3 líneas referenciando `SPDD.md`

**Verificación:** `ls repo-FacundoG97/templates/spdd/` muestra 4 archivos. `grep "SPDD" repo-FacundoG97/CLAUDE.md` retorna ≥1 hit.

### AC-2 — Reglas de cuándo aplicar SPDD escritas

`SPDD.md` contiene una sección "Cuándo aplicar SPDD vs prompt directo" con:

- Tabla de criterios (líneas de código, # archivos, criticidad, audiencia).
- Mínimo 5 ejemplos concretos de cada lado (qué amerita spec, qué no).
- Anti-patrones explícitos: "voy a escribir spec mientras codeo" (NO), "esto es chico no hace falta spec" (ver caso por caso), "cambio el AC mientras implemento" (STOP).

**Verificación:** lectura humana. La regla "si dudás, ¿spec o no?" debe responderse leyendo esa sección.

### AC-3 — Templates usables sin contexto adicional

Los 3 templates en `templates/spdd/` tienen:

- Header completo: nombre del campo, fecha, estado, gate de aprobación.
- Secciones obligatorias con placeholders `<topic>`, `<YYYY-MM-DD>`, `<subproyecto>`.
- Comentarios HTML `<!-- -->` que guían qué escribir en cada sección (no quedan en render).
- "Próximo paso" al final que refuerza el gate manualmente.

**Verificación:** copiar un template a un directorio nuevo, reemplazar placeholders, debe quedar un spec válido sin tener que abrir `SPDD.md` para entender estructura.

### AC-4 — Convención de trazabilidad documentada y demostrada

`SPDD.md §4 Trazabilidad` documenta:

- Regla 1: docstring con `AC-N[, AC-M]: <descripción>` en función principal.
- Regla 2: tests nombrados `test_ac<N>_<descripcion_snake>`.
- Regla 3: `grep -rn "AC-N" <subproyecto>/` retorna ≥3 hits (spec + código + test) cuando hay implementación.
- Regla 4: cómo manejar cuando un AC cambia (grep, actualizar, eventual Changelog).
- Regla 5: AC con múltiples implementaciones — TODAS llevan el tag.

**Verificación:** ejemplo concreto con `parse_total_ar` está en `SPDD.md`. Cuando se implemente scraper-hardening, `grep -rn "AC-1" coquitos/` debe retornar ≥4 hits.

### AC-5 — CLAUDE.md raíz menciona el workflow sin duplicar contenido

`repo-FacundoG97/CLAUDE.md` tiene una sección "Spec-Driven Development" de máximo 5 líneas que:

- Apunta a `SPDD.md` como fuente de verdad.
- Menciona el trigger principal: features nuevas, refactors >100 líneas, scrapers, APIs.
- Menciona la excepción: tareas chicas van directo.
- NO duplica el contenido de `SPDD.md` (no copia tablas, no repite reglas).

**Verificación:** `wc -l` de la sección debe dar ≤5 líneas de contenido.

### AC-6 — Dogfooding: este workflow se aplica a sí mismo

El propio diseño del workflow SPDD vive en `repo-FacundoG97/specs/spdd-workflow/` con `requirements.md` + `design.md` antes de escribir cualquier archivo de implementación. Esto demuestra que el workflow funciona y deja un ejemplo concreto de un spec real (chico, pero real) en el repo.

**Verificación:** existen `specs/spdd-workflow/requirements.md` y `specs/spdd-workflow/design.md` con fecha 2026-06-03, ambos con header "Estado: aprobado" antes de que se haya creado un solo archivo de `templates/spdd/`.

---

## Fuera de scope

- **Migrar specs existentes al nuevo formato.** `coquitos/specs/scraper-hardening/` ya está en formato 99% compatible con los templates nuevos; no se retrofiteca. Si después de implementar scraper-hardening detecto inconsistencias, las arreglo puntuales, no en bulk.
- **Hooks de Claude Code que enforcen el workflow.** Considerado en enfoque C (descartado): hooks PreToolUse que bloqueen `Write` sobre `*.py` si no hay `plan.md` aprobado. Decisión: empezar con docs solos, escalar a enforcement solo si la disciplina se cae.
- **Script `new-spec.sh`** que automatice copy + sed de templates. Considerado en enfoque B (descartado): suma ~15 min de trabajo y velocidad al arranque, pero el user prefirió enfoque A minimalista.
- **Templates para TS/JS/otros lenguajes.** Hoy todo es Python. Se mencionará en `SPDD.md` que la convención se traduce a JSDoc para JS/TS, pero sin templates específicos hasta que aparezca un sub-proyecto que los necesite.
- **Versionado semántico de specs (semver).** Cambios en specs se trackean vía git + Changelog opcional al final del doc. Overhead de semver no se justifica para un repo personal.
- **Skill custom de Claude Code** (`/new-spec`) que arme la estructura. Idem hooks: enfoque C descartado.
- **Integración con superpowers skills** (`writing-plans`, `executing-plans`). El user prefirió flujo propio de 3 fases. Si en el futuro quiere converger, plan.md puede formatearse compatible con `writing-plans` sin tocar requirements ni design.
- **Aplicar SPDD a tareas del trabajo en Globant.** El repo es personal. Si la convención del trabajo es distinta (dbt models en Databricks), no se mezcla.

---

## Notas para fase de diseño (no decidir acá)

- Formato exacto de cada sección dentro de los 3 templates: cuántas sub-secciones, qué tan rígido el header. Borrador en sección 3 del brainstorming.
- Contenido exacto de `SPDD.md`: tabla de criterios SPDD vs prompt, 5 ejemplos concretos. Borrador en sección 2 del brainstorming.
- Decidir si el `SPDD.md` incluye también la **historia/motivación** (link al artículo de Fran Soto) o solo las reglas operativas. Recomendación: motivación corta arriba, reglas debajo.
- Decidir si el dogfooding (AC-6) incluye también `plan.md` del workflow o solo requirements + design (porque la "implementación" son los 6 archivos a crear, que pueden listarse directo sin plan formal).

---

**Próximo paso:** revisar este doc. Si está OK, avanzar a `design.md` (fase 2). Si hay cambios, iterar acá antes.
