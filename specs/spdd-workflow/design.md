# Design — SPDD Workflow

**Proyecto:** repo-FacundoG97 — workflow de Spec-Driven Development a nivel repo madre
**Fase:** 2 / Design
**Predecesor:** [requirements.md](./requirements.md) (aprobado)
**Fecha:** 2026-06-03
**Estado:** Pendiente de aprobación. NO escribir archivos del workflow sin OK explícito.

---

## Alcance de este doc

Cubre las 5 áreas decididas durante el brainstorming (todas aprobadas en sesión):

1. **Estructura de archivos** del workflow en el repo madre.
2. **Contenido de `SPDD.md`** (las reglas operativas: cuándo aplicar, naming, gates, anti-patrones).
3. **Contenido de los 3 templates** (`01-requirements`, `02-design`, `03-plan`) + `README.md` del directorio.
4. **Update de `CLAUDE.md` raíz** (3 líneas que apuntan al workflow).
5. **Convención de trazabilidad** AC ↔ código ↔ test con ejemplos concretos.

**Fuera de scope para este doc:** orden exacto de creación de archivos, validación post-creación, integración con tests automatizados. Eso va en `plan.md`.

---

## 1. Estructura de archivos

### 1.1 Layout final

```
repo-FacundoG97/
├── CLAUDE.md                              ← EDITAR (agregar 3 líneas al final)
├── SPDD.md                                ← CREAR (reglas operativas)
├── specs/
│   └── spdd-workflow/                     ← este meta-spec (dogfooding, AC-6)
│       ├── requirements.md                ← creado en fase 1
│       └── design.md                      ← este archivo
└── templates/
    └── spdd/
        ├── README.md                      ← CREAR (qué son estos archivos)
        ├── 01-requirements.template.md    ← CREAR
        ├── 02-design.template.md          ← CREAR
        └── 03-plan.template.md            ← CREAR
```

**Total:** 5 archivos a crear, 1 a editar. Más los 2 docs de este meta-spec (ya creados en fase 1 y 2 respectivamente).

### 1.2 Decisiones de ubicación

| Decisión | Por qué | Alternativa descartada |
|---|---|---|
| `templates/spdd/` en raíz, no `coquitos/templates/` | Workflow es del repo madre (D2 del brainstorming), no de un sub-proyecto | `coquitos/templates/` — acopla el workflow a Coquitos |
| `SPDD.md` en raíz, no `docs/SPDD.md` | Visibilidad máxima al abrir el repo. Sigue patrón de `CLAUDE.md`, `README.md` | `docs/SPDD.md` — entierra el archivo |
| `specs/<feature>/` para futuros sub-proyectos, NO `specs/<subproyecto>/<feature>/` | Cada sub-proyecto maneja sus specs en `<subproyecto>/specs/<feature>/`. La raíz `specs/` queda solo para specs que abarcan el repo madre (como este) | `specs/<subproyecto>/<feature>/` en raíz — duplica jerarquía y obliga a cruzar directorios |
| `templates/spdd/README.md` separado | Cualquiera que entre a `templates/spdd/` entiende sin tener que buscar `SPDD.md` | Sin README — confunde si los `.template.md` son docs activos |

### 1.3 Naming de archivos en `templates/spdd/`

Los templates llevan sufijo `.template.md` (no `template-01.md` ni `requirements-template.md`) por estas razones:

- Prefijo numérico `01-`, `02-`, `03-` ordena alfabéticamente = orden cronológico del flujo. Útil con `ls`.
- Sufijo `.template.md` deja claro que el archivo final pierde el sufijo al copiarse. `cp 01-requirements.template.md /destino/requirements.md` — el destino queda con nombre limpio.
- Markdown extension preserva sintaxis highlighting en editores.

---

## 2. Contenido de `SPDD.md`

### 2.1 Estructura del doc (7 secciones)

| # | Sección | Contenido | Largo aprox |
|---|---|---|---|
| 1 | Cuándo aplicar SPDD vs prompt directo | Tabla de criterios + 5 ejemplos por lado | ~30 líneas |
| 2 | Estructura de un spec | Ubicación, 3 docs, gate entre fases (frase exacta) | ~20 líneas |
| 3 | Convención de naming | Folders kebab-case, AC IDs, tests, comentarios | ~25 líneas |
| 4 | Trazabilidad AC ↔ código ↔ test | 5 reglas con ejemplos concretos (parse_total_ar) | ~50 líneas |
| 5 | Versioning del spec | Commits + Changelog opcional para cambios mayores | ~15 líneas |
| 6 | Anti-patrones | Qué NO hacer, con razones | ~20 líneas |
| 7 | Referencia al template | Cómo arrancar un spec nuevo (cp + rename) | ~10 líneas |

