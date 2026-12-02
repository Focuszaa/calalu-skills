---
name: calalu-dev
description: Working on the CalAlu codebase (focuszaa/calalu, focuszaa/calalu-mcp) — the multi-tenant SaaS for Thai aluminium door and window shops. Use this whenever you touch estimation, pricing, recipes, templates, families, the MCP connector, or the CI for those repos; whenever a task mentions สูตร, แม่แบบ, ค่าแรง, ค่าโสหุ้ย, กระจก, บานเลื่อน, recipe starters, builder-options, compile.v1.json or golden matrix; and whenever you are about to open a PR, re-pin a snapshot, or change a number that a shop quotes a customer. The codebase has several fail-silent traps and byte-pinned files that look safe to regenerate and are not, so read this before editing rather than after CI goes red.
---

# Working on CalAlu

CalAlu prices real jobs for real shops. A wrong number here does not throw an
exception — it goes out on a quotation, a customer accepts it, and the shop
eats the difference. That is why this codebase has byte-pinned snapshots,
append-only tables and an explicit rule against inventing trade figures.
Most of what follows exists because someone already got burned.

Read `AGENTS.md` / `CLAUDE.md` in the repo first; they win over this file.

## The two repos

| repo | what it is |
|---|---|
| `focuszaa/calalu` | the app: Next.js + Prisma, TypeScript modular monolith |
| `focuszaa/calalu-mcp` | the MCP connector the AI assistant talks through |

Lowercase `focuszaa` is what `gh api` accepts.

## Before you touch anything: the invariants

These are verified against the shop's own 2563/2569 calculation workbooks.
Changing any of them changes what customers are charged, so they are owner
decisions, not engineering ones.

```
unitPrice = truncate_to_10( (materials × 1.1 + labour) × markup )
```

The 10% allowance applies to **materials only, never to labour** — it is the
Thai trade's waste allowance on material cost. Confirmed from แผ่น SD1:
`P53 = (P47+P48)*P10` → (420 + 600) × 1.35 = 1,377, and the sheet's own total
6,983 + 1,377 + 1,418 = 9,778 displays as 9,770.

Glass is billed by inch bands, not by actual area:

```
round each side UP to the next band in
  [0, 12, 18, 24, 30, 36, 42, 48, 60, 72, 84, 96, 108, 120] inches
sq ft = width_in × height_in ÷ 144          (1 inch = 25.4 mm)
```

Half-foot steps to 48 in, then full feet. Over 120 in is a special order.
Lives in `apps/web/src/modules/estimation/domain/glass-billing.ts`.

The band edges are sharp: a pane 765 mm wide is 30.1 in, clears the 30 band by
a tenth of an inch, and jumps to 36 — 20% more billed area for 3 mm of glass.
That is correct behaviour, so don't "fix" it; just know a small size change can
move a price a lot.

**What feeds the rule differs by family** and is deliberate, not a bug:
sliding and folding bill on the per-leaf opening cell; fixed, top light,
casement, swing and multipoint bill on net glass; hanging-sliding bills on
`opening − glass_deduct`.

## Never invent a trade number

Rates, bases, deduction rules, hardware counts and profile lengths come from
the shop or from a workbook sheet with a cited cell. If you need one and don't
have it, stop and ask — a plausible-looking default is worse than a blocked
task, because it ships silently.

This is also why `source` and `evidence` fields exist on recipes and families.
Write the sheet, the row and the cell. Evidence kept far from the number it
justifies is evidence that stops being updated when the number changes.

## The traps

### `source` is capped at 200 characters and an invalid descriptor is dropped silently

`family-descriptor.ts` caps `source` at 200 chars, and `loadFamilies` **drops**
a descriptor that fails validation instead of throwing. Write an evidence note
a few characters too long and the whole family disappears from the registry:
`builder-options` stops listing it and every test fails with
`family must be one of …`, which points at the caller, not at your file.

If a family mysteriously vanishes, check the length of `source` first.
Keep long evidence in `FAMILIES.md` / `TEMPLATE_MODEL_V2.md` and a short
pointer in the field.

### Two different places hold a family's behaviour, with different delivery

