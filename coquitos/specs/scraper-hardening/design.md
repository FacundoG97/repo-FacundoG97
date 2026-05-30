# Design — Scraper Hardening

**Proyecto:** Coquitos La Plata — robustecer `coquitos/data/franquify_sync.py`
**Fase:** 2 / Design
**Fecha:** 2026-05-30
**Predecesor:** [requirements.md](./requirements.md) (aprobado)
**Estado:** Pendiente de aprobación. NO escribir código sin OK explícito.

---

## Alcance de este doc

Cubre las 3 áreas que vos pediste:

1. **Validación contra ground truth.** Patrón "mes presente en Sheet vs control de Franquify", parsers de Total/Fecha argentinos, definición de threshold y semántica de PASS/WARN/FAIL.
2. **Manejo de errores de páginas.** Qué pasa cuando una página de Franquify falla durante el scraping concurrente, política de retry, threshold de tolerancia, cómo se exporta al reconcile como red de seguridad.
3. **Estrategia de dedup.** Por qué la key actual (`Fecha + Comprobante` con fallback a `Fecha + Total`) deja fugas, qué key nueva proponemos y cómo se preserva la idempotencia.

NO cubre (out-of-scope para este doc; se decide en fase 3 / plan):

- Estructura de archivos / módulos nuevos.
- Tests unitarios.
- CI / cron.
- Migración de datos existentes en el Sheet.

---

## 1. Validación contra ground truth

### 1.1 El patrón "mes presente vs control" (AC-10)

**Problema concreto:** el Sheet es transaccional (`franquify_ventas`, ~13.8k filas) y el reporte de Franquify es agregado (`reporte-ventas-*.csv`, 35–511 filas). Compararlos crudos no funciona porque:

- El Sheet tiene el mes corriente parcial (mes M, día D — solo hasta hoy).
- El control puede ser un snapshot "a fecha X" (no mes cerrado) — los reportes que tenemos están datados `08_03_2026`, no `marzo 2026 completo`.
- Hay meses donde el Sheet tiene datos pero el control no fue exportado, y viceversa.

**Patrón obligatorio (AC-10) — intersección de meses cubiertos:**

```
meses_validables = meses_completos_en_sheet  ∩  meses_completos_en_control
                                                  ↓
                                       descartar mes corriente del Sheet
                                       descartar mes parcial del control
```

Un mes M es "completo en el Sheet" si:
- `M < mes_corriente` (estrictamente menor que el mes de hoy), Y
- existen filas en `franquify_ventas` con `Fecha` dentro de M.

Un mes M es "completo en el control" si:
- El CSV de control trae el total del mes M, Y
- el snapshot del control es de una fecha posterior al último día de M (es decir, el reporte se exportó cuando M ya estaba cerrado).

Si el control trae el mes corriente (snapshot intra-mes), se hace una validación parcial separada (sección 1.4) — no se cruza con la mensual estricta.

**Casos de manejo según AC-10:**

| Mes M presente en | Acción | Log |
|---|---|---|
| Sheet ✓, control ✓ (ambos completos) | Reconciliar normal | — |
| Sheet ✓, control ✗ | SKIP M — no afecta veredicto | `SKIPPED: no hay control para 2026-05` |
| Sheet ✗, control ✓ | WARN — control huérfano | `WARN: control tiene datos para 2026-01 que no están en Sheet — ¿olvidaste --full?` |
| Mes corriente Sheet (parcial) + control de mes cerrado | NO comparar | — (caso C en §1.4 si ambos parciales) |
| 0 meses comparables tras aplicar la regla | exit 1 (warning) | `RECONCILE_SKIPPED: 0 meses con overlap` |

**Esta regla evita el falso bug del 50%** que apareció al comparar meses no alineados en el prototipo manual. Es estructural, no optimización.

### 1.2 Pipeline de validación

