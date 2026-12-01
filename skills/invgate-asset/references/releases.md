# Asset Management Releases — Version Reference

Snapshot 2026-11-30. Official release log: https://releases.invgate.com/asset-management/releases/cloud/

## Where to look

| Page | What it shows |
|---|---|
| `/asset-management/releases/cloud/` | Latest core release log |
| `?type=core` / `?type=agent` / `?type=proxy` | Per-component current version and log |
| `?b=old&type=core` | Archive of older core versions |
| `/es/...` and `/pt/...` | Same content in Spanish and Portuguese |

Current versions at snapshot: **Core 3.27** (Nov 17, 2026), **Agent 3.58**, **Proxy 3.46**. Core ships roughly every two weeks. The archive holds **230 core versions**, from 1.7.0 (Mar 22, 2019) to 3.27. Agent and proxy publish their current version only; the `?b=old` archive is populated for core.

Major lines: 1.x (2019–2023), **2.0** (Nov 10, 2023), **3.0** (Nov 5, 2025).

## Core 3.x index

Highlights only; the release page carries the full feature and bug-fix list.

| Version | Date | Main changes |
|---|---|---|
| 3.27 | Nov 17, 2026 | ID column in the Business Applications explorer |
| 3.26 | Nov 3, 2026 | French UI; more MCP tools; high-contrast display |
| 3.25 | Oct 20, 2026 | Connections in IGSM, BA diagrams and Public API; CDW integration and multiple shipments per purchase order; warranty detection |
| 3.24 | Oct 5, 2026 | AI tool usage detection; digital asset inventory; new currency symbol |
| 3.23 | Sep 23, 2026 | Custom fields for locations; filter and automate on CI connections; JSON body for Web Service Call actions |
| 3.22 | Sep 8, 2026 | Financials tab for VMware ESXi assets |
| 3.21 | Aug 25, 2026 | Connections between CIs; deployment self-approval block; tags in hardware leasing licensees |
| 3.20 | Aug 11, 2026 | Serverless/container AWS discovery; RFID physical audits; API key changes logged as events |
| 3.19 | Jul 28, 2026 | Contracts and licenses in Public API v2; inactive Intune device detection |
| 3.18 | Jul 15, 2026 | Automate SM request creation; flexible document templates; new currency symbol |
| 3.17 | Jun 30, 2026 | Custom fields on mobile; cleanup of non-reporting unapproved agents; cost center management |
| 3.16 | Jun 17, 2026 | Cost center management; smart recommendations; scheduled data export for CI reporting |
| 3.15 | Jun 2, 2026 | Find assets from an external list; purchase orders from CSV; location-level access control |
| 3.14 | May 19, 2026 | BA diagram mapping suggestions; tags in cloud asset explorer; cloud asset owners |
| 3.13 | May 7, 2026 | Smart recommendations; end-of-life detection for assets and databases |
| 3.12 | Apr 20, 2026 | Editable format field on computers/servers; OS build fields; asset merge includes SM requests |
| 3.11 | Apr 9, 2026 | Cloud asset status management; relationship suggestions; geolocation permission |
| 3.10 | Mar 27, 2026 | Bulk asset creation from network discovery |
| 3.9 | Mar 10, 2026 | Application service relationship suggestions; Linux application service discovery; empty-property filters |
| 3.8 | Feb 25, 2026 | Application service relationship suggestions |
| 3.7 | Feb 10, 2026 | Auto-healing via deployment actions; application service CI; move multiple CIs in BA diagrams |
| 3.6 | Jan 27, 2026 | Storage automation variable; built-in deployment packages; SQL Server discovery |
| 3.5 | Jan 13, 2026 | CRC currency symbol; built-in deployment packages |
| 3.4 | Jan 2, 2026 | Subnet-range and week filters; GKE discovery; ESXi and Chromebook manual creation; Chromebooks in Public API |
| 3.3 | Dec 16, 2025 | Computer usage insights; PLN currency; SCIM email validation |
| 3.2 | Dec 2, 2025 | Zendesk integration; manager-targeted automation alerts; deployment shortcuts |
| 3.1 | Nov 18, 2025 | Vendors API and vendors in CMDB; BA diagram sharing; bulk cloud subscription CSV upload |
| 3.0 | Nov 5, 2025 | Veil design; upgraded vendor management; chain of custody |

