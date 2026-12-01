# Approvals

Custom approval templates live at `Config > Solicitudes > Aprobaciones`. A template is a combination of independent choices.

## Global settings

The same screen carries instance-wide switches for all three families: **Confirmaciones de solución** (enabled, categories exempted from confirmation, expiry and reminder), **Aprobaciones espontáneas** (enabled, SLA/OLA pause, who may cancel besides administrators, approvers as followers, expiry, reminder interval/count, optional or required message on accept and reject), and **Aprobaciones personalizadas** (templates enabled, who may cancel, reminder interval/count). Templates can inherit or override the cancellation rule.

## Approver rule

| Rule | Meaning |
|---|---|
| Usuarios específicos | Named approvers |
| Número de usuarios de un grupo o mesa de ayuda | At least N members of a helpdesk/group |
| Porcentaje de usuarios de un grupo o mesa de ayuda | Percentage of a helpdesk/group |
| Primera respuesta de usuarios de un grupo o mesa de ayuda | First vote from that set decides |
| Manager del cliente | Customer's manager; helpdesk coordinators act as fallback |

Workflow approval stages extend this set with `Variable del proceso`, `Número de usuarios de una variable del proceso`, `Porcentaje de usuarios de una variable del proceso` and `Primera respuesta de algún usuario de una variable del proceso`. The workflow cancellation list also differs: it adds the process helpdesk and drops author/coordinator.

## Independent options

- **Administrador de aprobación**: fallback user when designated approvers cannot act.
- **Cancellation**: inherit the global rule or choose administrators, author, approval administrator, assigned agent or coordinator.
- **Scope**: helpdesks and/or categories where the template can be requested. Define scope deliberately; an empty scope is broad.
- **Prompt**: optional or required description with configurable helper text.
- **Timing**: independent SLA and OLA pause, approvers as followers, expiry in minutes/hours/days, optional working-hours counting.
- **Expiry action**: accept, reject or cancel.
- **Voting messages**: optional or required reason on accept and on reject.
- **Automated actions**: three independent sets, run on accept, reject and cancel, drawn from the shared action catalog in [automations.md](automations.md).

Use the smallest combination that expresses the rule. Do not add approvals or automated actions without a business outcome.

## Design checks

- A rule based on "N users of a group" needs a group with enough active members.
- Expiry without a sensible expiry action leaves requests in an ambiguous state.
- Pausing SLA/OLA changes reported times; decide it before enabling.
- Automated actions can change priority, reassign, add observers or call web services; review the action, not only the trigger.
