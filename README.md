# Home Automation Board (ESP32-C3, 4 Relays, 4 Switch Inputs)

A small PCB that lets an ESP32-C3 **switch 4 mains loads (lights, fans) with relays** and
**read 4 wall switches**, all powered directly from **230V AC**.
Today it only reads switches and drives relays. Later it will talk over **Wi-Fi or BLE** to an app or network.

> **Safety:** this board has 230V AC on it. Never touch it while it is plugged in.
> Never connect a USB-UART adapter while the board is on mains. Flash it with mains disconnected.

*Last updated: 6 Dec 2026 (Gerber export 12:32, BOM, board pictures and known issues).*

---

## What is on the board

| Block | Parts | What it does |
|---|---|---|
| AC to 5V | HLK-5M05, varistor RV1, X-cap C11 | Turns 230V AC into 5V DC and protects against spikes |
| 5V to 3.3V | LD1117S33 (U1) | Makes clean 3.3V for the MCU |
| Brain | ESP32-C3-WROOM-02 (U6) | Reads switches, drives relays, will do Wi-Fi/BLE |
| 4 relay drivers | MMBT2222A transistors, HF46F relays (K1-K4), flyback diodes D6-D9 | Small GPIO signal switches a big load |
| 4 switch inputs | LTV-817S optocouplers (U2-U5), 100K resistors | Safely reads 230V wall switches |
| Status LED | Red LED + 330 ohm (D5, R25), 0 ohm link R26 | Blinks for status, on GPIO18 |
| Programming | 6-pin header J1, RESET button (SW1), BOOT button (SW2) | Flash firmware over UART |
| Terminals | J2 (8 pin) mains in + loads, J3 (4 pin) switches | Wiring to the outside world, see section 5 |

---

## 1. The big picture

```mermaid
flowchart LR
    AC["230V AC<br/>Phase + Neutral"] --> PROT["Varistor + X-cap"]
    PROT --> HLK["HLK-5M05<br/>AC to 5V"]
    HLK -->|5V| LDO["LD1117<br/>3.3V LDO"]
    HLK -->|5V| RELAYS["4 Relay coils"]
    LDO -->|3.3V| MCU["ESP32-C3<br/>+ LED"]
    SW["4 Wall switches<br/>230V"] --> OPTO["4 Optocouplers"]
    OPTO -->|"active LOW"| MCU
    MCU -->|"3.3V GPIO"| DRV["4 Transistor drivers"]
    DRV --> RELAYS
    RELAYS --> LOAD["4 Loads<br/>lights / fans"]
    MCU -.->|"future: Wi-Fi / BLE"| CLOUD(["App / Network"])
```

---

## 2. Power flow (animated)

230V AC comes in at one corner of the board. The HLK module converts it to 5V.
The LDO then makes 3.3V for the MCU and LED. The 5V rail also feeds the relay coils.

![Power flow](images/power-flow.svg)

| Rail | Source | Feeds |
|---|---|---|
| 230V AC | Wall | HLK-5M05 input, relay contacts, switch inputs |
| 5V | HLK-5M05 | LD1117 input, relay coils |
| 3.3V | LD1117 | ESP32-C3, LED, pull-up resistors, optocoupler outputs |

---

## 3. How a relay is switched (animated)

The MCU pin can only give 3.3V and a few mA. A relay coil needs 5V and about 70mA.
So the GPIO turns on a transistor, and the transistor connects the coil to ground.

1. GPIO goes **HIGH** (3.3V).
2. Current flows through the **1K** resistor into the transistor base.
3. The transistor turns ON and the **5V relay coil** gets power.
4. The coil becomes a magnet and **closes the contact**.
5. Phase reaches the load and the lamp lights up.

A **4.7K resistor** from base to ground keeps the transistor OFF while the MCU is booting,
so relays do not click randomly at power-up.

A **1N4148WS diode (D6-D9)** sits across each relay coil (cathode to +5V, anode to the transistor). When the transistor turns OFF the coil
throws a voltage spike, and this diode absorbs it so the transistor is not damaged.

![Relay driver](images/relay-driver.svg)

---

## 4. How a wall switch is read (animated)

A wall switch carries 230V. We must never connect that to the MCU.
The optocoupler passes the information with **light**, so mains and the MCU stay electrically separate.

