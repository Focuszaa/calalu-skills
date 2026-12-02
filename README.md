# calalu-skills

Skills for working with [CalAlu](https://github.com/Focuszaa/calalu) — the
multi-tenant SaaS for Thai aluminium door and window shops.

| skill | for |
|---|---|
| [`calalu-dev`](calalu-dev/) | engineers and agents working on the CalAlu codebase |
| [`calalu-assistant`](calalu-assistant/) | helping a shop use CalAlu through its AI assistant (the `calalu_*` MCP connector) |

## Why these exist

Both skills are written from things that went wrong once.

CalAlu prices real jobs. A wrong figure doesn't raise an exception — it goes out
on a quotation, a customer accepts it, and the shop absorbs the difference. So
the codebase carries byte-pinned snapshots, append-only tables and a standing
rule against inventing trade numbers, and the assistant is deliberately limited
to drafts a person must confirm.

`calalu-dev` records the traps that cost real time: a `source` field capped at
200 characters that makes a whole job type vanish silently, two different files
holding a family's behaviour with completely different delivery to live shops,
snapshots that look regenerable and are not, CI runners that differ by nearly
2× and make two runs look comparable when they are not.

`calalu-assistant` records the rules that stop the assistant from quietly
costing a shop money: never guess a material, never show an unpriced item as
0 baht, never claim a template is ready to use, and treat a two-way choice as a
choice rather than an add-on toggle.

## Install

Copy a skill folder into `.claude/skills/` in a repo, or into
`~/.claude/skills/` to have it available everywhere:

```bash
git clone https://github.com/Focuszaa/calalu-skills
cp -r calalu-skills/calalu-dev ~/.claude/skills/
cp -r calalu-skills/calalu-assistant ~/.claude/skills/
```

## Layout

Each skill is a `SKILL.md` plus reference files that are read only when needed,
so the always-loaded cost stays small:

```
calalu-dev/
├── SKILL.md
└── references/
    ├── pricing-and-recipes.md   recipe/family model, options, labour bases,
    │                            composites, measured families
    └── environment.md           gh REST recipes, what can and cannot run
                                 locally, SIT access

calalu-assistant/
├── SKILL.md
└── references/
    ├── tools.md                 every calalu_* tool and the order to call them
    └── job-types.md             the families, what each needs, trade vocabulary
```

## Keeping them true

These describe a moving codebase. When a trap is fixed, delete it from the
skill — a warning about a problem that no longer exists costs attention and
teaches the wrong model. When a new one costs someone an afternoon, write it
down with the evidence that settles it, not just the symptom.
