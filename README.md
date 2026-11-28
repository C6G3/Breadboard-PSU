<div align="center">

# Breadboard-PSU

**Dual-Rail USB-C PD Breadboard Power Supply (3.3 V to 20 V, up to 3 A total)**

[![Status](https://img.shields.io/badge/Status-Under%20Development%20%26%20Testing-orange?style=flat-square)](#)
[![Copper Weight](https://img.shields.io/badge/PCB%20Copper-2%20oz%20Required-b87333?style=flat-square)](#pcb-fabrication)
[![Output](https://img.shields.io/badge/Output-3.3V%20%7C%205V%20%7C%209V%20%7C%2012V%20%7C%2015V%20%7C%2020V%20%40%203A-007ec6?style=flat-square)](#specifications)
[![License: MIT](https://img.shields.io/badge/License-MIT-brightgreen?style=flat-square)](LICENSE)

</div>

<p align="center">
  <img src="docs/5.png" alt="PCB Layout (Top and Bottom Copper)" width="48%" />
  <img src="docs/4.png" alt="3D Render of Breadboard-PSU" width="48%" />
</p>
<p align="center">
  <img src="docs/1.png" alt="Breadboard-PSU Full Schematic" width="97%" />
</p>

> [!WARNING]
> **Project Under Active Development & Testing**
>
> This project is still being developed and tested. Hardware validation, thermal/load testing, and firmware verification are not yet complete. **Do not fabricate this board or rely on it for daily use yet.**

---

## Overview

**Breadboard-PSU** is a compact, USB-C Power Delivery (PD) powered dual-rail power supply designed to mount directly onto standard solderless breadboards, just like classic breadboard PSU modules, while adding selectable high-voltage PD rails, independent rail clamping, and screw terminal outputs.

At its core, a **CH224K** USB PD sink controller paired with an **ATtiny214** microcontroller negotiates **5 V, 9 V, 12 V, 15 V, or 20 V** from any compliant USB-C PD wall charger. A dedicated **MP1584EN** buck converter provides an independent **Clamp Mode** (**3.3 V** or **5 V**), allowing you to lock one breadboard rail at a safe logic voltage while stepping the other rail across the full 5 V to 20 V PD range.

---

## Key Features

- **USB-C PD Multi-Voltage Output:** Supplies **3.3 V, 5 V, 9 V, 12 V, 15 V, and 20 V** from a **3 A max total input** shared across both rails (not 3 A per rail).
- **Independent Dual Rails:** Two independent power rails matching standard left/right breadboard power buses.
- **Per-Rail Clamp Mode (`CLAMP` / `VAR`):** Hold either rail at a regulated **3.3 V** or **5 V** via the onboard MP1584EN buck converter while the other rail tracks the selected USB-C PD voltage.
- **Double-Click PD Voltage Stepping:** Tactile `SELECT` push button (`KEY1`) requires a **double-click** to cycle through PD voltages (`5 V → 9 V → 12 V → 15 V → 20 V`), helping prevent accidental voltage changes from unintended single taps, with dedicated indicator LEDs.
- **Dual Output Interfaces:** Underside 2×4 pin headers (`J1`, `J2`) plug directly into breadboard power rails, paired with 5.0 mm screw terminals (`P1`, `P2`) on each side for wired or higher-current loads.
- **In-Circuit UPDI Programming:** Exposed test pads (`VDD`, `UPDI`, `TX`, `RX`, `GND`) with an onboard 1 kΩ SerialUPDI resistor for easy programming after assembly.
- **Over-Current Protection:** Resettable 24 V / 4 A PTC fuse (`F1`) on the variable PD power path.

---

## Specifications

| Parameter | Specification |
| :--- | :--- |
| **Input Interface** | USB Type-C (USB PD Sink) |
| **Cable Requirement** | Proper **USB-C E-rated / E-marked PD cable** required (rated ≥ 20 V / 3 A) |
| **Output Voltages** | **3.3 V** (clamp), **5 V**, **9 V**, **12 V**, **15 V**, **20 V** |
| **Max Current** | **3 A total input** (shared across both rails, not 3 A per rail) |
| **PD Sink Controller** | WCH **CH224K** (`U1`) |
| **Microcontroller** | Microchip **ATtiny214-SSNR** (`U3`), programmed via **UPDI** |
| **Clamp Buck Converter** | MPS **MP1584EN** (`U4`), jumper-selectable **3.3 V** or **5 V** |
| **Logic Supply LDO** | TI **TPS7B6933QDCYRQ1** (`U2`, 3.3 V high-voltage LDO) |
| **Protection** | 24 V / 4 A resettable PTC fuse (`F1`), bootstrap OVP IC (`U5`, P14C1S) |
| **Output Rails** | 2 independent rails (2×4 2.54 mm breadboard headers + 2-pin 5.0 mm screw terminals) |
| **PCB Dimensions** | ~62.1 mm × 59.8 mm, 2-layer FR4 (1.6 mm) |
| **Copper Weight** | **2 oz (70 µm) mandatory** |

---

## Hardware Architecture

### 1. USB-C PD Sink & Voltage Control (`CH224K` + `ATtiny214`)
- **CH224K (`U1`)** handles USB Power Delivery negotiation over the CC1/CC2 lines and supports digital voltage selection via its `CFG1`, `CFG2`, and `CFG3` pins.
- **ATtiny214 (`U3`)** monitors the tactile `SELECT` button (`KEY1`) for a **double-click** (added as a safety guard against accidental single clicks) and drives the CH224K configuration pins to request **5 V, 9 V, 12 V, 15 V, or 20 V** in sequence, illuminating the matching blue 0603 LED (`5V`, `9V`, `12V`, `15V`, `20V`).
- **TPS7B6933 (`U2`)** regulates `VBUS` directly down to a clean **3.3 V** rail (`VDD`) to power the ATtiny214, CH224K, and status LEDs across the full 5 V to 20 V input range.

### 2. Clamp Mode Buck Converter (`MP1584EN`)
- **MP1584EN (`U4`)** steps down the incoming PD `VBUS` to a fixed **3.3 V** or **5 V** clamp rail (`SW_F`).
- The **2×2 `CLAMP` jumper (`J5`)** selects the feedback resistor ratio:
  - **`3.3V` position:** Leaves `R19` (60.4 kΩ) disconnected, setting the feedback divider (`R11` = 127 kΩ, `R13` = 40.2 kΩ) to **~3.3 V**.
  - **`5V` position:** Places `R19` (60.4 kΩ) in parallel with `R13`, raising the regulated output to **~5.0 V**.
- **Low-Headroom Bootstrap Assist (`U5`, `P14C1S`):** When regulating 3.3 V from a 5 V PD input (high duty cycle / low headroom), the `P14C1S` over-voltage protection IC feeds `VBUS` to the buck bootstrap diode (`D2`) for stable charging and disconnects above ~6 V so the MP1584EN `BST` pin is never over-volted.
- **Power-Good Gating (`Q1`, `2SC1623`):** Inverts the CH224K active-low `PG` output to drive the MP1584EN `EN` pin, keeping the buck converter cleanly gated to valid PD power.

### 3. Dual-Rail Mode Switching (`SW1`, `SW2`)
Each of the two output rails has a dedicated SPDT slide switch (`SS-12D10L5`) labeled **`CLAMP`** and **`VAR`**:

| Switch Position | Rail Power Source | Available Voltages |
| :---: | :--- | :--- |
| **`CLAMP`** | MP1584EN buck converter (`SW_F`) | **3.3 V** or **5 V** (set via `CLAMP` jumper `J5`) |
| **`VAR`** | Fused USB-C PD `VBUS` (`VBUS_FU`) | **5 V, 9 V, 12 V, 15 V, or 20 V** (cycled via `SELECT` double-click) |

This lets you run, for example, **3.3 V or 5 V** on one breadboard rail for a microcontroller while simultaneously driving **9 V, 12 V, 15 V, or 20 V** on the opposite rail for motors, op-amps, or power stages, or set both rails to `CLAMP` or both to `VAR`.

---

## Controls & Usage

1. **Power Source & Cable:** Connect a USB-C PD power brick capable of supplying your target voltages (up to 20 V / 3 A) using a **proper USB Type-C E-rated (E-marked) cable**.
2. **Set the Clamp Voltage:** Before powering sensitive circuits, place the jumper on `J5` (`CLAMP`) onto either the **`3.3V`** or **`5V`** row.
3. **Configure Each Rail:** Slide each rail's switch (`SW1` / `SW2`) to:
   - **`CLAMP`** to lock that rail to the selected 3.3 V / 5 V clamp voltage, or
   - **`VAR`** to power that rail from the variable PD voltage.
4. **Select PD Voltage:** **Double-click** the **`SELECT`** tactile button (`KEY1`) to step the variable PD rail through **5 V → 9 V → 12 V → 15 V → 20 V**. Double-click input is required for safety so accidental single clicks will not jump the rail voltage. The corresponding LED indicates the active PD profile.
5. **Mount or Wire Loads:** Plug the bottom headers (`J1`, `J2`) directly onto a standard breadboard's dual power rails, or connect off-board loads to the 5.0 mm screw terminals (`P1`, `P2`). Pay close attention to the `+` / `-` silkscreen polarity markings.

> [!NOTE]
> Because `CLAMP` mode uses a step-down (buck) regulator fed from `VBUS`, selecting **5 V** clamp requires a higher input voltage (e.g., 9 V to 20 V) for full regulation headroom; at 5 V PD input, expect slight dropout if using the 5 V clamp setting.

---

## Firmware & UPDI Programming

The onboard **ATtiny214** (`U3`) is programmed in-circuit over **UPDI** using the 5 exposed 1.5 mm test pads along the top-right edge of the board:

| Test Pad | Net / Function |
| :---: | :--- |
| `VDD` | 3.3 V logic supply |
| `UPDI` | Direct UPDI programming pin (`PA0/RESET/UPDI`) |
| `TX` | Connected to `UPDI` via onboard 1 kΩ resistor (`R10`) for SerialUPDI |
| `RX` | Direct connection to `UPDI` for SerialUPDI |
| `GND` | Ground reference |

- **Dedicated UPDI Programmer:** Connect `VDD`, `UPDI`, and `GND`.
- **USB-to-TTL SerialUPDI Adapter (3.3 V logic):** Connect `TX`, `RX`, `VDD`, and `GND` directly, as the required 1 kΩ series resistor (`R10`) is already integrated on the PCB.

> Firmware source files will be published in [`software/`](software/) once bench testing and validation are complete.

---

## PCB Fabrication

> [!IMPORTANT]
> **2 oz Copper Required**
>
> This PCB **must be fabricated with 2 oz (70 µm) outer copper weight** to safely handle the **3 A total input** shared across both rails and manage thermal dissipation across the power planes and buck stage. Make sure to explicitly select **2 oz copper** at your PCB manufacturer (do not rely on the default 1 oz stackup value in the generated `.gbrjob` file).

Production Gerbers and drill files are located in [`hardware/`](hardware/).

| Fabrication Parameter | Value |
| :--- | :--- |
| **Layers** | 2 |
| **Board Size** | 62.13 mm × 59.82 mm |
| **Board Thickness** | 1.6 mm (FR4) |
| **Copper Weight** | **2 oz (70 µm)** |
| **Min Trace / Space** | 0.2 mm / 0.2 mm |
| **CAD Tool** | KiCad 10 |

<details>
<summary>View Individual Copper Layers (Top & Bottom)</summary>

<p align="center">
  <img src="docs/2.png" alt="Front Copper Layer (F.Cu)" width="48%" />
  <img src="docs/3.png" alt="Back Copper Layer (B.Cu)" width="48%" />
</p>
<p align="center">
  <em>Left: Front Copper (F.Cu) &nbsp;|&nbsp; Right: Back Copper (B.Cu)</em>
</p>

</details>

---

## Bill of Materials (BOM)

The full spreadsheet BOM is available at [`hardware/Breadboard PSU.xlsx`](hardware/Breadboard%20PSU.xlsx).

### Primary Semiconductors & Electromechanical Parts

| Ref | Qty | Part / Value | Description |
| :--- | :---: | :--- | :--- |
| `U1` | 1 | `CH224K` | USB-C PD sink controller (ESSOP-10) |
| `U2` | 1 | `TPS7B6933QDCYRQ1` | 3.3 V high-voltage LDO regulator (SOT-223) |
| `U3` | 1 | `ATTINY214-SSNR` | 8-bit AVR MCU with UPDI (SOIC-14) |
| `U4` | 1 | `MP1584EN-LF-Z-JSM` | 3 A step-down buck converter (ESOP-8) |
| `U5` | 1 | `P14C1S` | Over-voltage protection IC for buck bootstrap (SOT-23-6) |
| `USB1` | 1 | `USB-TYPE-C-018` | USB Type-C receptacle |
| `F1` | 1 | `24V 4A` (`2920L400/24GR`) | Resettable PTC fuse (2920) |
| `L1` | 1 | `4.7uH` (`VLS6045EX-4R7M`) | Shielded SMD power inductor (6×6 mm) |
| `D1` | 1 | `SL54F` | Schottky rectifier diode (SMAF) |
| `D2` | 1 | `1N4148WS T4` | Fast switching diode (SOD-323) |
| `Q1` | 1 | `2SC1623 300-400` | NPN transistor for `PG`→`EN` inversion (SOT-23) |
| `SW1, SW2` | 2 | `SS-12D10L5` | SPDT slide switches (`CLAMP` / `VAR`) |
| `KEY1` | 1 | `TSA063G60-250` | Tactile push button (`SELECT`) |
| `P1, P2` | 2 | `WJ128V-5.0-2P` | 2-pin 5.0 mm screw terminal blocks |
| `J1, J2` | 2 | `2×4 Pin Header` | 2.54 mm vertical headers (breadboard mount) |
| `J5` | 1 | `2×2 Pin Header` | 2.54 mm vertical header (`CLAMP` 3.3 V / 5 V jumper) |

<details>
<summary>Complete Bill of Materials (All Components)</summary>

| Reference | Qty | Value / Part | Notes / Package |
| :--- | :---: | :--- | :--- |
| `5V1, 9V1, 12V1, 15V1, 20V1` | 5 | `MHT192DBCT` | Blue 0603 LEDs |
| `C1, C3` | 2 | `1uF 10V` | 0603 ceramic capacitor |
| `C2` | 1 | `4.7nF` | 0603 ceramic capacitor |
| `C4` | 1 | `4.7uF 50V` | 0805 ceramic capacitor |
| `C5` | 1 | `4.7uF 10V` | 0603 ceramic capacitor |
| `C6` | 1 | `10uF 50V` | 1206 ceramic capacitor |
| `C7` | 1 | `22uF 16V` | 1206 ceramic capacitor |
| `C8` | 1 | `220pF 50V` | 0603 ceramic capacitor |
| `C9, C11, C12` | 3 | `100nF 25V` | 0603 ceramic capacitor |
| `C10` | 1 | `100nF 75V` | 0603 ceramic capacitor |
| `D1` | 1 | `SL54F` | Schottky diode (SMAF) |
| `D2` | 1 | `1N4148WS T4` | Switching diode (SOD-323) |
| `F1` | 1 | `24V 4A` | PTC resettable fuse (2920) |
| `GND1, RX1, TX1, UPDI1, VDD1` | 5 | `TestPoint` | 1.5 mm PCB test pads |
| `J1, J2` | 2 | `2×4 Pin Header` | 2.54 mm vertical male header |
| `J5` | 1 | `2×2 Pin Header` | 2.54 mm vertical male header (+ jumper shunt) |
| `KEY1` | 1 | `TSA063G60-250` | SMD tactile switch |
| `L1` | 1 | `4.7uH` | 6×6 mm SMD power inductor |
| `P1, P2` | 2 | `WJ128V-5.0-2P` | 2-pin 5.0 mm screw terminal |
| `Q1` | 1 | `2SC1623 300-400` | NPN transistor (SOT-23) |
| `R2, R5, R12, R16, R17` | 5 | `10k` | 0603 resistor |
| `R3, R4, R6, R7, R9` | 5 | `180` | 0603 resistor (LED current limiting) |
| `R8` | 1 | `1MΩ` | 0603 resistor (USB shield RC) |
| `R10, R20` | 2 | `1k` | 0603 resistor |
| `R11` | 1 | `127k` | 0603 resistor, 1% (buck FB) |
| `R13` | 1 | `40.2k` | 0603 resistor, 1% (buck FB) |
| `R14` | 1 | `68k` | 0603 resistor, 1% (buck COMP) |
| `R15` | 1 | `180k` | 0603 resistor (buck RT) |
| `R18` | 1 | `100k` | 0603 resistor |
| `R19` | 1 | `60.4k` | 0603 resistor, 1% (5 V clamp FB) |
| `SW1, SW2` | 2 | `SS-12D10L5` | SPDT slide switch |
| `U1` | 1 | `CH224K` | USB-C PD sink (ESSOP-10) |
| `U2` | 1 | `TPS7B6933QDCYRQ1` | 3.3 V LDO (SOT-223) |
| `U3` | 1 | `ATTINY214-SSNR` | ATtiny214 MCU (SOIC-14) |
| `U4` | 1 | `MP1584EN-LF-Z-JSM` | Buck converter (ESOP-8) |
| `U5` | 1 | `P14C1S` | Bootstrap OVP IC (SOT-23-6) |
| `USB1` | 1 | `USB-TYPE-C-018` | USB Type-C connector |

</details>

---

## Repository Structure

```text
Breadboard-PSU/
├── datasheets/   # Component datasheets (ATtiny214, CH224K, MP1584EN, TPS7B69, etc.)
├── docs/         # Schematic, PCB layout views, and 3D board render
├── hardware/     # Manufacturing Gerbers, drill files, job file, and BOM (.xlsx)
├── software/     # ATtiny214 UPDI firmware (in development)
├── LICENSE       # MIT License
└── README.md
```

---

## Development Status

- [x] Schematic capture & power stage design
- [x] 2-layer PCB layout (2 oz copper target) & Gerber generation
- [x] Bill of Materials (BOM)
- [ ] First-article PCB fabrication & assembly
- [ ] ATtiny214 UPDI firmware implementation & testing
- [ ] Load, ripple, and thermal verification up to 20 V / 3 A
- [ ] Release v1.0 for daily use

---

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for full details.
