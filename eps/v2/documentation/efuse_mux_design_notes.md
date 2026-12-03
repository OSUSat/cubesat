# Pack/USB-C MUX and Rail eFuse EN Control — Design Notes

Backs the schematic review of `pack_usbc_mux.kicad_sch` (issue #173) and
`i2c_mux_efuse_ctrl.kicad_sch` (issue #178). Everything here is derived from the
schematic as committed plus `documentation/datasheets/TPS25947.pdf` (SLVSFC9C,
rev May 2026).

## Document Control

- Version: 1
- Author: Griffin Ziemer
- Approver:
- Last Revised date: 2026-12-02
- Approval Status: Unapproved

## Devices

| Ref | Part | Role |
|---|---|---|
| U4 | TPS259474LRPW | Pack-side eFuse / ORing path into VSYS |
| U5 | TPS259474LRPW | USB-C (VBUS) eFuse / ORing path into VSYS |
| R48–R55 | 100k 1% 0402 | EN pull per switched rail — R48 up (OBC rail on at boot), R49–R55 down |
| TP1–TP3 | Test pad | PACK_PG, USB_PG, VSYS |
| TP4–TP11 | Test pad | R1_EN…R8_EN |
| TP12, TP13 | Test pad | PACK_EN, USB_EN |

Relevant TPS25947 limits: VIN 2.7–23 V recommended, 28 V absolute max,
withstands −15 V on IN; EN/UVLO, OVLO and PGTH comparators all trip at
1.20 V typ (1.183 V min / 1.223 V max rising, 1.09 V typ falling);
EN/UVLO, OVLO, PGTH pins 5 V recommended / 6.5 V absolute max;
RON 28.2 mΩ typ, 45 mΩ max; 5.5 A device rating; Tj −40 °C…+125 °C.

## Trip points as drawn

Computed with the 1.20 V typ rising / 1.09 V typ falling comparator thresholds.

| Function | Divider | Ratio | Rising | Falling |
|---|---|---|---|---|
| Pack EN/UVLO (U4.1) | R65 1M / R66 432k | 0.3017 | VBAT 3.98 V | 3.61 V |
| Pack OVLO (U4.2) | R40 619k + R41 32.4k / R42 100k | 0.1331 | VBAT 9.02 V | 8.19 V |
| Pack PG (U4.4) | R29 44.2k / R30 10k | 0.1845 | VSYS 6.50 V | 5.91 V |
| USB EN/UVLO (U5.1) | R67 1M / R68 432k | 0.3017 | VBUS 3.98 V | 3.61 V |
| USB OVLO (U5.2) | R43 332k + R44 22.1k / R45 100k | 0.2202 | VBUS 5.45 V | 4.95 V |
| USB PG (U5.4) | R33 28.7k / R34 10k | 0.2584 | VSYS 4.64 V | 4.22 V |

Comparator tolerance alone (1.183–1.223 V) moves each number by about ±2 %;
1 % resistors add roughly ±1.4 % worst case.

Current limit: RILM = 887 Ω (U4) and 1.3 kΩ (U5). Scaling the datasheet's
characterised point (RILM = 1.65 kΩ → 2.028 A typ) gives ≈3.8 A pack-side and
≈2.6 A USB-side, ±10 % device accuracy. Slew-rate caps C11/C16 = 1 nF,
blanking caps C12/C15 = 6.8 nF.

## EN behaviour (answers the pull-down question on #173)

The gate MOSFETs are gone; the MCU drives each EN/UVLO node directly through a
33k series resistor (R46 pack, R47 USB), and the input eFuses keep their
1M/432k divider to the input rail. Consequences, with VBAT at 8.4 V:

- MCU pin high-Z (reset, brownout, unprogrammed): node sits at 2.53 V, above
  the 1.20 V threshold, so **the input mux stays enabled**. VSYS survives an MCU
  reset, which is the behaviour we want for the main power path.
- MCU driving low: node is pulled to 0.25 V, below the 1.09 V falling
  threshold, so the MCU can still disable either input leg.
- MCU driving 3.3 V: node reaches 3.22 V, inside the 5 V recommended range for
  the EN/UVLO pin (6.5 V abs max).

The eight switched rails set their boot state the same way, with the pull on the
eFuse EN pin instead of a FET gate:

- RAIL_1 (OBC, 3.3 V): R48 pulls EN **up** to +3V3, so the OBC rail comes up at
  boot with no firmware, which the EPS power-up sequence requires.
- RAIL_2…RAIL_8: R49–R55 pull EN **down** to GND, so every other switched rail
  defaults off and only turns on when the controller drives it high.

Both cases hold through an MCU reset or brownout, since the pull — not the GPIO
— defines the state while the pin floats. That is the behaviour the review
comment on #173 asked for; it comes from the EN pull instead of a MOSFET gate
pulldown, because the FETs were removed.

## Derating

Team policy references `documentation/spec/EEE-INST-002_add1.pdf` and the GSFC
CubeSat handbook (derate below EEE-INST-002 where parts are not rad-hard). The
team has no numeric policy table checked in, so the margins below are stated as
a fraction of each part's own rating for the reviewer to accept or tighten.

| Item | Worst-case stress | Rating | Fraction |
|---|---|---|---|
| U4 VIN (pack, 2S full charge) | 8.4 V | 23 V rec / 28 V abs | 37 % / 30 % |
| U5 VIN (USB-C 5 V +5 %) | 5.25 V | 23 V rec / 28 V abs | 23 % / 19 % |
| U4 current at ILIM | ≈3.8 A | 5.5 A | 69 % |
| U5 current at ILIM | ≈2.6 A | 5.5 A | 47 % |
| EN/UVLO pin (MCU driving high) | 3.22 V | 5 V rec / 6.5 V abs | 64 % / 50 % |
| C10–C17 (incl. dVdt, ITIMER) | ≤8.4 V | 50 V | ≤17 % |
| R29 (highest-dissipation divider leg) | ≈1.1 mW | 62.5 mW (0402) | 1.7 % |
| R48–R55 EN pulls at 3.3 V | 0.11 mW | 62.5 mW (0402) | 0.2 % |

Conduction loss in the eFuses at their current limits is 0.64 W (U4) and
0.30 W (U5) using the 45 mΩ max RON; the junction-temperature check needs the
package θJA and the real rail load, so it belongs to the layout review.

## Open items

1. VSYS load budget is not defined anywhere, so the 3.8 A / 2.6 A current
   limits are unverified against actual rail draw.
2. No numeric team derating table exists in the repo. 69 % of the eFuse current
   rating is the tightest margin here and needs a reviewer decision.
3. Confirm the ILIM figures against the equation in TPS25947 §7.3.5.2 rather
   than the scaled characterisation point used above.
4. Compute output slew rate from C11/C16 and the blanking interval from
   C12/C15 (§7.3.5.1, §7.3.5.2) and add both to this file.
5. Keep the OVLO/PG annotations (9 V, 6.5 V pack; 5.5 V, 4.6 V USB) in step with
   these calculations if any divider value changes.
6. Root-sheet pins PACK_EN, USB_EN, PACK_PG, USB_PG, VSYS and R1_EN…R8_EN are
   still unconnected: the EPS controller sheet and the rail eFuse sheet do not
   exist yet. These are the remaining ERC errors on `eps.kicad_sch` and cannot
   be cleared inside #173/#178.
7. #178 as filed asks for an I2C mux (TCA9548A) symbol, footprint and subsheet.
   EPS v2 has no I2C mux; the sheet that exists is rail eFuse EN control. Either
   the issue needs rescoping or the mux needs adding, and the pre-work boxes
   (part tradeoff, CDS review for the power architecture) follow from that.
