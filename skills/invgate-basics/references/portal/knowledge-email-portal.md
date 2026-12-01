# Knowledge Base, email and portals

## Knowledge Base

Articles live at `Config > Artículos` and `Conocimiento`. The article list exposes category, id, creation date, status, published version, draft version, solved requests, rating, views, last view, visibility, last edit and responsible user.

### States and visibility

- **Estado**: Borrador or Publicado. A published article can still have an in-progress draft version; publishing a draft creates a new version.
- **Acceso**: Deshabilitado, Acceso privado or Usuarios registrados. Access controls who can search articles and receive suggestions while creating a request.
- **Comentarios**: all registered users or editors only.
- **Responsable**: owner of the article; useful for review and freshness.

### Configuration

`Config > Articulos` holds global access, comment permissions and per-portal permissions. Articles are organized in categories and can also be exposed as **fragmentos** for reuse. Integrations import and synchronize articles from external knowledge sources.

Catalog categories can attach KB categories, featured articles and a default article that opens before request creation. Use that to answer common questions before a ticket is created.

## Email

Email configuration lives at `Config > Email` with two sections.

### Outgoing

Outgoing accounts are added per helpdesk. Global options control:

- Attachments sent as actual attachments or as download links.
- Authentication required for link downloads.
- HTTPS in links generated from email.

Templates and notifications use these accounts; a test send reaches real recipients.

### Incoming

Incoming accounts define how mail becomes a request:

| Setting | Options |
|---|---|
| Servidor | Custom IMAP/POP3, Google, Gmail OAuth 2.0, Microsoft, OAuth 2.0 variants |
| Seguridad | None, SSL/TLS, STARTTLS |
| Autenticación | None, Basic, OAuth 2.0 |
| Sincronización | All unread mail, or a custom window from a date/time |
| Eliminar correos | Whether mail is removed after processing |
| Categoría / prioridad por defecto | Applied to requests created from that account |
| Usuarios desconocidos | Disabled, register as external, register as internal |
| Observadores por correo | Add external users as watchers from mail interaction |

Global incoming options allow replies by email (commenting on a request by replying) and creation of new requests from internal users by email. Both require at least one active incoming account.

External users interact by email only and can be converted to internal users; the reverse is not supported.

## Portals

Portals are configured at `Config > General > Portales`. There are two: the end-user self-service portal and the agent portal for agents' personal requests.

| Setting | Behavior |
|---|---|
| Nuevo diseño del portal de autoservicio | Modern Cloud design with preview before activation |
| Logo | Different assets for self-service/mobile and for the agent portal |
| Títulos | Browser/tab name, welcome title and request-creation title |
| URL personalizada de cierre de sesión | Redirect target after logout |
| Previsualización | Preview with sample data before activating changes |

The modern portal keeps search and the Virtual Service Agent visible, groups pending approvals and open requests, and can force a conversation before a request is created for conversational categories. Quick requests give users shortcuts to frequent categories.

The self-service creation flow is driven by the catalog: allowed categories, visibility rules, custom fields and description templates decide the form a user sees.

## Design checks

- Keep articles short, versioned and owned; publish only reviewed drafts.
- Use KB suggestions and default articles to deflect repeat requests.
- Configure at least one incoming account before enabling reply-by-email or create-by-email.
- Choose unknown-user handling deliberately; registering internal users from mail can affect licenses.
- Test outgoing links and attachments with a real recipient.
- Preview portal branding before activation; logos and titles are user-facing.
