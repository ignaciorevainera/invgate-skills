# SLA and OLA

SLA and OLA are configured under `Config > Solicitudes > SLA & OLA` and stored in separate lists.

## SLA

SLA rules are split by service type: **resolution** and **first response**. Each service has its own list and creation form (`/admin_requests/sla/new/service_id/<service_id>`). A global rule is one rule among many; targets are per rule, not product defaults.

### Rule fields

| Setting | Options / meaning |
|---|---|
| Nombre | Rule name |
| Tiempo + unidad | Target duration in hours or minutes |
| Pausado | None, according to the helpdesk schedule, or custom shifts |
| Calendario de feriados | Optional holiday calendar |
| Zona horaria | Timezone used by the clock |
| Revaluar al modificar | Re-evaluate and apply a different SLA when the request changes |
| Conservar tiempo | Carry elapsed time when the SLA is modified |
| Tiempo de resolución para clientes | Not visible, AI estimated resolution time, or a custom resolution time shown to the customer |

The customer-facing estimated time is independent of SLA pauses.

### Conditions and actions

SLA rules use the same grouped condition tree as automations: properties and operators are event/schema driven. See [automations.md](automations.md) for the property and operator families.

Actions are organized in **groups by execution percentage**: each group has a percentage threshold (for example 75%) and a list of actions loaded from the shared action catalog. This is how warnings and escalations are expressed before the deadline.

### Clock behavior

- **First response**: creation to the first visible reply by any technical user with access, not only the assignee.
- **Resolution**: creation to solution submission.
- A clock runs on calendar hours or working hours. Working hours use the helpdesk schedule plus holidays.
- Once a rule reaches its target it is not re-evaluated; a later change does not restart it unless re-evaluation is explicitly enabled.
- Re-evaluation and carry-time are separate switches. Decide both before splitting a target into stages.

## Global options

The SLA & OLA screen holds two global switches: **Pausado de SLA** (request states that pause the SLA; QA shows `Ninguno`) and **Notificación de zona de riesgo de SLA** (warns while a resolution SLA is at risk). Individual rules add their own pause settings on top.

## OLA

OLA rules live at `/admin_requests/ola/list` and are created at `/admin_requests/ola/new`. An OLA measures an internal commitment and requires at least one helpdesk.

| Setting | Options / meaning |
|---|---|
| Mesas de ayuda | Helpdesks the rule applies to |
| Tiempo + unidad | Target duration in hours or minutes |
| Pausado según horario | None, custom shifts, or the helpdesk schedule |
| Calendario / zona horaria | Holiday calendar and timezone |
| Pausado según estado | Customer, date, external entity, request or automatic activity |
| Conservar tiempo transcurrido | Carry elapsed time from a previous OLA: from the same OLA or from a different OLA |
| Acciones por porcentaje | Action groups with a threshold, as in SLA |

OLA actions use their own section of the action catalog. As with SLA, they are the way to notify or escalate before the internal target is breached.

## Design checks

- Confirm the helpdesk working calendar before promising a working-hours target.
- Decide which waiting states pause the clock; pausing changes reported time.
- Use re-evaluation and carry-time deliberately; both can change reported compliance.
- Place actions at meaningful thresholds rather than only at expiry.
- A customer-visible estimate is not the SLA clock: it ignores pauses.
- Report SLA and OLA separately from request status; a solved request can still have breached a target.