```
┌─────────────────────────────────────────────────────────────┐
│ 1. Leer Sheet (gspread.get_all_values)                       │
│    → list[dict] con Fecha, Cliente, Categoría, ..., Total    │
├─────────────────────────────────────────────────────────────┤
│ 2. Leer CSV de control (csv.DictReader)                      │
│    → autodescubrimiento por CONTENIDO (§1.6), no por mtime   │
│    → detectar tipo por header (total/categoría/producto)     │
│    → ignorar tipo "producto" (out of scope)                  │
├─────────────────────────────────────────────────────────────┤
│ 3. Filtrar Sheet según AC-11 (universo reconciliable)         │
│    → excluir Comprobante contiene "No generado"               │
│    → excluir parse_total(Total) == 0                          │
│    → reportar contadores: no_generado / total_cero / otros    │
├─────────────────────────────────────────────────────────────┤
│ 4. Parsear ambos a estructura canónica                        │
│    Sheet: rows = [{fecha: date, mes: "2026-04",              │
│                    categoría: str, total: float}, ...]        │
│    Control: {mes: "2026-04", total: float,                    │
│              by_categoria: {Frutos Secos: float, ...}}        │
├─────────────────────────────────────────────────────────────┤
│ 5. Determinar meses_validables (AC-10 — intersección)         │
│    → loggear SKIPPED / WARN por meses no comparables          │
│    → si meses_validables == ∅ → exit 1 (warning)              │
├─────────────────────────────────────────────────────────────┤
│ 6. Para cada mes en meses_validables:                         │
│    AC-1: comparar SUM(sheet.total) vs control.total          │
│    AC-2: comparar SUM(sheet.total) GROUP BY categoría        │
│          vs control.by_categoria                              │
│    AC-3: días sin filas en Sheet que el control reconoce      │
│          con actividad (sin aplicar filtro AC-11 — ver §1.7)  │
├─────────────────────────────────────────────────────────────┤
│ 7. Emitir veredicto: PASS / WARN / FAIL + diffs               │
│    Si FAIL: log incluye recomendación manual, NO auto-trigger │
└─────────────────────────────────────────────────────────────┘
```

### 1.3 Parsers — el corazón del problema

Hoy el código no parsea Total: lo usa como string. La reconciliación obliga a parsearlo bien o todos los números van a fallar el threshold de 0.5%.

**Parser de Total argentino:**

| Input string | Output float | Notas |
|---|---|---|
| `"$ 7.821"` | `7821.0` | Punto = miles |
| `"$ 1.234.567"` | `1234567.0` | Múltiples puntos = todos miles |
| `"$ 7.821,50"` | `7821.50` | Coma = decimal |
| `"$ 716.328,7"` | `716328.7` | Mezcla (visto en `reporte-ventas-08_03_2026.csv`) |
| `"$ 643.250"` | `643250.0` | Sin decimales |
| `"7821"` | `7821.0` | Sin signo |
| `""` o `None` | `0.0` o raise — TBD plan | |

Algoritmo: strip `$`, strip espacios. Si hay coma → último token después de la coma es decimal, el resto antes son miles concatenados sin puntos. Si no hay coma → quitar puntos, parsear como int.

**Parser de Fecha argentino:**

Ya existe `_parse_fecha()` en el código (`coquitos/data/franquify_sync.py:424`). Soporta `dd/mm/yyyy hh:mm` y `dd/mm/yyyy`. **No tocarlo**, solo reutilizarlo. Validar con tests en fase de plan que cubra los formatos que aparecen en el CSV del Sheet.

**Parser del CSV de control:**

El control tiene 3 formatos según primera columna del header:

| Header[0] | Tipo de reporte | Uso |
|---|---|---|
| `Categoria de productos` | Por categoría | AC-2 |
| `Productos` | Por producto | Ignorar (out of scope) |
| (otro / mensual) | Total mensual | AC-1 — pendiente de muestrearlo |

**Trade-off identificado:** los 3 archivos `reporte-ventas-08_03_2026*.csv` que tenemos hoy NO incluyen el reporte mensual / total. Solo categoría y producto. Necesitamos el reporte mensual de Franquify para AC-1. **Acción para vos antes de implementar:** exportar el reporte mensual desde Franquify y dejarlo en `coquitos/data/`. Si no se puede exportar, AC-1 se reduce a "suma de las categorías del reporte por-categoría = SUM(Total) del Sheet en ese período" — más débil porque depende de que el reporte por-categoría sea exhaustivo.

### 1.4 Tres casos de comparación

| Caso | Cuándo | Threshold | Veredicto si falla |
|---|---|---|---|
| **A — Mes cerrado vs control completo** | M < mes_corriente Y snapshot_control > último_día(M) | 0.5% | FAIL → log + recomendación + exit 2 (AC-4) |
| **B — Categoría dentro de mes cerrado** | igual que A, comparando por categoría | 1.0% | WARN → log, no afecta exit code |
| **C — Mes corriente parcial vs snapshot parcial** | M == mes_corriente Y control trae M parcial | 1.5% (relajado) | WARN → log, no afecta exit code |

