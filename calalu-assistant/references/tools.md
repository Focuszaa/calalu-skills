# The calalu_* tools, and the order to call them in

## Contents

- [Connection](#connection)
- [Materials and prices](#materials-and-prices)
- [Templates](#templates)
- [Customers, projects, quotations](#customers-projects-quotations)
- [Documents and reports](#documents-and-reports)
- [Help](#help)
- [Idempotency](#idempotency)

## Connection

| tool | use |
|---|---|
| `calalu_ping` | the server answers. Says nothing about the shop connection |
| `calalu_whoami` | the shop connection and the caller's role |
| `calalu_get_shop_profile` | shop name, tax id, address. `null` until saved |

If `labourRatesHidden` is true for this role, say the rates are hidden from
them rather than pretending there are none.

## Materials and prices

`calalu_search_materials` → ids, names, units, categories. No prices.
`calalu_get_material_prices` → the price in force on a date, or one material's
full history.

A material with no price returns `unitPrice: null` and
`priceStatus: "ไม่มีราคา"`. If `pricesVisible` is false, this role may not see
prices — say so; never estimate one.

Creating is possible (`calalu_create_material`, `calalu_add_material_price`,
`calalu_add_aluminium_price`, `calalu_add_hardware_sku`). **Editing and
archiving are not** — those are app work, so don't promise them.

Watch for duplicate catalogue rows with the same Thai name but different units.
Picking the wrong one is refused at create time with `MATERIAL_UNIT_MISMATCH`,
which is the system protecting the shop rather than a fault.

## Templates

```
calalu_template_starters        what this shop can build  ← always first
calalu_search_materials         find the materials for each position
  → show summary, get an explicit yes ←
calalu_create_template_draft    writes an UNCONFIRMED draft
calalu_preview_template         the figures, at up to 3 sizes
  → give openUrl, say it must be confirmed in the app ←
```

- `calalu_list_templates` / `calalu_get_template` — read what exists. Check
  `quotable` before using one on a quotation.
- `calalu_clone_template` — copy an existing one.
- `calalu_create_template_revision` — change a yes/no option default, a number
  option's limits, a component quantity formula, a `when` condition or a labour
  rate. Nothing else, and never a raw definition.
- `calalu_template_starters` also returns `measuredFamilies` (per sq m / per
  metre) separately from `families`, and `notSupported` — job types on the
  roadmap that this route cannot build yet.

`calalu_preview_template` takes every size inside `samples`, one entry per size:
`samples: [{ widthMm: 1800, heightMm: 1200 }]`. There is no `widthMm` at the top
level. A length-priced template takes `{ lengthMm }` alone. Options go at the
top level, not inside a sample.

Good sizes to preview: the sample size, plus the smallest and largest the shop
named.

## Customers, projects, quotations

```
calalu_search_customers / calalu_get_customer / calalu_create_customer / calalu_update_customer
calalu_list_projects / calalu_get_project / calalu_create_project / calalu_update_project
calalu_create_quotation_draft | calalu_create_quotation_with_lines
calalu_add_quotation_line / calalu_update_quotation_line / calalu_remove_quotation_line
calalu_create_quotation_revision
calalu_get_quotation / calalu_list_quotations
calalu_preview_quotation
```

Line edits are guarded by the revision token rather than an idempotency key.
A stale token is refused with `REVISION_CHANGED` and **nothing is written**.

Never put a customer's name, phone or tax id in a template's name or
description.

## Documents and reports

All read-only. They cannot approve, issue, void or take payment.

| tool | gives |
|---|---|
| `calalu_list_invoices` / `calalu_get_invoice` | invoices, payment status, balances, VAT and credit detail |
| `calalu_list_payments` / `calalu_list_receipts` | money in |
| `calalu_list_tax_documents` | tax documents |
| `calalu_sales_summary` | totals over a period |
| `calalu_receivables` | outstanding, by ageing bucket |
| `calalu_documents_report` | the documents behind one report figure |

`calalu_documents_report` is the one that makes a report checkable: pick a
`metric` (`receivable`, `invoiced`, `received`, `withholding_expected`,
`credit_due`, `quotations_approved`, …) and it lists the documents that make up
that number. If a total and its documents don't agree, say so.

## Help

`calalu_help_search`, `calalu_help_get`, `calalu_help_troubleshoot`.

`calalu_help_troubleshoot` takes an error code and finds the guide article for
it. Use it before explaining a code in your own words — the guide is written for
shops, in Thai, and says who has to act.

## Idempotency

Every write takes an `idempotencyKey` (a UUID). Send one every time.

- **Retry after an error or no answer: same input, same key.** CalAlu replays
  the first result (`replayed: true`) instead of writing twice.
- **A new key means a different write.** After fixing a refused field, show a
  new summary, get a new yes, use a new key.
- Never reuse a key with different data.

`responseIncomplete` means it **was** created but part of the answer could not be
read — show what you have, never invent the nulls, and read the rest with a read
tool. `UPSTREAM_WRITE_UNREADABLE` means the same thing more severely: it saved,
so don't retry with a new key.
