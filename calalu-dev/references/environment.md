# Environment and commands

Concrete recipes for the things that are awkward in this session type.

## GitHub without GraphQL

`gh`'s GraphQL endpoint answers 403, so everything in the `gh pr` family fails.
Use REST.

```bash
# PR state
gh api repos/focuszaa/calalu/pulls/729 \
  --jq '{n:.number,state:.state,draft:.draft,sha:.head.sha,mstate:.mergeable_state}'

# PR diff
gh api repos/focuszaa/calalu/pulls/729 -H "Accept: application/vnd.github.v3.diff"

# Files, with per-file patches
gh api repos/focuszaa/calalu/pulls/729/files --paginate

# Checks on a commit
gh api repos/focuszaa/calalu/commits/<sha>/check-runs --paginate \
  --jq '.check_runs[] | "\(.conclusion // .status)\t\(.name)"' | sort

# Which machine ran a job, and how long it took
gh api repos/focuszaa/calalu/actions/jobs/<job-id> \
  --jq '"runner=\(.runner_name) concl=\(.conclusion) \(.started_at)→\(.completed_at)"'

# A failed job's log, for the actual assertion rather than the summary
gh api repos/focuszaa/calalu/actions/jobs/<job-id>/logs > /tmp/job.log
sed 's/\x1b\[[0-9;]*m//g' /tmp/job.log | grep ' × ' | cut -c1-200

# Open a PR
gh api repos/focuszaa/calalu/pulls -X POST \
  -f title='...' -f head='<branch>' -f base='main' -F body=@/tmp/body.md

# Merge
gh api -X PUT repos/focuszaa/calalu/pulls/729/merge -f merge_method=merge

# Open a card (write the body to a file first — Thai text plus backticks
# through -f is a reliable way to mangle it)
gh api repos/focuszaa/calalu/issues -X POST -f title='...' -F body=@/tmp/card.md
```

Writing a body or card through `-F body=@file` rather than inline avoids shell
quoting damage to Thai text and backticks, which has mangled comments before.

## Repos not yet in the session

`gh api` answering "GitHub access to this repository is not enabled" is not a
permissions problem — attach it with the `add_repo` tool (`access: "push"` when
you need the API or to push), then clone once, inline, with a generous timeout.

## What cannot run locally

`prisma generate` is blocked by the egress proxy. Therefore:

- `pnpm typecheck` and `pnpm build` do not work
- exactly **3 pre-existing `TS2307` errors** and about **13 test files that
  fail to collect** are expected; they are not your change
- Postgres-backed integration tests and browser e2e run in CI only

`npx tsc --noEmit -p apps/web/tsconfig.json` still reports *other* type errors
usefully — if only those three TS2307 lines come back, your change typechecks.

## What does run locally

```bash
pnpm --filter @calalu/web lint
pnpm vitest run apps/web/src/modules/estimation/...        # pure domain tests
node scripts/check-user-guide.mjs
node --test scripts/check-user-guide.test.mjs
node scripts/build-help-index.mjs
pnpm check:openapi check:i18n check:architecture check:changelog check:ui-ratchet check:rls
GOLDEN_MATRIX_UPDATE=1 pnpm vitest run .../golden-matrix.test.ts   # only when prices really moved
```

## SIT

`https://calalu-sit.orcarlab.com`, tenant `c00toeclp3570f55c19799d97`.
Disposable — it exists to be broken and re-seeded.

Reach it through the MCP connector tools (`calalu_*`). `calalu_ping` reports the
connector version; `calalu_whoami` proves the shop connection.

Wiping and reinstalling recipes: delete `cell_recipes`, `cell_recipe_revisions`
and `frame_recipes` for the tenant (with the append-only triggers disabled and
re-enabled inside the same transaction), then press **"ติดตั้งสูตรตั้งต้น"**
under **สูตรต้นทุน** in the app. One button installs all of them; the toast
reports the count. A count equal to the previous one means nothing new shipped.

The connector has no tool to edit or archive a material — only
`calalu_create_material` and `calalu_add_material_price`. Archiving and renaming
are app work.

## Commit trailers

```
Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>
Claude-Session: <session url>
```

and PR bodies end with the Claude Code attribution block. Check the repo's own
`AGENTS.md`, which may say more.