**Por qué WARN en C y no FAIL:** el desfase de timing entre cuándo cierra una venta en Franquify y cuándo entra al reporte agregado puede ser de minutos a horas. Un mes corriente parcial es ruidoso por construcción. Si el threshold se viola, igualmente queremos saberlo, pero no queremos teñir un sync de FAIL por una venta de hace 3 minutos que el reporte aún no agregó.

**Sin auto-recovery (AC-4):** un veredicto FAIL en caso A genera log con recomendación accionable y exit code 2. NO se dispara `--full` automático — esa decisión queda en el operador porque AC-1 puede fallar por motivos que `--full` no resuelve (filtros AC-11 mal definidos, control de período distinto, etc.).

### 1.5 Salida estructurada

El módulo de reconcile retorna un objeto con shape:

```
ReconcileReport:
  status: "PASS" | "WARN" | "FAIL" | "SKIPPED"
  excluded_rows:
    no_generado: 104       # filas con Comprobante "No generado"
    total_cero:  38        # filas con parse_total == 0
    otros:        0        # otros filtros futuros
  meses_comparables: ["2026-03", "2026-04"]
  meses_skipped_sin_overlap:
    - mes: "2026-05", motivo: "no hay control para ese mes"
  meses_huerfanos_en_control:
    - mes: "2026-01", motivo: "control tiene datos pero Sheet no"
  monthly:
    - mes: "2026-03", sheet_total: 5234567.0, control_total: 5238900.0, diff_pct: 0.083, verdict: PASS
    - mes: "2026-04", sheet_total: 4100000.0, control_total: 4250000.0, diff_pct: 3.53,  verdict: FAIL
  by_category:
    - mes: "2026-03", categoria: "Frutos Secos", diff_pct: 0.4, verdict: PASS
    - mes: "2026-03", categoria: "Kiosco",       diff_pct: 1.8, verdict: WARN
  gaps:
    - fecha: "2026-04-02", control_indica_ventas: true, sheet_filas: 0
  worst_month_pct: 3.53
  worst_category: ("Kiosco", 1.8)
  recommended_action: "Ejecutá: python franquify_sync.py --full && python franquify_sync.py --reconcile-only"
```

Este objeto alimenta:
- El bloque de log de AC-6 (formateo de presentación).
- El veredicto final + exit code (AC-9). FAIL ⇒ exit 2 + recomendación, **sin auto-trigger**.
- El log de meses skipped / huérfanos (regla AC-10).

### 1.6 Autodescubrimiento del control por contenido (no mtime)

**Decisión clave (motivada por nota de Facu):** elegir el CSV de control por qué mes/es cubre, no por cuándo se descargó.

Algoritmo:

1. Listar `coquitos/data/reporte-ventas-*.csv`.
2. Para cada archivo:
   - Inferir período cubierto del filename: `reporte-ventas-DD_MM_YYYY.csv` → snapshot al día `DD/MM/YYYY`. Asumir que cubre desde algún punto pasado hasta esa fecha.
   - Opcional: leer el contenido y extraer rango de fechas si el CSV lo expone (ej. una fila "Período: 01/01/2026 a 08/03/2026"). En MVP, basta con el filename.
   - Detectar tipo por header (mensual / categoría / producto).
3. Determinar qué meses necesitamos reconciliar (= meses cerrados presentes en el Sheet).
4. Para cada mes target M:
   - Filtrar archivos cuyo snapshot >= último_día(M) (es decir, el reporte fue tomado cuando M ya estaba cerrado).
   - Entre los válidos, **preferir el snapshot más cercano al cierre de M** (el más temprano que aún sea válido) — minimiza la cantidad de transacciones post-cierre que podrían haberse colado.
5. Si para algún mes no hay control válido → ese mes va a `meses_skipped_sin_overlap`.

**Por qué no mtime:** mtime depende de cuándo bajaste el archivo. Si descargás un control viejo "para no perderlo", el mtime puede ser hoy pero el contenido ser de hace 3 meses. El reverse también pasa: un export más reciente puede cubrir un período que ya tenés validado, sin cubrir el mes que querés reconciliar ahora.

