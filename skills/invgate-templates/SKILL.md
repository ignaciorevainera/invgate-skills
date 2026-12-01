---
name: invgate-templates
description: >-
  Use this skill when the user asks to generate, design, or create HTML customization templates for InvGate tickets.
---

# InvGate Customization Templates

This skill provides instructions for generating HTML forms and templates tailored for the InvGate ticketing system.
When the user requests a new template or form fields for InvGate, strictly follow these design and structure rules.

## Where a Template Lives

Templates are configured at **Config > Solicitudes > Personalizaciones** and applied per category at request creation.

| Property | Behavior |
|---|---|
| Nombre / Categorías | A template applies to one or more catalog categories |
| Idioma | One template holds several languages; the user sees it in their instance language |
| Asunto | Title shown to the user when creating the request |
| Contenido | Rich content with native fields: text, textarea, select, checkbox, table |

Native fields are configurable: width, max characters, email/URL formatting, default value, multi-select and mandatory. They produce the same HTML controls listed below; keep `name` and `required` aligned with the custom fields so captured values are reportable.

## Design Rules

1. **HTML Structure (`<p>`)**: InvGate's editor requires fields and text to be wrapped in paragraph `<p>` tags. Do not use `<div>` or `<label>` wrappers. Every distinct line, title, or field must be enclosed in its own `<p>` or alongside its text inside a `<p>`.

2. **Section Titles**: Titles or main categories must be styled with blue color (`#3498db`) and bold text (`<strong>`).
   ```html
   <p><span style="color:#3498db"><strong>Título de la sección:</strong></span></p>
   ```

3. **Helper Text / Notes**: Explanatory text or notes must be italicized and colored gray.
   ```html
   <span style="color:#7f8c8d"><em>Texto aclaratorio.</em></span>
   ```

4. **Required Fields**: By default, ALL form inputs (`<input>`, `<select>`, `<textarea>`) must include the attribute `required="required"` unless the user explicitly states the field is optional.

## Field Examples

### Textarea
```html
<p><span style="color:#3498db"><strong>Motivo de la Solicitud:</strong></span></p>
<p><span style="color:#2980b9"><textarea cols="40" name="Motivo" required="required" rows="2"></textarea></span></p>
```

### Simple Text Input with Inline Helper
```html
<p>DNI n.&ordm;&nbsp;<input maxlength="8" name="DNI" required="required" size="8" type="text" />&nbsp;<span style="color:#7f8c8d"><em>Sin puntos ni espacios.</em></span></p>
```

### Multiple Select (Dropdown)
```html
<p><span style="color:#3498db"><strong>Sistemas Afectados:</strong></span></p>
<p><select multiple="multiple" name="Sistemas" required="required" size="3">
  <option value="ERP">ERP</option>
  <option value="CRM">CRM</option>
  <option value="Mail">Mail</option>
</select></p>
```

## Workflow

1. Acknowledge the user's request for an InvGate template.
2. Ask for the list of fields they want to include if they haven't provided them.
3. Generate the HTML code applying the exact tags and styles described above.
4. Output the raw HTML code block so the user can easily copy and paste it into InvGate.

## Field Discovery

When an InvGate MCP server is available, use `invgate-mcp` (`get_category_creation_form`) to see which custom fields and option values a category already defines before designing a template. Never reuse option values or IDs from a different instance.

## Official Documentation

See [customizations](../invgate-basics/references/portal/customizations.md) for the template property model and a generic HTML skeleton.

[`references/official-kb.md`](references/official-kb.md) — template configuration, category binding and multilingual behavior.

## Citing the Source

When the answer depends on a topic with a **dedicated** KB article, close the response with:

Más información:
- [Título del artículo](https://support.invgate.com/knowledgebase_articles/show/index/article_id/1550) — KB #1550

- Up to **3** citations, one per distinct topic covered in the answer.
- Only dedicated articles. No article, no citation; never infer an ID.
- Prefer links from `references/official-kb.md`.
- Omit when the answer comes from live instance data or is a design recommendation.
- Use the label in the user's language (`Más información` / `Further reading`).