1. Switch ON: 230V AC flows through two **100K** resistors (they drop the voltage and limit current).
2. A small current lights the LED inside the **LTV-817S** (a 1N4148 diode protects it on the AC half-cycle that goes the wrong way).
3. The light turns on the transistor inside the optocoupler.
4. That transistor pulls the GPIO to ground, so the MCU sees **LOW (0V)**.
5. Switch OFF: nothing pulls the pin down, the **4.7K pull-up** holds it at 3.3V = **HIGH**.

So the signal is **active LOW: LOW = switch ON, HIGH = switch OFF**.
A 1uF capacitor on each input smooths the 50Hz AC ripple so the MCU sees a steady level.

![Switch input](images/switch-input.svg)

---

## 5. Pin map (ESP32-C3-WROOM-02)

| Signal | GPIO | Notes |
|---|---|---|
| RL1_OUT | GPIO0 | Relay 1 driver |
| RL2_OUT | GPIO1 | Relay 2 driver |
| LED | GPIO18 | Active LOW status LED (through 0 ohm link R26) |
| (free) | GPIO2 | Not used. Has a 10K pull-up (R23) because it is a strapping pin |
| (free) | GPIO8 | Not used. Has a 10K pull-up (R24) because it is a strapping pin |
| RL3_OUT | GPIO3 | Relay 3 driver |
| SW1_OUT | GPIO4 | Switch 1 input (active LOW) |
| SW3_OUT | GPIO5 | Switch 3 input (active LOW) |
| SW2_OUT | GPIO6 | Switch 2 input (active LOW) |
| SW4_OUT | GPIO7 | Switch 4 input (active LOW) |
| BOOT | GPIO9 | BOOT button SW2, 10K pull-up (R12) + 100nF (C6) |
| RL4_OUT | GPIO10 | Relay 4 driver |
| Rx / Tx | GPIO20 / GPIO21 | UART0 for flashing and logs |
| RESET | EN | RESET button SW1, 10K pull-up (R11) + 100nF (C5) |
| (not used) | GPIO19 | Left unconnected |

> The pin map was read from the PCB net names (6 Dec 2026). If you change the schematic, update this table.

**Terminals**

| Terminal | Pin | Signal |
|---|---|---|
| J2 (8 pin) | 1 | Phase in |
| | 2 | Neutral in |
| | 3 | Earth |
| | 4 | Not used |
| | 5, 6, 7, 8 | Load 1, Load 2, Load 3, Load 4 (switched phase) |
| J3 (4 pin) | 1, 2, 3, 4 | Switch input 1, 2, 3, 4 (wall switch goes between Phase and this pin) |
| J1 (6 pin) | 1 | Not used |
| | 2 | Rx (adapter TX goes here) |
| | 3 | Tx (adapter RX goes here) |
| | 4 | +5V |
| | 5 | Not used |
| | 6 | GND |

---

## 6. Flashing the firmware (UART)

Use a USB-UART adapter (CP2102 or CH340) on header **J1**. The adapter must use **3.3V logic**. **Mains must be disconnected.**

| Adapter | J1 pin |
|---|---|
| TX | 2 (Rx) |
| RX | 3 (Tx) |
| 5V | 4 (+5V) |
| GND | 6 (GND) |

The board is powered from the adapter's 5V pin while flashing (the LD1117 makes 3.3V from it).
**Do not plug in 230V while the adapter is connected.** Both would feed the 5V rail.

1. Connect the adapter as in the table above.
2. Hold **BOOT (SW2)**, press and release **RESET (SW1)**, then release **BOOT**.
3. Upload from Arduino IDE (board: *ESP32C3 Dev Module*) or with esptool.
4. Press **RESET** to run the new firmware.

Note: USB pins (GPIO18/GPIO19) are not used for flashing. GPIO18 is used for the LED.

---

## 7. 3D view and layout

Board size is about **86.5 mm x 58 mm**. These pictures are rendered from the Gerber files (the same files the PCB factory gets), so what you see is the real board: green solder mask, gold pads, white silkscreen and drill holes.

| Top view | Bottom view |
|---|---|
| ![PCB top view](images/pcb-top.png) | ![PCB bottom view](images/pcb-bottom.png) |

Top side: ESP32 module, HLK power module, relays, terminals, optocouplers. Bottom side: relay driver transistors, resistors and diodes (SMD parts).

PCB source is in `Home-Automation.kicad_pcb`. Gerber files for manufacturing are in `Gerber/`. The same files are also zipped as `Gerber[6-12-26].zip`.

The bottom side has **tinned (exposed copper) strips** along the heavy mains tracks (Phase, Neutral and the four Loads). Phase runs mainly on the top layer and Neutral on the bottom layer (1.6 mm FR4 between them). The factory covers these strips with solder, which raises the current rating of the 1.0 mm to 2.0 mm tracks. They show as gold lines in the bottom picture.

