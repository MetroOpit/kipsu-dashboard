# KIPSU Dashboard — Guía de desarrollo

Dashboard operativo de mensajería KIPSU para la operadora hotelera (Colombia, Perú, Chile).
App de un solo archivo (`index.html`, ~4.900 líneas): HTML + CSS + JS vanilla, sin frameworks ni dependencias (solo Google Fonts).
Producción: GitHub Pages — https://metroopit.github.io/kipsu-dashboard/ (deploy = push a `main`).

## Reglas de desarrollo
- Todo en `index.html`. Sin archivos externos de JS/CSS, sin frameworks.
- Responder y comentar en español. Términos técnicos en inglés cuando sea estándar.
- Antes de editar, leer la sección relevante (el archivo es grande; evitar reemplazos a ciegas).
- Verificar sintaxis JS tras cada cambio:
  `node -e "const h=require('fs').readFileSync('index.html','utf8');new Function([...h.matchAll(/<script>([\s\S]*?)<\/script>/g)].pop()[1]);console.log('Sintaxis OK')"`
- Bottom sheet de hotel: siempre hijo directo de `<body>`, nunca dentro de `#filters-bar`.
- Si cambia el orden de columnas del Sheet, cambiar código y Sheet en el mismo deploy.
- Commits pequeños y descriptivos (no "Add files via upload"). Una rama por cambio relevante; merge a `main` = deploy.
- No guardar credenciales, claves ni datos de huéspedes en el repo ni en este archivo.

## Fuentes de datos
Cascada en `fetchData()`: Apps Script (JSONP, `SCRIPT_URL`) → CSV publicado (`SHEETS_CSV`) → proxies → carga manual.

## Columnas del Sheet (A–J) — índice JS en `parseCSV`
A Date · B Country · C Inn Code · D WMSR · E Count Checkin · F Msg Response · G No Response ·
H Total Conversation (cols[7]) · I Total Team Response Time, segundos (cols[8]) · J Welcome Message Sent (cols[9])

## KPIs y umbrales
| KPI | Fórmula | Meta | Verde / Amarillo / Rojo |
|---|---|---|---|
| WMSR | WelcomeSent(J) / CountCheckin × 100 | ≥ 70% | ≥70 / 50–69 / <50 |
| TMRR | MsgResp / (MsgResp+NoResp) × 100 | 100% | ≥100 / 80–99 / <80 |
| Avg. Response Time | TotalTime(I) / MsgResp | < 600 s | ≤600 / 601–900 / >900 |
| Total Conversations | Suma col H (desde 29/03/2026) | ≥ 30/mes por hotel, prorrateada a los días con datos del período (`convMetaForPeriod`) | ≥meta / ≥70% meta / <70% |

## Configuración de hoteles
Son 14 hoteles: los únicos que usan Kipsu (los demás hoteles de la compañía son de otra marca y no usan esta herramienta). No agregar hoteles que no estén en Kipsu.
`HOTEL_ORDER` y `HOTEL_COUNTRY` (~línea 1526) controlan tabla, ranking, heatmap, tendencia e histórico.
Un código que no esté en `HOTEL_ORDER` solo aparece en el filtro de hotel, NO en el resto de paneles.
Al agregar un hotel: actualizarlos ambos + los textos fijos "14" (logo-sub, bs-trigger, "de 14 configurados").

## Funciones clave
`autoLoad` · `fetchData` · `parseCSV` / `parseDateRobust` · `calcKPIs` · `renderDashboard` · `renderRanking` ·
`renderTrendCharts` · `renderHeatmap` · `renderComplianceHistory` · `populateHotelFilter` · `onCountryChange` ·
`syncBottomSheet` · `getFilteredRecords` · `checkAdminMode`

Paneles mensuales (matriz, ranking, comparación): `renderMonthlyPanels` calcula una vez con `calcMonthlyKPIsByHotel` y dibuja los registrados en
`MONTHLY_PANELS`. Comparten el KPI (`setMonthlyKPI`). Ignoran los filtros de período y hotel; respetan el de país.

Modo presentación (`setPresentMode`, botón en el header, solo > 1024 px): clase `html.present` con su propio bloque de CSS al final del `<style>`; agranda y contrasta todo
para compartir pantalla en Meet/Teams. Solo cambia estilos, no datos. Al agregar un panel, revisarlo también en este modo (texto ≥ 13px y colores sólidos en las celdas).

## Pendientes conocidos
- [ ] Confirmar que el Sheet ya tiene el orden H/I/J nuevo y que el Apps Script devuelve A–J.
- [x] Umbral de Conv por hotel en la tabla y la tarjeta: prorrateado al período.
- [x] Panel de Tendencia (`renderTrendCharts`): meta de Conv prorrateada al período y al número de hoteles.
- [x] `getTrendPeriods()`: el período anterior cubre los mismos días calendario que el actual; un mes en curso se compara solo hasta el último día con datos.
- [ ] Persistencia de filtros tras recargar (↻): forzar `onCountryChange()`.
- [ ] `buildSparkline()` definida y sin uso: reutilizar o eliminar.
- [ ] `ADMIN_KEY` está en texto plano en el JS público: no protege nada real; rotar y/o mover la validación al Apps Script.

## Mejoras solicitadas (en orden)
### 1. Matriz histórica hotel × mes, por KPI — ✅ publicada (10/12/2026)
Objetivo: ver cómo cerró cada hotel mes a mes en cada KPI y compararlo con los demás hoteles.
- Panel NUEVO debajo de `#compliance-panel` (se conserva "Histórico de Cumplimiento"). Función sugerida: `renderHotelMonthMatrix()`, llamada desde `renderDashboard()`.
- Formato: heatmap. Filas = hoteles (`HOTEL_ORDER`, agrupados por país), columnas = meses. Cada celda muestra el valor del KPI y el color verde/amarillo/rojo con los umbrales ya definidos arriba.
- Selector de KPI: WMSR, TMRR, Avg. Response Time, Total Conversations.
- Respeta el filtro de país. Incluir una fila "Global" (todos los hoteles del filtro).
- Agregación mensual ponderada con `calcKPIs()` sobre los registros del mes (no promediar promedios diarios).
- Meses parciales (el mes en curso y marzo 2026 para Conv, que existe desde 29/03/2026) deben marcarse como "parcial". Para Conv, prorratear la meta de 30/mes en meses parciales.
- Ocultar el panel si hay menos de 2 meses de datos (igual que el histórico actual).
- Móvil: scroll horizontal con la columna de hotel fija. Mantener las reglas de responsive existentes.

### 2. Comparación entre hoteles: tendencia multi-hotel y ranking mensual — ✅ implementada
Depende de la #1: reutilizar el selector de KPI y el helper de agregación mensual por hotel (sugerido: `calcMonthlyKPIsByHotel()`), para no recalcular en cada panel. Las dos partes son independientes y pueden hacerse por separado.
- **2a. Líneas multi-hotel por mes.** El usuario elige los hoteles a comparar (máx. 5) y ve su evolución mensual contra el promedio del grupo (ponderado) y la línea de meta. Mes sin datos = hueco en la línea, nunca cero. Mes parcial = punto hueco. SVG vanilla, en el estilo de `buildTrendSVG`. No depender solo del color: marcadores distintos por serie.
- **2b. Ranking mensual con variación.** Selector de mes (por defecto el último mes completo) y de KPI. Hoteles ordenados por el KPI, con valor, color de umbral y ▲▼ frente al mes anterior. En Avg. Response Time menor es mejor, así que se invierte el orden y el color de la flecha (igual que en `renderTrendCharts`). Hoteles sin datos al final. Respeta el filtro de país.
