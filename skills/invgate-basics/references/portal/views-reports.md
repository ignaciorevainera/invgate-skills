# Views, dashboards and reports

## Saved views

Request lists can be saved as views. The product ships predefined views such as No solucionados, Solucionados, No asignados, Mis Solicitudes, Mesas de ayuda, Aprobaciones, Tareas and Órdenes. New views are built at `/views/index/new`; list and show routes are `/views` and `/views/show`.

A view combines:

- **Type**: requests, approvals, product-catalog orders, tasks, or other view families.
- **Filters**: the same condition schema used by automations, stored in the view.
- **Columns**: ordered fields from a 50+ option catalog (id, title, status, waiting state, priority, type, category, helpdesk, creator, collaborators, customer, agent, description, dates, linked CIs, SLA state, customer companies/groups, source, worked time, cost, location, rating, process, process stage, AI sentiment, creation portal, plus custom and process fields).
- **Order and layout**: column order and sorting.
- **Visibility**: personal vs shared, with pinning controls for frequent views.

Views are addressed by id in the UI and in API calls. Use `invgate-views` for saved-view endpoints and anti-saturation patterns; resolve ids on the target instance.

## Dashboards

Dashboards live at `/dashboard`. Predefined boards cover backlog, basic request metrics, SLAs, customer satisfaction and times; custom boards are created from `/dashboard/item`.

### Global filters

A board can apply global filters to every chart:

- Estado, Prioridad, Categoría, Mesa de ayuda.
- Creation date and closure date with relative periods (today, yesterday, week, month, quarter, semester, year, and previous periods) or a custom from/to range.

### Charts

Common charts group requests by priority, type, helpdesk, waiting state or category, and show backlog over time. Each chart has its own query and grouping; adding a global filter narrows all charts on the board. Dashboards can be exported and refreshed on a bounded interval.

## Reports

`REPORTES` groups four report families and `Mis Reportes`:

| Family | Examples |
|---|---|
| Solicitudes | By organization, category, helpdesk, group or agent |
| SLA | By category or agent |
| Atención | Attention level by agent |
| AI Hub | Agent AI feature adoption |

Default reports show date controls and a result table with configurable columns.

### Custom report builder

New reports start at `/reports/custom/new` (also time-tracking and interval cubes). The builder is a drag-and-drop grid:

- **Métricas**: values to compute.
- **Columnas / Filas**: dimensions that group the metrics.
- **Filtros**: condition groups narrowing the data.
- **Guardar / Guardar como...**: update the current report or create a copy.

### Data exports

Data exports (`/reports/dataexports/show`) generate large datasets for BI tools. Configuration includes name, description, initial date/time, frequency (once, daily, weekly, every two weeks, monthly, yearly or custom weekday), source type (Solicitudes, Tareas, OLAs, SLAs, Artículos, Intervalos de solicitudes), selected columns, conditions and an externalized URL that exposes the output.

## Complex example

A custom report with metric "request count", rows by helpdesk, columns by priority, filters for creation date in the last quarter and category in a set; save it, then build an export with the same source and columns on a monthly schedule to a BI URL.

## Design checks

- Prefer a saved view for operational lists; use a report for aggregation.
- Resolve saved-view, category and helpdesk ids live; do not reuse ids from another instance.
- Global dashboard filters affect all charts; validate a board with more than one filter.
- Data exports expose data through an externalized URL; protect that URL and review the selected columns.
- Reports and exports can be scheduled; confirm frequency and recipients before enabling.
