# Grok Transfer — by AARPOTECH 1

Property of AARPOTECH 1. Copyright (c) 2026 AARPOTECH 1. All rights reserved.

A single-page tool that moves files between Grok and FreeMilk as one Markdown
bundle. It runs entirely on the device; nothing is uploaded anywhere.
AARPOTECH 1, FluidMilk and Grok work together on it. It carries the FluidMilk
look: soft milky waves drifting behind the page and a milk-pour reveal when
switching tabs (pure CSS, off when reduced motion is on).

## Use

- **To Grok**: pick files, tap *Build bundle*, then *Copy* or *Share* into the Grok app.
- **From Grok**: paste Grok's reply and tap *Split into files* to get each file back.

## Bundle format

```text
=== FILE: notes/plan.md ===
```markdown
...file content...
```
```

Each `=== FILE: path ===` line starts a file; the fenced block under it is its
content. Grok sends files back in the same format.
