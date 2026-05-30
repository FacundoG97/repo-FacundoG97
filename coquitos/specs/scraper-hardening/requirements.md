# Requirements — Scraper Hardening

**Proyecto:** Coquitos La Plata — robustecer `coquitos/data/franquify_sync.py`
**Fase:** 1 / Requirements
**Fecha:** 2026-05-30
**Estado:** Pendiente de aprobación. NO avanzar a diseño sin OK explícito.

---

## Problema

El sync incremental de Franquify (`coquitos/data/franquify_sync.py`) deja huecos en el dataset de Google Sheets (`franquify_ventas`) que no se detectan hasta que aparecen como anomalías en análisis posteriores. Hoy:

1. **No hay validación contra fuente de verdad.** Los reportes agregados de Franquify (`reporte-ventas-*.csv` por categoría / por producto) nunca se comparan contra el dataset transaccional del Sheet. No hay forma programática de saber si el Sheet refleja lo que Franquify dice oficialmente.
2. **`detect_and_fill_gaps()` es heurístico e insuficiente.** Solo mira días con 0 ventas en los últimos N días y backfillea `days_back * 3` páginas. Si el hueco está más atrás del rango, si Franquify reordena, o si el día tiene ventas parciales (lo que sea raro pero posible), queda invisible.
3. **Fallos silenciosos.** Cuando el login expira, una página devuelve 0 filas por timeout, o la paginación cambia, el sync termina con exit code 0 y el dataset queda corrupto sin que nadie se entere. El log dice "X filas agregadas" sin distinguir entre "todo OK" y "todo OK pero con N páginas perdidas en el camino".

Resultado operativo: los análisis (ticket promedio, MoM, estacionalidad) pueden estar leyendo un Sheet con días faltantes o totales mensuales sub-reportados, y la única forma actual de detectarlo es ojo humano sobre los dashboards.

---

## User Stories

**US-1 — Reconciliación contra control.**
Como analista de Coquitos, quiero que después de cada sync se compare el total del Sheet contra el reporte oficial de Franquify (mensual y por categoría), para garantizar que estoy analizando datos que matchean la fuente de verdad.

**US-2 — Detección de huecos confirmada contra control.**
Como analista, quiero saber qué días concretos están en blanco en el Sheet pero tenían ventas según el reporte de Franquify, para corregirlos antes de cualquier análisis temporal.

**US-3 — Veredicto claro + acción recomendada (no auto-recovery).**
Como operador del sync, quiero que cuando se detecte discrepancia mensual o huecos confirmados, el script emita un veredicto FAIL con la acción recomendada (correr `--full` manualmente) y salga con exit code != 0, para que YO decida si gastar un `--full` — el auto-disparo es riesgoso cuando AC-1 falla por motivos que `--full` no resuelve (filtros mal definidos, snapshot del control parcial, diferencias de universo).

**US-4 — Alertas accionables en el log.**
Como operador, quiero un bloque resumen al final del sync que diga (a) si pasó/falló la reconciliación, (b) qué mes/categoría está off y por cuánta plata, (c) qué días son huecos confirmados, para decidir en 10 segundos si confío en el dataset o tengo que intervenir.

**US-5 — Fallos visibles vía exit code.**
Como operador, quiero que el sync salga con exit code distinto de 0 cuando la reconciliación falla, para que un cron, GitHub Action o wrapper bash pueda detectarlo y notificar.

**US-6 — Validación opcional pero por default activa.**
Como operador, quiero poder saltear la validación con un flag (`--skip-reconcile`) en casos puntuales (Franquify down, reporte no disponible), pero el comportamiento default debe ser correrla siempre.

---

## Acceptance Criteria

### AC-1 — Reconciliación mensual contra reporte de Franquify

- Después del scrape + upload, el script lee el reporte mensual de control (CSV) y compara, para cada mes presente en ambos lados (regla obligatoria de AC-10):
  - `sheet_total_mes = SUM(parse_total(Total))` agrupado por mes en `franquify_ventas`, sobre el universo de filas definido en AC-11.
  - `control_total_mes` = total del mes del reporte de Franquify.
- **Threshold de PASS:** `abs(sheet_total_mes - control_total_mes) / control_total_mes < 0.005` (< 0.5%).
- Si algún mes excede el threshold → marca el sync como `RECONCILE_FAIL`. La acción la define AC-4 (no hay auto-recovery).
- **Parser de Total robusto:** `"$ 7.821"` = 7821, `"$ 1.234.567"` = 1234567, `"$ 7.821,50"` = 7821.50. Punto siempre es separador de miles (formato AR), coma es decimal (rara pero posible).

