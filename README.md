# CAN_Nexus — Isolated CAN-FD Transceiver Board

A galvanically isolated CAN-FD transceiver breakout for Nexus vehicle electronics.
It separates the CAN bus side from the microcontroller side across an isolation
barrier, so a fault or ground offset on the bus cannot propagate into the host
controller.

KiCad 9.0 project. Two-layer board, 48.05 mm × 30.00 mm.

---

## Overview

| | |
|---|---|
| **Transceiver** | TI ISO1042BDWR — isolated CAN-FD transceiver (SOIC-16 wide) |
| **Isolated supply** | Mornsun B0505S-1WR2 — 5 V → 5 V, 1 W isolated DC-DC |
| **Bus protection** | Littelfuse SM712 — TVS diode array (CAN / RS-485 rated) |
| **Termination** | R1, 120 Ω |
| **Board** | 2 layer, 1.6 mm, 48.05 × 30.00 mm |
| **Mounting** | 4 × ⌀4.0 mm holes, one per corner |

The isolation barrier runs through U1 (signal) and PS1 (power). Nets on the
controller side are `/5v`, `/3v3`, `/tx`, `/rx`, `/gnd`; nets on the bus side are
`/vcc`, `/CANH`, `/CANL`, `/gnd2`. The two grounds are intentionally separate —
**do not bridge `/gnd` and `/gnd2`**, as that defeats the isolation.

---

## Connectors

**J1 — CAN bus side** (1×3, 2.54 mm)

| Pin | Net | Silk |
|---|---|---|
| 1 | `/CANH` | H |
| 2 | `/CANL` | L |
| 3 | `/gnd2` | G |

**J2 — Controller side** (1×5, 2.54 mm)

| Pin | Net | Silk |
|---|---|---|
| 1 | `/3v3` | 3V3 |
| 2 | `/tx` | TX |
| 3 | `/rx` | RX |
| 4 | `/gnd` | GND |
| 5 | `/5v` | 5V |

`/3v3` sets the logic level on the controller side; `/5v` feeds the isolated
DC-DC. Supply both from the host.

---

## Bill of materials

| Ref | Value | Footprint |
|---|---|---|
| C1 | 4.7 µF | 0805 |
| C2 | 10 µF | 0805 |
| C3, C8 | 0.1 µF | 0805 |
| C4, C7 | 1 µF | 0805 |
| C5, C6 | 10 µF | 0805 |
| D1 | SM712 | SOT-23 |
| J1 | 1×3 header | PinHeader 2.54 mm vertical |
| J2 | 1×5 header | PinHeader 2.54 mm vertical |
| PS1 | B0505S-1WR2 | SIP (custom) |
| R1 | 120 Ω | 0805 |
| U1 | ISO1042BDWR | SOIC-16 wide (custom) |

---

## Repository layout

```
can_nexus.kicad_pro          Project file — netclasses, design rules
can_nexus.kicad_sch          Schematic (single sheet)
can_nexus.kicad_pcb          Board layout
sym-lib-table                Registers the project symbol libraries
fp-lib-table                 Registers the project footprint libraries
lib/
  ISO1042.kicad_sym          ISO1042BDWR symbol
  B0505S-1WR2.kicad_sym      B0505S-1WR2 symbol
TIIO42.pretty/
  DW0016B_N.kicad_mod        ISO1042 SOIC-16 wide footprint
isolator.pretty/
  CONV_B0505S-1WR2.kicad_mod B0505S-1WR2 SIP footprint
```

The four custom libraries are **project-local**. Nothing outside this repository
needs installing — clone and open. Standard parts (resistors, capacitors,
headers, SOT-23) come from the stock KiCad libraries.

---

## Getting started

```bash
git clone https://github.com/Haiendro/CAN_Nexus.git
cd CAN_Nexus
```

Open `can_nexus.kicad_pro` in KiCad. The files are KiCad 9.0 format; KiCad 10
will offer to upgrade them on first open — if you accept, commit the reformatted
files as a separate, clearly labelled commit so the design change history stays
readable.

Exporting fabrication files writes to `fab/` or `gerbers/`, both gitignored.
Generate them on demand rather than committing them.

---

## Design rules

Set in `can_nexus.kicad_pro`, matched to the board as routed:

| | |
|---|---|
| Track width | 0.2 mm |
| Via | 0.6 mm / 0.3 mm drill |
| Clearance | 0.2 mm |
| Min track width (DRC) | 0.15 mm |
| Zone clearance | 0.25 mm |

Netclasses: `Default`, `CAN` (`/CANH`, `/CANL`), `Power` (`/5v`, `/3v3`, `/vcc`,
`/gnd`, `/gnd2`).

---

## Known issues

Carried over from the original design — none are fixed in this repository, and
all are worth addressing before a respin:

- **ERC: 4 × `power_pin_not_driven`** on U1 VCC1/VCC2 and PS1 GND/0V. The
  schematic uses plain net labels rather than power symbols, so ERC cannot see a
  driver. Adding `PWR_FLAG` symbols clears it. Cosmetic — no effect on the netlist.
- **DRC: 5 × `starved_thermal`.** Several U1 ground pads reach the `/gnd2` zone
  through a single spoke instead of two. Affects thermal and mechanical
  reliability of those joints.
- **DRC: 1 × `malformed_courtyard`** on U1 — the courtyard is not a closed shape,
  so courtyard overlap checks are unreliable for that part.
- **DRC: 12 × `lib_footprint_mismatch`** on the stock parts (C1–C8, D1, J1, J2,
  R1). These appear because the board was drawn against KiCad 9 libraries and the
  stock footprints changed in KiCad 10. Expected, not a defect.
- **Silkscreen typo:** the board reads `TRANSCIEVER` (should be `TRANSCEIVER`).
- **Gerber output path** in the board file points at `../../../../../../Downloads/`.
  Retarget it before plotting.

Verified state: ERC 4 errors, DRC 18 violations, **0 unconnected items**.
