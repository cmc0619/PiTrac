# Z56-R3

[All three boards](../README.md) · [KiCad 10 project](KiCad%20Source%20Files/V3%20Connector%20%2B%20IRLED-codex-z56-r3.kicad_pro) · [Schematic PDF](Schematic/V3%20Connector%20%2B%20IRLED2%20Schematic-codex-z56-r3.pdf) · [Fabrication](Fabrication%20Files/) · [Assembly](Assembly%20Files/)

This revision changes one populated part from [Z56](https://github.com/cmc0619/PiTrac/tree/4a25800c7e812df2a8c8a594145846ae6c123b65/Hardware/codex-z56). R3 is a [Yageo MFR-25FRF52-51K1](https://www.digikey.com/en/products/detail/yageo/MFR-25FRF52-51K1/15049), 51.1 kΩ, 1%, 0.25 W, on the existing 7.62 mm axial footprint. With R4 at 2.2 kΩ, the nominal rail drops from 35.6 V to 30.3 V. This reduces energy loss in Q1 while leaving less voltage available for LED and wiring losses. The LED array, software, calibration target, copper, holes and enclosure interfaces are unchanged from Z56.

## Assembly

- Choose the combined breakaway board or the connector and LED pair. Use only matching `-codex-z56-r3` files. Check the **Z56-R3** marking on the back of each section.
- Fit D17 with its band at pin 1 on the right. Use the straight-lead R10 listed in the BOM and form it for 15.24 mm centers. Verify component and lid clearance on the first assembly.
- Calibrate each board with the existing V3 overwrite option. Keep each board’s calibration separate. Check switch current during power-up from an empty reservoir. The result depends on the supply ramp.

## Comparison with Original

At 5 V and 25 °C the simulation used the same eight driver pulses, matching LED strings and a separate calibration to the 10 A target for each circuit. The dip measures the loss in integrated LED current from the first flash to the weakest. Q1 energy covers the entire burst.

| Pulse width | Original dip | Z56-R3 dip | Original Q1 energy | Z56-R3 Q1 energy |
| --- | ---: | ---: | ---: | ---: |
| 8.68 µs | 1.90% | 0.07% | 9.14 mJ | 5.51 mJ |
| 17.36 µs | 6.98% | 0.25% | 17.34 mJ | 10.43 mJ |

The device models are approximate. Measure actual brightness and tracking with the Original as the control. With a modeled 1 ms supply ramp, both designs exceeded the [MC33063A switch rating](https://www.ti.com/lit/ds/symlink/mc33063a.pdf#page=4) in the first 1.5 ms after the ramp. With a 2 ms ramp, only the Original exceeded it in that window. Neither run establishes a hardware maximum.

## File checks

KiCad 10.0.8 reported zero DRC errors and zero unconnected items across all three boards. The combined and connector boards each retain 14 footprint library warnings. The combined schematic comparison reports two USB datasheet differences and two J6 data pins without pads. ERC retains one excluded U1 conflict. The BOM, placements and netlist were cross-checked. The drill data and Gerber drawing commands match Z56 except for the new back silkscreen.