**Total estimado:** 150-200 líneas. Header de motivación al principio (~10 líneas, link al artículo de Fran Soto).

### 2.2 Tabla de criterios SPDD vs prompt (sección 1)

| Criterio | Spec primero (SPDD) | Prompt directo |
|---|---|---|
| Líneas de código estimadas | >100 | <50 |
| # de archivos tocados | >2 | 1-2 |
| Criticidad para el negocio | Alta (data integrity, dinero) | Baja (UI cosmético, log msg) |
| Audiencia | Yo + Claude + futuro yo en 6 meses | Solo yo, ahora |
| Reversibilidad | Difícil (migrations, refactors estructurales) | Fácil (un commit revierte) |
| Riesgo de "se rompe sin que me entere" | Alto (scrapers, syncs, parsers) | Bajo (helpers, scripts one-off) |

**Regla agregada:** si 3+ criterios apuntan a SPDD, escribir spec primero. Si 4+ apuntan a prompt directo, ir directo. Caso ambiguo (mitad y mitad): preferir SPDD — el costo de escribir un spec malo es menor que el costo de implementar algo mal.

### 2.3 Cinco ejemplos concretos (sección 1, segunda mitad)

**Amerita SPDD:**
- Nuevo scraper para una fuente externa (Franquify-like).
- Refactor del esquema de dedup en `franquify_sync.py`.
- Pipeline de transformación de datos con >2 pasos.
- Implementar un nuevo módulo de reconcile (AC-1 a AC-11 del scraper-hardening).
- Cambiar la forma en que el sync sube a Google Sheets (auth, batch size, error handling).

**NO amerita SPDD (prompt directo):**
- Fix typo en un log message.
- Cambiar nombre de variable que se usa en 1 lugar.
- Agregar un print de debug.
- Modificar threshold de un AC ya implementado (es un commit puntual al código + al spec, no requiere re-spec).
- Exploración tipo "¿qué pasa si pruebo X?" antes de saber qué querés.

### 2.4 Anti-patrones (sección 6)

| Anti-patrón | Por qué es malo | Qué hacer en su lugar |
|---|---|---|
| "Voy a escribir el spec mientras codeo" | El spec sirve para alinear ANTES. Escribirlo después es documentación, no spec. | Detener código, escribir spec, gate, retomar. |
| "Esto es chico, no hace falta spec" (sin chequear criterios) | A veces lo "chico" es engañoso (un cambio de threshold de 0.5% a 1% puede romper toda la reconciliación) | Pasar por la tabla de criterios §1. Si dudás, escribilo en 5 min. |
| "Cambio el AC mientras implemento" | Invalida la trazabilidad y el contrato. Si lo necesitás cambiar, hay info nueva que el spec no contemplaba. | STOP. Volver a `requirements.md`, actualizar AC con razón, re-aprobar, retomar. |
| Comentarios sin AC ID (`# parser de Total`) | El nombre de la función ya lo dice. Sin valor. | Solo comentar AC ID (`AC-1, AC-11: ...`) o WHY no-obvio. |
| Tests sin prefijo `test_acN_` | Rompe la auditoría inversa con grep. | Renombrar tests al subir. Si un test cubre ≥2 AC, usar el más específico en el nombre y listar todos en docstring. |

---

## 3. Contenido de los 3 templates

### 3.1 Secciones obligatorias en cada template

**`01-requirements.template.md`** (~80 líneas en blanco):
- Header (proyecto, fase, fecha, estado). **Sin campo `Predecesor`** — es la primera fase.
- Problema (1-2 párrafos, con números si aplica).
- User Stories (US-N format).
- Acceptance Criteria (AC-N format, con threshold numérico cuando aplique).
- Fuera de scope (lista explícita).
- Notas para fase de diseño (preguntas abiertas que se zanjan en design).
- Próximo paso (frase exacta que refuerza el gate).

**`02-design.template.md`** (~100 líneas en blanco):
- Header (proyecto, fase, fecha, estado) + campo `Predecesor: [requirements.md](./requirements.md) (aprobado)`.
- Alcance de este doc (qué cubre, qué no).
- Áreas del diseño (1, 2, 3... cada una con problema/decisión/trade-offs).
- Decisiones tomadas (tabla resumen D1, D2, ... con link a sección).
- Preguntas abiertas para fase de plan.
- Próximo paso.

**`03-plan.template.md`** (~80 líneas en blanco):
- Header (proyecto, fase, fecha, estado) + campo `Predecesor: [design.md](./design.md) (aprobado)`.
- Resumen de implementación (3-5 líneas: scope, orden, estimación).
- Pre-requisitos (decisiones abiertas de design.md que SÍ se zanjan acá).
- Tareas ordenadas (T1, T2... cada una con: cubre AC, archivos, cambios, test nuevo, verificación).
- Matriz de cobertura AC → tareas (confirma que ningún AC quedó huérfano).
- Riesgos y mitigaciones.
- Próximo paso.

