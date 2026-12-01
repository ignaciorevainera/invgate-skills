# Integrations and API

Integrations live at `Config > Integraciones`. Sections: Applications, Virtual Service Agent, Asset Management, API and Global credentials.

## Applications

Supported applications include Microsoft Teams, WhatsApp (beta), Slack, Zapier, Jira and Azure DevOps. The page exposes a public Service Management URL used by these integrations.

Application configuration usually combines a name, description, catalog categories and permissions. Jira, for example, asks for:

- Jira URL, user email and API key.
- Categories where the integration applies.
- Permission relation: Agentes, Coordinadores or Administradores.
- Visualization: Usuarios finales, Agentes, Coordinadores or Administradores.
- A reusable global credential.

Azure DevOps links requests to Work Items; Zapier connects to calendars and other SaaS tools; Teams/Slack expose the Virtual Service Agent inside those channels.

## Virtual Service Agent

Channels:

| Channel | Notes |
|---|---|
| Microsoft Teams | Requires the Teams application integration |
| WhatsApp | Beta; requires the WhatsApp integration |
| Slack | Requires the Slack integration |
| Chat integrado | Embedded in the self-service portal; beta |

Each channel can be enabled independently. Customization covers greeting, header greeting and closing message; `{{UserName}}` interpolates the user name; markdown-style links with a URL are supported. Channel settings include catalog scope, whether public KB content is allowed and whether conversations are shown in the request.

## Asset Management integration

The integration connects Service Management to ITAM sources. Supported types include InvGate Asset Management, SCCM, FileWave and Lansweeper.

Configuration includes name, catalog categories, server/URL, port, SSL, access code or credentials, config files and a menu shortcut. End-user controls decide whether users can link assets and search the inventory from a request. Link CIs to requests from native workflow stages where possible.

## API

The API page exposes the instance base `https://<instance>/api/v1/`, a documentation link and API credentials.

| Setting | Behavior |
|---|---|
| Autenticación | Basic, or OAuth 2.0 client credentials |
| Alias / client id / secret | Credential identity; the secret is shown only once |
| Permisos (scopes) | One scope per endpoint and method, for example `incident (GET)` and `incidents.by.view (GET)` |
| Grant type | `client_credentials` |
| Token URL | Instance-specific token endpoint |

Request the narrowest scope set that covers the integration. A missing scope is an authorization error, not a bad payload. The API is rate limited; batch reads instead of looping. See `invgate-api` for endpoint details.

## Global credentials

Global credentials are reusable secrets for web service stages and integrations. Types:

- OAuth 2.0 authorization code.
- HTTP basic.
- HTTP custom header.
- OAuth 2.0 client credentials.

Fields include alias, description, application id, client secret, token URL, scope, client authentication mode (credentials in body or header) and an OAuth token for flows that need a pre-obtained token. Credentials are referenced by integration or workflow stage, so rotate them centrally.

## Design checks

- Least privilege: per-endpoint scopes on API credentials, narrow permissions on app integrations.
- Store secrets only in the credential configuration; never in templates, workflows or docs.
- Global credentials are shared: rotating one affects every stage that references it.
- Enable a Virtual Service Agent channel only after its application integration is configured.
- Scope asset-integration categories deliberately; all categories exposes more inventory than most users need.
- Verify endpoints and scopes on the target instance; versions and plans change them.
