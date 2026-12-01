# Custom fields and templates

`Config > Solicitudes > Personalizaciones` holds three lists: custom fields, request templates and canned responses. A separate shared-field list is used for fields reused across categories or processes.

## Custom fields

### Definition

| Setting | Behavior |
|---|---|
| Nombre / Descripción | Field label and helper text shown on the request form |
| Catálogo | Apply to all categories or to selected categories |
| Visible únicamente por agentes | Hide the field from end users |
| Editable únicamente por agentes | End users can see but not change the value |
| Tipo de campo | List, tree, text, number, checkbox, date, date/time, user, files, configuration items |

Some fields are predefined system fields with fixed behavior. Treat them as product features, not editable examples; inspect them before reusing their names in a template.

### Type-specific settings

- **List / tree**: options with label, key and stable hash; custom or alphabetical order.
- **Text**: format — none, number, integer, decimal, email, URL, IPv4, IPv6 or custom regex — plus an error message and a default value.
- **Number / date / date-time**: range or date behavior is configured in the type settings; read the form before assuming bounds.
- **User / files / configuration items**: source selector and cardinality are shown on the type panel.
- **Required**: not required, required for all actions, or required only for selected actions (create/edit, solve, cancel, reject).

The option **hash** is what conditions and formulas compare, not the visible label. Read it from the field definition before writing a rule.

### Scope and visibility

Catalog scope decides where the field appears. Agent-only visibility and agent-only editability are independent: a field can be visible to everyone and editable only by agents, or hidden from end users entirely. Required-by-action lets one field be mandatory at creation but optional when solving.

Shared fields are defined once and attached to several categories or process stages. Prefer a shared field when the same value must be reportable across branches.

## Request templates

A request template controls the creation form for one or more categories.

| Property | Behavior |
|---|---|
| Nombre / Categorías | Applies to one or more catalog categories |
| Idioma | One template holds several languages; the user sees their instance language |
| Asunto | Title shown at creation |
| Contenido | Rich content with native fields: text, textarea, select, checkbox, table |

Native fields support width, maximum length, email/URL formatting, default value, multi-select and mandatory. Keep each control `name` aligned with a custom field so the captured value stays reportable and usable in conditions.

Template content uses paragraph wrappers. Section titles use the blue heading pattern; helper text uses gray italics. Generic skeleton:

```html
<p><span style="color:#3498db;"><strong>Section title</strong></span></p>
<p>Label: <input name="field_name" required="required" type="text" /></p>
<p><span style="color:#7f8c8d"><em>Helper text.</em></span></p>
```

`Categorías` is template metadata (a multi-select category tree), not part of the HTML content. Confirm the template during field discovery with `invgate-mcp` before designing fields; option values and field ids are instance data.

## Canned responses

A response template has a title, helpdesk scope, category scope and rich body. It is selected by an agent while answering a request.

The body editor exposes variables. Two families:

- **Request variables**: `TICKET_TITLE`, `TICKET_DESCRIPTION`, `TICKET_NUMBER`, `TICKET_PRETTY_NUMBER`, `TICKET_STATUS`, `TICKET_PRIORITY`, `TICKET_TYPE`, `TICKET_CATEGORY`, `TICKET_CUSTOMER`, `TICKET_CUSTOMER_FNAME`, `TICKET_CUSTOMER_EMAIL`, `TICKET_CUSTOMER_PHONE`, `TICKET_CUSTOMER_COMPANIES`, `TICKET_CUSTOMER_GROUP`, `TICKET_CUSTOMER_LOCATIONS`, `TICKET_AGENT`, `TICKET_AGENT_FNAME`, `TICKET_CREATION_DATE`, `TICKET_OCCURRED_DATE`, `TICKET_LOCATION`, `TICKET_LOCATION_FULL_PATH`, `HELPDESK_NAME`, `ORGANIZATION`, `ATTACHED_FILES_DESCRIPTION_LINKS`.
- **Custom-field variables**: `CUSTOM_FIELD=<id>`, where the id must be resolved on the target instance.

Scope by helpdesk and category before publishing; a response template visible in the wrong queue can leak wording or internal process detail.

## Design checks

- A template alone can be a complete solution; do not add a process only to collect fields.
- Prefer native field types and format validation to free-text instructions.
- Use a custom regex with a clear error message when the format is known.
- Compare list options by hash in conditions and formulas.
- Reuse shared fields for values needed in more than one branch.
- Export or record field definitions before a bulk change; option hashes and IDs are not portable across instances.