| what | where | reaches an existing shop |
|---|---|---|
| default labour rows | `application/families/<family>.json` → `defaults.labour` | **immediately on deploy** (read from code) |
| positions, yes/no options, their labels and defaults | `application/recipe-starters/<id>.json` | **never** — installed into the shop as a copy |

Trace for the first: `api/v1/templates/builder-options/route.ts` →
`builderOptionsOf` → `builder-options.ts` →
`labour(defaultVariantOf(descriptor).labour ?? descriptor.defaults.labour)`.

The second is the live bug: a shop's recipes are a **frozen snapshot** taken
when the starters were installed. Editing a starter JSON changes nothing for
shops that already exist until they press **"ติดตั้งสูตรตั้งต้น"** again. So a
merged, deployed, green change can still be invisible to every real shop.
Say so when you ship one.

### The repo often already knows the answer

Before setting a family default, **look for the same sheet's SD port**.
`sd-parity-support.ts` has carried `per-set` plus `per-sqft-billed-glass` for
sliding the whole time, while `families/sliding.json` shipped `per-sash` and no
glass labour at all — a figure inferred from the words "600 บาท" without
checking the port of the very sheet it came from. Eight hours later it had to be
corrected against that same sheet.

So the checklist item is: when you are about to write a number into a family
descriptor, grep for the sheet id and the family name first. Another path may
already have the verified version, with its evidence attached.

### A labour row can make a whole family fail to load

`FAMILY_LABOUR_NO_GLASS` (`family-descriptor.ts`) requires that if a family
declares a glass-labour row, **every cell recipe of every variant has a glass
row**. Fail that and the descriptor doesn't load, so the family disappears the
same silent way an over-long `source` makes it disappear.

`COMPOSITE_LABOUR_NO_GLASS` (`composite.ts`) is the composite-time counterpart,
and it **refuses the compile rather than warning**. Shipped starters all have
glass, so this cannot fire for them — but a shop-edited recipe is unguarded, and
a family that gained a glass-labour row has a reachable path here it did not
have before.

Both belong to the same family of faults: **adding a row that looks additive can
delete a whole job type from the catalogue.** After touching labour rows, check
that every family still appears in `builder-options`.

### Byte-pinned snapshots that must not be regenerated

`compile.v1.json` and `reopen.v1.json` carry a *never regenerate* comment.
`golden-matrix.v1.json` is designed to be regenerated when prices move.

When a change moves a pinned digest, the established pattern is a **documented
exception, not a re-pin**: `family-parity.test.ts` holds `LABOUR_AT_SNAPSHOT`
and `OPTIONS_AT_SNAPSHOT`, which rebuild the comparison as the family stood at
snapshot time. `composite-glass-parity.test.ts` needs the same treatment when a
cell is a sliding family. Extend the pattern one level rather than regenerating.

Distinguish the two kinds of move in your commit message and docs, because they
mean different things to a reader: **a digest that moved because prices changed**
versus **a digest that moved because the compiler now emits one more key**. If
you regenerate the golden matrix and the diff contains only labour lines and
totals, that is itself evidence the other change was price-neutral.

### Append-only tables

`cell_recipe_revisions` rejects `UPDATE` and `DELETE` through a DB trigger.
Clearing recipes needs `ALTER TABLE … DISABLE TRIGGER` and `ENABLE TRIGGER`
inside the same transaction.

### `pg.Client` is shared across a test file

`rls-catalog-isolation.integration.test.ts` runs every attack through one
client per login with `BEGIN`/`ROLLBACK`. One abandoned test leaves that client
in an aborted transaction and everything after it answers `25P02`. A single
timeout therefore reports as ~25 failures that look like tenant isolation is
broken. **A failing positive control is the tell**: if a test asserting "the
real owner CAN write their own row" fails, the cause is never an over-strict
RLS policy.

## CI

CI minutes are limited and the owner has asked for them to be spent carefully.

- **Open PRs as draft** unless told otherwise, and mark ready when you are done.
- **Batch cards into one PR** when they touch the same files, and group them
  sensibly — one snapshot move is cheaper than three.
