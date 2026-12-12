# Labeled control builds and five-set budget

Each subfolder contains combined, connector and LED alternatives for a historical board. Use **combined alone** or **connector plus LED**. Each package contains one manufacturing ZIP and the matching source BOM and placement list. For Z56 use the parent folder's fabrication and assembly files. Request both legend layers. IDs are printed on the back of each section, including the breakaway LED board. Check that the fabricator does not replace the IDs with its order number.

| Back ID | Control source | R1 | R10 | Parts for 5 | Combined budget for 5 | Split budget for 5 |
|---|---|---:|---:|---:|---:|---:|
| ORIG | [Inventor](https://github.com/PiTracLM/PiTrac/tree/78f1de60fd21398f34d348f19f55e73029bc95f9/Hardware) | 0.15 Ω | 5% | $268.33 | $367 | $388 |
| CLAUDE | [Main hardware](https://github.com/cmc0619/PiTrac/tree/6678bf6369cc5cfca910db3a5e0869c59c67dd3b/Hardware) | 0.15 Ω | 5% | $277.62 | $382 | $404 |
| CODEX | [First Codex](https://github.com/cmc0619/PiTrac/tree/6678bf6369cc5cfca910db3a5e0869c59c67dd3b/Hardware/codex) | 0.15 Ω | 5% | $268.33 | $367 | $388 |
| FABLE | [Fable5.2](https://github.com/cmc0619/PiTrac/tree/6678bf6369cc5cfca910db3a5e0869c59c67dd3b/Hardware/fable5.2) | 0.22 Ω | 5% | $277.47 | $382 | $403 |
| V2 | Local Codex V2 eaef5b0 | 0.27 Ω | 5% | $277.47 | $382 | $403 |
| Z56 | Parent folder | 0.27 Ω | 1% | $285.90 | $390 | $412 |

## Control integrity

[Archive hashes](control-checksums.csv) record the original and labeled ZIPs. All 15 control packs differ internally only in the bottom legend. Copper, masks, paste, cut lines and drills are original. The historical KiCad projects themselves do not contain these IDs. Use the labeled ZIPs here for this comparison.

These are historical controls, with their original manufacturing limitations. In particular, ORIG has 16 USB-C annular-ring violations on the connector in KiCad 10 (0.0698 mm versus the project's 0.127 mm rule). Confirm fab capability before using it. Review USB hole fit on ORIG and CODEX. Request DFM for all designs. ORIG, CLAUDE and FABLE use absolute Gerber coordinates while their placement files use the board origin. Confirm registration before assembly. The placement origin in KiCad is (60.198, 48.3188) mm for combined and LED, and (60.198, 74.93) mm for connector. The split LED and connector need an external connection. Verify polarity.

## Cost method

Planning estimates in USD on 2026-12-12. No supplier bid, order or availability guarantee. [Parts by version](prices.csv) includes quantities, breakpoints and distributor links. [Totals](costs.csv) show each five-set run separately. Parts are costed at published US small-quantity breaks per MPN without pooling variants. Ten [VSMA1085400 LEDs](https://www.digikey.com/en/products/detail/vishay-semiconductor-opto-division/VSMA1085400/15786357) cost $23.40 per set at this tier. U1 uses a $6.03 Mouser allowance for TI MC33063AP. Confirm stock before committing. D1 uses a $0.62 SB150-E3/54 pricing proxy because the exact /73 listing showed bulk quantities. The BOM still specifies /73 and no substitution is authorized.

The assembly scenario uses selected [JLCPCB standard rates](https://jlcpcb.com/help/article/pcb-assembly-price) with retail component costs as a planning model. Per job allow $25.56 setup, $8.21 stencil and $8.21 fixture. Combined adds a second-design fee of $25.56. Split uses two jobs. Add $1.53 per unique SMT part type, $0.0016 per SMT joint and $0.0164 per through-hole joint. Counts use unique numbered pads per component and type. Allow $15 for five bare combined panels or $10 per five bare split boards. These bare-board amounts are assumptions. Shipping, tax, tariffs, overage, parts logistics, handling, testing, cables, panel engineering and small-order minimums are excluded. The relative BOM differences are more dependable than the installed totals.
