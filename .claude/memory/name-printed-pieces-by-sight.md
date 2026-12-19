---
name: name-printed-pieces-by-sight
description: "Writing Kyle a bench or fit-check doc for printed parts? Name each piece by what he sees, never by CAD role or file name. A project's first print list opens with the filament to buy"
source: spark/name-printed-pieces-by-sight@25
metadata:
  type: feedback
---

When a doc tells Kyle what to do with printed pieces, name each piece by what he can see in his hand: its size, its shape, a feature he can point at. Give the file it came from once, in the piece list. CAD role names ("motor end", "infeed end", "boss", "ear pocket", "inner wall") are jargon at the bench.

**Why:** 2026-09-30, the conveyor coupon fit check: *"some of these tests are hard to understand exactly. the coupons were 2 files that produced 3 parts."* He had to translate "the block's groove onto the infeed end's rail" into "the smallest piece sliding on the rail in the middle of the medium size piece". One file printing two pieces made file-based names worse.

**How to apply:** open the doc with a piece list by size and shape (tall plate, medium plate, small block, wedge). Say which file made which piece, and call out a file that prints two. Then use only those names in every step, and locate features by sight ("the rail across the middle", "either side of the big round hole").

**A project's first print list opens with the filament to buy.** Kyle buys filament as he goes. On the KE 50 conveyor (2026-12-16) that left one plate partway between two eSun lines that differ in shine and temperature, and the chain's single PETG HF roll about 60 g from running short, less than one plate of links. He said he'll do better at ordering supplies on future projects.

**Why:** a list of plates with no supply count can't tell him a roll will run out partway through a plate, or that a material has no spare for a failed plate.

**How to apply:** when a project's first print list is written, start it with what to buy. Total the sliced grams per material and colour, add room for at least one failed plate of the biggest kind, and set that against the rolls he has. He has settled on eSun PETG. Its PETG-Basic (shiny; eSun's sheet gives 250 °C) and plain PETG (less shiny, prints cooler) are different filaments, so name the one each part goes in.

Related: [[bench-task-lists-are-dated]], [[printing-tree-supports]], [[printing-tpu-by-object]].
