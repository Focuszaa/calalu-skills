# The recipe and family model

Read this when you are changing how a piece is priced, adding a family or a
variant, or trying to work out why a line appeared, disappeared or came out at
a quantity you did not expect.

## Contents

- [Layers](#layers)
- [Families, variants and leaf counts](#families-variants-and-leaf-counts)
- [Positions](#positions)
- [Options](#options)
- [Labour bases](#labour-bases)
- [Parameters](#parameters)
- [Composites](#composites)
- [Measured families](#measured-families)
- [Where a number can come from](#where-a-number-can-come-from)

## Layers

```
families/<family>.json        descriptor: leaves, perLeaf, parameters,
                             variants, defaults.labour, pieceKind, source
        ↓ shipped in code, read live
recipe-starters/<id>.json     the BOM: rows, quantity formulas, options,
                             evidence per row
        ↓ installed INTO a shop as a copy, then frozen
cell_recipes / frame_recipes  what the shop actually prices with
        ↓ compiled per template revision
template revision             definition v2 — self-contained, carries its own
                             overhead %, markup, rounding and labour rates
        ↓ snapshotted
quotation revision            frozen once approved; later price changes do not
                             move an approved revision
```

The freeze at each step is the point. An approved quotation must not change
because a profile went up tomorrow — proven on SIT by raising `TST-P-FRAME`
from 600 to 900 and watching the approved revision stay at 87,520 while a
draft revision recalculated to 109,360 once a line was touched.

A consequence worth remembering: **a draft revision holds the price it was
opened with** until a line is edited. A draft left overnight and sent to a
customer untouched carries yesterday's prices.

## Families, variants and leaf counts

A family may be published once per leaf count through `legacyIds`
(`sliding-2`, `sliding-3`, `sliding-4`), and **the positions are not the same
at every count** — 4-leaf sliding has `smooth-handle-with-hole` and
`smooth-handle-without-hole` that 2-leaf does not, and `sash/wheel` defaults
to 4 rather than 2.

When the leaf count is known, pass it. Resolution is per leaf count at the
family level, and `positionSets` carries it per variant.

A variant may declare its own `leaves` range. `fixed-outer` declares
`{default: 4, min: 4, max: 4}`. If a variant with `min == max == N` is refused
at `leaves: N`, that is a bug, not a configuration error — exactly the shape of
GitHub #727.

## Positions

Each position says what it needs:

| `material` | meaning |
|---|---|
| `required` | a shop material must be chosen |
| `required_when_on` | needed only while the row is on |

`kind` is `profile`, `glass`, `hardware` or `accessory`, and it decides the
unit and whether glass labour applies. `materialCategories` constrains what may
be chosen — a hardware position will not take an `ACCESSORY` material even when
the names match, and a unit mismatch is refused at create time with
`MATERIAL_UNIT_MISMATCH` rather than quietly mispriced.

`quantity` is either `{kind: "count", default, max}` or
`{kind: "shape", default: "recipe", shapes: [...]}` where a shape is a named
measure of the piece (`perimeter`, `w`, `h`, `w2`, `h2`, `sashes`, `panes`).

Synthetic ids such as `sash-unlabeled-row-43` come from a recipe row with no id
of its own, numbered by position in the sheet. They price correctly but the id
moves if the sheet is edited, so nothing should key on them. A ratchet test
stops new ones appearing.

## Options

Yes/no options are per-piece choices a shop answers on each quotation line.
They are **not** add-on toggles, and treating them as such is how CalAlu lost a
key handle from a BOM.

`door` on the sliding family is the cautionary case. In แผ่น SD1 it is a
**dropdown with two values, `ประตู` and `หน้าต่าง`** (cell `M7` on SD1 and
SD4(2), `O6` on SD7) — a mutually exclusive choice with no third state. Ported
to v2 it became a checkbox labelled "มีประตู", which reads as *shall I add a
door*, so leaving it unticked reads as *no door added* rather than *this is a
window*. It also feeds the `smooth-box` quantity, so it changes aluminium as
well as hardware:

```
smooth-box = ((width − (door × width)) × box_reinforced)
           + ((width + height + height) × box_reinforced)
```

Measured at 1500×1200 the two settings differ by 40 baht, and above roughly
1,780 mm wide `door: true` is the *cheaper* one, because the profile saved
grows with width while the handle is flat.

The lesson generalises: **when an option came from a two-way choice, the label
has to show both sides.** A default only closes the `null` hole; the label is
what stops the wrong answer.

An option with no declared `default` is answered `false` by `validate.ts` and
reported as `null` over the API, which a client cannot interpret. Declaring
`"default": false` makes `recipe-compile.ts` emit a key it previously omitted,
which moves a pinned digest without moving any price — see the snapshot section
of SKILL.md.

## Labour bases

| basis | charges |
|---|---|
| `per-set` | once per piece, whatever the leaf count |
| `per-sash` | once per leaf |
| `per-sqft-billed-glass` | per sq ft of **billed** glass, not net area |
| `per-metre` | per metre of a named measure |
| `per-count` | per unit of a named count |
| `per-measure` | per sq m or per metre, measured families only |

The basis matters more than the rate. Sliding was shipped as `per-sash` 600
when แผ่น SD1 rows 47–48 say **`1 ชุด × 600`** plus **glass labour 10/sq ft** —
on a 4-leaf piece that billed 2,400 of aluminium labour instead of 600 and
omitted the glass labour entirely. When an owner gives you a figure, ask what
it is per.

A labour row can read its rate from the glass type with `rateFromGlassType`
instead of carrying a number, which is how `GlassLabourRate` (per shop, per
glass material, dated, append-only) is meant to be used.

**Two mechanisms currently disagree.** The SD-port path writes
`rateSource: "glass-type"` and reads the shop's table; the guided builder writes
a fixed `rateBaht`. So a shop that has set per-glass-type rates still gets the
hard-coded number on builder-made templates. Worth knowing before you add
another glass-labour row — and worth saying out loud rather than matching
whichever one you happened to read first.

**`per-set` is charged per cell inside a composite, not per piece.** `cellLabour`
maps `per-sash` to `per-count(sashes)` but passes `per-set` straight through,
and labour is cell-scoped, so a two-cell sliding composite bills the set fee
twice. The workbook sheets say nothing about composites, so what it *should* do
is an owner question, not something to settle in code.

A family with no labour rows at all is legal and produces a `NO_LABOUR_ROWS`
warning rather than a silent zero.

## Parameters

Whole-number inputs with a declared range, applied before the quantity formulas:
`glass_deduct`, `corner_deduct`, `mesh_allowance`, `cassette_deduct`,
`guide_deduct`, `height_deduct`. `parseParameters` enforces each parameter's own
`min..max`.

Current maxima across all families are ≤ 200. A static test pins that
assumption, because registry-derived `BUILDER_<PARAM>` codes are only out of the
draft vocabulary while every max stays under four digits.

## Composites

A piece of several cells: at most 4 columns, 4 rows, 5 in all, at least 2 cells.
The shared frame and dividers live on the composite (`frame/top`, `frame/side`,
`frame/bottom`, `frame/mullion`, `frame/transom`); each cell carries its own
family, variant, leaves, positions, rows, extras and labour.

Two rules that bite: framed and frameless families cannot mix
(`COMPOSITE_FRAME_MISMATCH`), and a row with several cells needs one leaf per
cell (`COMPOSITE_MULLION_WITH_LEAVES`).

**Glass is billed per cell on that cell's own basis**, so one composite can mix
bases — verified on D01, where the top light billed net glass and the sliding
cells billed their opening.

Labour is scoped to the cell, not the piece, which is why a composite whose
cells belong to families with no default labour ends up with no glass labour at
all while still billing the glass.

## Measured families

Priced by area or length rather than by BOM. One `rate` position taking a shop
material priced per sq m or per metre, no leaves, no layout, no parameters.
`measure` sets the rounding step and mode of the billed quantity.

Rounding is half-up at the declared step: 1.217958 m² at step 0.01 bills 1.22.
If the rate is left to the quotation, nothing is priced until `rate_material`
is supplied — `pricing.complete` is `false` and the item is listed in `missing`
with `option_not_chosen`. Never render that as 0 baht.

## Where a number can come from

In descending order of trust:

1. **The shop's own workbook sheet**, with the sheet and cell cited
2. **A figure the owner states**, with its basis confirmed
3. **A manufacturer catalogue**, recorded with its confidence — these say
   things like `ความเชื่อมั่นกลาง` and are system-specific, so they are worth
   confirming with the shop before relying on them
4. Nothing else

A recipe whose `source` says it has no shop sheet is the one to question first
when a quantity looks odd. `provenance: unverified` on a family means no shop
has ever checked it; a draft can still be created, but say so.
