# PiTrac V3 • codex-radical

Use this prototype to test whether moving the ADC changes the readings. It uses the same components, circuit, flash timing and software as [Z56](../codex-z56/). The two boards provide a layout comparison. Comparing either one with V2 also changes the reference and shunt.

## Build

Open the [KiCad 10 project](KiCad%20Source%20Files/V3%20Connector%20%2B%20IRLED-codex-radical.kicad_pro) or the [schematic PDF](Schematic/V3%20Connector%20%2B%20IRLED2%20Schematic-codex-radical.pdf). Use the [fabrication files](Fabrication%20Files) and [matching BOM and centroid files](Assembly%20Files) from this directory only.

- Choose either the combined breakaway PCB or the connector and LED pair. The combined BOM already includes the ten LEDs. The separate IRLED2 list in the combined folder is a subset.
- Specify two-sided silkscreen. The back of each section reads **codex-radical**. Keep order markings clear of both IDs.
- Fit the band of D17 at pin 1 on the right. Use the straight-lead R10 in the BOM. Observe the new pin 1 mark on U6. Form the [Yageo ZOR-25 links](https://media.digikey.com/pdf/Data%20Sheets/Yageo%20PDFs/Leaded%20Resistors.pdf#page=38) at R19 and R23 on 10.16 mm centers. TP4 is a bare plated probe pad and needs no part.
- The [seven-board budget](costs.csv) uses [these prices and assumptions](../codex-z56/Bakeoff/README.md). Both new variants use 75 placements. Five sets cost an estimated $285.90 for parts, $390.39 assembled as combined boards or $411.81 assembled as split pairs. The totals exclude freight, tax and testing. Get a DFM review and confirm stock and lead forming before fabrication.

## Layout comparison

U6 moved to the right and rotated 180°. C14 sits next to its supply pin. R19, R23 and R22 moved with it. The two zero-ohm links previously used 15.24 mm spacing. The new SPI routes clear the area under the ADC body. The change removes 35 ground stitching vias in the rerouted area and adds one signal via each for MOSI, MISO and CS1. The flash-current copper and boost layout remain in place.

| PCB measurement in mm | Z56 | codex-radical |
|---|---:|---:|
| R10 to U6 current input, including R19 span | 82.50 | 54.71 |
| Current input including TP4 branch | 82.50 | 79.11 |
| LDO sense network including R22 branch and R23 span | 55.19 | 38.63 |
| MISO | 31.55 | 17.05 |
| MOSI | 42.60 | 38.66 |
| Clock | 40.09 | 42.91 |
| CS0 | 49.25 | 45.57 |
| CS1 | 16.12 | 40.90 |

Lengths sum the routed segment centerlines, plus pad pitch for the two links. They exclude vertical barrels and actual lead bends. The current measurement starts at R10 and excludes the 2 mm wide power connection. The former TP4 probe position was R19 pin 2. A 24.40 mm branch now reaches a separate 1.5 mm plated pad there. That branch can still pick up noise. The direct route is 34% shorter, while total connected length falls only 4%. The longer CS1 route and changed 3.3 V feed are also worth measuring. The circuit simulation in the Z56 notes omits layout parasitics and cannot rank these two layouts.

## Checks and bench test

KiCad 10.0.8 found zero DRC errors and zero open connections on all three boards after zone refill. The combined and connector versions retain 14 footprint library warnings each. Combined schematic parity retains two USB datasheet field differences and two unused J6 data pins without pads. ERC retains the existing excluded U1 conflict. All 65 schematic pin groups match Z56. Assembly part numbers, placement coordinates and rotations were checked against the saved boards.

Compared with V2, the outlines, non-plated drills, mounting holes, connectors, light positions and external probe locations are preserved. The internal plated drills changed. A physical enclosure and lid fit check is still needed. KiCad renders may omit components without 3D models.

Calibrate each board separately with the V3 overwrite option. Follow the [Z56 bench precautions](../codex-z56/README.md) and verify switch peaks and current on first power-up. With the same supply, enclosure, software, optics and exposure, compare both ADC channels against an independent measurement at idle and during identical bursts. Record current error, sample spread, first-to-weakest flash area on a photodiode and image detection rate. Rotate the same LED section between connector builds if using split boards to reduce LED variation.
