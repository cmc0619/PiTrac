# PiTrac V3 hardware

Choose one design and use its own project, fabrication files and assembly files together. The inventor’s Original is the control for both prototypes.

| Design | Combined KiCad project | Assembly | Gerbers | Feedback R3 | Nominal rail |
| --- | --- | --- | --- | ---: | ---: |
| [Original](Original/) | [Open project](Original/KiCad%20Source%20Files/V3%20Connector%20%2B%20IRLED.kicad_pro) | [BOM and positions](Original/Assembly%20Files/) | [ZIPs](Original/Fabrication%20Files/) | 60.4 kΩ | 35.6 V |
| [Z56-R3](codex-z56-r3/) | [Open project](codex-z56-r3/KiCad%20Source%20Files/V3%20Connector%20%2B%20IRLED-codex-z56-r3.kicad_pro) | [BOM and positions](codex-z56-r3/Assembly%20Files/) | [ZIPs](codex-z56-r3/Fabrication%20Files/) | 51.1 kΩ | 30.3 V |
| [Radical](codex-radical/) | [Open project](codex-radical/KiCad%20Source%20Files/V3%20Connector%20%2B%20IRLED-codex-radical.kicad_pro) | [BOM and positions](codex-radical/Assembly%20Files/) | [ZIPs](codex-radical/Fabrication%20Files/) | 60.4 kΩ | 35.6 V |

- **Original** preserves the four V3 directories from [the fork’s saved inventor revision](https://github.com/cmc0619/PiTrac/tree/78f1de60fd21398f34d348f19f55e73029bc95f9/Hardware) byte for byte, including the original legends.
- **Z56-R3** uses the Z56 layout and stabilized reference with a lower reservoir voltage. Its back markings read `Z56-R3`.
- **Radical** keeps the original Radical circuit and relocated ADC. Its back markings read `codex-radical`. Comparing Radical with Z56-R3 changes both layout and rail voltage. Use [the earlier Z56](https://github.com/cmc0619/PiTrac/tree/4a25800c7e812df2a8c8a594145846ae6c123b65/Hardware/codex-z56) to isolate layout effects.

## Ordering and comparison

Use one combined breakaway board **or** one connector board plus one LED board per set. The combined assembly list includes the ten LEDs. The IRLED2 list inside the combined folder covers that subset. Request both silkscreen layers and keep order markings clear of the IDs. Label the Original separately when the boards arrive.

Calibrate each complete set separately. Use the same supply, software settings, exposure, optics and enclosure. Include Original in each run. Compare current, optical pulse consistency and ball detection at the normal driver setting. Verify startup current on the actual supply before repeated testing. Simulation alone cannot establish switch compliance or camera performance.

## Previous designs

[Archive](Archive/) retains the legacy boards and the prior [Claude](Archive/Claude/), [Codex](Archive/codex/) and [Fable 5.2](Archive/fable5.2/) files. Claude contains the four V3 directories previously at the root of Hardware. Older instructions referring to the former main hardware refer to that copy.
