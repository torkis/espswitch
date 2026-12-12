# ESP32 switch for Home Assistant

An 8-channel relay board with an ESP32-S3 for low-power loads such as GU10 LED lamps, running ESPHome. Boards can be daisy-chained: one ESP32 drives several 8-channel modules.

📖 Project page: **https://torkis.me/projects/espswitch/** ([magyarul](https://torkis.me/hu/projects/espswitch/))

![PCB layout](docs/images/pcb-layout.png)

## Overview

The board uses an ESP32-S3-WROOM N4 module. The relays are driven by a ULN2803ADW, fed by a 74HC595 serial-in/parallel-out shift register connected to the ESP. The 74HC595's QH' output goes to the next module, so with the two ribbon cable connectors any number of modules can be chained. The chained modules do not need the power supply module or the ESP32.

Power comes from an MP1584 module set to 3.3 V, with VIN from a switch-mode supply (24 V recommended, 12 V or possibly 5 V with matching relays). The relays are space-saving Omron 8 A slim types. There is a wide clearance gap between the mains side and the control side.

Four similar switches currently run in the house on RS485 Modbus, controlled by an ESP32-based gateway. This board was designed to replace them. It is installed in two places in the house, 2-3 modules in one enclosure each.

## Repository layout

| Path | Content |
|---|---|
| `docs/espswitch-schematic.pdf` | Schematic + PCB print |
| `docs/bom.csv` | Bill of materials with notes |
| `docs/images/` | Schematic and PCB layout previews |
| `production/espswitch-gerber.zip` | Gerber and drill files (JLCPCB) |
| `esphome/` | ESPHome configuration |