### AC-2 — Reconciliación por categoría

- Para los meses comparables según AC-10 (intersección Sheet ∩ control), comparar `SUM(Total) GROUP BY Categoría` del Sheet (universo de AC-11) contra el reporte por categoría de Franquify.
- **Threshold de PASS:** diferencia absoluta por categoría < 1% del total de esa categoría en el reporte de control.
- Si una categoría excede el threshold → marca como `RECONCILE_WARN` (no FAIL — las categorías pueden tener desfases legítimos de timing entre cuándo cierra una venta y cuándo entra al reporte agregado).
- Reporta en el log la categoría peor (mayor diferencia absoluta en pesos).

### AC-3 — Huecos confirmados contra reporte diario/mensual

- Definición operativa de **hueco**: un día D donde `count(filas en Sheet para D) == 0` Y el reporte de Franquify indica que hubo ventas ese día (o ese mes, si solo hay control mensual). El día D debe estar dentro de un mes comparable según AC-10.
- El script lista huecos confirmados en los últimos N días (default 90, configurable vía `--gap-days`).
- **No falsos positivos:** un día con 0 ventas en Sheet Y 0 ventas en reporte NO es hueco — es un día real sin actividad (lunes feriado, día cerrado, etc.).
- Si existen >= 1 huecos confirmados → marca como `RECONCILE_FAIL`. La acción la define AC-4 (no hay auto-recovery).
- **Out of scope explícito:** detección de huecos parciales (día con N filas en Sheet pero el reporte dice que hubo M > N) — ver "Fuera de scope".

### AC-4 — Veredicto + recomendación, NO auto-recovery

Cuando la reconciliación marca FAIL (sea por AC-1, AC-3, o ambos), el script:

1. Loggea con detalle el motivo del FAIL: qué mes, qué diff %, qué huecos puntuales.
2. Imprime una recomendación accionable en el log final: `"Ejecutá: python franquify_sync.py --full && python franquify_sync.py --reconcile-only"` (o el comando que corresponda según el caso).
3. **NO ejecuta nada automáticamente.**
4. Termina con exit code 2 (ver AC-9).

**Por qué NO auto-recovery:**
- AC-1 puede fallar por motivos que `--full` no resuelve: filtros mal definidos del universo de filas (AC-11), snapshot del control de un mes parcial vs Sheet de mes cerrado, diferencias de definición entre Sheet y reporte. En esos casos auto-disparar `--full` gasta ~10 min y vuelve a fallar igual.
- El criterio "cuándo correr `--full`" es semántico, no automatizable a este nivel de madurez del sistema.
- Si AC-2 = WARN (sin FAIL): se loggea pero no afecta exit code ni recomendación.

### AC-5 — Idempotencia preservada

- Correr el sync 2 veces seguidas en un Sheet ya reconciliado:
  - No agrega filas duplicadas (la rama principal de dedup `Fecha + Comprobante` se mantiene; el fallback se fortalece — ver nota de diseño).
  - Termina con exit code 0 y log indicando "reconciliado, sin cambios".
- La clave de dedup `Fecha + Comprobante` se mantiene como rama principal. El fallback (cuando `Comprobante` está vacío o es "No generado") se fortalece — los detalles van en el design.

### AC-6 — Observabilidad: bloque final estructurado

Al final del sync, el log imprime un bloque con este formato (texto plano, alineado, sin JSON ni colores):

```
============================================================
SYNC SUMMARY
============================================================
Filas nuevas (incremental):     <N>
Filas excluidas del SUM:        no_generado=<N> total_cero=<N> otros=<N>   (AC-11)
Meses comparables:              [2026-03, 2026-04]   (AC-10)
Meses skipped (sin overlap):    [2026-05]  ← solo en Sheet
AC-1 Reconcile mensual:         PASS | FAIL (peor mes: 2026-04, diff +2.3% / $45.230)
AC-2 Reconcile por categoría:   PASS | WARN (peor cat: Frutos Secos, diff -1.4% / -$43.200)
AC-3 Huecos confirmados:        0 | N días: [2026-03-15, 2026-04-02, ...]
Acción recomendada:             — | "Ejecutá: python franquify_sync.py --full ..."
Exit code:                      0 | 1 | 2
============================================================
```

- Usa el `logging.basicConfig` existente (timestamp + level + msg). No introducir librerías nuevas.

### AC-7 — Input del control

