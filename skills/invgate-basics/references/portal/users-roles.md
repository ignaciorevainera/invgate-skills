# Users, roles and notifications

User administration lives at `Config > Usuarios`. Its sections are Users, Groups/companies/locations, Authentication, Directory services, Roles and permissions, and Notifications.

## Users

Two base types:

- **Usuario final**: creates and follows requests, approves and rates; no license.
- **Agente**: resolves requests and can coordinate helpdesks or configure the product; consumes a license.

Agent licenses are **Nominal** (named user) or **Concurrente** (shared pool). The role assigned to a user is separate from the base type.

### User form

| Tab | Fields |
|---|---|
| Básico | Type, license, role, name, last name, username, email, groups, company, locations, password setup method |
| Contacto | Email, address, phone, office, mobile, other, fax |
| Localización | Language, timezone, country, city, location |
| Otros | Manager, department, position, employee number, document, birthday, custom attributes |
| Mesas de ayuda | Helpdesks the user belongs to |

Password setup methods are manual, temporary or user-defined. Language and timezone drive notification timing and the UI. Manager is used by approval rules based on the customer's manager.

Users can be imported from CSV and exported. The import form validates emails and offers a password-setup notification.

## Groups, companies and locations

| Entity | Definition |
|---|---|
| Grupo | Name only; used for visibility, approvals and notifications |
| Empresa | Name, groups and external id; new company members are automatically added to the selected groups |
| Ubicación | Name and parent in a location tree |

Companies and locations feed visibility rules, escalation criteria and automations. Removing a user from a company can also remove group membership, so review the group list when editing a company.

## Authentication

Authentication options hold authorized domains for new users and authentication services. Supported services include Google, Microsoft Identity Platform, LDAP and SAML. Each service has its own configuration; adding a service does not disable local login unless the instance policy says so.

## Directory services

Provisioning imports users, groups and locations from directory sources. LDAP sources support connection tests, preview lists, mass sync, import jobs and error counts. Preview before importing; a sync can change group membership and deactivate users.

## Roles and permissions

`Config > Usuarios > Roles y permisos` defines ACL roles. Default roles cover Administrator, Standard Agent and End User; custom roles can be added, duplicated, disabled, enabled or deleted. Each role holds a permission set per object, usually View / Edit / Manage, and can be assigned to specific users.

Use the smallest role that lets a user do the job. Combining a custom role with restricted helpdesks and visibility rules is how most least-privilege designs are expressed.

## Notifications

Notifications are configured per event type and channel. Available controls include per-type save, reset to defaults, CC addresses, test send and editing of the email template. Outgoing email accounts are configured separately under Email and attached per helpdesk where needed.

Notifications follow user language and timezone. A test send reaches real recipients.

## External users

External users interact by email: they create requests, receive updates, approve solutions and rate them, but cannot act as approvers inside the platform. They are generated from mail interaction or created via API and can be converted to internal users; the reverse is not supported.

## Design checks

- Choose license type before bulk-creating agents; nominal and concurrent licenses behave differently.
- Set manager for users who participate in manager-based approvals.
- Use groups, companies and locations deliberately: all three are filter dimensions.
- Least privilege: custom role + restricted helpdesk, not a broad default role.
- Preview directory imports; syncs can overwrite membership.
- Test notifications with a safe recipient; test sends are real.
