# CarStatTracker PCB Design
**Form Factor:** 2.8" × 2.8" (fits 3×3" enclosure with margin)  
**Layer Count:** 4-layer (Top Cu / GND Plane / PWR Plane / Bottom Cu)  
**MCU:** ESP32-S3-MINI-1 (WiFi 802.11 b/g/n + BT 5.0 LE built-in)

---

## 1. Functional Block Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        CAR 12V INPUT                            │
│                             │                                   │
│                    ┌────────▼────────┐                          │
│                    │  PROTECTION     │  TVS + Fuse + Reverse    │
│                    │  BLOCK          │  Polarity MOSFET         │
│                    └────────┬────────┘                          │
│                             │ 12V clean                         │
│                    ┌────────▼────────┐                          │
│                    │  BUCK REG       │  12V → 5V (MP2315GJ)     │
│                    │  500mA          │                          │
│                    └────────┬────────┘                          │
│                             │ 5V                                │
│              ┌──────────────┼──────────────┐                   │
│              │              │              │                    │
│    ┌─────────▼──┐  ┌────────▼───┐  ┌──────▼──────┐            │
│    │ LDO 3.3V   │  │ USB-C      │  │ Charge LED  │            │
│    │ TLV1117-33 │  │ (CP2102N)  │  │ indicator   │            │
│    └─────────┬──┘  └────────┬───┘  └─────────────┘            │
│              │ 3.3V         │ UART0                             │
│              │              │                                   │
│    ┌─────────▼──────────────▼──────────────────────┐           │
│    │              ESP32-S3-MINI-1                   │           │
│    │  WiFi 802.11 b/g/n  |  Bluetooth 5.0 LE        │           │
│    │  240MHz Xtensa LX7  |  8MB Flash  |  512KB RAM │           │
│    └──┬────────┬──────────┬────────────┬────────────┘           │
│       │ SPI    │ I2C      │ UART1      │ GPIO                   │
│       │        │          │            │                        │
│  ┌────▼──┐ ┌───▼───┐ ┌────▼────┐  ┌───▼───┐                   │
│  │GPS    │ │ICM-   │ │CAN      │  │Status │                   │
│  │L86-M33│ │42688P │ │SN65HVD │  │LEDs   │                   │
│  │       │ │6-Axis │ │230      │  │x3     │                   │
│  │Speed  │ │IMU    │ │(OBD-II) │  │       │                   │
│  └───────┘ └───────┘ └────┬────┘  └───────┘                   │
│                            │                                    │
│                    ┌───────▼───────┐                            │
│                    │ OBD-II / CAN  │                            │
│                    │ 4-pin Header  │                            │
│                    └───────────────┘                            │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Component Selection & Rationale

### 2.1 Microcontroller — ESP32-S3-MINI-1
| Spec | Value |
|------|-------|
| Part # | ESP32-S3-MINI-1-N8 |
| Supplier | Mouser / Digi-Key |
| Price | ~$3.20 each |
| WiFi | 802.11 b/g/n 2.4 GHz |
| Bluetooth | BT 5.0 LE (BLE) |
| CPU | Dual-core Xtensa LX7 @ 240 MHz |
| Flash | 8 MB |
| Package | LCC (13.2 × 16.6 mm) — has integrated antenna |

**Why ESP32-S3:** Single module covers WiFi + BT5, no external RF chips needed, has USB-native (no USB-UART bridge needed for DFU), proven ecosystem. The integrated PCB trace antenna means you don't need an external antenna footprint for wireless.

---

### 2.2 IMU — ICM-42688-P (Accel + Gyro)
| Spec | Value |
|------|-------|
| Part # | ICM-42688-P |
| Supplier | Mouser #602-ICM-42688-P |
| Price | ~$4.50 |
| Interface | SPI (up to 24 MHz) or I2C |
| Accelerometer | ±2/4/8/16g, 16-bit |
| Gyroscope | ±15.6 to ±2000 dps, 16-bit |
| ODR | Up to 32 kHz |
| Package | LGA-14 (2.5 × 3.0 mm) |
| Supply | 1.71–3.6V |

**Tracks:** Longitudinal braking/acceleration (X-axis accel), lateral cornering/turning (Y-axis accel + Z-axis gyro), vertical road bumps (Z-axis accel). Use SPI for best noise performance.

---

### 2.3 GPS Module — L86-M33
| Spec | Value |
|------|-------|
| Part # | L86-M33 (Quectel) |
| Supplier | Mouser / Digi-Key |
| Price | ~$12.00 |
| Interface | UART (4800–115200 baud), NMEA 0183 |
| Channels | 99 acquisition / 33 tracking |
| Update Rate | Up to 10 Hz |
| Accuracy | 2.5m CEP (open sky), velocity: 0.1 m/s |
| Cold Start | 27s typ |
| Package | 9.7 × 10.1 × 2.4 mm LCC with patch antenna |
| Supply | 3.3V, 20mA typ acquisition |

**Tracks:** Vehicle speed (km/h and mph), heading, altitude, coordinates. The integrated patch antenna means no external SMA needed — just keep it near the top of the enclosure facing up.

---

### 2.4 CAN Bus Transceiver — SN65HVD230
| Spec | Value |
|------|-------|
| Part # | SN65HVD230DR |
| Supplier | TI / Digi-Key |
| Price | ~$1.80 |
| Interface | CAN 2.0B, up to 1 Mbps |
| Supply | 3.3V (logic-compatible directly with ESP32-S3) |
| Package | SOIC-8 |
| Purpose | Read vehicle speed (and other PIDs) directly from OBD-II CAN |

**Why CAN:** GPS speed has ~1s latency and drops in tunnels. CAN lets you read the ECU speed signal (PID 0x0D) at 10–100ms intervals. The SN65HVD230 is 3.3V compatible — no level shifting needed.

---

### 2.5 Power — Buck Converter (12V → 5V)
| Spec | Value |
|------|-------|
| Part # | MP2315GJ-Z |
| Manufacturer | Monolithic Power Systems |
| Price | ~$1.20 |
| Vin | 4.5–24V (handles car cranking voltage dips) |
| Vout | 5V @ 1.2A |
| Efficiency | 93% typ |
| Package | TSOT-23-8 |
| Fsw | 500 kHz |

Needs: 10µH inductor (CDRH4D18-100MC), 22µF input cap, 47µF output cap.

---

### 2.6 Power — LDO (5V → 3.3V)
| Spec | Value |
|------|-------|
| Part # | TLV1117-33CDCYR |
| Price | ~$0.60 |
| Vin | up to 15V |
| Vout | 3.3V @ 800mA |
| Package | SOT-223 |

Feeds ESP32-S3, ICM-42688-P, L86-M33, SN65HVD230.

---

### 2.7 USB-UART Bridge — CP2102N
| Spec | Value |
|------|-------|
| Part # | CP2102N-A02-GQFN28R |
| Price | ~$1.50 |
| Purpose | USB-C → UART for firmware flashing |
| Package | QFN-28 |

Auto-reset circuit: CP2102N RTS/DTR → 100nF caps → ESP32-S3 EN/GPIO0 (standard Arduino-style auto-flash).

---

### 2.8 Input Protection
| Component | Part | Purpose |
|-----------|------|---------|
| Fuse | Polyfuse 1.5A 15V (MF-MSMF150/16X-2) | Overcurrent on 12V input |
| TVS Diode | SMAJ14A | Transient voltage suppression (car load-dump up to 40V) |
| P-MOSFET | Si2333DS | Reverse polarity protection |
| Schottky | SS14 | Blocking diode |

---

### 2.9 Connectors & Indicators
| Component | Part | Notes |
|-----------|------|-------|
| Power input | 2-pin screw terminal (3.5mm pitch) | 12V from car fuse tap |
| OBD-II/CAN | 4-pin 2.54mm header | CAN-H, CAN-L, GND, 12V |
| USB-C | USB4135-GF-A (GCT) | Programming + 5V input alternate |
| Status LEDs | Red (power), Blue (BT), Green (GPS lock) | 0402 package |
| Boot/Reset | 2× 4.5mm tactile switch | Boot + EN buttons |
| Debug UART | 4-pin 2.54mm header | TX, RX, 3.3V, GND |

---

## 3. Full Bill of Materials

| Ref | Component | Value/Part# | Package | Qty | Unit Price |
|-----|-----------|-------------|---------|-----|-----------|
| U1 | ESP32-S3-MINI-1 | N8 variant | LCC 13.2×16.6 | 1 | $3.20 |
| U2 | ICM-42688-P | 6-axis IMU | LGA-14 | 1 | $4.50 |
| U3 | L86-M33 | GPS module | 9.7×10.1mm | 1 | $12.00 |
| U4 | SN65HVD230DR | CAN xcvr | SOIC-8 | 1 | $1.80 |
| U5 | MP2315GJ-Z | Buck 12V→5V | TSOT23-8 | 1 | $1.20 |
| U6 | TLV1117-33 | LDO 5V→3.3V | SOT-223 | 1 | $0.60 |
| U7 | CP2102N | USB-UART | QFN-28 | 1 | $1.50 |
| C1 | 22µF 25V | Input bulk | 0805 | 1 | $0.10 |
| C2 | 47µF 10V | Buck output | 0805 | 1 | $0.12 |
| C3 | 10µF 10V | LDO bypass | 0805 | 2 | $0.08 |
| C4-C9 | 100nF 10V | Decoupling | 0402 | 8 | $0.02 |
| C10-C11 | 100nF | Auto-reset | 0402 | 2 | $0.02 |
| C12 | 4.7µF | ESP32 VCC | 0805 | 1 | $0.08 |
| C13-C14 | 12pF | USB termination | 0402 | 2 | $0.02 |
| L1 | 10µH 1.5A | Buck inductor | CDRH4D18 | 1 | $0.35 |
| R1 | 100kΩ | CAN split term. | 0402 | 2 | $0.01 |
| R2-R4 | 10kΩ | Pull-ups I2C/EN | 0402 | 4 | $0.01 |
| R5-R7 | 330Ω | LED current limit | 0402 | 3 | $0.01 |
| R8-R9 | 27Ω | USB data lines | 0402 | 2 | $0.01 |
| R10 | 10kΩ | Boot pull-up | 0402 | 1 | $0.01 |
| D1 | SMAJ14A | TVS 12V input | SMA | 1 | $0.40 |
| D2 | SS14 | Schottky 1A | SMA | 1 | $0.20 |
| D3 | Red 0402 LED | Power LED | 0402 | 1 | $0.05 |
| D4 | Blue 0402 LED | BT status | 0402 | 1 | $0.05 |
| D5 | Green 0402 LED | GPS lock | 0402 | 1 | $0.05 |
| Q1 | Si2333DS | P-MOSFET reverse protect | SOT-23 | 1 | $0.35 |
| F1 | MF-MSMF150 | 1.5A polyfuse | 1812 | 1 | $0.30 |
| J1 | USB4135-GF-A | USB-C receptacle | SMD | 1 | $0.80 |
| J2 | 2-pin screw term | 12V car input | 3.5mm | 1 | $0.40 |
| J3 | 4-pin 2.54mm | OBD/CAN header | THT | 1 | $0.15 |
| J4 | 4-pin 2.54mm | Debug UART | THT | 1 | $0.15 |
| SW1 | Boot switch | 4.5mm tactile | SMD | 1 | $0.20 |
| SW2 | Reset switch | 4.5mm tactile | SMD | 1 | $0.20 |
| **TOTAL** | | | | | **~$30.00** |

---

## 4. ESP32-S3 Pin Assignment

| GPIO | Signal | Peripheral | Notes |
|------|--------|------------|-------|
| GPIO0 | BOOT | SW1 + CP2102N DTR | Active LOW to enter bootloader |
| GPIO1 | SPI_MOSI | ICM-42688-P | SPI bus |
| GPIO2 | SPI_MISO | ICM-42688-P | SPI bus |
| GPIO3 | SPI_CLK | ICM-42688-P | SPI bus |
| GPIO4 | IMU_CS | ICM-42688-P | Active LOW |
| GPIO5 | IMU_INT1 | ICM-42688-P | Data-ready interrupt |
| GPIO6 | GPS_TX (RX into ESP) | L86-M33 UART TX | UART1 |
| GPIO7 | GPS_RX (TX from ESP) | L86-M33 UART RX | UART1 |
| GPIO8 | GPS_STANDBY | L86-M33 | Active LOW standby |
| GPIO9 | GPS_RESET | L86-M33 | Active LOW reset |
| GPIO10 | CAN_TX | SN65HVD230 | UART2 CAN-TX |
| GPIO11 | CAN_RX | SN65HVD230 | UART2 CAN-RX |
| GPIO12 | LED_POWER | Red LED | Active HIGH |
| GPIO13 | LED_BT | Blue LED | Active HIGH |
| GPIO14 | LED_GPS | Green LED | Active HIGH |
| GPIO43 | UART0_TX | CP2102N | Default debug/flash UART |
| GPIO44 | UART0_RX | CP2102N | Default debug/flash UART |
| EN | RESET | SW2 + CP2102N RTS | Active LOW |

---

## 5. Schematic Sub-circuits

### 5.1 Power Input Protection
```
CAR_12V ──[F1: 1.5A Polyfuse]──┬──[D1: SMAJ14A TVS to GND]
                                │
                         Gate──[Q1: Si2333DS P-MOSFET]──12V_CLEAN
                         Source = CAR_12V (after fuse)
                         Gate tied to GND via R (always-on, self-protecting)
```

### 5.2 Buck Converter (12V → 5V)
```
12V_CLEAN ──[C1: 22µF]──[MP2315 VIN]
               MP2315 SW ──[L1: 10µH]──┬── 5V_BUS
                                        └──[C2: 47µF]── GND
               FB pin: resistor divider for 5.0V output
               EN pin: tied HIGH (always on)
```

### 5.3 LDO (5V → 3.3V)
```
5V_BUS ──[TLV1117 VIN]──[TLV1117 VOUT]── 3V3_BUS
                          └──[C3: 10µF + C4: 100nF]── GND
```

### 5.4 Auto-Reset Circuit (CP2102N → ESP32-S3)
```
CP2102N_DTR ──[C10: 100nF]──── ESP32_GPIO0 (BOOT)
CP2102N_RTS ──[C11: 100nF]──── ESP32_EN   (RESET)
```
This enables one-click flashing from Arduino IDE / esptool.

### 5.5 CAN Bus
```
ESP32_GPIO10 (TX) ──► SN65HVD230 TXD
ESP32_GPIO11 (RX) ◄── SN65HVD230 RXD
SN65HVD230 CANH ──[R1: 60Ω split termination]── J3 pin 1
SN65HVD230 CANL ──[R1: 60Ω split termination]── J3 pin 2
Note: 60Ω split = two 120Ω resistors in parallel, placed at board end
```

### 5.6 IMU SPI (ICM-42688-P)
```
3V3 ──[C: 100nF]── ICM-42688-P VDD & VDDIO
ESP32 SPI bus (GPIO 1/2/3/4) → ICM-42688-P
IMU INT1 → ESP32 GPIO5 (wakeup-capable)
CLKIN pin: leave floating (uses internal oscillator)
```

---

## 6. PCB Layout — 2.8" × 2.8" (71mm × 71mm)

### 6.1 Layer Stackup
```
Layer 1 (Top):    Signal routing + most components
Layer 2 (GND):    Solid ground plane (NO cuts under ESP32 antenna!)
Layer 3 (PWR):    Split: 3V3_BUS left half, 5V_BUS right half
Layer 4 (Bottom): Secondary signals, via stitching
```

### 6.2 Component Placement Map
```
┌─────────────────────────────────────────────────────┐
│  ┌──────────────┐   ┌─────────────┐  [SW1] [SW2]   │
│  │  L86-M33     │   │ ESP32-S3-   │                 │
│  │  GPS Module  │   │ MINI-1      │  [LED][LED][LED]│
│  │  (patch ant  │   │             │                 │
│  │   faces up)  │   │  (antenna   │                 │
│  └──────────────┘   │  edge clear)│                 │
│                     └─────────────┘                 │
│  [ICM-42688-P]    [SN65HVD230]    [CP2102N]         │
│  (center board,   (near J3)       (near J1 USB-C)   │
│   away from       CAN header ─►   ◄─ USB-C J1       │
│   switching regs) [J3]                              │
│                                                     │
│  ┌──────────────────────────────────────────────┐  │
│  │ POWER SECTION (bottom edge)                   │  │
│  │ [J2 12V]─[F1]─[D1/Q1]─[MP2315+L1]─[TLV1117] │  │
│  └──────────────────────────────────────────────┘  │
│                   [J4 Debug]                        │
└─────────────────────────────────────────────────────┘
```

### 6.3 Critical Layout Rules

**ESP32-S3 Antenna Keep-Out:**
- The antenna is on the edge of the module opposite the pads
- Keep 3mm clearance on all sides of the antenna edge
- NO copper (any layer) under the antenna — this includes the GND plane
- Place ESP32 near a corner/edge of PCB with antenna pointing away from board center

**IMU Placement:**
- Place ICM-42688-P at the board's geometric center
- Mount the PCB flat/level in the car for accurate axis alignment
- Silkscreen the axis orientation on the PCB (X = forward/back, Y = left/right)
- Use short, matched-length SPI traces < 50mm
- Decoupling cap (100nF) must be within 0.5mm of VDD pin

**GPS Module:**
- Place in a corner where the patch antenna faces UP toward the car roof
- Keep away from the switching regulator (noise interference)
- Minimum 5mm clearance from any metal enclosure walls on the antenna side

**Power Section:**
- Group all power components on one edge
- MP2315 switching node (SW pin) trace: keep SHORT and FAT (50 mil min)
- Place L1 inductor next to MP2315 SW pin, then output cap immediately after
- Pour a ground copper pour under the MP2315 for thermal relief

**USB-C:**
- Place CP2102N directly behind J1 USB-C receptacle
- Short USB D+/D- traces with matching lengths (< 20mm, length match < 0.5mm)
- Add 27Ω series resistors on D+ and D- lines

### 6.4 Trace Widths
| Signal | Width |
|--------|-------|
| 12V power | 40 mil (1.0mm) |
| 5V power | 30 mil (0.76mm) |
| 3.3V power | 25 mil (0.635mm) |
| Buck SW node | 50 mil (1.27mm) |
| SPI signals | 8 mil (0.2mm) |
| UART signals | 8 mil (0.2mm) |
| CAN bus | 10 mil (0.25mm) |
| USB D+/D- | 8 mil (0.2mm) — length matched |
| General signal | 6 mil (0.15mm) |

---

## 7. Firmware Architecture (ESP-IDF / Arduino)

```
CarStatTracker Firmware
├── sensors/
│   ├── imu.cpp       — ICM-42688-P SPI driver, Kalman filter
│   ├── gps.cpp       — L86-M33 NMEA parser (TinyGPS++)
│   └── can.cpp       — OBD-II PID reader (speed PID 0x0D)
├── comms/
│   ├── ble.cpp       — BLE GATT server, custom service UUID
│   └── wifi.cpp      — WiFi AP + HTTP server for config portal
├── data/
│   ├── logger.cpp    — Rolling buffer, event detection
│   └── events.cpp    — Hard brake / sharp turn detection
└── main.cpp          — FreeRTOS tasks, 100Hz sensor loop
```

### BLE Service Design
- **Service UUID:** `4FAFC201-1FB5-459E-8FCC-C5C9C331914B`
- **Speed Characteristic:** NOTIFY, float km/h, 10Hz
- **Accel Characteristic:** NOTIFY, 3× float (X/Y/Z g), 50Hz  
- **Gyro Characteristic:** NOTIFY, 3× float (X/Y/Z dps), 50Hz
- **Events Characteristic:** NOTIFY, hard brake / sharp turn flags
- **Config Characteristic:** READ/WRITE, thresholds and settings

---

## 8. Manufacturing Notes

- **PCB Fab:** JLCPCB or PCBWay — 4-layer, 1oz copper, ENIG finish
- **Stencil:** Order stainless steel stencil for SMD paste application
- **Assembly:** ICM-42688-P and CP2102N QFN require reflow oven or hot air
- **Testing:** Flash test firmware via USB-C before enclosure assembly
- **Enclosure:** Hammond 1553DBK (3.54"×2.56"×0.98") or 3D print from STEP export

---

## 9. Estimated Costs

| Item | Cost |
|------|------|
| PCB fabrication (5-pack, JLCPCB) | $12 |
| Components (per board) | $30 |
| Stencil | $8 |
| **Total per unit** | **~$50** |