**Trade-off:** si el filename no parsea (el usuario renombró el archivo), el autodescubrimiento falla para ese archivo. Mitigación: log con WARN y usar `--control-file` explícito.

### 1.7 AC-3 (huecos) no aplica filtro AC-11

Detalle implementacional importante: la detección de huecos por día (AC-3) se hace sobre TODAS las filas del Sheet, sin filtrar "No generado" ni `Total == 0`. Razón: un día tiene "actividad real" si tuvo cualquier transacción, sin importar si esa transacción entra al SUM reconciliado. Si todo lo del 15/04 fue "No generado", igual cuenta como día con actividad — no es hueco.

El control sí puede excluir esas filas; eso afecta la comparación de totales (AC-1) pero no la presencia/ausencia de actividad por día (AC-3).

---

## 2. Manejo de errores de páginas

### 2.1 Comportamiento actual y por qué falla

En `scrape_all_sales()` (`franquify_sync.py:206`), las páginas se piden en batches de 10 vía `Promise.all([fetch(...), ...])`. Cuando una `fetch` falla, el `.catch(err => { errorCount++; return []; })` la convierte en página vacía. El errorCount se loggea pero **no afecta el flujo**: el sync continúa, sube las filas que sí obtuvo, retorna exit code 0.

Falla silenciosa de manual: si la página 47 (que contiene ventas del 15/04/2026) timeoutea, esas ~20 filas se pierden. La gap detection actual no las recupera porque mira "días con 0 filas" — si las otras páginas trajeron alguna venta del 15/04, el día está "cubierto".

### 2.2 Estrategia: 3 capas de defensa

```
┌─────────────────────────────────────────────────────────────────┐
│ Capa 1 — Batch concurrente con tracking de páginas fallidas      │
│  El JS retorna {rows, failed_pages: [num, num, ...]} en lugar    │
│  de solo {rows, errorCount}                                       │
├─────────────────────────────────────────────────────────────────┤
│ Capa 2 — Retry secuencial de páginas fallidas                    │
│  Para cada page en failed_pages: reintentar individualmente      │
│  con timeout más alto y backoff (1s, 2s, 4s). Hasta 3 intentos.  │
│  Las que sigan fallando se acumulan en still_failed.             │
├─────────────────────────────────────────────────────────────────┤
│ Capa 3 — Reconcile como red de seguridad (post-hoc)              │
│  Si still_failed pasó el threshold de §2.3 y afectó algún total  │
│  mensual >0.5% → AC-1 marca FAIL → log + recomendación de --full │
│  manual + exit 2. NO se dispara nada automático (AC-4).          │
└─────────────────────────────────────────────────────────────────┘
```

### 2.3 Política de threshold

Después de las capas 1 y 2:

| Métrica | Acción |
|---|---|
| `still_failed == 0` | Continuar normal. Log: "todas las páginas extraídas OK". |
| `0 < len(still_failed) <= 3` Y `len(still_failed) / total_pages < 1%` | Continuar con WARN. Log: lista de page numbers. El reconcile decide si efectivamente afectó algún mes. |
| `len(still_failed) > 3` o `>= 1%` | Abort: no subir nada al Sheet. Exit code 4. El Sheet queda intacto en su estado previo. |

**Por qué un threshold tan estricto:** preferimos un sync que falla ruidoso y deja el Sheet sin cambios, antes que un sync silencioso que sube datos parciales. El reconcile es una red de seguridad, no la primera línea — si podemos evitar subir basura, mejor.

**Trade-off:** un sync incremental típico procesa ~45 páginas. `>3` páginas falladas = ~7% del incremental = corte conservador. En un `--full` de ~700 páginas, 3 fallos = 0.4%, que pasa el threshold. Aceptable porque el `--full` es más raro y el reconcile post-hoc lo va a marcar si hubo agujero real.

### 2.4 Reintentos: detalles

| Parámetro | Valor | Justificación |
|---|---|---|
| Max intentos por página | 3 | Más allá no agrega valor; problema crónico = problema de Franquify, no de red |
| Backoff entre intentos | 1s, 2s, 4s | Exponencial moderado |
| Timeout individual | 15s (vs ~5s default) | Las páginas grandes pueden ser lentas; subir el techo |
| Paralelismo en retry | 1 (secuencial) | Si el batch concurrente falló, asumir que Franquify está rate-limiteando — no apretar más |