### 3.2 Mecanismo de guía: comentarios HTML

Cada sección del template tiene un comentario HTML al principio que guía qué escribir:

```markdown
## Problema
<!-- Qué está roto/falta hoy. Concreto, con números si se puede. NO solución todavía. -->
```

**Por qué HTML comments y no inline `[describir aquí]`:**

| Opción | Pros | Contras |
|---|---|---|
| **HTML comments (`<!-- -->`)** | No renderizan en GitHub/Markdown preview. Se ven al editar. Limpieza automática del doc final | Si alguien no los ve y borra el contenido sin agregar, quedan vacíos |
| Inline `[describir aquí]` | Visible en cualquier viewer | Hay que limpiarlos al editar; si se olvida, queda basura en el render |
| Sin guía | Doc más limpio | Hay que abrir `SPDD.md` para entender qué va en cada sección |

**Decisión:** HTML comments. Compromiso entre guía y limpieza. Los placeholders `<topic>`, `<YYYY-MM-DD>`, `<subproyecto>` SÍ son visibles (encerrados en `<>`), porque son obligatorios de reemplazar y queremos que canten si se olvidan.

### 3.3 README.md del directorio templates

Corto, ~20 líneas:

```markdown
# Templates SPDD

Estos archivos NO son docs activos — son templates para arrancar specs nuevos.

## Cómo usar

1. Decidir si el trabajo amerita SPDD (ver `../../SPDD.md` §1).
2. Copiar los 3 templates al directorio del feature:

   cp templates/spdd/*.template.md <subproyecto>/specs/<feature-kebab>/

3. Renombrar quitando el sufijo `.template`:

   cd <subproyecto>/specs/<feature-kebab>/
   for f in *.template.md; do mv "$f" "${f%.template.md}.md"; done

4. Reemplazar placeholders `<topic>`, `<YYYY-MM-DD>`, `<subproyecto>`.
5. Llenar el `requirements.md` primero. NO avanzar a `design.md` sin aprobación.

## Reglas completas

Ver `repo-FacundoG97/SPDD.md`.
```

---

## 4. Update de `CLAUDE.md` raíz

### 4.1 Diff exacto

Estado actual de `repo-FacundoG97/CLAUDE.md`:

```
# Como trabajar conmigo

## Comunicacion
- Español argentino, tuteo, directo. Sin formalidades ni cheerleading.
- Denso y accionable. 3 conceptos bien explicados > 15 bullets

## Nivel
- 5+ años en data/dev. Sin explicaciones basicas. Directo al punto tecnico.

## Formato
- Tablas comparativas cuando hay opciones.
- Ejemplos concretos con datos reales, no abstracciones.
- Si hay un trade-off, decimelo aunque no lo pregunte.
```

Agregado al final (5 líneas de contenido):

```diff
  ## Formato
  - Tablas comparativas cuando hay opciones.
  - Ejemplos concretos con datos reales, no abstracciones.
  - Si hay un trade-off, decimelo aunque no lo pregunte.
+
+ ## Spec-Driven Development
+ Workflow SPDD para este repo: leer `SPDD.md` antes de empezar features nuevas, refactors >100 líneas, scrapers, APIs.
+ Para tareas chicas (bug puntual, ajuste cosmético, exploración) ir directo sin spec.
+ Templates en `templates/spdd/`. Specs viven en `<subproyecto>/specs/<feature-kebab>/`.
```

### 4.2 Cumple AC-5

| Criterio AC-5 | Cumple |
|---|---|
| ≤5 líneas de contenido | ✓ (3 líneas + título) |
| Apunta a `SPDD.md` como fuente de verdad | ✓ |
| Menciona trigger principal | ✓ ("features nuevas, refactors >100 líneas, scrapers, APIs") |
| Menciona la excepción | ✓ ("tareas chicas van directo sin spec") |
| NO duplica contenido de SPDD.md | ✓ (no copia tabla ni 5 ejemplos) |

---

## 5. Convención de trazabilidad

### 5.1 Las 5 reglas (resumen — detalle completo va en `SPDD.md §4`)

| # | Regla | Ejemplo |
|---|---|---|
| 1 | Docstring de función principal lleva `AC-N[, AC-M]: <descripción>` | `"""AC-1, AC-11: parser de Total formato argentino."""` |
| 2 | Tests nombrados `test_ac<N>_<descripcion_snake>` | `def test_ac1_parse_total_punto_es_miles():` |
| 3 | `grep -rn "AC-N" <subproyecto>/` retorna spec + código + test + plan | ≥4 hits cuando está implementado |
| 4 | Cuando un AC cambia: actualizar spec, grep, actualizar código/tests, eventual Changelog | `spec: AC-3 threshold 0.5% → 1%` (commit msg) |
| 5 | AC con múltiples implementaciones: TODAS llevan el tag | parser + filtro + log llevan AC-11 cada uno |