- **MVP:** el control se lee de un CSV local. Path se infiere por **contenido** (qué mes/es cubre el CSV) o se pasa explícito con `--control-file <path>`. **No usar mtime del archivo** — un export más reciente puede cubrir un mes que ya tenés, y un archivo más viejo puede ser el único que cubre el mes que estás reconciliando.
- El autodescubrimiento debe:
  1. Listar `coquitos/data/reporte-ventas-*.csv`.
  2. Para cada uno, inferir el período cubierto (del filename `08_03_2026` y/o del contenido del CSV).
  3. Elegir el que cubre los meses que necesitamos reconciliar. Si hay varios candidatos válidos, preferir el snapshot más tardío que aún caiga dentro o después del mes target.
- Tres tipos de control esperados, ya presentes en `coquitos/data/`:
  - **Mensual / total** (necesario para AC-1).
  - **Por categoría** (necesario para AC-2).
  - **Por producto** (NO se usa — fuera de scope, ver abajo).
- Si no se encuentra archivo de control que cubra los meses a reconciliar → log warning, AC-1/AC-2/AC-3 se saltan, exit code 1 (warning, no error fatal).

### AC-8 — Flags de control y compatibilidad

- Nuevos flags:
  - `--skip-reconcile`: saltea AC-1, AC-2, AC-3. Comportamiento equivalente al sync actual.
  - `--control-file <path>`: override del autodescubrimiento.
  - `--reconcile-only`: corre solo AC-1/AC-2/AC-3 sobre el Sheet actual sin scrapear nada (útil para debugging).
- Flags existentes (`--full`, `--pages`, `--visible`, `--debug`, `--skip-gap-check`, `--gap-days`) siguen funcionando idéntico.
- `--skip-gap-check` queda como alias deprecated de `--skip-reconcile` (o se mantiene, decidir en diseño).

### AC-9 — Exit codes

| Code | Significado |
|------|-------------|
| 0    | Sync OK, AC-1/AC-2/AC-3 PASS (o WARN para AC-2). |
| 1    | Sync OK pero validación saltada por falta de control file, falta de overlap entre Sheet y control (AC-10), o `--skip-reconcile`. |
| 2    | Sync OK pero reconciliación marca FAIL (AC-1 o AC-3). Acción manual recomendada en el log. Dataset sospechoso. |
| 3+   | Errores del scraper actual (login, paginación, Sheets API) — comportamiento pre-existente. |

### AC-10 — Solo comparar meses presentes en AMBOS lados

La reconciliación (AC-1, AC-2, AC-3) opera EXCLUSIVAMENTE sobre meses que están presentes tanto en el Sheet como en el control. **Prohibido comparar períodos distintos** — esta es la regla que evita el falso bug del 50% que vimos hoy al comparar meses no alineados.

Reglas:

- **Mes en Sheet pero no en control:** loggear `SKIPPED: no hay control para 2026-05`. No se reconcilia, no afecta veredicto.
- **Mes en control pero no en Sheet:** loggear `WARN: control tiene datos para 2026-01 que no están en el Sheet` (¿olvidaste correr `--full`?). Marca como WARN, no FAIL.
- **Mes corriente del Sheet (parcial):** NO se compara contra un control de mes cerrado. Si el control también es snapshot intra-mes del mismo mes, se aplica una comparación relajada (definida en el design).
- **Si tras aplicar la regla quedan 0 meses comparables:** sync termina con exit code 1 (warning) y log indica "reconcile no se pudo correr por falta de overlap".

**Por qué es un AC y no una nota de diseño:** la regla es semántica, no implementacional. Si se viola, el sync da resultados engañosos (falsos FAIL de magnitud arbitraria). Tiene que estar verificable a nivel test/aceptación, no escondida en el código.

### AC-11 — Universo de filas que entran al SUM

El `sheet_total_mes` que se compara contra `control_total_mes` (AC-1) y el `sheet_total_categoría` (AC-2) **NO se computan sobre todas las filas del Sheet**. Se aplican estos filtros:

| Filtro | Acción | Justificación |
|---|---|---|
| `Comprobante` contiene "No generado" | **Excluir** del SUM | Son ventas sin comprobante oficial emitido. Hipótesis: no entran al reporte agregado de Franquify. Validar muestreando en fase de plan. Si el control SÍ las incluye, se invierte la regla. |
| `parse_total(Total) == 0` | **Excluir** del SUM | Filas anuladas, de prueba, o ítems de regalo. No suman al control. |
| Estado != `finished` | **Excluir** (defensivo) | El scraper ya filtra esto vía URL (`filter[state]=state_finished`), pero queda documentado por las dudas. |

