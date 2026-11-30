# Drone FC — rev A schematic (draft for review)

Open `drone_fc.kicad_pro` in KiCad (made in KiCad 7, opens in 8/9). It uses only stock KiCad libraries. Run ERC once you've opened it.
There are 5 sheets: Power, USB, MCU, Sensors, Connectors. The root sheet has the pin map and design notes.
`drone_fc_schematic.pdf` is the same schematic as a PDF.

## Places I changed your spec (easy to revert)
1. **ESC connector is 8-pin JST-SH, not 5-pin.** It matches the UAngel's own 8-pin cable: GND, VBAT, M1–M4, NC, CURR.
   A 5-pin plug has no ground, so the motor signals would have no reference. VBAT goes through a 10k/1k divider to PC1 for battery voltage.
   **Check the cable direction before plugging in.** The ESC silkscreen reads `C N 4 3 2 1 + -`, and the FC side is numbered pin 1 = GND.
2. **Radio connector is 12-pin JST-GH, not 10-pin.** I added **DIO1**, the SX1281 interrupt line (PF10), and a second GND.
   Your diagram leaves out DIO1, which would force the firmware to poll. Since the radio breakout isn't designed yet, this is free to change now.

## Decisions
- **MCU in LDO-only supply mode.** VDDSMPS, VFBSMPS and VSSSMPS go to GND and VLXSMPS is left open (RM0399 fig. 22). This keeps 480 MHz (VOS0) available.
  Firmware **must** call `HAL_PWREx_ConfigSupply(PWR_LDO_SUPPLY)`. If it doesn't, the chip locks up; hold BOOT0 and press RESET to recover.
- **VCAP capacitors:** 2.2 µF + 2.2 µF + 100 nF. The datasheet specifies two 2.2 µF, but the LQFP144 package has three VCAP pins.
- **Power input:** PDB 5V and USB VBUS (through a 500 mA polyfuse) are each fed through an SS34 Schottky diode onto +5V, so they can be plugged in together without fighting.
- **LDOs and their loads:**

  | Rail | Part | Load | Worst-case heat |
  |---|---|---|---|
  | +3V3 | AMS1117 | MCU ~300 mA + CH340 + translator | ~0.45 W |
  | +3V3_RF | AMS1117 | E28 radio, ~600 mA TX peaks | ~0.8 W peak |
  | +3V3_PER | XC6206 | GPS ~70 mA + baro | ~0.1 W |
  | +1V8_IMU | XC6206 | IMU + translator A-side | negligible |

  The radio LDO gets hot at full TX power. If that becomes a problem, a small buck converter would fix it.
- **USB-C uses a CH340C bridge to USART1 (PA9/PA10).** That gives a debug console with no USB stack in your firmware.
  It also lets you flash through the STM32 UART bootloader: hold BOOT0, press RESET, then use STM32CubeProgrammer.
  The STM32's native USB pins are left unused.
- **IMU level shifting uses a TXS0108E, not a TXB.** The TXS tolerates the I2C pull-ups most breakout boards have; TXB parts misbehave with pull-ups.
  FSYNC is grounded. ACL/ADA (auxiliary I2C) are not connected.
- **Crystal:** 8 MHz 3225, 20 pF load (LCSC C49158087), with 27 pF load caps. Tune the caps on the bench if the clock is off.
- **Extras:** four power LEDs, two status LEDs (PE0/PE1), BOOT0 and RESET buttons, and a 1×6 2.54 mm SWD header (3V3, SWCLK, GND, SWDIO, NRST, SWO).
  Spare headers: UART6, UART7, I2C1 (4.7k pull-ups), and four TIM1 PWM outputs.

## Please check
1. **ICM-20948 breakout:** does it have its own regulator on VCC? If it has a 3.3 V LDO (often marked 662K), feeding 1.8 V in gives about 1.7 V out.
   That's marginal. In that case, either bypass the LDO or run the breakout at 3.3 V and drop the translator.
2. **BMP390 breakout:** it has onboard MOSFET level shifters, so keep SPI2 at about 1 MHz or below.
3. **Unverified LCSC numbers:** the STM32H755ZIT6, the JST-SH8 and JST-GH12 connectors, the polyfuse, and the 27 pF caps have no LCSC number yet.
   Every other part has an LCSC number in its schematic fields.

## Next
Once you've reviewed the schematic: 50×100 mm 4-layer board with 4× M2 holes, all tall parts on the top side, then placement and routing.

## PCB (rev A, autorouted)
`drone_fc.kicad_pcb` is 100 × 50 mm, 4 layers: F.Cu signal + GND pour / In1 GND plane / In2 +3V3 plane / B.Cu signal + GND pour.
It has 4× M2 holes (2.2 mm) 3.5 mm in from each corner. Every part is on the top side.
Each footprint is linked to its schematic symbol, so Tools → Update PCB from Schematic keeps them in sync.

How it was routed:
1. Every GND and +3V3 SMD pad got its own short locked stub and via down to the inner plane.
   On the MCU, those vias sit under the package body.
2. Freerouting routed everything else: 0.2 mm signals, 0.5 mm power rails, 0.6/0.3 mm vias.

**DRC result:** 0 unconnected, 0 clearance errors, 0 drill errors. Only silkscreen warnings are left
(reference labels overlapping each other or pads). Those are cosmetic; JLC clips silk off pads.

**Worth hand-checking or improving before ordering:**
- The 100 nF MCU caps connect to the chip through the planes, not by direct traces. That works, but short direct traces are better.
- Some top-layer signals run under the MCU body between its pads. That's allowed, but check you're happy with it.
- The radio SPI lines and the motor signals are long autorouted traces. They're fine at these speeds.
- Module overhang: I assumed each breakout is about 15 mm wide. The IMU module hangs to the right of its socket, toward the ESC. The baro module hangs upward. Measure your boards.

## Fab files (fab/)
- `gerbers/`: Gerber and drill files. Upload `drone_fc_gerbers_JLC.zip` to JLCPCB and choose 4 layers, 1.6 mm.
- `BOM_JLCPCB.csv` and `CPL_JLCPCB.csv`: for JLC assembly.
  The parts without an LCSC number are the MCU, the polyfuse, the 27 pF caps, the JST-SH8/GH12 connectors and the headers/sockets.
  Pick those in JLC's BOM tool, or fit the THT headers yourself.
  JLC's parts preview sometimes shows rotation offsets on SOT-223/SOT-23/connectors, so check the placement preview before confirming.
