# Asset Management UI capabilities

Product-level capability map. Evidence tags: `[UI]` observed in the Cloud configuration map, `[Ops]` documented in operations/KB references, `[API]` from the v2 OpenAPI catalog, `[Verify]` not confirmed in the reviewed instance. No instance values are recorded.

## Cross-check with the main skill

| Topic | State | Note |
|---|---|---|
| Lifecycle states | Partly observed | UI showed states mapped to `Monitoreado` or `No monitoreado`; `Oculto` is documented but was not present in the reviewed instance. Treat it as plan/config dependent. |
| Discovery sources | Observed with naming drift | UI uses `Omnissa Workspace ONE`; older docs and the skill say `Workspace ONE`. Also adds PostgreSQL and SQL Server database sources. |
| MCP endpoint | Observed | `/mcp/v1/` with personal tokens and a BETA toggle. |
| Automations | Broader than the skill | UI showed scheduled triggers (monthly on first Monday), not only event triggers. |
| Agent secret key | Observed, never recorded | Deployment command carries `SECRET_KEY`; it is a credential, not documentation. |
| Asset types | Observed | Native vs custom types; native 3.x types include Kubernetes nodes/clusters, ESXi, Chromebook, tablet, phone. |

## Assets and CIs

- Explorers: assets, cloud assets, digital assets, other CIs, discovery results and audits.
- Fields are scoped per CI family/type; a field can apply to one or several types, or to all cloud asset types.
- Types are native or custom. Inventory ID templates define prefix, base, digits and suffix, and can use the ID as asset name.
- Smart tags classify assets by rule and re-evaluate on lifecycle change.
- General switches observed: geolocation, automatic merge, automatic connection cleanup, governance, automatic responsible assignment. Each has side effects; review before enabling.
- Governance for the database CI family requires evidence (who, when, why) for edits to governed properties; it does not fire on bulk edit, CSV import or API changes. `[Ops]`

Complex example: a governed database CI whose owner changes only after a recorded justification, with a scheduled automation notifying the owner 30 days before contract expiry.

## Software

- Explorer views: installed software, metering, compliance, OS updates and cloud subscriptions. `[Ops]`
- Metering requires the agent on Windows; compliance compares installations with licenses, and license type decides the missing-license math.
- Policies classify titles as allowed, forbidden or under review.
- Application services (Apache, IIS, SQL Server, Exchange and others) are discovered and can be registered as CIs or used in business applications. `[Ops]`
- AI tool detection reports Claude/Codex accounts and third-party components (MCP servers, skills, plugins). It is inventory telemetry, not DLP. `[Ops]`

## Contracts

- Software contracts cover licenses and suites; asset contracts cover maintenance, rental, leasing, support and warranty.
- License types: users (Named, Concurrent, CAL) and devices (Installations, CAL). Compliance depends on the type.
- A scheduler automation on a contract expiration date can call the Service Management API and open a renewal request. `[Ops]`

## Purchasing

- Vendors, product catalog, purchase orders, shipments and cost centers.
- Purchase-order APIs are available as an integration entry in Config. `[UI]`
- Cost centers are CIs with a unique code, optional parent, owner and tags; they link to assets, contracts and orders and feed chargeback reports. `[Ops]`

## CMDB

- Business applications group CIs with a diagram, relationships, requests and activity.
- Connections link two CIs through a validated type; they are visible from both ends. Connection types define allowed source and target CI types.
- Business-application relationships belong to the diagram and can only be edited there.
- Connections can be created through the public API and trigger automations. `[API]`
- Connection cleanup on CI deletion is configurable in CIs > General. `[UI]`

## Audits

- Physical audits compare expected assets in a location against scanned assets.
- Capture methods: RFID mobile app, QR codes and manual entry.
- Result states include expected, found, missing, misplaced, excluded and unknown. `[Ops]`
- Editing the scope of an audit with existing results recalculates the expected set. `[Ops]`
- Audits have a dedicated route under Assets. `[UI]`

## Automations

- Triggers: asset, agent and scheduler events. Scheduler allows recurring runs, for example monthly on the first Monday. `[UI]`
- Actions: email, update fields and software deployment; plan entitlements decide availability.
- Plan actions carefully: a scheduler action can call an external API, and automation can change lifecycle state.
- Governance does not record bulk edit, CSV import or API changes. `[Ops]`

## Dashboards, views and exports

- Explorer views can be saved and scheduled by email. Stock alerts use a view with the condition `send only if result count matches`. `[Ops]`
- View-based data export has no row limit, up to 1,500 columns, daily/weekly/monthly scheduling, a UUID and a stable URL for BI. Only custom views expose it, not predefined ones. `[Ops]`
- A Public API v2 endpoint supports the same export. `[API]`
- Dashboards include predefined and custom boards with global filters and PDF export. `[Ops]`

## Roles and visibility

- Roles define CI permissions per type: View / Edit / Manage.
- Rules filter by tags and smart tags and are incremental: the most permissive matching rule wins.
- `Manage` applies its tag filter only to viewing and editing; a newly created asset without required tags may be invisible to that role.
- Authentication, directory services and roles are under Settings > Usuarios. `[UI]`

## Agent, proxy and discovery

- Agent deployment has platform tabs, proxy/direct reporting, install vs reinstall, and compatibility notes. Installers come from InvGate update host and carry a secret key that must never be recorded. `[UI]`
- First agent report can take up to 10 minutes. `[UI]`
- Proxy sits under Config > Descubrimiento > Proxies. `[UI]`
- Discovery sources seen: InvGate Discovery, Apple, SOTI MobiControl, Omnissa Workspace ONE, Kubernetes, PostgreSQL, SQL Server, Google Cloud Platform, Microsoft Hyper-V, VMware, Microsoft Intune, Active Directory, AWS, Azure, JAMF and Google Workspace.
- Network discovery uses ICMP, TCP ports, DNS reverse, mDNS and ARP; discovered devices are reviewed and converted into assets. `[Ops]`

## API and MCP

- v2 base: `/public-api/v2`, OAuth 2.0 client credentials with `read` / `write` scopes; 85 paths and 125 operations. `[API]`
- Response envelopes vary by family; see [api-v2.md](api-v2.md).
- v1 (`/public-api`) covers locations, asset statuses, business applications and activity not exposed by v2. `[API]`
- MCP server is BETA at `/mcp/v1/` with personal tokens; `invgate-mcp` documents tool behavior.

## Guardrails

- Read-only navigation still produces normal server traffic on production instances.
- Never persist instance names, IDs, IPs, tokens, secret keys, counts or license details.
- Resolve type, field, location and lifecycle ids live in the target instance.
- Treat UI copy as unstable; several sources show English descriptions in a Spanish UI.
- Confirm plan entitlements before promising software deployment, metering or automation behavior.
