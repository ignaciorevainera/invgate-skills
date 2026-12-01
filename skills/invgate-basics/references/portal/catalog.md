# Service catalog

The catalog lives at `Config > Catálogo > Catálogo de servicios` and has two surfaces: the category tree and the product catalog. Categories define what a user can request and where it is served; products define optional items that can be attached to categories or processes.

## Category tree

- The tree starts at `Raíz`; every category can have a parent and any depth. Reorganize mode changes parents and order.
- A category row shows its name and the helpdesk/level it routes to. A category without a level routes to the parent, which sends work to coordinators instead of agents.
- A category can be marked as a leaf-only selection or stay selectable with children. The catalog option `Modo de selección de catálogo` decides whether the whole tree or only leaves are selectable.
- `Orden personalizado` switches from alphabetical to manual order.
- `Recomendación de categorías` suggests categories from previous usage.

Row actions: pin/unpin (quick access), force chat with the Virtual Service Agent, duplicate, edit, delete. Delete is blocked when it would remove the last item.

## Category form

| Tab | Fields |
|---|---|
| General | Icon, name, description, keywords, pinned, conversational, parent |
| Options / assignment | Assign to helpdesk or process; helpdesk/level; advanced assignment rules; available request types and default; custom fields; request template; canned responses; visibility rules; solution-approval exception; request cancellation; custom approvals |
| Rules | Advanced assignment rules (condition groups) and automatic category rules |
| Knowledge Base | Knowledge categories, featured articles, default article |
| Products | Products offered from this category |

### Assignment

`Asignar a` switches between `Mesa de ayuda` and `Proceso`.

- Helpdesk mode routes to one helpdesk/level by default and can add advanced rules. Rule conditions use fields such as Cliente, Empresa del cliente, Grupo del cliente, Prioridad, Tipo and Ubicación, grouped with AND/OR.
- Process mode binds the category to a process; the process start form replaces the simple creation form.

### Types and form

`Tipos` selects which request types the category allows and `Tipo preseleccionado` sets the default. `Campos personalizados` adds fields to the creation form; `Plantillas de solicitudes` selects the description template; `Plantillas de respuesta` selects canned responses.

### Visibility and approvals

A category can apply one or more visibility rules, be exempt from solution confirmation, allow customer cancellation and require custom approvals. These options narrow the creation experience without changing the route.

## Visibility rules

Visibility rules are category-scoped and evaluated per role/portal. They combine:

- Roles: Administrador, Agente estándar, MDA Automatizaciones, Usuario final.
- Scope: groups, companies and locations.
- Portal type: Autoservicio, Agente.
- Category set: all categories visible, or selected categories plus a default.
- Priorities: allowed set and default.
- Date behavior: hide the occurrence date.
- Location behavior: customer locations only, or agents see all locations.

Rules are ordered. Confirm whether the instance uses first-match or cumulative evaluation before adding overlapping rules; overlapping rules are the usual cause of a category appearing for the wrong role.

## Products

`Config > Catálogo > Catálogo de productos` is separate from the category tree. A product has icon, name, description, keywords and categories; when Asset Management is integrated, it can link products from the Asset Management catalog to assign assets automatically. In processes, product offering is configured inside the process instead of the category.

An empty product catalog is valid; products are optional.

## Import, export and bulk edits

- `Importar categorías` accepts CSV. Download the template first; hierarchy levels are referenced by id and helpdesks accept name or id.
- `Exportar` exports the tree; use it before bulk changes.
- `Asignación masiva` changes the helpdesk/level for many categories at once.
- `Reorganizar` changes parent/order; review routes after moving branches.

## Design checks

- Bind categories to levels, not parent helpdesks.
- Keep one category per distinct form; do not reuse a category for unrelated fields.
- Decide leaf-only vs any-node before publishing the catalog.
- Test a category as each role and portal; visibility rules can hide it silently.
- Export the tree before a bulk reassignment or import.