### 2.5 Logging

```
[INFO] Extracción completa: 11432 filas en 45 páginas, 2 errores en primer pase.
[INFO] Retry de 2 páginas fallidas: [12, 33]
[INFO]   Página 12: OK en intento 1 (18 filas)
[WARN]  Página 33: falló intentos 1, 2, 3 — abandonada
[WARN] still_failed = [33]. Continuando con WARN.
[INFO] Reconcile verificará si la página 33 afectó algún total mensual.
       Si AC-1 marca FAIL, el log recomendará correr --full manualmente.
```

---

## 3. Estrategia de dedup

### 3.1 Análisis del dedup actual

`build_dedup_key()` (`franquify_sync.py:363`):

```
key = "{Fecha}|{Comprobante}"             si Comprobante != ""
key = "{Fecha}|{Total}"                   en otro caso
```

**Fugas conocidas:**

| Escenario | ¿Genera duplicado? | Severidad |
|---|---|---|
| Misma venta con whitespace distinto en Comprobante (` 6255` vs `6255`) | Sí | Media — depende de cómo Franquify renderiza |
| Misma venta con cambio cosmético del prefijo (`Otro - 17738` → `Recibo - 17738`) | Sí | Baja — improbable |
| Dos ventas reales en el mismo minuto, ambas Mostrador, ambas Efectivo, mismo monto, sin Comprobante | NO se duplica → se pierde una | Alta — colisión genuina (caso del fallback) |
| **Venta real con Comprobante + venta "No generado" en el mismo minuto por el mismo monto** | **NO se duplica → se pierde una** | **Alta — caso concreto observado** |
| Refund / edición de una venta ya en el Sheet | NO se actualiza | Baja — append-only por decisión |

El caso crítico nuevo (cuarto en la tabla) es real: hay ~104 filas "No generado" en el Sheet hoy. Si una de ellas comparte fecha (al minuto) y monto con una venta real, el dedup actual las colapsa. El código de dedup hoy:

```python
if comprobante:
    return f"{fecha}|{comprobante}"
return f"{fecha}|{total}"   # ← acá colisionan venta real (Comprobante vacío por X razón) y No generado
```

Si el `Comprobante` de una "No generado" se renderiza como string vacío (cosa que hay que verificar muestreando), ambas caen al fallback `Fecha+Total` y colisionan. Si "No generado" llega como `Comprobante = "No generado - 17738"`, NO colisiona — entra por la rama de `cmp:`. La nueva key (§3.2) cubre ambos casos.

### 3.2 Nueva key — diseño

```
def build_dedup_key(row):
    fecha = normalize(row["Fecha"])               # strip whitespace
    comprobante = normalize(row["Comprobante"])
    is_no_generado = comprobante.startswith("no generado")

    if comprobante and not is_no_generado:
        return f"{fecha}|cmp:{comprobante}"

    # Rama fallback (fortalecida) — cubre Comprobante vacío Y "No generado"
    cliente    = normalize(row["Cliente"])
    forma_pago = normalize(row["Forma de pago"])
    total_norm = str(parse_total(row["Total"]))   # número, no string AR
    ng_flag    = "ng" if is_no_generado else "fb"  # discrimina No generado de empty
    return f"{fecha}|{ng_flag}:{cliente}|{forma_pago}|{total_norm}"
```

Cambios respecto al actual:

1. **Normalización aplicada antes de comparar.** `strip()` + lowercase para texto, parser numérico para Total. Resuelve fugas por whitespace/casing.
2. **Prefijos `cmp:` / `fb:` / `ng:` en la key.** Hacen explícito qué rama matcheó — útil para auditoría. **Clave para el caso "No generado":** una venta real con Comprobante (`cmp:`) y una "No generado" con mismo Fecha+Total NUNCA colisionan porque tienen prefijos distintos (`cmp:` vs `ng:`).
3. **Fallback más fuerte.** `Cliente + Forma de pago + parsed_total` agregados reducen colisión genuina a casos patológicos.
4. **"No generado" tratado como rama propia (`ng:`).** No comparte espacio de keys con ventas reales sin comprobante.

**Detalle a verificar en plan:** muestrear el Sheet para confirmar si "No generado" llega como `"No generado - 17738"` (texto con numerito) o como string vacío. Si trae numerito único, podemos usar `cmp:` directo y el caso del cuarto escenario de §3.1 desaparece. Si llega vacío o como "No generado" a secas, la rama `ng:` es necesaria.

