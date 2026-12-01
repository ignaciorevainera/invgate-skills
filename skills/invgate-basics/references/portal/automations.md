# Automations

Automations live at `Config > Solicitudes > Automatizaciones` (`/admin_requests/triggers/list`). An automation is a named rule: one or more events, condition groups and ordered actions. The global option `Modo de ejecución de acciones automáticas` chooses between `La primera que cumpla las condiciones` and `Todas las que cumplan las condiciones`.

Lists can be exported and the screen also manages `Solicitudes programadas`. QA shows execution mode `Todas las que cumplan las condiciones`. Individual forms are at `/admin_requests/triggers/new` and `/admin_requests/triggers/new/id/<id>`.

## Events

`Nueva solicitud`, `Nueva respuesta en solicitud`, `Solicitud escalada`, `Cambio de prioridad de solicitud`, `Cambio de estado de solicitud`, `Cambio de categoría de solicitud`, `Cambio de estado de espera de solicitud`, `Cambio de ubicación de solicitud`, `Solicitud reasignada`, `Confirmación de solución aceptada`, `Confirmación de solución rechazada`, `Cambio en un campo personalizado`, `Cambio de sentimiento del cliente en la solicitud`, `Solicitud calificada por el cliente`.

Select every event that must evaluate the rule. The same condition can run at creation and again after a field changes.

## Conditions

Conditions are grouped. Rules inside a group join with AND; groups join with OR (`Cumplir con todas las siguientes condiciones` / `o cumplir con todas las siguientes condiciones`). The condition schema is event-dependent: available properties and operators are loaded for the chosen event, so build the tree after selecting events.

### Property families

| Family | Examples |
|---|---|
| Request core | Asunto, Descripción, Estado, Prioridad, Tipo, Origen, Categoría, ID, Ubicación, Mesa de ayuda |
| People | Agente, Cliente, Creador |
| Waiting | `En espera de` with per-state operators, including `not_on_hold` |
| Timing | `Momento de ejecución`: in/out of helpdesk working hours |
| Process | Proceso relacionado, Etapa del proceso, fields from each process |
| Custom fields | Every configured custom field, grouped under `Campos personalizados` |
| Satisfaction | Initial/current customer sentiment |
| Replies | Visibility of the last reply |

### Operator families

| Type | Operators |
|---|---|
| Text | is, is not, like, not like; custom text also string contains / not contains, defined / not defined |
| List / custom option | is, is not, in, not in, defined / not defined |
| Date | is, is not, date range, defined / not defined, after, before, after/before range, in the last N days, before N days, exactly N days ago, in the next N days, exactly N days |
| Number / id / rating | is, is not, in, not in, greater, less, greater/less or equal |
| Person | me, is, is not, in/not in company, helpdesk, location or group, email like, agent-position variants, not assigned |
| Tree | is child / is not child for category, helpdesk and location |
| Waiting | one operator per waiting state plus `not_on_hold` |
| Working hours | in working hours / outside working hours |

List options compare by the stable option hash, not the visible label. Read it from the field definition before writing a condition.

## Actions

Shared catalog (also used by approval automated actions):

`Disparar aprobación`, `Rechazar solicitud`, `Reasignar solicitud`, `Agregar observador`, `Enviar correo`, `Cambiar prioridad`, `Llamar a web service`, `Notificar SLA expirado`, `Notificar SLA`, `Escalar Solicitud`, `Cambiar categoría`, `Agregar tareas`, `Reabrir solicitud`, `Notificar OLA`, `Notificar OLA expirado`.

| Action | Configuration |
|---|---|
| Disparar aprobación | Choose a custom approval template |
| Reasignar solicitud | Target helpdesk/group, target agent |
| Agregar observador | Observer type (specific user or customer coordinator), user, notification subscription |
| Cambiar prioridad | Target priority (Baja…Crítica) |
| Cambiar categoría | Target category, optional reassignment re-evaluation |
| Agregar tareas | Name, description, due date, responsible, required/optional |
| Web service | URL, method, auth, headers, body, response mapping |
| Enviar correo | Recipients, template and request/custom-field variables |

Actions run in the listed order. A failing action can stop later actions unless failure handling is explicit. A web-service test call reaches the external system for real.

## Complex example

Event `Cambio en un campo personalizado`; conditions: custom field `is` a specific option AND helpdesk `is` a level AND `Momento de ejecución` `in_working_hours`; actions: add task → reassign to another level → add observer → send email with `CUSTOM_FIELD=<id>` variables. With execution mode `La primera que cumpla`, a second automation can then handle the opposite option without both firing.

## Design checks

- Choose the execution mode before adding overlapping rules.
- Group conditions by boolean meaning; a single OR tree is hard to reason about.
- Verify operators after changing events; the property/operator schema is regenerated.
- Build the negative case: which requests must not trigger the rule.
- Prefer native actions and connectors over a web service that calls the product's own API.
- Test web-service actions against a safe endpoint before publishing.
