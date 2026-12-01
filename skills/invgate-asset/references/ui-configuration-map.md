# Asset Management UI Configuration Map

Product-level map of navigation, configuration screens and discovery catalog in the Cloud UI. Observed read-only on 2026-11-30 / 2026-12-01. **No instance data is recorded here** — no asset names, IPs, IDs, credentials, tokens, secret keys, company identifiers or node counts. Routes, labels, tabs and settings apply to any Asset Management instance; resolve their values live on the target instance.

## Version evidence

- **Core v3.27**, shown in `Config > Sistema > Versión`. Matches the release index in [releases.md](releases.md).
- **Agent 3.58.1**, shown on the agent deployment page. The release log reports Agent 3.58; patch versions can differ.
- UI theme selector shows **Clásico / Veil**, with Veil active, consistent with the 3.0 Veil release.
- MCP server is labelled **BETA** and uses personal tokens; endpoint `/mcp/v1/`.
- Discovery catalog contains recently added sources (SOTI MobiControl, Kubernetes, Apple, SQL Server/PostgreSQL), consistent with 3.x releases.

## Navigation map (hash routes)

Main navigation:

| Label | Route |
|---|---|
| TABLERO | `/#/home/dashboard` |
| ACTIVOS | `/#/assets/explorer` |
| SOFTWARE | `/#/software/explorer` |
| CONTRATOS | `/#/contracts/explorer` |
| COMPRAS | `/#/procurement/purchase-orders` |
| CMDB | `/#/business/explorer` |
| OTROS CIS | `/#/others` |
| ACTIVIDADES | `/#/global-activities/explorer` |
| RECOMENDACIONES | `/#/smart-recommendations` |
| CONFIG | `/#/settings/index` |

Secondary asset routes seen: `/#/assets/cloud/explorer`, `/#/assets/digital/explorer`, `/#/assets/discovery`, `/#/assets/audits`.

Config top-level sections and their subpages (routes are not named after the visible label — use the route, not an assumed path):

| Section | Route | Subpages |
|---|---|---|
| General | `/#/settings/preferences` | Ubicaciones `settings/location`; Etiquetas `settings/tags`; Documentos `settings/documents`; Móvil `settings/mobile` |
| Usuarios | `/#/settings/users` | Autenticación `settings/users/authentication`; Servicios de directorio `settings/users/ldap`; Permisos `settings/users/roles` |
| CIs | `/#/settings/general` | Campos `settings/custom-fields`; Conexiones `settings/connection-definitions`; Tipos de activos `settings/asset-types`; Salud `settings/health`; Ciclo de vida `settings/asset-status`; ID de inventario `settings/inventory-pattern`; Automatizaciones `settings/automations`; Medición de software `settings/software-metering`; Depreciación `settings/depreciations` |
| Despliegue de software | `/#/settings/software-deployment` | Controles de seguridad `settings/software-deployment/feature-management`; Unidades compartidas `settings/software-deployment/shared-drives` |
| Descubrimiento | `/#/settings/agent-deploy` | Proxies `settings/agent-deploy/proxy`; Fuentes de descubrimiento `settings/assets-discovery`; Perfiles de SNMP `settings/snmp-profiles`; Impresoras `settings/printers-discovery` |
| Correo electrónico | `/#/settings/outgoing-emails` | — |
| AI Hub | `/#/settings/ai-hub` | Servidor MCP BETA `settings/ai-hub/mcp-server` |
| Integraciones | `/#/settings/service-management` | API `settings/api`; Escritorio remoto `settings/remote-desktop-integration`; APIs de garantía `settings/warranty-detection`; API de órdenes de compra `settings/purchase-apis` |
| Sistema | `/#/settings/system` | Privacidad `settings/privacy`; Eventos `settings/events` |

## Configuration surfaces observed

Presence and shape only, never the configured values.

