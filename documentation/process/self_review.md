# Self-Review Log

## How to Use This

Before submitting any of your own PRs, design review requests, or ATP sign-offs:

1. Run the relevant one-page checklist against your own work, honestly.
2. Add one short entry below.
3. Get one other person (co-lead, faculty advisor, or a peer team member) to actually look at it and countersign.

## Log


| Date | Item (PR/design/ATP) | Checklist used | Self-check notes (what passed, what's N/A and why, what's still open) | Countersigned by |
|---|---|---|---|---|
| 2026-12-02 | #173 Pack & USB-C MUX subsheet (`eps/v2/hardware/pack_usbc_mux.kicad_sch`) | checklists/schematic_review.md | Pass: hierarchical sheet with title/rev/date, all nets labelled, 1% tolerance on every resistor, 50V rating on every cap, TPS25947 datasheet in `eps/v2/documentation/datasheets/`, test points on PACK_PG/USB_PG/VSYS plus PACK_EN/USB_EN (TP12/TP13), stale MOSFET-era UVLO annotations and the colliding ITIMER/DVDT/ILIM stub labels removed so the sheet reads cleanly when exported, sheet ERC clean (0 violations in this sheet). Operating points and derating written up in `eps/v2/documentation/efuse_mux_design_notes.md`. N/A: level shifting (single 3V3 control domain into EN/UVLO through 33k, 3.22V worst case vs 5V rec), redundancy (two independent input legs already), inductors (none). Open: team has no numeric derating table, so 69% of the eFuse current rating is unaccepted; VSYS load budget undefined; `6.8v`/`4.5v` sheet notes do not match computed trip points; root-sheet PACK_EN/USB_EN/PG/VSYS pins unconnected until the EPS controller sheet exists; peer review not yet done. | |
| 2026-12-02 | #178 Rail eFuse EN control subsheet (`eps/v2/hardware/i2c_mux_efuse_ctrl.kicad_sch`) | checklists/schematic_review.md | Pass: title/rev/date, all 8 EN nets labelled and brought out one pin per rail, 100k 1% pull per rail setting its boot state (RAIL_1/OBC on, RAIL_2-RAIL_8 off), test point per EN line (TP4-TP11), sheet ERC clean. Boot states verified against the sheet notes: R48 pulls RAIL_1 (OBC) EN high so that rail comes up without firmware, R49-R55 pull their rails off; the +3V3 PWR_FLAG stays as the placeholder source until #174 is drawn. N/A: decoupling/pull-ups/level shifting/ESD (no ICs or external connectors on this sheet), inductors, current sense. Open: issue as filed asks for a TCA9548A I2C mux symbol, footprint and subsheet that EPS v2 does not contain - needs rescoping or the mux added; root-sheet R1_EN-R8_EN pins unconnected until the controller and rail eFuse sheets exist; peer review not yet done. | |


### Example entry


| Date | Item | Checklist used | Self-check notes | Countersigned by |
|---|---|---|---|---|
| 2026-07-05 | EPS board Rev C layout | checklist-layout.md | All items pass except thermal vias | J. Doe (faculty advisor) |


## Guidance for Notes

- "N/A because X" is a fine answer
- Don't skip this even under time pressure; checking yourself will catch mistakes
