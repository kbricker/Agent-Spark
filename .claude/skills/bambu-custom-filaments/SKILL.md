---
name: bambu-custom-filaments
description: Set up a filament preset for Kyle as a Bambu Studio custom filament, one file per printer in his base folder sharing one P id, so it lists on the A1 and the P2S and carries its brand to the AMS. Use whenever he asks for a filament preset.
---

# Bambu custom filaments

Kyle wants each filament set up under its brand with the maker's values (asked 2026-12-26; eSUN PETG done that day). Write it as Bambu Studio's Create Filament dialog would, from its source:
- One file per printer in `%APPDATA%\BambuStudio\user\1157060575\filament\base\`, named `<Brand> <Type> @Bambu Lab P2S 0.4 nozzle` (and `@Bambu Lab A1 0.4 nozzle`). Each needs a `.info` beside it. All of a filament's files share `filament_id` = `"P"` + the first 7 hex of md5(`<Brand> <Type>@1157060575`).
- Body: Bambu's `Generic <type> @BBL <printer>`, flattened (parent chain, then its `include` template, then own keys). Drop `type`, `instantiation`, `setting_id`, `include`. Set `inherits` "", `from` "User", the brand in `filament_vendor`, then the maker's values. Write sorted keys, 4-space indent, CRLF.
- `.info`: `user_id` set, with `sync_info`, `setting_id` and `base_id` empty, so Studio uploads it to his account at its next launch. If Studio is open, he reopens it.
- Prove it by slicing a cube on that printer with the CLI (the skill bambu-cli-print-files). The heater lines and `tray_info_idx` show it took.
- Studio's own filament list puts every user preset under Custom, whatever its brand; only Bambu's built-in filaments get a brand heading, and nothing on our side changes that. The brand shows on the AMS slot and the printer's screen. Kyle dislikes this (2026-12-27); tell him it is Studio's design before he asks.
- Bambu ships built-in filament settings for the P2S only from Bambu Lab and Generic (checked on disk 2026-12-27). Its only eSUN setting is eSUN PLA+, for older printers including the A1; there is no built-in eSUN PETG.
- eSUN PETG: 245 °C on Kyle's A1 preset, and never above 250 °C, his limit (2027-01-01). eSUN's data sheet (v2.0, July 2025) gives 230–260 °C, under 150 mm/s. His P2S preset still says 240 °C. Textured plate 80 °C, other plates 75 °C (eSUN 75–90 °C). P2S flow 10 mm³/s. Everything else is Bambu's.