- **CIs > General** exposes five switches: geolocalización de activos, fusión automática, limpieza automática de las conexiones afectadas, gobernanza, asignar responsables automáticamente. These match the guardrails in the main skill: lifecycle changes and merges have side effects, and connection cleanup is configurable.
- **Campos** lists custom fields with their type in the subtitle (`Campo del sistema`, `Texto`, `Lista`, `Área de texto`) and how many asset types they apply to, or `todos tipos de activos Cloud`. This confirms field scope is per CI family/type, not global.
- **Tipos de activos** separates `Tipo de activo Nativo` from `Tipo de activo Personalizado`, and shows the number of fields per type. Native types present include Chromebook, Cluster de Kubernetes, ESXi de VMware, Nodo de Kubernetes, Tablet, Teléfono — evidence that the 3.x asset types are live on this release. Custom types are instance-defined; do not hardcode them.
- **Ciclo de vida** shows instance-defined state names, each mapped to `Monitoreado` or `No monitoreado`. No `Oculto` state was present. The behavior, not the label, drives license counting and automation.
- **ID de inventario** has a setting for using the Inventory ID as the asset name, with a type selector, plus a templates section. This corroborates the skill's Inventory ID model.
- **Automatizaciones** can be time-scheduled (the instance has a monthly schedule on the first Monday), not only event-driven. Check both triggers and actions when reviewing an automation.
- **API** page has `Recursos`, `URL de acceso`, `Documentación de API` and credential creation. Credentials are scoped to `Service Management` and `Asset` resources and can be full-access. Never copy credential names, client IDs, secrets or tokens from this screen.
- **MCP** page confirms `/mcp/v1/` with personal tokens and a BETA enable toggle. Use the dedicated `invgate-mcp` skill for tool behavior.
- **Integraciones** also exposes Escritorio remoto, APIs de garantía and API de órdenes de compra. The purchase-order API entry is new in 3.25.
- **Sistema** shows product version, release notes link, subscription, demonstration mode and node count. Do not copy those values into skills or config files.

## Discovery source catalog shown in the UI

`InvGate Discovery`, `Apple`, `SOTI MobiControl`, `Omnissa Workspace ONE`, `Kubernetes`, `PostgreSQL`, `SQL Server`, `Google Cloud Platform`, `Microsoft Hyper-V`, `VMware`, `Microsoft Intune`, `Active Directory`, `Amazon Web Services`, `Microsoft Azure`, `JAMF`, `Google Workspace`.

Consequences for the skills:

- The source list in the main skill is a capability catalog, not a fixed enum. The UI uses **Omnissa Workspace ONE** where older docs say only `Workspace ONE`.
- Several catalog cards show English descriptions in a Spanish UI. Treat UI copy as unstable; confirm a source on the target instance before designing an integration.
- PostgreSQL and SQL Server discovery are database sources, not asset types. Keep the distinction from the software/CMDB explorers.

## Agent and proxy deployment

- The deployment page has platform tabs (Windows observed), a report target choice (proxy or direct to server), a new-installation vs reinstall switch, and compatibility notes by OS.
- Installers come from `https://www.invgate.tech/media/updates/` and the command carries `PROTOCOL`, `IP`, `PORT` and `SECRET_KEY`. **Never record or repeat the `SECRET_KEY`.** It is a deployment credential, not documentation.
- First agent report can take up to 10 minutes. Use this when diagnosing a newly installed agent that is not yet inventoried.
- The proxy screen exists under `Config > Descubrimiento > Proxies`; proxy state is instance data. Proxy sizing and ports remain as documented in [operations.md](operations.md).

## Guardrails

- Read-only navigation still produces normal server traffic on a production instance. No forms were submitted and no mutation buttons were used.
- `readOnly` browser tabs block input tools, but page JavaScript can still act; do not use `eval` with `fetch`, do not export, do not download and do not follow credential-bearing links.
- Do not persist production names, IDs, IPs, tokens, secret keys, counts or license details. Capture structure, labels, routes and behavior only.
- If a screen needs a decision (login, 2FA, consent), hand it to the user instead of solving it.
- If the popup of a password manager or extension covers the page, skip that screen rather than forcing a click.

## Cross-references

- API parameters, payloads and response shapes: [api-v2.md](api-v2.md).
- Version history: [releases.md](releases.md).
- Feature behavior and configuration: [operations.md](operations.md).
