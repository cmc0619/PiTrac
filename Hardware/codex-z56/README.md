# PiTrac V3 • Z56 bakeoff prototype

**Use this folder on its own.** Open the [combined project](KiCad%20Source%20Files/V3%20Connector%20%2B%20IRLED-codex-z56.kicad_pro) in KiCad 10. The [schematic](Schematic/V3%20Connector%20%2B%20IRLED2%20Schematic-codex-z56.pdf) covers both builds. Choose one combined breakaway board or the connector-only and LED-only pair. Match each [Gerber ZIP](Fabrication%20Files) to its [BOM and positions](Assembly%20Files). The IRLED2 subset in the combined assembly folder is already included in the combined BOM. Request bottom silkscreen on **both** sections to retain the Z56 ID after separation.

## Changes from Codex V2

- D17 replaces R13. Fit the [Vishay BZX55B5V6-TR](https://www.vishay.com/docs/85604/bzx55.pdf) with the band on D17 pin 1, the right-hand pad at the R12/R14 junction (old R13 pad 2). The local footprint origin is the anode. Follow the silk bar for orientation. The diode stabilizes the bias as the reservoir discharges.
- R10 is [Vishay PAC100001007FA1000](https://www.vishay.com/docs/28731/pacserie.pdf), 0.100 Ω, 1%, 1 W. Straight axial leads, 0.83 mm maximum diameter, fit 1.2 mm drills on 15.24 mm centers. The body is at most 11 × 4.3 mm. Form the straight leads for this spacing. Avoid the 17.8 mm preformed variant. Check actual bend clearance before a run. A nominal 10 A pulse dissipates 10 W for 17.36 µs or 0.174 mJ. Even repeating at the shortest 0.703 ms interval gives 0.247 W average. Consult the [AC01 R10 pulse diagram](https://www.vishay.com/docs/28730/ac_ac-at_ac-ni.pdf#page=5) referenced by PAC01. Bench verification of pulse response, lead resistance and heating remains necessary.
- The clock and MISO traces pass around U6 on the back. The current measurement leaves directly from R10. Its two thin copper sections total 67.26 mm versus 68.57 mm before, excluding the 15.24 mm R19 link. The clock route grew from 37.26 to 40.09 mm. The revised routing follows [Microchip's layout guidance](https://ww1.microchip.com/downloads/en/DeviceDoc/21034F.pdf#page=18). Its effect on measurement noise is unmeasured.
- V2's 0.27 Ω R1, 0.75 A F1 and P4SMA43CA D16 remain. The TVS does not guarantee a 40 V switch limit. Check startup and switch peaks on the bench.

## Verification and comparison

All three saved boards passed KiCad 10.0.8 DRC with no errors or open connections. The two connector layouts retain 14 footprint library warnings each. Combined parity retains J2/J5 datasheet differences and J6 missing unused data pads 2 and 3. ERC has one existing excluded U1 emitter/flag conflict. Compared with V2, the 65 pin groups match after mapping D17 to R13, and drill coordinates, outline, mounting, interfaces and component positions match. The combined BOM has 75 parts, split 65 + 10. No software changes.

**Calibrate each board separately before use.** Use V3 calibration with overwrite. Never reuse a saved DAC value from another board. Keep the same software, enclosure, camera gain, optics, supply and timing. Record the actual shunt resistance, gate voltage, measured current, first-to-weakest pulse area on a photodiode, image detection rate and warm-up drift. Verify safe LED sharing and switch waveforms before running repeated bursts.

In the 25 °C precharged ngspice model, the weakest of eight 17.36 µs flashes lost 0.38% of first-pulse electrical charge versus 8.78% for V2. Recovery to 99% of the nominal rail after the last flash took 4.14 ms versus 2.41 ms. The 8.68 µs losses were 0.07% versus 2.00%. A separate simulated calibration sweep at the 1% R10 endpoints gave 9.86–10.03 A versus 9.45–10.46 A at 5%. These are circuit estimates with matched LEDs, approximate driver, transistors and Zener, and ideal ADC quantization. They do not predict layout parasitics, optical performance or hardware limits.

See the [labeled controls and cost model](Bakeoff/README.md).
