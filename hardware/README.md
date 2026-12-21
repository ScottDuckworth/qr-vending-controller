# Hardware — KiCad PCB Project

KiCad 9/10 project for the **QR-Activated Battery Vending Controller** carrier board (2-layer PCB).

## Project Files
- `qr-vending-controller.kicad_pro` — KiCad project settings (includes `Default` 0.25 mm signal netclass and `Power_12V` 0.8 mm netclass for `VBAT*` / `SOLENOID*` nets)
- `qr-vending-controller.kicad_sch` — Schematic (open in KiCad Schematic Editor)
- `qr-vending-controller.kicad_pcb` — 2-layer PCB layout (open in KiCad PCB Editor)

## Target Pinout (Seeed Studio XIAO ESP32-C6)

| XIAO Pin | ESP32-C6 GPIO | Function | Notes |
| :--- | :--- | :--- | :--- |
| `D0` / `A0` | `GPIO0` | Battery ADC (`ADC1_CH0`) | `R1` 470 kΩ (1%) to `VBAT+`, `R2` 100 kΩ (1%) + `C1` 100–470 nF ceramic to `GND` |
| `D5` | `GPIO23` | Shared sensor power-gate | `R3` 1 kΩ to `Q1` (2N2222) base; low-side switches Hall + IR `GND` |
| `D7` | `GPIO17` | Solenoid MOSFET PWM/TRIG | 1.5 kHz PWM to D4184 / MOSFET gate driver |
| `D8` | `GPIO19` | IR break-beam `OUT` | Active LOW, internal pull-up |
| `D9` | `GPIO20` | Hall sensor `OUT` | A3144 open-collector, active LOW, internal pull-up |
| `3V3` | — | Regulated 3.3 V input | Fed from low-Iq 3.3 V PFM buck (consider a jumper/header to disconnect `3V3` when flashing via USB-C) |

## Layout Notes
- **Antenna keepout:** Place the XIAO ESP32-C6 near a board edge with no copper/ground pour underneath its ceramic antenna end.
- **High-current path (`Power_12V`):** Keep `VBAT+`, `F1` (3–5 A fuse), solenoid connector, `D1` flyback diode (`1N5819` / `1N4007`), `C2` (`100 µF / 16 V`), and MOSFET traces short and wide (≥ 0.8 mm).
- **ADC accuracy:** Place `C1` and `R2` close to XIAO `D0` and tie `R2` / `C1` directly to a clean `GND` return near the XIAO `GND` pin.
- **USB flashing convenience:** Adding a 2-pin jumper (or Schottky/ideal-diode isolation) on the external `3V3` buck output makes it easy to flash over USB-C without the external buck fighting the XIAO's on-board LDO.
