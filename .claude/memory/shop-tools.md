---
name: shop-tools
description: "Designing a jig or cut, or advising on printing, drying or buying for Kyle? His gear: Bosch JS260 jigsaw, 1617-series router, digital meter, Bambu A1 and P2S, Space Pi dryer that feeds while drying; purchases are plans under epics 1346/1347"
source: spark/shop-tools@33
metadata:
  type: user
---

Kyle's tools and equipment. The hand and power tools are as he gave them on 2026-11-22, and the Bosch part numbers were checked against Bosch and retailer listings. His 3D-printing gear is recorded as Hive plans.

- **Digital meter.** In Kyle's words, "you have the digital meter."
  - It reads distance and tilt by laser.
  - It is 53 mm wide, so the beam runs 26.5 mm off its narrow edge.
  - Corner angles come from the digital angle meter, whose two arms lie along the corner's edges.
- **Jigsaw.** "its a Bosch JS260".
- **Router.** Kyle called it "the router RA 1161". It is a Bosch 1617/1618-series motor; he hasn't given the motor's model.
  - **RA1161** is the fixed base. With its subbase off it mounts under a router table, and the T-wrench sets the bit depth from above.
  - **RA1166** is the plunge base, Kyle's "manual frame". It plunges up to 2 5/16".
  - **RA1181** is the router table: a 27" × 18" aluminum benchtop table with a tall aluminum fence faced in MDF.
  - **RA1054** is the deluxe edge guide. It also works as a circle guide up to 32" across.
  - **RBS010** is Kyle's "blade kit": ten carbide bits with ½" shanks, made up of:
    - three straight bits
    - two surface-forming bits
    - one joinery bit
    - three edge-forming bits, one of them a 45° chamfer (85597M, 1-5/16" across, bearing-guided)
    - one trimming bit
- **3D printing.** Each purchase is its own plan in BottleToSpool (app 11): the children of epic 1346 (A1 upgrades) and epic 1347 (the printer fleet), under spec `spec-a1-upgrades-fleet`. Search them (`hive_plan_list` with `parentId` or `search`, and `includeCompleted: true`) before treating his equipment as unknown. Whether an order has arrived is on its plan.
  - **Printers.** A standard Bambu A1. On 2026-12-19 Kyle ordered an AMS lite for it (1346.3), mainly so a print carries on from a second roll of the same filament, and a P2S Combo (1347.1), in use as of 2026-12-26.
    - **The P2S** is an enclosed CoreXY with a 256 mm cube, so it prints the ABS and ASA the open A1 can't. It has no chamber heater: it holds heat by closing its case and switching its air between inside and outside (Bambu's P2S FAQ). The nozzle reaches 300 °C and the bed 110 °C. Its AMS 2 Pro holds and dries four spools.
    - **In Bambu Studio** the P2S takes Bambu's own presets: printer `Bambu Lab P2S 0.4 nozzle`, process `0.20mm Standard @BBL P2S`, and filaments `… @BBL P2S`. Kyle's own process presets (Tylman) and PETG presets inherit `@BBL A1` ones, so they appear only for the A1. A filament set up with the skill bambu-custom-filaments inherits nothing and has one file per printer, so it lists on both.
  - **Dryer.** A Creality Space Pi (1346.6, bought 2026-11-24): one spool, up to 70 °C, a timer up to 48 h, and a PTFE feed port, so the printer prints from the spool while it dries.
  - **Storage.** PETG and other non-PLA spools live in their sealed bags with desiccant.

**Why (3D printing):** on 2026-12-19 spark hedged on whether the dryer could feed the printer. Kyle: "you should have the equipment info on the dryer".

**Why (P2S):** Kyle asked on 2026-12-26 to update his tools for the new printer. The facts come from his Bambu Studio 02.09.02.65 system presets and Bambu's P2S pages.

Related: [[printing-tree-supports]], [[printing-tpu-by-object]].
