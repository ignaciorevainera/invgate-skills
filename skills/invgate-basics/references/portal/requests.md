# Requests: creation, lists and filters

## Creation

Agents create from `/incident/create`; end users create from the self-service portal. The form is driven by the chosen category: template, custom fields and catalog visibility decide what appears.

Creation options include requester, category, type, priority, title, description and category-specific fields. A category can be bound to a process, which replaces the simple form with the process start form.

## List filters

The request list exposes field filters and saved views:

- Field filters: `Estado`, `Prioridad`, `Mesa de ayuda`, `Agente`, `Última actualización`, `Fecha de actualización`.
- Saved views: `No solucionados`, `Solucionados`, `No asignados`, `Mesas de ayuda`, `Mis Solicitudes`, `Aprobaciones`, `Tareas`, `Órdenes`.

Saved views are addressed by filter id. Do not hardcode a filter id across instances.

## Request options

`Config > Solicitudes > General` controls request id format, inactivity reminders for agent and customer, inactivity expiry, default message privacy (public/private), cancellation by category, end-user collaboration, observers/mentions, delegated approvals, public comments on closed/rejected/cancelled requests, restricted mode, internal-comment visibility and manual assignment.

Restricted mode limits lists to the user's helpdesks, groups, companies or observed helpdesks. Confirm it before designing a role or view.

## Reading requests

Use `invgate-views` for saved views and bulk reads, and `invgate-api` for field-level payloads. The list is a UI projection; API field names and enum ids must be resolved live.
