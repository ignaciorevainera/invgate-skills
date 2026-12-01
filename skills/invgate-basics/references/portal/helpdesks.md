# Helpdesks and levels

Helpdesks live at `Config > Mesas de ayuda`. They define who works a request and when. Categories bind to a **level**, not to the parent helpdesk, because assignment engines and agents live on levels.

## Structure

```text
Helpdesk (coordinators)
└── Subhelpdesk or level (agents, assignment engine)
    └── Agents
```

- **Coordinadores**: manage a helpdesk/subhelpdesk and its requests.
- **Agentes**: work requests; they consume a license.
- Levels are generated from their parent and cannot be renamed independently.
- A category pointing to the parent routes work to coordinators instead of agents.

## Global options

| Option | Behavior |
|---|---|
| Mesa de ayuda predeterminada | Receives requests that cannot be assigned or escalated |
| Reasignación de solicitudes | `Solo niveles` or `Mesas de ayuda y niveles` |
| Ausencias por agentes | Lets agents manage their own absences |

Lists can be imported and exported; `Actualización masiva` changes many rows at once.

## Row actions

Helpdesks and levels expose: observers, escalations, working hours, outgoing email account (helpdesks only), duplicate, edit, delete. Levels have their own edit/clone/delete actions. Deletion warns when child helpdesks or scheduled/predetermined helpdesks are involved.

### Edit helpdesk

Name, parent and `Mesa restringida`. Restricted mode limits who can see and work requests in that branch.

### Edit level

Choose the assignment engine and the agents.

| Engine | Behavior |
|---|---|
| Round Robin | Rotates requests across agents, equalizing workload |
| Carga de trabajo | Assigns to the agent with the least pending work |
| Libre | Agents take requests themselves; no automatic assignment |
| Decisión del coordinador | Coordinators assign each request |
| Asignación inteligente | AI selects by experience, availability and workload |

Agents are added from a level-specific selector. A level can have multiple shifts and an outgoing email account is configured on the parent helpdesk.

## Escalations

Escalation rules have a default fallback helpdesk and ordered condition groups. Rule criteria include Categoría, Cliente, Empresa del cliente, Grupo del cliente, Prioridad, Tipo and Ubicación. If no rule matches, the request escalates to the default helpdesk.

## Working hours

Assignment of working hours is per helpdesk/level and per user:

- **Turnos**: one or more shifts selected for the helpdesk.
- **Feriados**: optional holiday calendar.
- **Huso horario**: timezone used by the schedule.
- **Después del horario**: `Escalar` or `Asignar en próximo turno`.

Shifts and holidays are managed under `Config > Mesas de ayuda > Jornadas laborales`. The same calendar feeds working-hour SLAs and automations that evaluate `Momento de ejecución`.

## Observers and email

Observers are configured as users and groups at helpdesk level. They see activity without acting unless they become collaborators. The outgoing email account attached to a helpdesk is used for outbound messages from that queue.

## Design checks

- Bind categories to levels; keep parent helpdesks for coordination and fallback.
- Pick the assignment engine before adding agents; changing it changes routing behavior.
- Define shifts and holidays before promising working-hours targets.
- Test escalation rules against the fallback case.
- A restricted helpdesk can make a category invisible to the wrong role; test as each role.