### 5.2 Por qué grep y no matriz mantenida

| Aproximación | Overhead | Riesgo de desincronía |
|---|---|---|
| **Grep contra docstrings + test names** (elegida) | Cero. Funciona desde el primer commit. | Cero — el código ES la fuente de verdad |
| Matriz manual en spec (tabla AC → archivo:línea → test) | Alto. Hay que mantenerla a cada refactor | Alto — se desincroniza al primer renombre que olvidás reflejar |
| Auto-generación de matriz desde grep | Medio (script + CI) | Bajo si está automatizado, pero suma infra |

**Decisión:** grep solo. Si en el futuro la auditoría se vuelve frecuente, escalamos a auto-generación. Mientras tanto el comando `grep -rn "AC-1" coquitos/` ES la matriz, viva en cada momento.

### 5.3 Caveat lenguajes no-Python

Hoy todo es Python. `SPDD.md` menciona en una nota que la convención se traduce a otros lenguajes así:

| Lenguaje | Regla 1 (comentario) | Regla 2 (test) |
|---|---|---|
| Python | Docstring `"""AC-N: ..."""` | `def test_acN_...` |
| TS/JS | JSDoc `/** AC-N: ... */` | `describe("AC-N", () => { it("...") })` |
| SQL (dbt models) | Comentario en `description` del schema.yml | dbt tests con nombre `test_acN_...` |

Sin templates específicos hasta que aparezca un sub-proyecto que los necesite.

---

## 6. Decisiones tomadas (resumen ejecutivo)

| # | Decisión | Sección |
|---|---|---|
| D1 | `templates/spdd/` y `SPDD.md` viven en la raíz del repo madre, NO dentro de coquitos | §1.2 |
| D2 | 5 archivos a crear + 1 a editar; cero scripts, cero hooks (enfoque A minimalista) | §1.1 |
| D3 | Templates con sufijo `.template.md`, prefijo numérico `01-/02-/03-` para orden | §1.3 |
| D4 | `SPDD.md` ~150-200 líneas, 7 secciones | §2.1 |
| D5 | Criterio "3+ criterios apuntan a SPDD → escribir spec; ambiguo → preferir SPDD" | §2.2 |
| D6 | Cinco ejemplos concretos por lado (amerita / no amerita SPDD), tomados de Coquitos | §2.3 |
| D7 | Templates usan HTML comments para guiar, placeholders `<>` visibles para reemplazo obligatorio | §3.2 |
| D8 | `templates/spdd/README.md` propio (~20 líneas), corto, link a `SPDD.md` para reglas completas | §3.3 |
| D9 | 3 líneas agregadas al final del `CLAUDE.md` raíz, NO duplica contenido de `SPDD.md` | §4.1 |
| D10 | Trazabilidad vía grep contra docstrings + test names. Cero matriz mantenida | §5.2 |
| D11 | Caveat de lenguajes no-Python documentado en `SPDD.md` pero sin templates específicos | §5.3 |
| D12 | Dogfooding: este meta-spec (`specs/spdd-workflow/`) se crea ANTES que los archivos de implementación | requirements AC-6 |

---

## 7. Preguntas abiertas para fase de plan

No bloquean este design. Se zanjan en `plan.md`:

1. **Orden exacto de creación de archivos.** Sugerido: (1) `SPDD.md` primero, (2) `templates/spdd/README.md` + 3 templates, (3) edit `CLAUDE.md` al final. Validar en plan.
2. **¿`plan.md` para este meta-workflow?** AC-6 (dogfooding) puede cumplirse con requirements + design solos, porque la "implementación" son 6 archivos que se listan en este design. Alternativa: crear `plan.md` corto solo para mantener consistencia con la convención de 3 docs. Decidir en plan.
3. **Validación post-implementación.** ¿Verifico AC-1 a AC-6 a mano corriendo `ls` y `grep`, o agrego un script de smoke test? Probablemente a mano (es one-off), pero mencionar el comando exacto en plan.
4. **Commit strategy.** ¿Un solo commit "SPDD workflow: setup inicial" con todos los archivos, o commits separados por área (templates, SPDD.md, CLAUDE.md)? Sugerencia: uno solo, el cambio es atómico.

---

**Próximo paso:** si el design está OK, avanzar a `plan.md` (fase 3). Si hay cambios, los itero acá antes.