**Estado observado del Sheet hoy (referencia, no AC):** ~104 filas "No generado" sumando ~$1M, ~38 filas con `Total = 0`. Sin este filtro, AC-1 da FAIL por definición de datos, no por bug del scraper.

**Reportar contadores en el log:** `excluded_no_generado`, `excluded_total_cero`, `excluded_otros`. Sirve para auditar la regla en cada corrida.

**Alcance del filtro:**
- AC-1 y AC-2 → aplican el filtro.
- AC-3 (huecos por día) → **NO aplica** el filtro. Un día "tiene actividad" si tiene >= 1 fila, sin importar si era "No generado". Si todo lo del día fue "No generado", igual cuenta como "día con actividad" para huecos.

**Riesgo conocido:** la asunción "el control no incluye No generado" es una hipótesis. En fase de plan hay que validarla muestreando 1–2 meses. Si está mal, se invierte: incluir todo en el SUM y dejar al control absorber la diferencia.

---

## Fuera de scope

- **Migrar el backend.** Sigue siendo Google Sheets. No tocar la hoja `venta x hora` ni fórmulas downstream.
- **Cambiar la rama principal del dedup** (`Fecha + Comprobante`). Se mantiene. El **fallback** sí se fortalece (motivo en notas de diseño: colisiona ventas reales con "No generado" si comparten fecha y monto).
- **Reconciliación por producto.** Las transacciones del scraper no traen producto, solo Categoría. Cruzarlo contra catálogo o parsear Comprobante está fuera de alcance.
- **Detección de huecos parciales.** Día con N filas en Sheet vs M > N filas en reporte. La definición de hueco que aplicamos es estricta: 0 filas vs hubo ventas. Justificación: el control disponible es agregado (totales por categoría/mes), no a nivel transacción individual, así que detectar "faltan 3 ventas de un día con 27" requeriría otro tipo de control que no existe hoy.
- **Reconciliación intra-día (por hora).** El reporte de control no tiene esa granularidad.
- **Alertas externas** (Slack, email, Telegram, webhook). Output exclusivo: stdout/file log + exit code. Una capa superior puede notificar.
- **Refactor estructural del scraper.** Mantener la organización de funciones actual. Solo se agrega lo necesario para AC-1 a AC-11.
- **Backfill histórico one-off.** Si la reconciliación detecta huecos previos al primer mes presente en el Sheet, los reporta pero no los corrige automáticamente.
- **Auto-detección de cambios de schema en Franquify.** Si Franquify cambia columnas o estructura HTML, el sync sigue fallando con error claro, se ajusta a mano.
- **Tests automatizados / CI.** Si conviene agregarlos se decide en fase de diseño; no son requirement.
- **Reescribir el sync en otro lenguaje / framework.** Python + Playwright + gspread se mantiene.

---

## Notas para la fase de diseño (no decidir acá)

Estas son preguntas que quedan abiertas y se zanjan en el design doc, no en requirements:

- ¿Dónde vive la lógica de reconcile? ¿Módulo nuevo `reconcile.py` o funciones dentro de `franquify_sync.py`?
- ¿El parser de Total se centraliza? Hoy no existe — se usa el string crudo.
- ¿Cómo se obtienen los reportes mensuales históricos (para reconciliar meses pasados, no solo el último)? Manual / scraping de la sección reportes / API si existe.
- Formato exacto del CSV de control: cuántas variantes hay, headers, encoding, locale.
- **Dedup — fortalecer el fallback.** La rama actual `Fecha + Total` colapsa ventas legítimas con "No generado" si comparten fecha y monto (caso real plausible: una venta de Mostrador a las 13:00 por $5.000 + una "No generado" a las 13:00 por $5.000 = misma key, una se pierde). El fallback debe incluir más campos discriminatorios (Cliente + Forma de pago + Total normalizado, o flag explícito de "no generado").
- **Autodescubrimiento del control por contenido, no mtime.** El archivo que necesitás depende del mes que estás reconciliando, no de cuándo lo bajaste. Inferir período cubierto del filename (`reporte-ventas-08_03_2026.csv` → snapshot al 08/03/2026) y/o del contenido del CSV.

---

**Próximo paso:** revisar este doc. Si está OK, avanzar a `coquitos/specs/scraper-hardening/design.md` (fase 2). Si hay cambios, iterar acá antes.
