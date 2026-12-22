---
name: bambu-cli-print-files
description: Build Kyle a ready-to-print Bambu 3mf headlessly with Bambu Studio's CLI. It resolves no inherits or include yet reports Success, so flatten his presets first, set per-part settings in the 3mf, and prove it by slicing a copy. Use whenever you make him a print file without the GUI.
---

# Bambu print files from the CLI

Bambu Studio's CLI (`C:\Program Files\Bambu Studio\bambu-studio.exe`) builds the 3mf: `--load-settings "machine.json;process.json" --load-filaments filament.json --arrange 1 --export-3mf out.3mf part.stl part.stl` (one STL per copy). It writes `result.json` (read `error_string`) into the working folder, so run it from the scratchpad. First used for the House cabinet shims, 2026-12-20.

- **It applies each preset file's own keys over generic defaults.** It follows neither `inherits` nor `include`, and a half-resolved preset still reports "Success.": outer wall 60 mm/s, PLA at density 0, and a generic start G-code that heats to 205. Resolve both yourself from `%APPDATA%\BambuStudio\system\BBL\{machine,process,filament}`, in the order parent chain, then includes, then own keys. The A1's start G-code lives in an `include` template. Kyle's user presets are in `%APPDATA%\BambuStudio\user\1157060575\`. The flattened file also needs `type`, and the system parent's `compatible_printers`, or the CLI refuses it.
- **Keep the preset names.** When Kyle opens the file, Bambu Studio selects his own presets by `print_settings_id` and `filament_settings_id`.
- **Edit the 3mf itself for the rest.** Per-part settings go in `Metadata/model_settings.config`, as `<metadata key value>` entries under each `<object>` (for example 100% zig-zag infill and an outer-only brim). The plate type is `curr_bed_type` in `project_settings.config`. Positions are each `<item transform>` in `3D/3dmodel.model`; `--arrange` packs parts about 2 mm apart, so their brims merge. Then run the file through the CLI once (`--export-3mf` with no settings) to normalise it.
- **Prove it on a sliced copy** (`--slice 0`). Its G-code should show the `;===== machine: A1` header, `M109 S<filament temp>` and `M190 S<bed temp>`. Its `slice_info.config` gives the time and the weight; check the weight against the solid volume. Hand Kyle the unsliced file.

Related: [[printing-tree-supports]], [[name-printed-pieces-by-sight]].