### 3.3 Trade-off: por qué no usar hash

| Opción | Pros | Contras |
|---|---|---|
| **String concat (propuesta)** | Inspeccionable a ojo en el log; fácil debuggear duplicados | Key larga (~80 chars) |
| **MD5 / SHA1 del concat** | Key corta y uniforme | Opaca en logs; cambios de schema invalidan todo el set |
| **Tuple en memoria** | Igual de inspeccionable, sin string overhead | El Sheet no guarda la key — la reconstruimos en cada corrida, hay que reconstruirla idéntica |

**Decisión:** mantener string concat, porque las keys solo viven en memoria durante el sync. No se persisten al Sheet (el Sheet tiene las columnas crudas).

### 3.4 Migración de keys

El dedup se reconstruye en cada corrida (`get_existing_keys()` lee el Sheet y arma el set en memoria). No hay estado persistido de keys. Por lo tanto **no hay migración necesaria** — el cambio de algoritmo es backwards-compatible siempre que la nueva key produzca el mismo identificador lógico para una fila que ya está en el Sheet.

**Riesgo de duplicación en la primera corrida post-cambio:** si una fila vieja del Sheet tiene `Comprobante = " Otro - 17738 "` (con espacios extra que no removíamos) y Franquify hoy devuelve `"Otro - 17738"` (sin espacios), el dedup viejo las trataba como distintas pero el nuevo las trata como iguales → no duplica. ✓

**Riesgo inverso:** si una fila vieja entró por el fallback `Fecha+Total` (Comprobante vacío) y hoy Franquify le asignó Comprobante, el nuevo algoritmo produce key `cmp:...` que no matchea la vieja `fb:...` → se duplica.

**Mitigación:** en la primera corrida post-cambio, agregar paso de auditoría: detectar pares (fila vieja sin Comprobante, fila nueva con Comprobante) que matchean por `Fecha+Cliente+FormaPago+Total` y reportarlos. Si son < 10, fix manual. Si son más, plantear estrategia.

**Trade-off:** la auditoría es código extra. Alternativa: aceptar que la primera corrida puede duplicar N filas marginales y arreglarlo a mano. Decisión: implementar la auditoría como dry-run primero (`--audit-dedup`), correrla, ver cuántos casos hay, decidir.

### 3.5 Cambios de comportamiento que NO hacemos

- **No upsert.** Si una venta del Sheet cambió en Franquify (refund, edición de Total), el sync no la actualiza. Append-only. Si esto importa, se trata como hueco semántico en el reconcile (categoría / mes con diff > threshold), no en el dedup.
- **No borrado.** Si una venta desaparece de Franquify, no se borra del Sheet. Lo mismo: el reconcile lo va a marcar.
- **No cambio de la columna del Sheet.** La clave de dedup vive en memoria; el Sheet sigue con las 6 columnas actuales.

---

## 4. Cómo se conectan las 3 áreas

```
                  ┌──────────────────┐
                  │  scrape Franquify │
                  │  (con retries §2)│
                  └────────┬─────────┘
                           │
                  still_failed >threshold?
                       │      │
                      Sí      No
                       │      │
                  exit 4    continúa
                            │
                  ┌────────▼─────────┐
                  │  dedup §3 (con    │
                  │  ramas cmp/fb/ng) │
                  │  → filas nuevas   │
                  └────────┬─────────┘
                           │
                  ┌────────▼─────────┐
                  │  append al Sheet  │
                  └────────┬─────────┘
                           │
                  ┌────────▼─────────────┐
                  │  reconcile §1        │
                  │  · filtrar AC-11      │
                  │  · meses comparables  │
                  │    AC-10              │
                  │  → veredicto + accion │
                  └────────┬─────────────┘
                           │
              ┌────────────┼────────────────────────┐
              │            │            │           │
            PASS          WARN         FAIL       SKIPPED
              │            │            │           │
           exit 0       exit 0     log recomienda  exit 1
                                  --full manual    (sin overlap)
                                  exit 2
                                  (NO auto-trigger)
```

**Flujo de "qué hago cuando":**

