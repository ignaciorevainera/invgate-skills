# Processes and workflows

Processes live at `Config > Procesos` (`/admin_workflows`), now a top-level CONFIG section rather than part of `Solicitudes`. A process is a graph of stages attached to catalog categories. The page has four tabs: `Procesos` (`#admin_workflows_processes`), `Campos compartidos` (`#admin_workflows_shared_fields`, custom fields reusable across processes), `Bloques reutilizables` (`#admin_workflows_building_blocks`) and `Integraciones` (`#admin_workflows_integrations`, connector operations with a `Filtrar` control).

## Creation paths

The `+` menu offers four ways to start:

- **Crear proceso en blanco**: empty builder at `/admin_workflows/manage`.
- **Generar proceso con IA**: generate a process from a description.
- **Usar plantilla**: start from a saved process template.
- **Importar proceso**: import an `.sdw` file.

The list supports export and `.sdw` import. Each row shows creation/modification metadata, a validation flag, UI version, assignment state and publication state.

## Lifecycle

A process must be valid, published and assigned to at least one category.

| State | Meaning |
|---|---|
| Revisión pendiente | Configuration errors block publication |
| Publicación pendiente | Draft changes exist; running requests keep the published version |
| Inactivo / Sin categoría | Published but not assigned; nothing triggers it |
| Activo | Valid, published and assigned |

Row actions: publish version, assign categories, edit, and options (export, version history, delete). Category assignment uses `/admin_workflows/manage/get-categories` and `/admin_workflows/manage/assign-categories`. Version history lists published versions only; export is time-limited, so back up an `.sdw` before a large refactor.

## Builder

The builder combines a canvas of nodes with a stage menu. Nodes carry source and target connections; changing an edge must update both ends. Variables registered in the process are interpolated as `{{variable_id}}` in titles, bodies and formulas.

### Stage menu

| Group | Stages |
|---|---|
| General | Inicio, Formulario, Aprobación, Tareas, Web service, Condicional, Correo, Cancelar, Pausa, Fórmula, Subprocesos, Entrega de productos |
| Integraciones | Prebuilt connectors (ADP, Active Directory, Asana, Azure DevOps, Google Workspace, Jira, Microsoft Graph, NinjaOne, Workday, Zoom, and more) |
| Asset Management | Generar documento, Modificar elemento de configuración, Despliegue de software, Crear elemento de configuración |
| Service Management | Agregar observador, Crear anuncio, Crear solicitud, Responder solicitud, Editar solicitud, Reasignar solicitud |
| Bloques reutilizables | Saved stage sequences inserted as one stage |

### Approval stage

Approval stages expose nine rule types: specific users; number or percentage of users in a helpdesk/group; first response from such a group; customer manager; plus the four process-variable variants (specific variable user, number, percentage, first response). Additional settings: approval administrator, cancellation rule, expiry with working-hours option and expiry action, SLA pause, approvers as followers, and optional/required messages on accept and reject. Branches are accepted, rejected and cancelled; route all three.

### Task stage

Tasks have name, description, due date and responsible. Options include planning mode, dynamic creation, visible to end users, optional tasks and copied tasks. Optional tasks do not block the stage.

### Form and web service stages

Form stages use fields from the process variables and can apply visibility rules. Web service stages configure URL, method, authentication, headers, body and response mapping; a test call reaches the external system for real.

### Subprocesses and product delivery

Subprocesses create parallel child requests, optionally one per item of a list or user variable. Product delivery records fulfillment and can update assets.

## Reusable blocks and integrations

Reusable blocks are saved stage sequences with exposed variables mapped by reference. A block cannot contain another block, and a selection with branches leaving it cannot become a block. Blocks are managed from their own list and inserted from the builder menu.

Integration blocks are prebuilt connector stages. They require credentials before use; credentials are reusable across stages and processes.

## Design checks

- Use a process for stages, waits, approvals, tasks or child requests; use an automation for one event-driven action.
- A template alone can be a complete solution; do not add a process just to collect fields.
- Fix review errors before assigning categories; an invalid process cannot be published.
- Publish after every change; the draft does not affect running requests.
- Store IDs returned by child-request, announcement or API stages in variables before later stages need them.
- Back up an `.sdw` before a refactor and verify the published version after restoring.