## Public API and MCP timeline

Version, date and the change that affects API or integration work.

| Version | Date | Change |
|---|---|---|
| 3.27 | Nov 17, 2026 | Business Applications explorer shows the ID, useful when matching API records |
| 3.26 | Nov 3, 2026 | Additional Asset Management MCP tools |
| 3.25 | Oct 20, 2026 | Public API exposes native and custom CI connections; custom connections can be created, updated and deleted |
| 3.20 | Aug 11, 2026 | API key create/update/delete recorded in Settings > System > Events |
| 3.19 | Jul 28, 2026 | Public API v2 supports asset and software contracts, plus license assignment |
| 3.4 | Jan 2, 2026 | `/chromebooks/` endpoints in Public API (Workspace status, IMEI) |
| 3.1 | Nov 18, 2025 | Vendors API and vendors as CMDB CIs |
| 2.48 | Sep 10, 2025 | Remote session data through the Public API |
| 2.45 | Aug 1, 2025 | `/computers/` returns the last logged-in user |
| 2.39 | May 6, 2025 | Attachments to CIs through the Public API |
| 2.30 | Jan 3, 2025 | Business Application relationships exported through the Public API |
| 2.1 | Nov 22, 2023 | v2 rewrite for assets and computers (`assets-lite`, `computers`) |
| 1.119 | Oct 27, 2023 | Custom field values via v2; people list and detail via v2 |
| 1.117 | Sep 29, 2023 | Document templates and PDF render via v2 |
| 1.115 | Aug 30, 2023 | Finance via v2; cost centers and suppliers endpoints |
| 1.91 | Sep 15, 2022 | Document creation through the API |
| 1.66 | Oct 4, 2021 | Asset status filter on `assets-lite`; `asset-types` endpoint |
| 1.61 | Jul 14, 2021 | Custom fields endpoint |
| 1.55 | Apr 28, 2021 | Create and update owners through the API |
| 1.46 | Nov 26, 2020 | API documentation redesign with parameters and response formats |
| 1.39.6 | Oct 5, 2020 | `keyword_exact` filter |
| 1.39.5 | Sep 25, 2020 | Asset creation falls back to inventory ID, then a generated name |
| 1.36.1 | Aug 10, 2020 | Read-only API credentials |
| 1.29 | Mar 2, 2020 | Reported RAM, motherboard and storage in `computers`; `status_behavior` filter |
| 1.27 | Feb 3, 2020 | Create and update assets; people filter by location |
| 1.19 | Oct 21, 2019 | Assets endpoint |
| 1.18 | Oct 7, 2019 | Owner assignment |
| 1.17 | Sep 23, 2019 | Asset lifecycle status |
| 1.16 | Sep 9, 2019 | Users endpoint |
| 1.13 | Jul 2, 2019 | Edit asset location and inventory ID |

## Reading release notes correctly

- Endpoint names in notes drift from the current spec. Notes say `/chromebook`, `/custom-field-value/`, `/document-template` and `/cost-centers`; the published v2 uses `/chromebooks/`, `/custom-field-value-cis/`, `/document-templates/` and `/cost-center/`. The OpenAPI document wins.
- A note says "Public API" without a version. Historic notes before 2.1 describe v1 paths; check the current `/public-api/v2` spec before reusing a payload.
- Cloud receives features first. On-Premise instances lag and some plan-gated features never appear there. Confirm on the target instance.
- Agent, proxy and core version independently. An agent feature may require a newer core, and vice versa.
- Release dates are Cloud rollout dates, not the date the target instance received the change.
- Reply with the version and date when a behavior changed, for example "available since core 3.25 (Oct 20, 2026)". If the instance is older, say the feature is absent instead of describing it as current.

## Cross-references

- API parameters, payloads and response shapes: [api-v2.md](api-v2.md).
- Feature behavior and configuration: [operations.md](operations.md).
