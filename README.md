# Mini In-Wall Smart Socket Controller (40 x 40 mm)

A 40 x 40 mm, 2-layer FR4 smart relay and in-wall socket controller built around an **ESP32-C3FH4** Wi-Fi/BLE SoC and a non-isolated **LNK306DN** buck converter. Designed in **KiCad** to fit behind wall switches or sockets inside standard wall or junction boxes.

> **HIGH VOLTAGE SAFETY WARNING**
> This board connects directly to AC mains (110-240 VAC) and uses a non-isolated buck topology (LNK306DN), meaning the low-voltage GND reference sits at mains potential. Do not handle, probe, or flash the board while connected to AC mains, and always house the assembled PCB inside an insulated enclosure.

---

## Specifications

| Parameter | Value |
| :--- | :--- |
| Board Dimensions | 40.0 x 40.0 mm (2-layer FR4, 1.6 mm) |
| Microcontroller | ESP32-C3FH4 (RISC-V, 4 MB flash, 40 MHz crystal) |
| Antenna | Johanson 2450AT18A100E chip antenna + L2/C4/C5 matching network |
| Power Supply | LNK306DN non-isolated buck (5V rail) + AP2112K-3.3 LDO (3.3V rail) |
| Input Protection | 5A fuse, 10D471K MOV, 0.1 uF X2 capacitor, 8.2 ohm resistor |
| Relay Driver | 5V relay (65MB) driven via 2N7002 MOSFET + 1N4148W flyback diode |
| Programming Header | 6-pin UART/pogo-pad header (3V3, U0TXD, U0RXD, GPIO9, EN, GND) |

---

## Layout Renders

### Top View (F.Cu)
![Top 3D View](docs/images/top-view.png)

### Bottom View (B.Cu)
![Bottom 3D View](docs/images/bottom-view.png)

---

## Layout Notes

* **Partitioning:** AC terminals (J1, J5), protection (RV1, C10), rectification, and 400V bulk capacitors sit in the lower section, with the 3.3V LDO, ESP32-C3FH4, and control circuitry in the upper section.
* **Ground Pour:** The B.Cu GND zone is kept local to the upper low-voltage section rather than flooding the mains side or antenna area.
* **Bottom Components:** The ANR8040 inductors are placed on B.Cu to save top-side space.

---

## 6-Pin Header Pinout (J2)

| Pin | Net | Function |
| :---: | :--- | :--- |
| 1 | +3V3 | 3.3V supply (for offline UART flashing only) |
| 2 | U0TXD | UART TX (GPIO21 via 499 ohm resistor, 10k pull-up) |
| 3 | U0RXD | UART RX (GPIO20) |
| 4 | GPIO9 | Boot strap pin (pull LOW during reset for UART bootloader) |
| 5 | EN | Chip enable (CHIP_PU) |
| 6 | GND | Ground |

* Relay control pin: GPIO17 (RELAY)

---

## Repository Structure

```text
mini-smart-socket-controller/
├── kicad/                  # KiCad schematic, PCB, and project files
├── docs/
│   └── images/             # 3D renders and schematic images
├── .gitignore
└── README.md