Ready-to-order files are attached to every [release](https://github.com/torkis/espswitch/releases/latest).

## Power supply

- Input: P1 VIN, **24 V recommended**; 12 V also works with 12 V relays (G5NB-1A-E-DC12). The MP1584 may make 3.3 V even from 5 V (with G5NB-1A-E-DC5 relays), but that is untested. Protection: D1 unipolar SMAJ24A TVS across the input: it clamps overvoltage above 24 V and also protects against reverse polarity, C1 220 µF bulk capacitor.
- U1 MP1584 module set to 3.3 V (VCC), C2 10 µF + C3 100 nF in front of the module. **Check the output voltage before fitting the module!**
- On an adjustable module, replace the trimmer with 47 k ∥ 56 k (≈ 25.5 k; with the module's 8.2 k bottom resistor this gives ≈ 3.29 V).
- The MP1584 module is soldered about 1 mm above the PCB; only the bottom GND pour is under it.
- The relay coils run directly from VIN, so the relay coil voltage must match VIN (G5NB-1A-E-DC24 for 24 V). The ULN2803's COM pin (10) is tied to VIN, so its built-in diodes act as freewheeling diodes. C5 100 nF next to the ULN2803.

> [!CAUTION]
> **5 V supply (untested):** the MP1584 needs at least 4.5 V at its input, so from 5 V there is little headroom for 3.3 V. The ULN2803 drops about 1 V, so a 5 V relay coil gets only about 4 V. That is probably still enough to pull in (75% of 5 V = 3.75 V), but with little margin.

## Control

- ESP32-S3 → SN74HC595 (U5) → ULN2803ADW (U4) → relays.
- OE is pulled up to VCC by R4 10 k, so all relays are off at power-up until the firmware sets them.
- The 74HC595's QH' output (CHN) continues on connector J5 (OUTPUT) to the SER input of the next module.

| Function | GPIO |
|---|---|
| SER | IO9 |
| OE | IO10 |
| RCLK | IO11 |
| SCLK | IO12 |
| LED (LD1) | IO3 |
| BOOT (J2) | IO0 |
| RST (J1) | EN |
| UART RXD / TXD (J3) | RXD0 / TXD0 |

J3 UART: 1 GND, 2 RXD, 3 TXD, 4 VCC.

## Chaining (J4 INPUT / J5 OUTPUT, 10-wire ribbon cable)

| Pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| J4 INPUT | VIN | GND | VCC | GND | SER | GND | SCLK | GND | RCLK | OE |
| J5 OUTPUT | VIN | GND | VCC | GND | CHN | GND | SCLK | GND | RCLK | OE |

- On chained (slave) modules the U1 power module and the ESP32 are not fitted; VIN and 3.3 V arrive on the ribbon cable.
- Shift out 8 bits per module. The first byte shifted out ends up on the last module of the chain.

## Outputs, mains side

- P3 (SW1-4): 1-4 OUT1-OUT4, 5 COM. P2 (SW5-8): 1-4 OUT5-OUT8, 5 COM.
- The relay COMs are connected in groups of four, each group with a 3 mm plated COM pad. An insulated wire jumper (component side) between these pads joins the two groups if all 8 channels share the same supply.
- Only one phase is allowed within a module. Different phases occur at most between two modules mounted far apart.
- The high-current traces are tinned on the bottom side (mask opened); the minimum clearance between mains nets is 2.37 mm.

## Firmware

ESPHome (esp-idf): [`esphome/espswitch.yaml`](esphome/espswitch.yaml). Copy `esphome/secrets.example.yaml` to `secrets.yaml` and fill it in. The first upload goes over serial (J3 + BOOT), after that OTA.

The example drives two chained modules (16 channels): `M1 OUT1-8` is the module with the ESP, `M2 OUT1-8` the next one on the ribbon cable. Each channel is a `light` entity in Home Assistant. For a different number of modules change `sr_count` and the `output`/`light` lists. On the board the relays are in reverse order on the shift register (QA = OUT8 … QH = OUT1); the config already accounts for this.

To build several devices from one config, use it as a package and set only the name per device:

```yaml
substitutions:
  device: espswitch1
  name: espSwitch 1

packages:
  common: !include espswitch.yaml
```

### Flashing

The first upload goes over a serial cable, after that ESPHome updates over Wi-Fi (OTA). I use a CP2102 USB-UART module (3.3 V logic):

- Power the board from its own supply and leave the adapter's 3.3 V / 5 V pin unconnected: the CP2102's 3.3 V output gives only about 100 mA, too little for the ESP32-S3, and it would work against the board's own 3.3 V.
- Connect only three wires to J3 UART: adapter TX → RXD, adapter RX → TXD, GND → GND (J3: 1 GND, 2 RXD, 3 TXD, 4 VCC).
- Download mode: short the J2 BOOT pins, then short J1 RST briefly (or switch the power on with BOOT shorted).
- Upload with `esphome run espswitch.yaml --device /dev/ttyUSB0`, then remove the BOOT short and reset the board (J1 RST).

## Bill of materials

[`docs/bom.csv`](docs/bom.csv): designator, quantity, value, package and a note on the role of every part (GitHub shows it as a table). The `chained` column marks the parts of a chained module, which is driven over the ribbon cable by the previous module and has no ESP32 or power supply of its own: U4, U5, C5, C6, J4, K1-K8, P2, P3 (15 parts).

## Assembly, manufacturing

- ESP32-S3-WROOM-1U module with an external antenna. The footprint also leaves room for the PCB-antenna module, with a cutout under the antenna.
- There is a 1 mm hole under the module's EPAD: it can be soldered to GND from the bottom with an iron, feeding solder. The hole connects directly to the GND pour (no thermal relief), so it needs a larger tip and more time.
- Manufactured at JLCPCB; Gerber and drill files are in [`production/espswitch-gerber.zip`](production/espswitch-gerber.zip).

## License

- Hardware (`docs/`, `production/`): [CERN-OHL-P-2.0](LICENSES/CERN-OHL-P-2.0.txt)
- Firmware (`esphome/`): [MIT](LICENSES/MIT.txt)
