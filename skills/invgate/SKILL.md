---
name: invgate
description: Use when a user asks about InvGate Service Management or Asset Management without naming a skill, mixes several InvGate domains in one request, or asks which InvGate skill applies.
---

# InvGate skill router

## Overview

A dispatcher with no product facts. Its result is the ordered list of InvGate skills to load before answering. Skip it when the user already named a skill or the request is not about InvGate.

## Route table

| Signal in the request | Load |
|---|---|
| how InvGate works, onboarding, where a setting belongs, layer choice | `invgate-basics` |
| endpoint, payload, auth, scope, curl, HTTP error | `invgate-api` |
| live names/IDs, `get_enums`, current entities, MCP tools | `invgate-mcp` |
| designing catalog items, categories, custom fields, visibility rules, products | `invgate-catalog` |
| ticket HTML template, description template, variables | `invgate-templates` |
| process, `.sdw`, workflow stages, process approvals, Mermaid diagram | `invgate-workflows` |
| saved view, `view_id`, bulk export, reports, polling | `invgate-views` |
| inventory, discovery, agent, proxy, contracts, CMDB, Asset API v2 | `invgate-asset` |
| SOP, KB article, ADR, changelog, improvement proposal | `invgate-docs` |

## Load order

1. When real IDs or names are needed, load `invgate-mcp` before the skill that consumes them.
2. When the request asks where a setting lives and how to call it, load `invgate-basics` before `invgate-api`.
3. When two rows match with no dependency, load both; when none matches, ask one short clarifying question and route again.

Example: "traeme los estados reales y armame un curl para crear un ticket" → load `invgate-mcp`, then `invgate-api`.

## Common mistakes

- Answering from this skill instead of loading the routed skills.
- Routing on a product name alone when the user already named a skill.
- Loading all nine skills when one covers the request.
