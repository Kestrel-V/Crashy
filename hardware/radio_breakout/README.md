# SX1280 + HC-12 radio breakout, rev A

KiCad project (made in KiCad 7, opens in 9). 40 x 30 mm, 2 layers, 1.6 mm. All SMD parts on top.
Open `radio_breakout.kicad_pro`.

## Layout
- **HC-12** on the left. Its 27.4 mm length runs along the 30 mm side, with the header end at the bottom.
  It sits flush and is soldered through five 2.54 mm plated holes (V G R T S, pin 1 square).
- **HC-12 antenna:** the module's ANT2 hole has a matching plated hole on the breakout.
  A 3 x 1.7 mm antenna pad sits past the module's top end, joined to it and to the ANT castellation.
  Solder the antenna to the module and this pad. There is no ground pour within ~2 mm of it.
- **E28-2G4M27SX (SX1280)** on the right, landscape, IPEX at the bottom-left of the module.
  It sits flush on castellated pads.
- **J1** (top edge, 12-pin GH) for the SX1280 and **J2** (bottom edge, 5-pin GH) for the HC-12, as in your sketch.
- **2x M3 holes, diagonal:** top-left (beside the HC-12, above the caps) and bottom-right.
  Each has ~2.75 mm of clearance for a 5.5 mm socket head.
  The J1 side is tight: about 0.03 mm between the head and J1's left metal tab.

## Connectors: pin for pin with the FC
| GH pin | J1 (to FC J7) | J2 (to FC J13) |
|---|---|---|
| 1 | +3V3 | **+5V** |
| 2 | GND | GND |
| 3 | MISO | HC12_RXD (FC UART4_TX) |
| 4 | MOSI | HC12_TXD (FC UART4_RX) |
| 5 | SCK | SET |
| 6 | NSS | |
| 7 | RXEN | |
| 8 | TXEN | |
| 9 | NRESET | |
| 10 | BUSY | |
| 11 | DIO1 | |
| 12 | GND | |

Use **1:1 (same-side) GH cables**, so that pin 1 goes to pin 1.

## Power
- **SX1280:** 3.3 V from the FC (+3V3_RF), with 22 uF + 100 nF (C1, C2) on the breakout.
  The caps are in the strip next to the HC-12, about 18 mm of trace from the module's VCC pin. Nothing fits closer on one side.
  The FC's +3V3_RF bulk caps help too.
- **HC-12: 5 V.** D1 (M7 / 1N4007) is in series, as the HC-12 manual asks for supplies above 4.5 V,
  so the module's built-in LDO doesn't overheat in long transmits. About 4.2 V reaches the module. C3/C4 are 10 uF + 100 nF.
- **FC change needed:** FC J13 pin 1 is currently +3V3_RF. It must become +5V before this board is plugged in.
- With 5 V on the HC-12, its TXD can idle near its supply. It goes to the FC's PD0 (UART4_RX), which is a 5 V-tolerant pin.

## Assumptions to check before ordering
1. **E28 width.** Ebyte's drawing says 16.0 mm and its photo says 15.0 mm.
   The pads run from 6.4 to 8.6 mm off the module centre, so they catch either size. Pin positions are from the drawing: 1.27 pitch, pin 1 at 2.69 mm from the end.
2. **HC-12 size and ANT2 position.** The outline is drawn at 14.4 mm (a 13.2 mm outline is on F.Fab).
   The header holes are centred across the width, 1.3 mm from the end. ANT2 is taken from the manual drawing:
   1.3 mm from the far end, in line with pin 2 (GND). Check that against your module with calipers. If it's off, move pad 6 in `radio_breakout.pretty/HC-12_FlushTHT`.
3. **Flush mounting** assumes the HC-12 has no parts on its underside near the header.
4. **Traces under the modules.** Some F.Cu traces and tented vias run under the E28, all covered by solder mask.
   Signals and +3V3 cross the HC-12's footprint on B.Cu only.

## Checks run
- The netlist from the schematic matches the design: 11 parts, 17 nets. The footprints are linked to the symbols.
- DRC (KiCad 7): 0 unconnected, 0 clearance errors.
  The remaining warnings are expected:
  - courtyard overlaps from the M3 holes' 3.45 mm courtyard circle (the real head is 2.75 mm), and between the E28's pad courtyard and J2 (no physical overlap);
  - silk clipped at the rounded corners;
  - "library not in config" for the stock KiCad libraries (only in my headless setup).
- I couldn't run ERC; this KiCad version's command line doesn't have it. Please run it once in KiCad.

## Fab (fab/)
- `radio_breakout_gerbers_JLC.zip`: 2 layers, 1.6 mm.
- `BOM_JLCPCB.csv` and `CPL_JLCPCB.csv` cover the JLC-placed parts (J1, J2, D1, C1–C4).
  The E28, the HC-12 and their header pins are hand-soldered.
  Check D1's and the GH connectors' rotation in JLC's placement preview. JLC's rotation offsets for those footprints often need a fix.
- LCSC: J1 C265421, J2 C189896, D1 C95872, C1 C45783, C2/C4 C14663, C3 C15850.
