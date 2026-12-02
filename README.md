# Home Automation Board (ESP32-C3, 4 Relays, 4 Switch Inputs)

A small PCB that lets an ESP32-C3 **switch 4 mains loads (lights, fans) with relays** and
**read 4 wall switches**, all powered directly from **230V AC**.
Today it only reads switches and drives relays. Later it will talk over **Wi-Fi or BLE** to an app or network.

> **Safety:** this board has 230V AC on it. Never touch it while it is plugged in.
> Never connect a USB-UART adapter while the board is on mains. Flash it with mains disconnected.

---

## What is on the board

| Block | Parts | What it does |
|---|---|---|
| AC to 5V | HLK-5M05, varistor RV1, X-cap C11 | Turns 230V AC into 5V DC and protects against spikes |
| 5V to 3.3V | LD1117S33 (U1) | Makes clean 3.3V for the MCU |
| Brain | ESP32-C3-WROOM-02 (U6) | Reads switches, drives relays, will do Wi-Fi/BLE |
| 4 relay drivers | MMBT2222A transistors, HF46F relays (K1-K4) | Small GPIO signal switches a big load |
| 4 switch inputs | LTV-817S optocouplers (U2-U5), 100K resistors | Safely reads 230V wall switches |
| Status LED | Red LED + 330 ohm (D5, R25) | Blinks for status, on GPIO2 |
| Programming | 6-pin header J1, RESET and BOOT buttons | Flash firmware over UART |
| Terminals | J2 (8 pin) loads, J3 (4 pin) switches | Wiring to the outside world |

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
| LED | GPIO2 | Active LOW status LED, has pull-up |
| RL3_OUT | GPIO3 | Relay 3 driver |
| SW1_OUT | GPIO4 | Switch 1 input (active LOW) |
| SW3_OUT | GPIO5 | Switch 3 input (active LOW) |
| SW2_OUT | GPIO6 | Switch 2 input (active LOW) |
| SW4_OUT | GPIO7 | Switch 4 input (active LOW) |
| BOOT | GPIO9 | BOOT button, 10K pull-up |
| RL4_OUT | GPIO10 | Relay 4 driver |
| Rx / Tx | GPIO20 / GPIO21 | UART0 for flashing and logs |
| RESET | EN | 10K pull-up + RESET button |

> The pin map was read from the schematic. If you change the schematic, update this table.

---

## 6. Flashing the firmware (UART)

Use a 3.3V USB-UART adapter on header **J1** (3V3, GND, Tx, Rx, EN, IO9). **Mains must be disconnected.**

1. Connect adapter **TX to board Rx**, adapter **RX to board Tx**, and GND to GND.
2. Hold **BOOT**, press and release **RESET**, then release **BOOT**.
3. Upload from Arduino IDE (board: *ESP32C3 Dev Module*) or with esptool.
4. Press **RESET** to run the new firmware.

---

## 7. 3D view and layout

Board size is about **86 mm x 58 mm**. These pictures are rendered from the Gerber files (the same files the PCB factory gets), so what you see is the real board: green solder mask, gold pads, white silkscreen and drill holes.

| Top view | Bottom view |
|---|---|
| ![PCB top view](images/pcb-top.png) | ![PCB bottom view](images/pcb-bottom.png) |

Top side: ESP32 module, HLK power module, relays, terminals, optocouplers. Bottom side: relay driver transistors, resistors and diodes (SMD parts).

PCB source is in `Home-Automation.kicad_pcb`. Gerber files for manufacturing are in `Gerber/`.

---

## 8. Bill of materials (BOM)

**The BOM is up to date** and matches the latest schematic and PCB. It is in the `BOM/` folder:

| File | What |
|---|---|
| `BOM/Home-Automation.csv` | Clean BOM exported from KiCad (references, values, footprints) |
| `BOM/Home-Automation - Cost.csv` | Same BOM with shop links and prices |

Rough cost from the shop links (INR): about **Rs 1215 for one board** and about **Rs 6074 for five boards**.
The big items are the ESP32-C3 module, the HLK-5M05 power module and the 4 relays.
Prices change, so check the links before ordering.

---

## 9. Roadmap

- [x] Schematic and PCB layout
- [x] Gerber files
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
| `BOM/` | Bill of materials (plain and with costs) |
| `Gerber/` | Files to send to the PCB manufacturer |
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