| Veredicto | Auto? | Manual recomendado | Exit |
|---|---|---|---|
| PASS | — | — | 0 |
| WARN (AC-2 o caso C) | — | revisar log pero no urgente | 0 |
| FAIL (AC-1 / AC-3 caso A) | **NO** auto | `python franquify_sync.py --full && python franquify_sync.py --reconcile-only` | 2 |
| SKIPPED (sin overlap AC-10, sin control file, o `--skip-reconcile`) | — | exportar control de los meses faltantes | 1 |
| Scraping abort (still_failed > threshold) | — | reintentar el sync; si persiste, investigar Franquify | 4 |

---

## 5. Decisiones tomadas (resumen ejecutivo)

| # | Decisión | Sección |
|---|---|---|
| D1 | Solo comparar meses presentes en AMBOS lados (Sheet ∩ control) — regla obligatoria, evita falso bug 50% | §1.1 / AC-10 |
| D2 | Mes corriente vs control parcial: WARN con threshold relajado 1.5%, no FAIL | §1.4 |
| D3 | Parser de Total maneja formato AR robustamente, ver tabla §1.3 | §1.3 |
| D4 | Si no tenemos reporte mensual de Franquify exportado, AC-1 cae back a "suma de categorías" — degradado | §1.3 |
| D5 | Retry de páginas fallidas: 3 intentos con backoff 1/2/4s, individual | §2.4 |
| D6 | Abort + exit 4 si > 3 páginas fallaron Y >= 1% del total | §2.3 |
| D7 | Reconcile como red de seguridad para errores de páginas — pero NO dispara auto-trigger, solo marca FAIL + recomienda manual | §2.2 / AC-4 |
| D8 | Dedup: normalización (strip + lowercase) antes de comparar; 3 ramas explícitas `cmp:` / `fb:` / `ng:` para evitar colisión "No generado" vs venta real | §3.2 |
| D9 | Append-only: no upsert, no delete. Cambios reales se detectan en reconcile, no en dedup | §3.5 |
| D10 | Auditoría dry-run de dedup pre-cambio para estimar riesgo de duplicación | §3.4 |
| D11 | Universo de filas reconciliable (AC-11): excluir Comprobante "No generado" y `Total == 0` del SUM. AC-3 (huecos) NO aplica el filtro | §1.2 §1.7 |
| D12 | Autodescubrimiento del control por contenido (filename → snapshot date), no por mtime. Elegir snapshot más cercano al cierre del mes target | §1.6 |
| D13 | NO auto-recovery. AC-1/AC-3 FAIL → log con recomendación accionable + exit 2. La decisión de correr `--full` queda en el operador | §1.4 / AC-4 |

---

## 6. Preguntas abiertas para fase de plan

No bloquean el design, pero hay que zanjarlas antes de codear:

1. **Reporte mensual de Franquify:** ¿se puede exportar el "total mes a mes" o solo tenemos por-categoría y por-producto? Esto define si AC-1 es estricto o degradado.
2. **Encoding del CSV de control:** los archivos en `coquitos/data/` son UTF-8 o latin1? El header tiene tildes (`Categoria` sin tilde, `Participación` con tilde) — necesitamos confirmar al leerlo.
3. **Múltiples CSVs de control disponibles — política de elección:** §1.6 propone "snapshot más cercano al cierre del mes target". Validar muestreando que esto produzca el menor desfase contra el SUM del Sheet. Si dos snapshots cubren el mismo mes con totales distintos, decidir cuál es ground truth.
4. **Frecuencia esperada del sync:** ¿diaria, semanal, on-demand? Cambia el threshold tolerable del mes corriente.
5. **Universo del control (AC-11):** ¿el reporte agregado de Franquify INCLUYE o EXCLUYE las "No generado"? Muestrear: tomar un mes cerrado, calcular SUM del Sheet con y sin filtro AC-11, comparar contra control. Si el matching es mejor SIN filtro, se invierte la regla AC-11.
6. **Formato del Comprobante "No generado":** ¿llega como string vacío, como `"No generado"`, o como `"No generado - 17738"`? Define si la rama `ng:` del dedup es necesaria o redundante.
7. **`--reconcile-only` en cron:** ¿queremos un job separado que corra solo reconcile sobre el Sheet existente, sin scrapear? Útil para detectar drift sin gastar Playwright.

---

**Próximo paso:** si el design está OK, avanzo a `coquitos/specs/scraper-hardening/plan.md` (fase 3) con el plan de implementación paso a paso. Si hay cambios, los itero acá antes.
