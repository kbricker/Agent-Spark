---
name: printing-tree-supports
description: "Designing a part for 3D print? Follow spec-design-for-print: flat print pose, rounded edges, Tylman's hole sizes and preset, tree supports only where a part needs them"
source: spark/printing-tree-supports@23
metadata:
  type: feedback
---

Model every printed part by the rules in the Hive spec `spec-design-for-print`. Read it with hive_spec_get before you model a part. The rules were measured on Tylman Design's PETmachine kit. In short:
- Choose the print pose in CAD, largest flat face down, and export the STL in that pose, not the assembly pose.
- Round the top edges (about 1 mm) and outside vertical corners (about 2 mm) that don't mate with anything.
- Take hole, counterbore, bearing-seat and fit sizes from the spec, and calibrate press fits with a graded test piece.
- Shape the part to print without support. Where a flat ceiling must face down, turn supports on for that part only, as tree supports, set the way the spec's supports section says.
- Slice on Kyle's preset "0.20mm Standard @BBL A1 - Tylman", and deliver a ready-to-print 3mf with the per-part settings set.

Material is PLA+ by default.

**Why:** On 2026-12-01 Kyle's PETmachine test piece printed cleaner than our conveyor straight, on the same A1 with the same sealed PETG. He said: "we need to adopt this knowledge in our modelling and our print settings so we can hit the same quality for things we desgin from scratch". This replaces the earlier rule, which kept supports on for every part and said not to shape parts to avoid them. He still wants support wherever a part needs it ("rather waste material than get a shit print and have to redo"), as tree supports.

**How to apply:** before modelling or exporting any printed part (TendWright, House, BottleToSpool or anything new), open the spec and design to it. Related: [[tendwright]], [[printing-tpu-by-object]], [[name-printed-pieces-by-sight]], [[shop-tools]].
