---
name: a1-blob-check-corner
description: "Laying out an A1 plate with a long or large part? Keep the outline around everything out of the corner x over 226, y over 224 mm, or the printer's per-layer blob check is off for the whole plate"
metadata:
  type: reference
---

Bambu's A1 code checks the nozzle for a blob of stuck plastic on every layer from the fourth on (`G39.3`), but leaves the check out of the whole plate when the outline around everything on it reaches the corner x 226 to 256, y 224 to 256 mm. Nothing has to be printed in that corner. Measured 2027-01-02: a 290 mm bar at 45 degrees gave 0 checks in 640 layers on either diagonal; at 50 degrees, moved left so its outline ended at x 217, it gave 637.

**Why:** the slicer says nothing when it drops the check, and Kyle has lost long A1 prints to loose plastic (December 2026).

**How to apply:** in the proof slice of any A1 file, count `G39.3` per plate against its layers. If it is 0, turn or move the parts until the outline misses that corner, then slice again. The P2S has no such zone. Goes with the skill bambu-cli-print-files and [[printing-tpu-by-object]].
