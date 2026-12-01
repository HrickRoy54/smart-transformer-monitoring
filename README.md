# GSM-Based Transformer Fault Detection System






An embedded monitoring and protection system for power transformers that tracks **temperature**, **oil level**, **load current**, and **voltage** in real time. Built around an **Arduino UNO** and **SIM800L GSM module**, it displays live telemetry on a **16×2 I2C LCD** and dispatches automated SMS fault and recovery alerts to maintenance personnel.

---

## Key Features

- **Multi-Parameter Telemetry:** Continuously monitors transformer winding/body temperature (`LM35`), insulating oil level (`HC-SR04`), load current (`ACS712`), and line voltage (voltage divider).
- **Automated GSM SMS Alerts:** Sends instant fault and recovery SMS notifications via `SIM800L` AT commands with state-tracking flags to prevent duplicate alerts.
- **Local Diagnostics Display:** Real-time readout of Temperature (`°C`), Oil Status (`FULL`/`LOW`), Current (`mA`), and Voltage (`V`) on a 16×2 I2C LCD.
- **Early Fault Prevention:** Detects overheating, oil leakage/low cooling oil, overload conditions, and under-voltage anomalies before catastrophic failure.

---
## Working Model
<img width="402" height="266" alt="Screenshot 2026-12-01 at 10 02 18 PM" src="https://github.com/user-attachments/assets/bfb5d68d-9562-4274-af4b-132ded1e6ef7" />

## Circiut Diagram

<img width="415" height="221" alt="Screenshot 2026-12-01 at 10 06 20 PM" src="https://github.com/user-attachments/assets/586d49ec-d079-47a2-9288-54db853405c8" />



## System Architecture

```mermaid
flowchart LR
    subgraph Sensors & Conditioning
        S1[LM35<br/>Temperature]
        S2[HC-SR04<br/>Oil Level]
        S3[ACS712<br/>Current Sensor]
        S4[9-0-9V Transformer +<br/>Bridge Rectifier +<br/>Voltage Divider]
    end

    S1 -->|Analog A0| MCU[Arduino UNO<br/>ATmega328P]
    S2 -->|Digital D9, D10| MCU
    S3 -->|Analog A2| MCU
    S4 -->|Analog A3| MCU

    MCU -->|I2C 0x27| LCD[16x2 LCD<br/>Local Telemetry]
    MCU -->|UART D4, D5| GSM[SIM800L GSM Modem]
    GSM -->|Cellular SMS| CELL[Control Room /<br/>Operator Mobile]
```

---

## Hardware Components

| Component | Specifications | Role |
| :--- | :--- | :--- |
| **Arduino UNO** | ATmega328P, 16 MHz, 32 KB Flash, 14 Digital / 6 Analog I/O | Core microcontroller for data acquisition and alert logic |
| **GSM Module (SIM800L)** | Quad-band GSM (800 MHz), 3.4V–4.4V DC, UART, standard SIM | Sends SMS fault and recovery notifications |
| **Step-Down Transformer** | 240V AC input, 9-0-9V / 500 mA output, 50/60 Hz | Steps down AC mains for measurement and load testing |
| **Bridge Rectifier** | 4× Diodes (1000V PRV, 1.0A forward current) | Converts stepped-down AC to DC for voltage sensing |
| **Voltage Divider Circuit** | 47 kΩ & 10 kΩ resistors | Scales DC voltage within Arduino's 0–5V ADC range |
| **Current Sensor (ACS712)** | 4.5V–5.5V DC, -20A to +20A range, 100 mV/A sensitivity | Measures load current (averaged over 10 samples) |
| **Temperature Sensor (LM35)** | -55°C to +150°C, 10 mV/°C linear output, ±0.5°C accuracy | Monitors transformer operating temperature |
| **Ultrasonic Sensor (HC-SR04)** | 5V DC, 40 kHz, 30° sensing cone | Measures distance to oil surface to detect low oil level |
| **16×2 I2C LCD** | 5V DC, I2C address `0x27` | Displays live sensor readings locally |
| **Load Lamp & Switch** | 6W, 490 Lumens lamp; 250V AC switch | Simulates transformer load and fault conditions |

---

## Pin Configuration

| Module / Sensor | Pin | Arduino UNO Pin | Notes |
| :--- | :--- | :--- | :--- |
| **LM35** | `VOUT` | `A0` | Analog temperature input (`10 mV/°C`) |
| **ACS712** | `OUT` | `A2` | Analog current input |
| **Voltage Divider** | `Vout` | `A3` | Scaled transformer voltage input |
| **HC-SR04** | `Trig` / `Echo` | `D9` / `D10` | Ultrasonic oil-level measurement |
| **SIM800L GSM** | `RX` / `TX` | `D4` / `D5` | `SoftwareSerial` at `9600 bps` |
| **16×2 I2C LCD** | `SDA` / `SCL` | `A4` / `A5` | I2C bus (`0x27`) |

---

## Fault Thresholds & SMS Alert Logic

| Parameter | Fault Condition | Recovery Condition | SMS Notification |
| :--- | :--- | :--- | :--- |
| **Temperature** | `>= 70 °C` | `<= 70 °C` | Over-temperature fault / back to normal |
| **Oil Level** | `distance > 4 cm` | `distance <= 4 cm` | Low oil level fault / oil level back to normal |
| **Load Current** | `>= 250 mA` | `<= 251 mA` | Overload fault detected / recovered |
| **Voltage** | `< 7 V` | `>= 8 V` | Voltage/overload fault detected / recovered |

---

## Getting Started

### Prerequisites
- [Arduino IDE](https://www.arduino.cc/en/software)
- Required Libraries:
  - `Wire.h` (built-in)
  - `SoftwareSerial.h` (built-in)
  - `LiquidCrystal_I2C.h`

### Setup & Deployment
1. **Assemble Hardware:** Wire all sensors, the bridge rectifier + voltage divider, the 16×2 I2C LCD, and the SIM800L module (using an external 3.4V–4.4V power supply for SIM800L) according to the pin table.
2. **Insert Active SIM Card:** Place a standard 2G-capable SIM card with SMS balance into the SIM800L slot.
3. **Configure Recipient Number:** In the Arduino sketch, replace the phone number in the `AT+CMGS` commands with your target mobile number:
   ```cpp
   gsmSerial.println("AT+CMGS=\"<RECIPIENT_PHONE_NUMBER>\"");
   ```
4. **Verify I2C Address:** Confirm your LCD module's I2C address (default `0x27`) using an I2C scanner if the display remains blank.
5. **Upload & Run:** Flash the sketch to the Arduino UNO via Arduino IDE (`9600 bps` serial monitor for debugging).

---

## Project Team & Acknowledgements

**Ramakrishna Mission Shilpapitha** — Belgharia, Kolkata-700056  
Department of Electronics and Telecommunication Engineering (ETCE) | 6th Semester | Session: 2022–2023 | Group-D

**Team Members:**
- **Hrick Roy** (`415`)
- **Anirban Ghosh** (`421`)
- **Subham Kumar Dutta** (`427`)
- **Agniva Ghosh Roy** (`429`)
- **Subhajit Samanta** (`435`)
- **Avi Mistri** (`437`)
- **Shubhankar Maity** (`440`)

**Faculty Guidance:** Prof. Sagar Bose, Prof. Partha Sarkar, Prof. Santanu Basu, Prof. Anjan Sengupta  
**Principal:** Swami Dhyeyananda Maharaj
