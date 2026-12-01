# Asset Management Public API v2 — Endpoint Reference

Source: the OpenAPI 2.0 document served by the instance at `/public-api/swagger/v2/?format=openapi`. Snapshot 2026-11-30, Cloud instance. **85 paths, 125 operations.** This is the product endpoint set, not an instance contract: plans, versions and custom configuration change what the instance accepts. Every ID below is instance data.

## Connection and authentication

- Base URL: `https://[instance]/public-api/v2`. Most paths end with a slash; `/data-export` and the `/integrations/cdw/*` paths do not.
- v1 lives at `https://[instance]/public-api` (no `/v1` segment). Use it only for what v2 does not expose; see [v1](#v1-api-only-for-what-v2-does-not-cover).
- Authentication: OAuth 2.0 client credentials. Token URL `/oauth2/token/`; scopes `read` and `write`.
- A credential marked **read-only** accepts GET only. Without that flag it can POST, PUT, PATCH and DELETE.
- General limit: **1,000 requests per minute**. `assets-lite`, custom field values and `health` have plan-based limits. Batch reads instead of looping per asset.
- `Content-Type: application/json` for everything except `/attachments/` (multipart).

```bash
curl -X POST "https://[instance]/oauth2/token/" \
  -d "grant_type=client_credentials" \
  -d "client_id=$AM_CLIENT_ID" \
  -d "client_secret=$AM_CLIENT_SECRET" \
  -d "scopes=read"
```

The scope parameter name and the token lifetime are instance settings. Read them from the credential page under **Settings > Integrations > API** before coding.

## Response formats

| Family | Envelope |
|---|---|
| Standard list | `{count, next, previous, results}` |
| Standard detail | bare object |
| Cursor list | `{next, previous, results}` — `installed-software` |
| No total | `{next, previous, results}` — `software`, `software-versions` (pagination omits `count` on purpose) |
| Plain array | `asset-types`, `connection-types/families`, `connection-types/compatible-families`, remote-desktop integrations |
| JSON:API | `computers`, `servers` and the v1-only resources: `data[].attributes/relationships`, `links`, `meta.pagination` |
| Delete | `204`, no body |

Errors use the JSON:API error object, not the flat `{status, info}` of the Service Management API:

```json
{
  "errors": [
    {
      "detail": "Invalid pk \"0\" - object does not exist.",
      "source": { "pointer": "/data/attributes/location" },
      "status": "400"
    }
  ]
}
```

Codes in use: `200`, `201`, `204`, `400` (payload or business rule), `401` (missing or invalid credentials), `403` (read-only credential or feature disabled), `404`, `429` under rate limiting, `500` on the CDW webhooks.

## Endpoint catalog

Legend: `*` marks a required query parameter. `—` means the operation has none. Body fields are listed with `req:` for required ones. Response cells list top-level fields; `results[...]` lists the fields of each list item.

### Assets and inventory

| Operation | Query parameters | Body | Response 200/201 |
|---|---|---|---|
| `GET` `/asset-types/` | — | — | array [asset_type_code, icon, is_active, name, type] |
| `GET` `/assets-lite/detail/` | inventory_id, name, owner__email, owner__name, serial, status_behavior, physical_identifier_epc, asset_physical_tag, asset_types, ids, owner, keyword, keyword_exact, status_name, location_ids, location_ids_or_location_empty, owner_is_empty, location_is_empty, status_ids, tag_ids, ordering | — | {count,next,previous,results} with nested owner, location, sources and finance |
| `GET` `/assets-lite/{id}/` | — | — | {id, asset_type, name, serial, inventory_id, asset_physical_tag, physical_identifier_epc, created_at, reported_at, updated_at, manufacturer, model, commercial_model, default_ip, sources, owner, status, location, finance} |
| `GET` `/assets-lite/` | inventory_id, name, owner__email, owner__name, serial, status_behavior, physical_identifier_epc, asset_physical_tag, asset_types, ids, owner, keyword, keyword_exact, status_name, location_ids, location_ids_or_location_empty, owner_is_empty, location_is_empty, status_ids, tag_ids, ordering | — | {count,next,previous,results} results[core asset fields] — no page/page_size documented |
| `GET` `/chromebooks/{id}/` | — | — | {id, asset_name, imei, workspace_status} |
| `GET` `/chromebooks/` | name, chrome_status, ids, ordering, page | — | {count,next,previous,results} results[id, asset_name, imei, workspace_status] |
| `GET` `/cloud-assets/{id}/` | — | — | {id, name, source, created_at, reported_at, updated_at, cloudasset_type, cloudasset_type_code, category, provider, region, management_group_id, resource_container_id} |
| `GET` `/cloud-assets/` | name, ids, providers, categories, regions, cloudasset_types, ordering, page | — | {count,next,previous,results} results[id, name, source, created_at, reported_at, updated_at, cloudasset_type, cloudasset_type_code, category, provider, region, management_group_id, resource_container_id] |
| `GET` `/computers/{id}/remote-desktop-integration/` | os | — | array [client_logo, connection_url, integration_id, ips, name, supported_os, type] |
| `GET` `/computers/{id}/` | include | — | JSON:API single object (spec example mirrors the list) |
| `GET` `/computers/` | inventory_id, name, owner__email, owner__name, serial, status_behavior, physical_identifier_epc, asset_physical_tag, ids, owner, keyword, keyword_exact, status_name, location_ids, location_ids_or_location_empty, owner_is_empty, location_is_empty, status_ids, tag_ids, hostname, default_ip, ordering, page, page_size, include | — | JSON:API {links,data,meta.pagination} attributes[total_storage, total_ram, format_type, name, inventory_id, serial, virtual, firewall_status, antivirus_status, connectivity_status, last_logged_user] |
| `GET` `/database-system/{id}/` | — | — | {id, name, sources, created_at, reported_at, updated_at, datasystem_type, datasystem_type_code, engine, engine_version, ip_address, port, database_count, owner} |
| `GET` `/database-system/` | name, ids, ordering, page | — | {count,next,previous,results} results[id, name, sources, created_at, reported_at, updated_at, datasystem_type, datasystem_type_code, engine, engine_version, ip_address, port, database_count, owner] |
| `GET` `/installed-software/{id}/` | — | — | {id, resource_type, install_date, install_path, uninstall_call, computer, version} |
| `GET` `/installed-software/` | os_info__asset_id, asset_id, ordering, cursor | — | {next,previous,results} cursor pagination, no count |
| `GET` `/manufacturers/{id}/` | — | — | {id, name} |
| `GET` `/manufacturers/` | name, type_code, ordering, page | — | {count,next,previous,results} results[id, name] |
| `GET` `/os-updates/{id}/` | — | — | {id, install_date, status, computer, os_update_version} |
| `GET` `/os-updates/` | os_info__asset_id, asset_id, ordering, page | — | {count,next,previous,results} results[id, install_date, status, computer, os_update_version] |
| `GET` `/servers/{id}/remote-desktop-integration/` | os | — | array [client_logo, connection_url, integration_id, ips, name, supported_os, type] |
| `GET` `/servers/{id}/` | include | — | JSON:API {links,data,meta.pagination} attributes[total_storage, total_ram, format_type, name, inventory_id, serial, virtual, firewall_status, antivirus_status, connectivity_status, last_logged_user] |
| `GET` `/servers/` | inventory_id, name, owner__email, owner__name, serial, status_behavior, physical_identifier_epc, asset_physical_tag, ids, owner, keyword, keyword_exact, status_name, location_ids, location_ids_or_location_empty, owner_is_empty, location_is_empty, status_ids, tag_ids, hostname, default_ip, ordering, page, page_size, include | — | JSON:API {links,data,meta.pagination} attributes[total_storage, total_ram, format_type, name, inventory_id, serial, virtual, firewall_status, antivirus_status, connectivity_status, last_logged_user] |
| `GET` `/software-versions/` | program, version, internal_version, ids, ordering, page | — | {next,previous,results} no count |
| `GET` `/software/` | name, manufacturer, ids, ordering, page | — | {next,previous,results} no count |
| `PATCH` `/assets-lite/{id}/` | — | {name, serial, inventory_id, manufacturer, model, status, location, owner} | {id, asset_type, name, serial, inventory_id, asset_physical_tag, physical_identifier_epc, created_at, reported_at, updated_at, manufacturer, model, commercial_model, default_ip, sources, owner, status, location, finance} |
| `POST` `/assets-lite/` | — | {req: manufacturer, model; asset_type required per description; name, serial, inventory_id, asset_physical_tag, physical_identifier_epc, location, owner, status} | {id, asset_type, name, serial, inventory_id, asset_physical_tag, physical_identifier_epc, created_at, reported_at, updated_at, manufacturer, model, commercial_model, default_ip, sources, owner, status, location, finance} |
| `PUT` `/assets-lite/{id}/` | — | {name, serial, inventory_id, manufacturer, model, status, location, owner} | {id, asset_type, name, serial, inventory_id, asset_physical_tag, physical_identifier_epc, created_at, reported_at, updated_at, manufacturer, model, commercial_model, default_ip, sources, owner, status, location, finance} |

### Custom fields

| Operation | Query parameters | Body | Response 200/201 |
|---|---|---|---|
| `DELETE` `/custom-field/{id}/delete-choices/` | keys_to_remove* | — | {choice_list} |
| `GET` `/custom-field-value-cis/{id}/` | — | — | {id, custom_field, ci, value} |
| `GET` `/custom-field-value-cis/` | ci_ids, custom_field_ids, custom_field_name, value, value_exact, value_number, value_date, ci_type, ci_family, ordering, page | — | {count,next,previous,results} results[id, custom_field_id, ci_family, ci_type, ci_id, value] |
| `GET` `/custom-field-value/{id}/` | — | — | {id, custom_field, asset, value} |
| `GET` `/custom-field-value/` | asset_ids, custom_field_ids, custom_field_name, value, value_exact, value_number, value_date, ordering, page | — | {count,next,previous,results} results[id, custom_field_id, asset_id, value] |
| `GET` `/custom-field/` | name, family, apply_to, ordering, page | — | {count,next,previous,results} results[id, datatype, name, description, is_required, apply_to_all_assets, apply_to_all, ci_families, apply_to, choice_list] |
| `POST` `/custom-field-value-cis/multiple/` | — | array of {custom_field_id, ci_id, ci_type, value} | array [custom_field_id, ci_id, ci_type, value] |
| `POST` `/custom-field-value-cis/` | — | {req: custom_field_id,ci_id,ci_type,value; id, custom_field_id, ci_id, ci_type, value} | {custom_field_id, ci_id, ci_type, value} |
| `POST` `/custom-field-value/` | — | {req: custom_field_id,asset_id,value; id, custom_field_id, asset_id, value} | {custom_field_id, asset_id, value} |
| `POST` `/custom-field/{id}/update-choice-list/` | — | {req: choice_list; choice_list} | {choice_list} |

### CMDB and connections

| Operation | Query parameters | Body | Response 200/201 |
|---|---|---|---|
| `DELETE` `/connection-types/{id}/` | — | — | 204, no body |
| `DELETE` `/connections/{id}/` | — | — | 204, no body |
| `GET` `/business-applications/relationships/` | page | — | array [{id, ci_type, relationships[]}] |
| `GET` `/business-applications/{id}/relationships/items/` | — | — | array [{id, name, family, object_id, ci_type, profile_url}] |
| `GET` `/business-applications/{id}/relationships/` | — | — | {id, ci_type, relationships[]} |
| `GET` `/connection-types/compatible-families/` | family* | — | array [id, name, definitions] |
| `GET` `/connection-types/families/` | — | — | array [id, name] |
| `GET` `/connection-types/{id}/` | — | — | {id, name, description, is_native, from_families, to_families} |
| `GET` `/connection-types/` | name, ids, is_native, ordering, page | — | {count,next,previous,results} results[id, name, description, is_native, from_families, to_families] |
| `GET` `/connections/{id}/` | — | — | {id, relationship, connection_type_id, source, from_ci, to_ci, criticality, bidirectional, description, business_application, last_update, is_readonly, flagged, flag_reason} |
| `GET` `/connections/` | page, ci_family*, ci_id*, source, criticality, connection_type_id, related_ci_family, source_target, bidirectional, relationship, flagged, ordering | — | {count,next,previous,results} results[id, relationship, connection_type_id, source, from_ci, to_ci, criticality, bidirectional, description, business_application, last_update, is_readonly, flagged, flag_reason, source_target] |
| `PATCH` `/connection-types/{id}/` | — | {name, description, from_families, to_families} | {id, name, description, is_native, from_families, to_families} |
| `PATCH` `/connections/{id}/` | — | {connection_type_id, criticality, bidirectional, description} | {id, relationship, connection_type_id, source, from_ci, to_ci, criticality, bidirectional, description, business_application, last_update, is_readonly, flagged, flag_reason} |
| `POST` `/connection-types/` | — | {req: name,from_families,to_families; name, description, from_families, to_families} | {id, name, description, is_native, from_families, to_families} |
| `POST` `/connections/` | — | {req: from_ci,to_ci,connection_type_id; from_ci, to_ci, connection_type_id, criticality, bidirectional, description} | {id, relationship, connection_type_id, source, from_ci, to_ci, criticality, bidirectional, description, business_application, last_update, is_readonly, flagged, flag_reason} |

### Contracts and financials

| Operation | Query parameters | Body | Response 200/201 |
|---|---|---|---|
| `DELETE` `/contracts/{id}/` | — | — | 204, no body |
| `GET` `/contracts/{id}/licensees/` | — | — | {count,next,previous,results} results[id, name, email] |
| `GET` `/contracts/{id}/software/` | — | — | {count,next,previous,results} results[id, program, version, internal_version] |
| `GET` `/contracts/{id}/` | — | — | {id, contract_id, name, status, contract_family, contract_type, licensee_type, software_type, total_licenses, assigned_license_count, auto_assign, owner, finance, created_at} |
| `GET` `/contracts/` | name, status, ids, contract_family, contract_type, software_type, licensee_type, ordering, page | — | {count,next,previous,results} results[id, contract_id, name, status, contract_family, contract_type, licensee_type, software_type, total_licenses, assigned_license_count, auto_assign, owner, finance, created_at] |
| `GET` `/finance/detail/` | assets, ordering | — | single finance object with nested supplier and cost_center |
| `GET` `/finance/{id}/` | — | — | {id, asset, acquisition_type, acquisition_date, acquisition_price, actual_price, depreciation_percentage, residual_value, warranty_date, supplier, cost_center, order_id, purchase_order, invoice_id} |
| `GET` `/finance/` | assets, ordering | — | {count,next,previous,results} results[id, asset, acquisition_type, acquisition_date, acquisition_price, actual_price, depreciation_percentage, residual_value, warranty_date, supplier, cost_center, order_id, purchase_order, invoice_id] |
| `PATCH` `/contracts/{id}/` | — | {name, contract_family, contract_type, owner, auto_assign, total_licenses, software_type, licensee_type, finance} | {id, contract_id, name, status, contract_family, contract_type, licensee_type, software_type, total_licenses, assigned_license_count, auto_assign, owner, finance, created_at} |
| `PATCH` `/finance/{id}/` | — | {req: asset,acquisition_type; id, asset, acquisition_type, acquisition_date, acquisition_price, actual_price, residual_value, depreciation_percentage, warranty_date, supplier, cost_center, order_id, purchase_order, invoice_id} | {id, asset, acquisition_type, acquisition_date, acquisition_price, actual_price, depreciation_percentage, residual_value, warranty_date, supplier, cost_center, order_id, purchase_order, invoice_id} |
| `POST` `/contracts/{id}/licensees/assign/` | — | {req: licensee_ids; licensee_ids} | {detail}; 400 returns {licensee_ids: reason} |
| `POST` `/contracts/{id}/licensees/unassign/` | — | {req: licensee_ids; licensee_ids} | {detail}; 400 returns {licensee_ids: reason} |
| `POST` `/contracts/{id}/software/assign/` | — | {program_ids, program_version_ids} | {detail}; 400 returns the failing field |
| `POST` `/contracts/{id}/software/unassign/` | — | {program_ids, program_version_ids} | {detail}; 400 returns the failing field |
| `POST` `/contracts/` | — | {req: name,contract_family; name, contract_family, contract_type, owner, auto_assign, total_licenses, software_type, licensee_type, finance} | {id, contract_id, name, status, contract_family, contract_type, licensee_type, software_type, total_licenses, assigned_license_count, auto_assign, owner, finance, created_at} |
| `PUT` `/finance/{id}/` | — | {req: asset,acquisition_type; id, asset, acquisition_type, acquisition_date, acquisition_price, actual_price, residual_value, depreciation_percentage, warranty_date, supplier, cost_center, order_id, purchase_order, invoice_id} | {id, asset, acquisition_type, acquisition_date, acquisition_price, actual_price, depreciation_percentage, residual_value, warranty_date, supplier, cost_center, order_id, purchase_order, invoice_id} |

### Purchasing and vendors

| Operation | Query parameters | Body | Response 200/201 |
|---|---|---|---|
| `DELETE` `/cost-center/{id}/` | — | — | 204, no body |
| `DELETE` `/purchase-order-shipments/{id}/` | — | — | 204, no body |
| `DELETE` `/supplier/{id}/` | — | — | 204, no body |
| `DELETE` `/vendors/{id}/` | — | — | 204, no body |
| `DELETE` `/vendors/{vendor_id}/contacts/{id}/` | — | — | 204, no body |
| `GET` `/cost-center/{id}/` | — | — | {id, code, name, description, parent, owner, asset_count, contract_count, po_count} |
| `GET` `/cost-center/` | code, ordering, page | — | {count,next,previous,results} results[id, code, name, description, parent, owner, asset_count, contract_count, po_count] |
| `GET` `/purchase-order-shipments/{id}/` | — | — | {id, purchase_order, source, tracking_number, tracking_url, invoice_number, carrier, ship_date, expected_delivery_date, ship_to, shipping_address, ship_method, ship_instructions, items, created_at, updated_at} |
| `GET` `/purchase-order-shipments/` | purchase_order, source, tracking_number, invoice_number, ids, ordering, page | — | {count,next,previous,results} results[id, purchase_order, source, tracking_number, tracking_url, invoice_number, carrier, ship_date, expected_delivery_date, ship_to, shipping_address, ship_method, ship_instructions, items, created_at, updated_at] |
| `GET` `/purchase-orders/{id}/` | — | — | {id, order_number, vendor, purchase_order_type, creation_date, billing_address, status, subtotal, freight, handling, tax, total_cost, cost_center, contract, items} |
| `GET` `/purchase-orders/` | vendor, status, ids, ordering, page | — | {count,next,previous,results} results[id, order_number, vendor, purchase_order_type, creation_date, billing_address, status, subtotal, freight, handling, tax, total_cost, cost_center, contract, items] |
| `GET` `/supplier/{id}/` | — | — | {id, company_name} |
| `GET` `/supplier/` | page | — | {count,next,previous,results} results[id, company_name] |
| `GET` `/vendors/{id}/` | — | — | {id, company_name, legal_name, status, tax_id, country, website, address, email, billing_currency, phone, industry} |
| `GET` `/vendors/{vendor_id}/contacts/{id}/` | — | — | {id, name, job_title, description, email, phone} |
| `GET` `/vendors/{vendor_id}/contacts/` | page | — | {count,next,previous,results} results[id, name, job_title, description, email, phone] |
| `GET` `/vendors/` | page | — | {count,next,previous,results} results[id, company_name, legal_name, status, tax_id, country, website, address, email, billing_currency, phone, industry] |
| `PATCH` `/cost-center/{id}/` | — | {req: code; id, code, name, description, parent, owner, asset_count, contract_count, po_count} | {id, code, name, description, parent, owner, asset_count, contract_count, po_count} |
| `PATCH` `/purchase-order-shipments/{id}/` | — | {tracking_number, invoice_number, carrier, ship_date, expected_delivery_date, ship_to, shipping_address, ship_method, ship_instructions, items} | {id, purchase_order, source, tracking_number, tracking_url, invoice_number, carrier, ship_date, expected_delivery_date, ship_to, shipping_address, ship_method, ship_instructions, items, created_at, updated_at} |
| `PATCH` `/supplier/{id}/` | — | {req: company_name; id, company_name, contact_name, address, email, phone} | {id, company_name} |
| `PATCH` `/vendors/{id}/` | — | {req: company_name; id, company_name, legal_name, status, tax_id, country, website, address, email, billing_currency, phone, industry} | {id, company_name, legal_name, status, tax_id, country, website, address, email, billing_currency, phone, industry} |
| `PATCH` `/vendors/{vendor_id}/contacts/{id}/` | — | {req: name,job_title,email,phone; id, name, job_title, description, email, phone} | {id, name, job_title, description, email, phone} |
| `POST` `/cost-center/` | — | {req: code; id, code, name, description, parent, owner, asset_count, contract_count, po_count} | {id, code, name, description, parent, owner, asset_count, contract_count, po_count} |
| `POST` `/integrations/cdw/order-confirmations` | — | — | "Message received and persisted" |
| `POST` `/integrations/cdw/purchase-order-items` | — | — | "Message received and persisted" |
| `POST` `/purchase-order-shipments/` | — | {req: purchase_order; purchase_order, tracking_number, invoice_number, carrier, ship_date, expected_delivery_date, ship_to, shipping_address, ship_method, ship_instructions, items} | {id, purchase_order, source, tracking_number, tracking_url, invoice_number, carrier, ship_date, expected_delivery_date, ship_to, shipping_address, ship_method, ship_instructions, items, created_at, updated_at} |
| `POST` `/purchase-orders/` | — | {order_number, vendor, vendor_name, purchase_order_type, creation_date, billing_address, status, freight, handling, tax, cost_center, contract, items} | {id, order_number, vendor, purchase_order_type, creation_date, billing_address, status, subtotal, freight, handling, tax, total_cost, cost_center, contract, items} |
| `POST` `/supplier/` | — | {req: company_name; id, company_name, contact_name, address, email, phone} | {id, company_name} |
| `POST` `/vendors/{vendor_id}/contacts/` | — | {req: name,job_title,email,phone; id, name, job_title, description, email, phone} | {id, name, job_title, description, email, phone} |
| `POST` `/vendors/` | — | {req: company_name; id, company_name, legal_name, status, tax_id, country, website, address, email, billing_currency, phone, industry} | {id, company_name, legal_name, status, tax_id, country, website, address, email, billing_currency, phone, industry} |
| `PUT` `/cost-center/{id}/` | — | {req: code; id, code, name, description, parent, owner, asset_count, contract_count, po_count} | {id, code, name, description, parent, owner, asset_count, contract_count, po_count} |
| `PUT` `/supplier/{id}/` | — | {req: company_name; id, company_name, contact_name, address, email, phone} | {id, company_name} |
| `PUT` `/vendors/{id}/` | — | {req: company_name; id, company_name, legal_name, status, tax_id, country, website, address, email, billing_currency, phone, industry} | {id, company_name, legal_name, status, tax_id, country, website, address, email, billing_currency, phone, industry} |

### People, tags and events

| Operation | Query parameters | Body | Response 200/201 |
|---|---|---|---|
| `DELETE` `/people/{id}/` | — | — | 204, no body |
| `GET` `/people/detail/` | ids, name, email, name_or_email, date_of_birth, employee_id, department, company, position, phone, cellphone, address, location_name, location_id, username, manager_name, manager_email, ldap_synchronized, scim_synchronized, ordering | — | {count,next,previous,results} results[id, name, email, date_of_birth, employee_id, position, department, company, phone, cellphone, address, person_type, user{id,username}, manager{id,name,email}, location{id,name,description}, cost_center{id,code,name}] |
| `GET` `/people/{id}/` | — | — | {id, name, email, date_of_birth, employee_id, position, department, company, phone, cellphone, address, person_type, user, manager, location, cost_center} |
| `GET` `/people/` | ids, name, email, name_or_email, date_of_birth, employee_id, department, company, position, phone, cellphone, address, location_name, location_id, username, manager_name, manager_email, ldap_synchronized, scim_synchronized, ordering | — | {count,next,previous,results} results[id, name, email, date_of_birth, employee_id, position, department, company, phone, cellphone, address, person_type, user, manager, location, cost_center] |
| `GET` `/setting-events/` | event_in, ordering, page, date_after, date_before | — | {count,next,previous,results} results[id, category, sub_category, event, author, priority, date, changes] |
| `GET` `/tags/{id}/` | — | — | {id, name, color, description, smart_tag, locked} |
| `GET` `/tags/` | tag_ids, name, partial_name, smart_tag, locked, ordering, page | — | {count,next,previous,results} results[id, name, color, description, smart_tag, locked] |
| `GET` `/user-events/` | event_in, ordering, page, date_after, date_before | — | {count,next,previous,results} results[id, author, event, date, description, priority] |
| `PATCH` `/people/{id}/` | — | {name, email, date_of_birth, employee_id, position, department, company, phone, cellphone, address, manager, location, cost_center} | {id, name, email, date_of_birth, employee_id, position, department, company, phone, cellphone, address, person_type, user, manager, location, cost_center} |
| `POST` `/people/` | — | {req: name, email per description; date_of_birth, employee_id, position, department, company, phone, cellphone, address, manager, location, cost_center} | {id, name, email, date_of_birth, employee_id, position, department, company, phone, cellphone, address, person_type, user, manager, location, cost_center} |
| `POST` `/tags/assign/` | — | array of {req: tag_id,ci_id,ci_family; tag_id, ci_id, ci_family} | array [tag_id, ci_id, ci_family] |
| `POST` `/tags/unassign/` | — | array of {req: tag_id,ci_id,ci_family; tag_id, ci_id, ci_family} | array [tag_id, ci_id, ci_family] |
| `POST` `/tags/` | — | {req: name,color; id, name, color, description} | {id, name, color, description} |
| `PUT` `/people/{id}/` | — | {name, email, date_of_birth, employee_id, position, department, company, phone, cellphone, address, manager, location, cost_center} | {id, name, email, date_of_birth, employee_id, position, department, company, phone, cellphone, address, person_type, user, manager, location, cost_center} |

### Health and requests

| Operation | Query parameters | Body | Response 200/201 |
|---|---|---|---|
| `GET` `/health-rule/{id}/` | — | — | {count,next,previous,results[health rule]} — yes, paginated envelope |
| `GET` `/health-rule/` | ordering, page | — | {count,next,previous,results} results[name, description, tags, position, computers, healthcondition_set, is_global] |
| `GET` `/health/{computer}/` | — | — | {computer, updated_at, health_rule, status} |
| `GET` `/health/` | status, computer_ids, health_rule, ordering, page | — | {count,next,previous,results} results[computer, updated_at, health_rule, status] |
| `GET` `/requests/` | asset_ids, ordering, page | — | {count,next,previous,results} results[asset_id, open_count, closed_count] |

### Documents, attachments and export

| Operation | Query parameters | Body | Response 200/201 |
|---|---|---|---|
| `GET` `/data-export` | id*, link_header | — | 200, no documented body (description only) |
| `GET` `/document-templates/{id}/` | — | — | {id, name, variables} |
| `GET` `/document-templates/` | name, ordering, page | — | {count,next,previous,results} results[id, name, variables] |
| `POST` `/attachments/` | — | multipart: ci_ids*, ci_family*, file* | 200, no documented body |
| `POST` `/document-templates/{id}/render/` | — | {req: asset_ids,copy; variables, asset_ids, copy} | {id, document_name, document_file_b64} |

## Core object shapes

Asset summary (`/assets-lite/`). Custom fields are **not** included; read them from `/custom-field-value-cis/`.

```json
{
  "id": 1,
  "asset_type": "Computer",
  "name": "My Computer",
  "serial": "1111",
  "inventory_id": "INV-PC1234",
  "asset_physical_tag": "AST-000123",
  "physical_identifier_epc": "EPC-000123",
  "created_at": "2017-04-14T17:40:05.018498Z",
  "reported_at": "2017-04-14T17:40:05.018498Z",
  "updated_at": "2019-04-22T16:18:22.763717Z",
  "manufacturer": "Hardware supplier INC",
  "model": "ABC1234",
  "commercial_model": "XPS 13",
  "default_ip": "192.168.0.1",
  "sources": [1],
  "owner": 1,
  "status": 1,
  "location": 2,
  "finance": 2
}
```

`/assets-lite/detail/` replaces the IDs with objects: `owner {id, name}`, `location {id, name}`, `sources [{id, name}]`, `finance {id, warranty_date}`.

Connection (`/connections/`). Rows come from several sources; only `source = "Dependency"` is writable.

```json
{
  "id": 12,
  "relationship": "Runs on",
  "connection_type_id": 3,
  "source": "Dependency",
  "from_ci": { "ci_family": "asset", "ci_id": 12, "name": "SRV-01" },
  "to_ci": { "ci_family": "asset", "ci_id": 7, "name": "ESXi-01" },
  "criticality": "High",
  "bidirectional": false,
  "description": "",
  "business_application": null,
  "last_update": "2026-01-15T10:00:00Z",
  "is_readonly": false,
  "flagged": false,
  "flag_reason": null,
  "source_target": "Source"
}
```

Contract (`/contracts/`). `contract_id` is the business identifier; `id` is the API identifier.

```json
{
  "id": 149,
  "contract_id": "SC-000149",
  "name": "Microsoft 365 E3",
  "status": "Active",
  "contract_family": "software",
  "contract_type": null,
  "licensee_type": "user_named",
  "software_type": "suite",
  "total_licenses": 120,
  "assigned_license_count": 96,
  "auto_assign": "none",
  "owner": 7,
  "finance": { "cost_type": "total", "cost_frequency": "year", "cost_amount": { "amount": "9600.00", "currency": "USD" }, "start_date": "2026-01-01" },
  "created_at": "2026-01-01T00:00:00Z"
}
```

Custom field value (`/custom-field-value-cis/`). `ci_type` is the type name, not the family: `Computer`, `Software Contract`, `Business Application`. List fields store `{key, label}`.

```json
{
  "id": 34,
  "custom_field_id": 21,
  "ci_family": "Contract",
  "ci_type": "Software Contract",
  "ci_id": 149,
  "value": { "key": "SSD_KEY", "label": "SSD" }
}
```

Financials: `/finance/` returns IDs for `supplier` and `cost_center`; `/finance/detail/` returns the nested objects. `acquisition_type` is one of `bought`, `rented`, `leased`, `device as a service`, `donated`, `replacement`, `demonstration`.

Health (`/health-rule/`): `{name, description, tags, position, computers, healthcondition_set[{id, health_rule, condition_key, parameter, criticity}], is_global}`.

Document render (`/document-templates/{id}/render/`) returns `{id, document_name, document_file_b64}` and assigns the PDF to the listed assets.

`computers` and `servers` use JSON:API:

```json
{
  "links": { "first": "...", "last": "...", "next": "...", "prev": null },
  "data": [{
    "type": "Computer",
    "id": "1",
    "attributes": { "name": "Computer-1", "inventory_id": "INV-001", "total_ram": 16000, "connectivity_status": "Offline" },
    "relationships": { "owner": { "data": null }, "finance": { "data": { "type": "Finance", "id": "2078" } }, "osinfo_set": { "data": [], "meta": { "count": 0 } } },
    "meta": { "pagination": { "page": 1, "pages": 6, "count": 564 } }
  }]
}
```

Add `?include=` with a comma-separated relation path to append objects to `included`. The full relation list is the `include` parameter description on `/computers/`.

## Recipes

Resolve IDs before writing. Asset type, status, location, connection type, tag, person and vendor IDs are all instance data.

```bash
# Asset types (plain array, no pagination)
GET /public-api/v2/asset-types/

# Custom fields, filtered by family and type
GET /public-api/v2/custom-field/?family=asset&apply_to=Computer

# Connection types valid for a family
GET /public-api/v2/connection-types/compatible-families/?family=asset

# Locations and lifecycle states: v1 only
GET /public-api/locations/?name=Main
GET /public-api/asset-status/
```

Create an asset. `asset_type` is required by the endpoint description even though the schema only marks `manufacturer` and `model`. Send the type name, not the code.

```bash
POST /public-api/v2/assets-lite/
{
  "name": "NB-001",
  "manufacturer": "Dell",
  "model": "XPS 13",
  "asset_type": "Computer",
  "serial": "ABC123",
  "inventory_id": "INV-NB-001",
  "location": 12,
  "owner": 7,
  "status": 1
}
```

Set a custom field after the asset exists:

```bash
POST /public-api/v2/custom-field-value-cis/
{ "custom_field_id": 21, "ci_id": 1001, "ci_type": "Computer", "value": "2026-01-15" }
```

Connect two CIs:

```bash
POST /public-api/v2/connections/
{
  "from_ci": { "ci_family": "asset", "ci_id": 12 },
  "to_ci": { "ci_family": "asset", "ci_id": 7 },
  "connection_type_id": 3,
  "criticality": "High",
  "bidirectional": false
}
```

Create a Cloud Software contract. The `finance.start_date` is required when the `finance` block is sent. `saas` only accepts `licensee_type = subscription` and `auto_assign = all_subscriptions`.

```bash
POST /public-api/v2/contracts/
{
  "name": "Salesforce Sales Cloud",
  "contract_family": "software",
  "software_type": "saas",
  "licensee_type": "subscription",
  "auto_assign": "all_subscriptions",
  "total_licenses": 20,
  "finance": {
    "cost_type": "total",
    "cost_frequency": "year",
    "cost_amount": { "amount": "9600.00", "currency": "USD" },
    "start_date": "2026-01-01"
  }
}
```

Render a document. `variables` is an **array** of `{key, value}` despite the description calling it a dictionary.

```bash
POST /public-api/v2/document-templates/4/render/
{ "asset_ids": [1001], "copy": "original", "variables": [{ "key": "owner", "value": "John Doe" }] }
```

Read the latest export of a custom view (Power BI, Apptio). `id` is the view public UUID, not the numeric view ID.

```bash
GET /public-api/v2/data-export?id=<view-uuid>&link_header=true
```

## Quirks and gaps

- `assets-lite` returns a paginated envelope but documents **no** `page` or `page_size`. Treat it as plan-limited and narrow with filters; do not assume you can page through it.
- `asset_type` cannot be changed through `PUT`/`PATCH`: it is not in either body. There is **no DELETE** for assets.
- `cost-center` PUT and PATCH both declare `code` as required, so a partial update still needs the code.
- `people` requires `name` and `email` in prose only; the schema declares no required field.
- `finance` PUT and PATCH require `asset` and `acquisition_type`. `order_id` is derived from `purchase_order`: sending a conflicting value, or unlinking the order while keeping `order_id`, returns `400`.
- `/supplier/` and `/custom-field-value/` are deprecated. Use `/vendors/` and `/custom-field-value-cis/`. `/supplier/{id}/` is flagged deprecated on DELETE too.
- `/assignable-sd-entities/` claims to be available in v2, but the published v2 document does not contain it. Treat it as unavailable.
- `/health-rule/{id}/` returns `{count, next, previous, results}` instead of a single object.
- `/finance/detail/` is a list endpoint whose example is a single object with nested `supplier`/`cost_center`.
- The `/computers/{id}/` example duplicates the list example. Read the attribute descriptions, not the example.
- `/vendors/` and `/supplier/` accept only `page`; filter client-side or by ID.
- `/requests/` returns only `open_count` and `closed_count` per asset. It does not return Service Management request details.
- `tags` colors: `red`, `pink`, `purple`, `dark-purple`, `dark-blue`, `blue`, `light-blue`, `light-green`, `green`, `orange`.
- `ci_family` (tags, attachments, connections): `asset`, `business_application`, `cloud_asset`, `database`, `cloud_software`, `contract`, `location`, `people`, `software`, `application_service`, `vendor`, `cost_center`, `audit`, `digital_assets`, `purchase_order`, `device`.
- `purchase-order-shipments`: a line item cannot ship more than its purchase order quantity; `source` is always `manual`.
- `purchase-orders` accepts `vendor` (id) or `vendor_name`; with only the name, an unknown vendor is created.

## v1 API (only for what v2 does not cover)

Base `https://[instance]/public-api`. Same OAuth token and scopes. These resources are JSON:API and are **not** in v2. Everything else in v1 is deprecated in favor of v2.

| Operation | Query parameters | Body | Response |
|---|---|---|---|
| `GET /locations/` | name, full_path, ordering, page, page_size, include | — | `{links, meta.pagination, data[]}` — `data[].attributes`: name, full_path, description, content_type |
| `POST /locations/` | include | `{data:{type:"Location", attributes:{name, description}, relationships:{parent:{data:{id,type}}}}}` | `{data}` |
| `GET /locations/{id}/` | include | — | `{data}` |
| `PUT /locations/{id}/` | include | `{data:{type, id, attributes:{name, description}, relationships}}` | `{data}` |
| `PATCH /locations/{id}/` | include | same as PUT | `{data}` |
| `GET /asset-status/` | name, ids, is_internal, ordering, page, page_size | — | `{data[]}` — `attributes`: name, description, behavior (`tracked`, `hidden`, `untracked`), is_internal |
| `GET /business-applications/` | owner__name, owner__email, name, owner, keyword, keyword_exact, tag_ids, location_ids, location_ids_or_location_empty, owner_is_empty, location_is_empty, ordering, page, page_size, include | — | `{data[]}` — `attributes`: name, created_at, updated_at, status (`deleted`, `active`, `draft`), item_count, url_profile |
| `GET /business-applications/{id}/` | include (owner, location) | — | `{data}` |
| `GET /activity/` | target_content_type_id, target_object_id, verb, level, asset_id, business_application_id, ordering, `page[number]`, `page[size]`, include (actor_agent, actor_user) | — | `{data[]}` — `attributes`: actor_display_value, actor_person_id, actor_person_avatar, verb, before, after, verb_description, target_description, description |
| `GET /activity/{id}/` | include | — | `{data}` |

Deprecated v1 operations and their v2 replacement:

| v1 (deprecated) | Use instead |
|---|---|
| `GET/POST /assets-lite/`, `GET/PUT/PATCH /assets-lite/{id}/` | v2 `/assets-lite/` |
| `GET /assets-lite/{id}/custom_fields/` | v2 `/custom-field-value-cis/?ci_ids={id}` |
| `GET /asset-types/` | v2 `/asset-types/` |
| `GET/PUT/PATCH /assets/`, `/assets/{id}/` | v2 `/assets-lite/` (V1 carries per-type attributes; v2 does not) |
| `GET /computers/`, `/computers/{id}/` | v2 `/computers/` |
| `GET /document-templates/`, `POST /document/` | v2 `/document-templates/` and `/document-templates/{id}/render/` |
| `GET /finance/`, `/finance/{id}/` | v2 `/finance/` |
| `GET /installed-software/`, `/installed-software/{id}/` | v2 `/installed-software/` |
| `GET/POST/PUT/PATCH /people/`, `/people/{id}/` | v2 `/people/` |
| `GET /tags/`, `/tags/{id}/` | v2 `/tags/` |
| `GET /business-applications/{id}/relationships/items/` | v2 `/business-applications/{id}/relationships/items/` |
| `GET /assignable-sd-entities/` | no v2 equivalent |

If a request needs a v1 resource, keep it read-only and pinned to `/public-api`; do not mix `/v2` paths with v1 payload shapes.

## Guardrails

- Resolve every ID on the target instance before writing: asset types, statuses, locations, custom fields, connection types, tags, people, vendors.
- Read-only credentials cannot write. Confirm the credential flag before designing a write flow.
- Do not change lifecycle state to "clean up" inventory: state affects license counting and automation events.
- `/connections/{id}/` only edits `Dependency` rows. Native connection types cannot be modified or deleted.
- Contract deletes are soft. Verify whether the contract must remain for compliance history.
- `/document-templates/{id}/render/` and `/attachments/` write into the assets. Confirm the target assets and the template before calling them.
