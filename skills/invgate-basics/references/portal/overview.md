# Service Management portal and configuration surface

Product reference for InvGate Service Management (Cloud). It describes capabilities and option shapes, not one tenant. Available options, labels and limits vary by plan, permissions and configuration; verify on the target instance.

## Navigation

Labels below are Spanish UI; each user sees their instance language. Routes are stable product routes.

| Label | Route |
|---|---|
| TABLERO | `/dashboard` |
| MI TRABAJO | `/mywork` |
| COORDINADOR | `/manager` |
| SOLICITUDES | `/incident/list` (redirects to the default saved filter) |
| SOLICITADOS | saved filter view, selected by filter id |
| CONOCIMIENTO | `/knowledgebase_articles/list` |
| REPORTES | `/reports` |
| CONFIG | `/admin_index` |

Creation and detail routes use the `/incident/*` family even though the admin routes use `/admin_requests/*`. Treat that split as product behavior, not a broken link.

## Configuration map

`CONFIG` groups: `General`, `Usuarios`, `Mesas de ayuda`, `Catálogo`, `Solicitudes`, `Artículos`, `Email`, `AI Hub`, `Integraciones`, `Gamification`, `Sistema`.

Sub-pages are anchors on one route; lists load through module endpoints:

| Area | Anchor | List endpoint |
|---|---|---|
| General > Portales | `admin_general#admin_general_portals` | — |
| Solicitudes > Personalizaciones | `admin_requests#admin_requests_customizations` | `/admin_requests/custom-fields/list`, `/admin_requests/templates/list`, `/admin_requests/canned-responses/list` |
| Solicitudes > Aprobaciones | `admin_requests#admin_requests_approvals` | `/admin_requests/approvals/list` |
| Solicitudes > Automatizaciones | `admin_requests#admin_requests_triggers` | `/admin_requests/triggers/list` |
| Solicitudes > SLA | `admin_requests#admin_requests_sla` | `/admin_requests/sla/list/service_id/<service_id>` |
| Solicitudes > OLA | `admin_requests#admin_requests_ola` | `/admin_requests/ola/list` |
| Solicitudes > Procesos | `admin_requests#admin_requests_workflows` | `/admin_workflows/manage` |
| Catálogo > Productos | `admin_catalog#admin_catalog_items` | — |
| Integraciones | `admin_integrations#admin_integrations_assets`, `..._api`, `..._global_credentials` | — |

Additional list endpoints: `/admin_requests/external-entities/list`, `/admin_workflows/building-block/list/type/non_biac`, `/admin_workflows/building-block/list/type/biac`. The BIAC list holds integration blocks; the other holds user-created reusable blocks.

## Request types

The product ships six default types: Pregunta, Incidente, Incidente mayor, Pedido de servicio, Problema and Pedido de cambio. Custom types extend the list up to the plan limit. The display name does not define the API `type_id`: confirm the mapping per instance.

## Portals

`Config > General > Portales` configures the agent self-service portal and the end-user self-service portal: logo, browser title, request-creation title, welcome title and custom logout URL. The modern self-service design has a preview before activation; migration timing is announced in the portal itself.

Logo guidance separates the 4:1 self-service/mobile asset from the 1:1 agent asset. File format and size limits are shown by the upload control, so read them there instead of assuming a fixed value.

## Integrations and API

`Config > Integraciones` contains applications (Teams, WhatsApp, Slack, Zapier, Jira, Azure DevOps), the Virtual Service Agent, the Asset Management integration, the API and global credentials. The API page exposes `https://<instance>/api/v1/`, a documentation link and credentials of type Basic and OAuth 2.0. Never copy credential values between instances.

## Module references

- [catalog.md](catalog.md)
- [helpdesks.md](helpdesks.md)
- [users-roles.md](users-roles.md)
- [knowledge-email-portal.md](knowledge-email-portal.md)
- [views-reports.md](views-reports.md)
- [integrations-api.md](integrations-api.md)
- [approvals.md](approvals.md)
- [customizations.md](customizations.md)
- [automations.md](automations.md)
- [sla-ola.md](sla-ola.md)
- [processes.md](processes.md)
- [requests.md](requests.md)
