# Requests: creation, lists and filters

## Creation

Agents create from `/incident/create`; end users create from the self-service portal. The form is driven by the chosen category: template, custom fields and catalog visibility decide what appears.

Creation options include requester, category, type, priority, title, description and category-specific fields. A category can be bound to a process, which replaces the simple form with the process start form.

## List filters

The request list exposes field filters and saved views:

- Field filters: `Estado`, `Prioridad`, `Mesa de ayuda`, `Agente`, `Última actualización`, `Fecha de actualización`.
- Saved views: `No solucionados`, `Solucionados`, `No asignados`, `Mesas de ayuda`, `Mis Solicitudes`, `Aprobaciones`, `Tareas`, `Órdenes`.

Saved views are addressed by filter id. Do not hardcode a filter id across instances.

## Request origin (Origen)

`Origen` is a system-defined, read-only enum: sources cannot be added, renamed or deleted, and there is no configuration screen for them. You only choose the source recorded at creation (`source_id` via API/MCP) and use **Origen** as a condition in automations (event `Nueva solicitud`), as a saved-view filter or in reports. Resolve the available IDs per instance with `get_enums` or `GET /incident.attributes.source`; do not hardcode them.

## Request options

`Config > Solicitudes > General` controls request id format, inactivity reminders for agent and customer, inactivity expiry, default message privacy (public/private), cancellation by category, end-user collaboration, observers/mentions, delegated approvals, public comments on closed/rejected/cancelled requests, restricted mode, internal-comment visibility, manual assignment, creation of new customers by agents, hiding selected actions from agents, editing own messages within one hour, agent self-assignment inside the same level, and request/message translations. The same screen exposes **Importar solicitudes** and an **Entidades externas** list (add/edit/delete).

Restricted mode limits lists to the user's helpdesks, groups, companies or observed helpdesks. Confirm it before designing a role or view.

## Request types

`Config > Solicitudes > Tipos` lists each type with a description. System types are marked `PREDEFINIDO` (QA: Pregunta, Incidente, Incidente mayor, Pedido de servicio, Problema, Pedido de cambio) and cannot be removed; custom types can be added.

## Reading requests

Use `invgate-views` for saved views and bulk reads, and `invgate-api` for field-level payloads. The list is a UI projection; API field names and enum ids must be resolved live.
