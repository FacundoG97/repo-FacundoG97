# Spec-Driven Development (SPDD) — Workflow del repo

**Aplica a:** todos los sub-proyectos de `repo-FacundoG97/` (coquitos y futuros).
**Versión:** 1.0 (2026-06-03)
**Motivación:** [Prompt Engineering vs Spec Engineering — Fran Soto](https://substack.com) (ago 2025). Specs versionadas junto al código, traceability AC ↔ código ↔ test, decisión consciente de cuándo aplicar SPDD vs prompt directo.

---

## 1. Cuándo aplicar SPDD vs prompt directo

### Tabla de criterios

| Criterio | Spec primero (SPDD) | Prompt directo |
|---|---|---|
| Líneas de código estimadas | >100 | <50 |
| # de archivos tocados | >2 | 1-2 |
| Criticidad para el negocio | Alta (data integrity, dinero, fuentes externas) | Baja (UI cosmético, log msg, helpers) |
| Audiencia | Yo + Claude + futuro yo en 6 meses | Solo yo, ahora |
| Reversibilidad | Difícil (migrations, refactors estructurales) | Fácil (un commit revierte) |
| Riesgo de "se rompe sin que me entere" | Alto (scrapers, syncs, parsers) | Bajo (scripts one-off) |

**Regla:** si 3+ criterios apuntan a SPDD → escribir spec primero. Si 4+ apuntan a prompt directo → ir directo. Caso ambiguo (mitad y mitad) → preferir SPDD. El costo de escribir un spec malo es menor que el costo de implementar algo mal.

### Ejemplos concretos — amerita SPDD

- Nuevo scraper para una fuente externa (Franquify-like, otro POS, etc.).
- Refactor del esquema de dedup en `franquify_sync.py`.
- Pipeline de transformación de datos con >2 pasos.
- Implementar un nuevo módulo de reconcile (AC-1 a AC-11 del scraper-hardening).
- Cambiar la forma en que el sync sube a Google Sheets (auth, batch size, error handling).

### Ejemplos concretos — NO amerita SPDD (prompt directo)

- Fix typo en un log message.
- Cambiar nombre de variable que se usa en 1 lugar.
- Agregar un print de debug.
- Modificar threshold de un AC ya implementado (commit puntual al código + al spec; no requiere re-spec completo).
- Exploración tipo "¿qué pasa si pruebo X?" antes de saber qué querés.

---

## 2. Estructura de un spec

### Ubicación

```
<subproyecto>/specs/<feature-kebab-case>/
├── requirements.md   (fase 1)
├── design.md         (fase 2)
└── plan.md           (fase 3)
```

**Excepción:** specs que abarcan el repo madre (ej. este mismo workflow) viven en `repo-FacundoG97/specs/<feature>/`.

### Gate de aprobación entre fases

Cada doc termina con: `**Próximo paso:** revisar este doc. Si OK, avanzar a <siguiente>. Si hay cambios, iterar acá antes.`

**Regla dura:** NO avanzar a la fase siguiente sin OK explícito en el chat. NO escribir código sin `plan.md` aprobado (salvo excepción §5).

---

## 3. Convención de naming

| Elemento | Formato | Ejemplo |
|---|---|---|
| Feature folder | kebab-case, sustantivo (no verbo) | `scraper-hardening` ✓, `fixing-scraper` ✗ |
| AC IDs | `AC-N`, sin subindex como regla general | `AC-1`, `AC-11`. `AC-1.3` solo si hay sub-criterios separados |
| User Story IDs | `US-N` | `US-1`, `US-2` |
| Decisión IDs | `D1`, `D2`, ... en tabla "Decisiones tomadas" del design | `D1`, `D12` |
| Tarea IDs | `T1`, `T2`, ... en plan.md | `T1`, `T2` |
| Tests | `test_ac<N>_<descripcion_snake_lowercase>` | `test_ac1_parse_total_punto_es_miles` |
| Comentarios en código | docstring `AC-N[, AC-M]: <descripción>` | `"""AC-1, AC-11: parser de Total argentino."""` |

---

## 4. Trazabilidad AC ↔ código ↔ test

### Regla 1 — Docstring en función principal

```python
def parse_total_ar(s: str) -> float:
    """AC-1, AC-11: parser de Total formato argentino.

    Punto = miles, coma = decimal. Ver design.md §1.3.
    """
    ...
```

- Solo en la función/clase **principal** que implementa el AC. NO en cada línea, NO en helpers internos.
- Opcional: linkear a sección del design para detalle.

### Regla 2 — Tests nombrados por AC

```python
def test_ac1_parse_total_punto_es_miles():
    assert parse_total_ar("$ 7.821") == 7821.0

def test_ac1_parse_total_coma_es_decimal():
    assert parse_total_ar("$ 7.821,50") == 7821.50

def test_ac11_excluye_no_generado_del_sum():
    ...
```

**Regla dura:** cada AC tiene ≥1 test. Si un AC no puede testearse (ej. "el log imprime un bloque legible"), marcarlo en `plan.md` como **gap** explícito con justificación.

### Regla 3 — Búsqueda inversa con grep

Dado un AC, debés poder encontrar todo en 1 comando:

```bash
grep -rn "AC-1" <subproyecto>/
```

Output esperado (≥4 hits cuando hay implementación):
```
coquitos/data/franquify_sync.py:245: """AC-1, AC-11: parser de Total formato argentino.
coquitos/tests/test_franquify_sync.py:12: def test_ac1_parse_total_punto_es_miles():
coquitos/tests/test_franquify_sync.py:16: def test_ac1_parse_total_coma_es_decimal():
coquitos/specs/scraper-hardening/requirements.md:46: ### AC-1 — Reconciliación mensual...
coquitos/specs/scraper-hardening/plan.md:23: - **Cubre AC:** AC-1, AC-11
```

Cero infraestructura: solo grep. Esa ES la matriz, viva en cada momento.

### Regla 4 — Cuando un AC cambia

1. Actualizar el AC en `requirements.md` (commit: `spec: AC-1 threshold 0.5% → 1%`).
2. `grep -rn "AC-1" <subproyecto>/` para encontrar todo lo afectado.
3. Actualizar docstrings + tests que ya no apliquen.
4. Si el cambio es mayor (cambio de scope): agregar entrada en sección **Changelog** al final del spec.

### Regla 5 — AC con múltiples implementaciones

Si un AC se implementa en N funciones (ej. AC-11 vive en parser + filtro + log), TODAS llevan el ID en su docstring. Buscar `AC-11` debe traer las N funciones, no solo la "principal".

### Caveat: lenguajes no-Python

Hoy todo es Python. La convención se traduce así:

| Lenguaje | Regla 1 (comentario) | Regla 2 (test) |
|---|---|---|
| Python | Docstring `"""AC-N: ..."""` | `def test_acN_...` |
| TS/JS | JSDoc `/** AC-N: ... */` | `describe("AC-N", () => { it("...") })` |
| SQL (dbt models) | Comentario en `description` del schema.yml | dbt tests con nombre `test_acN_...` |

Sin templates específicos hasta que aparezca un sub-proyecto que los necesite.

---

## 5. Versioning del spec

**Cambios menores** (ajustar threshold, renombrar AC, clarificar wording):
- Commit al spec con mensaje claro: `spec: AC-3 threshold 0.5% → 1%`.
- No requiere sección extra en el spec.

**Cambios mayores** (cambio de scope, eliminar/agregar AC, redefinir user story):
- Commit al spec + agregar entrada en sección **Changelog** al final del spec.
- Formato del Changelog: `YYYY-MM-DD: <descripción del cambio>. Razón: <por qué>.`

**Regla:** cada spec se rige por las reglas vigentes cuando se creó. NO retroaplicar reglas viejas. Si `SPDD.md` cambia, los specs existentes no se reformatean automáticamente.

### Excepción: trivial implementation = skip plan

Para implementaciones triviales (listado puntual de archivos a crear/editar, sin decisiones nuevas, sin AC nuevos a verificar), `plan.md` puede saltarse documentando la decisión en el design. Ejemplo: el propio meta-spec de este workflow (`specs/spdd-workflow/`) saltó plan.md porque la implementación es "crear 5 archivos + editar 1", listada explícitamente en `design.md §1.1`.

**Criterio para saltar plan.md:**
- ≤10 archivos a crear/editar Y
- Sin decisiones técnicas pendientes (todo zanjado en design) Y
- Sin tests automatizados a definir (validación es manual con `ls` / `grep`).

Si dudás → escribir plan.md igual. El overhead es bajo.

---

## 6. Anti-patrones

| Anti-patrón | Por qué es malo | Qué hacer en su lugar |
|---|---|---|
| "Voy a escribir el spec mientras codeo" | El spec sirve para alinear ANTES. Escribirlo después es documentación, no spec. | Detener código, escribir spec, gate, retomar. |
| "Esto es chico, no hace falta spec" (sin chequear criterios) | A veces lo "chico" es engañoso (un cambio de threshold de 0.5% a 1% puede romper toda la reconciliación) | Pasar por la tabla §1. Si dudás, escribilo en 5 min. |
| "Cambio el AC mientras implemento" | Invalida la trazabilidad y el contrato. Si necesitás cambiarlo, hay info nueva que el spec no contemplaba. | STOP. Volver a `requirements.md`, actualizar AC con razón, re-aprobar, retomar. |
| Comentarios sin AC ID (`# parser de Total`) | El nombre de la función ya lo dice. Sin valor. | Solo comentar AC ID (`AC-1, AC-11: ...`) o WHY no-obvio. |
| Tests sin prefijo `test_acN_` | Rompe la auditoría inversa con grep. | Renombrar tests al subir. Si un test cubre ≥2 AC, usar el más específico en el nombre y listar todos en docstring. |
| Spec sin "Fuera de scope" explícito | Genera scope creep en design y plan. | Listar siempre lo que NO se hace, con razón. |
| Iterar el design sin volver a leer requirements | Las decisiones de design empiezan a contradecir AC. | Releer requirements antes de cada cambio importante de design. |

---

## 7. Cómo arrancar un spec nuevo

```bash
# 1. Decidir si amerita SPDD (ver §1)
# 2. Copiar templates al directorio del feature
cp templates/spdd/*.template.md <subproyecto>/specs/<feature-kebab>/

# 3. Renombrar quitando .template
cd <subproyecto>/specs/<feature-kebab>/
for f in *.template.md; do mv "$f" "${f%.template.md}.md"; done

# 4. Reemplazar placeholders <topic>, <YYYY-MM-DD>, <subproyecto>
# 5. Llenar requirements.md. NO avanzar a design.md sin aprobación.
```

Templates en `repo-FacundoG97/templates/spdd/`. Ver `templates/spdd/README.md` para detalles.