---

## 8. Bill of materials (BOM)

Both BOM files are **updated** (6 Dec 2026) and match the latest schematic and PCB (70 parts). The relay link now points to the **5V HF46F-G/5-HS1T** relay (the earlier link was a 24V relay), and the flyback diodes, the 0 ohm link R26, the 470pF Earth capacitors and the varistor RV1 are included. They are in the `BOM/` folder:

| File | What |
|---|---|
| `BOM/Home-Automation.csv` | BOM exported from KiCad (references, values, footprints) |
| `BOM/Home-Automation - Cost.csv` | Same BOM with shop links and prices |

Rough cost from the shop links (INR): about **Rs 1291 for one board** and about **Rs 6455 for five boards**.
The big items are the HLK-5M05 power module, the ESP32-C3 module, the 4 relays and the 4 optocouplers.
Prices change, so check the links before ordering.

---

## 9. Roadmap

> **Known issues:** the PCB still has some low clearance spots between Neutral and low-voltage tracks (the worst is 0.8 mm; 3 mm or more is needed). They are listed with X,Y positions in [KNOWN_ISSUES.txt](KNOWN_ISSUES.txt). Pictures with the spots circled: `images/problems-top.png`, `images/problems-bottom.png`.

- [x] Schematic and PCB layout
- [x] Gerber files (latest export 6 Dec 2026)
- [x] Tinned (solder mask opening) strips on the bottom mains tracks
- [ ] Firmware: relay control and switch reading
- [ ] Wi-Fi control (web page / MQTT)
- [ ] BLE control from a phone app
- [ ] Enclosure

---

## Files

| File / folder | What |
|---|---|
| `Home-Automation.kicad_sch` | Schematic |
| `Home-Automation.kicad_pcb` | PCB layout |
| `Home-Automation.pdf` | Schematic PDF |
| `Module/` | Relay footprint and 3D model library (HF46F) |
| `BOM/` | Bill of materials (plain and with costs) |
| `Gerber/` | Files to send to the PCB manufacturer |
| `Gerber[6-12-26].zip` | Same Gerber files in one zip, ready to upload |
| `images/` | Animated diagrams used in this README |

---

## 10. More diagrams (Mermaid)

### Signal journey: wall switch to lamp

```mermaid
sequenceDiagram
    participant S as Wall switch (230V)
    participant O as Optocoupler
    participant M as ESP32-C3
    participant T as Transistor
    participant R as Relay
    participant L as Lamp
    S->>O: Switch ON, small AC current
    O->>M: Pulls GPIO LOW (active LOW)
    M->>M: Firmware sees switch ON
    M->>T: GPIO HIGH (3.3V)
    T->>R: Connects 5V coil to GND
    R->>L: Contact closes, lamp ON
    Note over M: Later: also send state over Wi-Fi / BLE
```

### Firmware loop (planned)

```mermaid
flowchart TD
    A([Power ON]) --> B["Relays OFF, LED OFF"]
    B --> C["Read 4 switch inputs"]
    C --> D{"Any switch<br/>changed?"}
    D -- Yes --> E["Toggle that relay<br/>(GPIO HIGH or LOW)"]
    D -- No --> F["Check Wi-Fi / BLE command"]
    E --> G["Send new state to app"]
    F --> G
    G --> C
```

### Boot and flashing

```mermaid
stateDiagram-v2
    [*] --> Reset: power ON or RESET pressed
    Reset --> NormalBoot: GPIO9 = HIGH
    Reset --> DownloadMode: GPIO9 = LOW (BOOT held)
    NormalBoot --> Running: run firmware from flash
    DownloadMode --> Flashing: esptool or Arduino IDE over UART
    Flashing --> Reset: press RESET
    Running --> Reset: RESET pressed
```

### Which side is dangerous

```mermaid
flowchart LR
    subgraph MAINS["Mains side - 230V - DANGEROUS"]
        direction TB
        P["Phase / Neutral"]
        K["Relay contacts"]
        W["Wall switch inputs"]
        H["HLK-5M05 input"]
    end
    subgraph LV["Low voltage side - 5V / 3.3V"]
        direction TB
        V5["5V rail"]
        V33["3.3V rail"]
        E["ESP32-C3"]
    end
    H -->|"isolated 5V"| V5
    V5 --> V33 --> E
    W -. "light only (optocoupler)" .-> E
    E -. "relay coil via transistor" .-> K
```