- **Push once.** Do all local verification first.
- **After a merge to main, check the full e2e suite**, because PRs run only the
  `@critical` subset (`E2E_GREP` is set from the event name) and main runs
  everything. Several regressions have only ever appeared there.
  `template-builder-sliding.spec.ts` is the repeat offender: it carries no
  `@critical` tag and asserts builder field ids directly, so a change to the
  sliding family passes every PR check and then breaks main. If you touched
  sliding, assume that spec is the one that will go red.

### Runners are not interchangeable

Self-hosted runners differ by nearly 2×: a job that took 8 m 42 s on
`lenovo-ci-runner` took 16 m on `bruda-slave-01`. Two 30-second integration
tests are the only ones without the headroom to survive that, and they time out.

**Always check `runner_name` before comparing two CI runs.** "The same job
passed on the previous commit" is not evidence if it ran on a different machine.

```bash
gh api repos/focuszaa/calalu/commits/<sha>/check-runs --paginate \
  --jq '.check_runs[] | "\(.conclusion // .status)\t\(.name)"'
gh api repos/focuszaa/calalu/actions/jobs/<job-id> --jq '.runner_name'
```

### Never call a check flaky without proof

A guide deploy smoke check was dismissed as flaky when it was telling the truth,
and the published guide sat stale for a day. There is a warning about it in
`docs/development/CI.md`. Acceptable conclusions are "it is caused by this
change, here is the link" or "it is pre-existing or environmental, here is the
evidence". Prefer evidence that costs no CI: run history, shared fixture
prefixes, the vitest config, the job logs you already have.

## Environment limits

- `gh` **GraphQL is blocked (403)**. REST only. `gh pr view`, `gh pr diff`,
  `gh pr create` and `gh pr merge` do not work; use
  `gh api repos/focuszaa/<repo>/pulls/...`, with
  `-H "Accept: application/vnd.github.v3.diff"` for a diff.
- `prisma generate` is blocked by the egress proxy, so `pnpm typecheck` and
  `pnpm build` cannot run locally. **Three pre-existing `TS2307` errors and
  about 13 test files that fail to collect are expected** — not findings.
  Targeted `vitest` on pure-domain tests and the `node scripts/*.mjs` checks
  do work.
- Postgres-backed integration tests and browser e2e are CI's job, not yours.

## Checks worth running before you push

```bash
pnpm --filter @calalu/web lint
pnpm vitest run <the files you touched>
node scripts/check-user-guide.mjs
node --test scripts/check-user-guide.test.mjs
node scripts/build-help-index.mjs
pnpm check:openapi check:i18n check:architecture check:changelog
```

## Thai is a product requirement, not a nicety

User-facing strings live in `apps/web/src/lib/i18n/messages/th.ts`; server and
API messages follow the repo's `{ th, en }` pair convention in the domain
module. Customer-guide prose in `docs/user/*.html` is Thai, and
`check-user-guide.mjs` enforces the error-code index. A new warning code that a
shop can hit needs guide prose in Thai, or an explicit entry saying why it does
not — see `draft-issue-codes.ts` and `scripts/lib/guide-help-ids.mjs`.

## Verifying against SIT

The SIT shop is disposable and exists to be tested against. When a change
affects pricing, verify it end to end through the MCP connector rather than
trusting the unit tests: create a draft, preview it, and **check the arithmetic
by hand** — the sum of the material lines must equal the overhead row's
`quantity` exactly, and the formula above must reproduce `unitPrice` to the baht.

If the assistant side is what you are changing, read the `calalu-assistant`
skill in this repo: it documents the contract from the user's side.

## Opening a card

Cards go on GitHub (never Jira). A good one here carries: the symptom, the
evidence from more than one direction, the line that proves where the fault is,
what is explicitly out of scope, and an invariant-shaped test request — one that
catches the whole family of the bug rather than the single case you found.
State plainly when something is a diagnosability problem rather than a
production vulnerability, so it is not prioritised as a security issue.

## Reference files

- `references/pricing-and-recipes.md` — the recipe/family model, option
  semantics, labour bases, composites and measured families
- `references/environment.md` — concrete commands, gh REST recipes, SIT access
