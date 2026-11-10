# V3 hardware: Fable5.2 variant

This variant starts from the main hardware under `Hardware/` (the Opus5.5 design at `8c4c4d3`) and changes three component values. Nothing else is different: every footprint, position, track, zone, via, hole and outline is the same, so boards made from the main Gerbers can be populated to this variant.

| Change | Reason and effect |
| --- | --- |
| D16: P4SMA39CA to P4SMA43CA | The 39 V part has a 33.3 V working voltage and a 37.1 V minimum breakdown. The rail is set to 35.6 V and reaches about 37 V at the extremes of the MC33063 reference and the R3/R4 tolerance, so an unlucky unit could hold the TVS in conduction continuously. The 43 V part has a 36.8 V working voltage and a 40.9 V minimum breakdown. Same SMA footprint. |
| F1: MF-MSMF050-2 (0.5 A hold) to MF-MSMF075-2 (0.75 A hold) | The boost input draws roughly 0.25 A at idle. A 0.5 A polyfuse derates to about 0.3 A at 60-70 C, which leaves little margin against nuisance trips in a warm enclosure. Same 1812 footprint. |
| R1: 0.15 Ohm to 0.22 Ohm, `PNP300JR-73-0R22` | 0.15 Ohm sets the MC33063 peak-current limit at 2 A, above its 1.5 A switch rating and L1's 1.7 A rating. 0.22 Ohm sets it at about 1.36 A. Same resistor series and footprint. |

## Trade-offs

- **D16.** The main design chose 39 V deliberately, as a clamp that fails short and trips F1 if the feedback divider opens. With the 43 V part the clamp level in that fault rises from about 37-41 V to about 41-45 V. C6 (50 V), Q1/Q2 (55 V) and the LEDs remain covered. The LM317L's 40 V input-output limit can be exceeded by a few volts in that fault, and the MC33063 (40 V) is not protected in either variant.
- **F1.** A dead short on VIR still trips the fuse, because that current is limited only by R1, L1 and D1. A 0.75 A fuse takes longer to trip on a partial overload than a 0.5 A one.
- **R1.** Energy per switching cycle falls by roughly a fifth, so C6 recharges more slowly after a strobe burst. Estimated available output is about 2.5 W against under 1 W of standing load. Recharge time between bursts has not been measured.

## Files

- `KiCad Source Files/`: KiCad 9 projects, boards, schematic sheets and local libraries, all suffixed `-fable5.2`. Open `V3 Connector + IRLED-fable5.2.kicad_pro`. The custom library is `Pi Connector Parts-fable5.2`; footprint and symbol item names are unchanged.
- `Fabrication Files/`: Gerber and drill ZIPs regenerated from these boards.
- `Assembly Files/`: BOMs and centroids. Only the R1, F1 and D16 part numbers differ from main; placements are identical.
- `Schematic/V3 Connector + IRLED2 Schematic-fable5.2.pdf`: regenerated schematic. The sheets carry revision `V1-fable5.2`, and the protection note on the Power sheet describes the new D16.

## Verification

Checked with KiCad 9.0.8 (`kicad-cli`), all severities reported:

| Check | Main | This variant |
| --- | --- | --- |
| ERC, full schematic | 0 errors, 1 warning (U1 emitter to ground) | same |
| DRC, combined board | 0 errors, 0 unconnected, 14 library-footprint warnings, 2 parity warnings (J6 unused pins) | same |
| DRC, connector-only board | 0 errors, 0 unconnected, 14 library-footprint warnings | same |
| DRC, LED-only board | clean | same |

- Pad-level netlists extracted from each board match main exactly; the only differences are the three value and part-number changes.
- All 33 Gerber and drill files match main's shipped fabrication files line for line once creation date and project name are excluded.

## Limits

These are calculated changes. Nothing here has been built or measured: no bench check of rail voltage, TVS leakage, fuse behaviour at temperature, or strobe recharge time. Part ratings are quoted from memory of the manufacturer datasheets and should be confirmed when ordering.

Not changed, and still open from the review:

- U2 (LM317L, TO-92) dissipates about 0.34 W at the top of its output range. A series dropper resistor would help but needs a new part and routing.
- The calibration code targets 10 A LED pulses; check that against the VSMA1085400 surge rating.
