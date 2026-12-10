# Well Pump Works

A cistern-fed well pump regulator using an ESP32 microcontroller, a DFRobot Gravity submersible pressure sensor, and a 2-pole DIN-rail contactor to automatically maintain water level in the cistern.

## Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Level Sensor Placement](#level-sensor-placement)
- [Controller State Machine](#controller-state-machine)
- [Wiring Summary](#wiring-summary)
- [Safety](#safety)
- [Documentation](#documentation)
- [Definitions](#definitions)
- [Status](#status)

## Overview

This project uses a DFRobot Gravity submersible pressure (water level) sensor in the cistern to monitor water depth. An ESP32 microcontroller reads the sensor and controls a ShillehTek opto-isolated relay board. When the water level drops to the LOW setpoint, the relay energizes a Hofwgele HCH8s-25Z 2-pole 25A DIN-rail contactor via its 24V DC coil. The contactor switches L1 and L2 of the 240V supply to the well pump (through the pump's control box or motor overload). When the water reaches the HIGH setpoint, the pump turns off. Hysteresis between the setpoints prevents rapid cycling.

## How It Works

The signal chain from sensor to pump:

1. **Sensor reads water level** — The DFRobot Gravity submersible pressure sensor (KIT0139) sits at the bottom of the cistern and outputs a 4–20 mA current signal proportional to water depth (0–5 meters).

2. **Converter outputs voltage** — The DFRobot SEN0262 current-to-voltage converter (included with KIT0139) converts the 4–20 mA signal to 0–3.3V, safe for the ESP32's ADC input. The 24V supply powers the sensor loop through the converter.

3. **ESP32 reads and decides** — The ESP32 reads the converter's voltage on an ADC pin, converts it to water depth, and compares against the LOW (≤80%) and HIGH (≥100%) setpoints.

4. **GPIO triggers relay** — When level drops to or below the LOW setpoint, the ESP32 sets a GPIO HIGH, triggering the opto-isolated relay board's IN1 input.

5. **Relay switches 24V** — The relay's NO (normally open) contact closes, sending +24V from the DC supply through the relay's COM terminal to the contactor coil's A1 terminal.

6. **Contactor energizes** — The 24V DC coil pulls in both poles of the HCH8s-25Z contactor, connecting L1 and L2 through the contactor's contacts to the pump.

7. **Pump runs** — 240V flows through the pump control box (with motor overload protection) to the well pump. Water fills the cistern.

8. **High level reached** — When level ≥ HIGH setpoint, the ESP32 sets GPIO LOW, the relay opens, the contactor de-energizes, and the pump stops.

## Level Sensor Placement

![Cistern level sensor placement](docs/cistern-sensor-placement.svg)

The pressure sensor probe hangs at the very bottom of the cistern, positioned away from the inlet to avoid turbulence. The probe's 4–20 mA signal travels through the SEN0262 current-to-voltage converter, which outputs an analog voltage to an ESP32 ADC pin.

## Controller State Machine

![Controller state machine](docs/controller-state-machine.svg)

The controller has four states: Idle, Pumping, Cooldown, and DryWellFault. Stop conditions are evaluated first and always preempt a start.

## Wiring Summary

### Sensor to ESP32 (via SEN0262 converter)

- Sensor 4–20 mA loop: +24V supply → SEN0262 V+ → sensor cable → sensor → sensor cable → SEN0262 signal input
- SEN0262 output (0–3.3V) → ESP32 ADC pin (GPIO 34, 35, 36, or 39)
- SEN0262 GND → ESP32 GND (common ground with 5V and 24V supplies)

### GPIO to Relay Board

- ESP32 GPIO (3.3V logic) → IN1 on ShillehTek relay board
- Relay board VCC → +5V supply
- Relay board GND → 5V supply GND and ESP32 GND (common ground)

### Relay to Contactor Coil

- +24V supply → relay COM terminal
- Relay NO terminal → contactor coil A1 (+)
- Contactor coil A2 (-) → 24V supply 0V (ground)

### 240V Power Circuit

- 2-pole breaker L1 → contactor terminal 1
- 2-pole breaker L2 → contactor terminal 3
- Contactor terminal 2 (T1) → pump control box L1 → pump
- Contactor terminal 4 (T2) → pump control box L2 → pump
- Ground straight through from panel to control box to pump (not switched)

## Safety

- **Hardwired high-level float switch** — Install a normally-closed high-level float switch in series with coil A1 as a failsafe. If the cistern overfills (controller failure), the float opens and de-energizes the contactor regardless of the ESP32 state.

- **Flyback diode** — Install a 1N4007 diode across the contactor coil terminals A1 and A2. The stripe (cathode) goes toward A1 (+). This suppresses the inductive voltage spike when the coil de-energizes, protecting the relay contacts.

- **Fuse protection** — Install a 1A fuse on the +24V line before the relay COM terminal. This protects the low-voltage wiring if a short occurs.

- **Grounding** — Ground the enclosure/panel. Ensure all equipment grounds are continuous from the breaker panel through to the pump.

- **Wire separation** — Keep 240V mains wiring physically separated from low-voltage (5V/24V) wiring inside the enclosure. Use separate cable entry points if possible.

- **Contactor rating** — The 25A rating of the HCH8s-25Z is suitable for pumps up to about 2 HP at 240V. Verify your pump's full-load amps are within the contactor's rating.

- **Professional installation** — Have a licensed electrician verify and/or install the 240V side of this project. 240V can kill.

### Dry-Run Protection

Submersible pumps must never run dry. When the well runs low, motor current drops as the pump unloads. The water itself cools the motor and lubricates the bearings; without it, both fail quickly. No manufacturer specifies a safe dry-run time—damage can begin within seconds.

**Design targets for this controller:**

| Parameter | Target | Notes |
|-----------|--------|-------|
| Trip time | ~3 seconds | After motor current drops below the dry-run threshold |
| Restart delay | 15–30 minutes minimum | Allows well recovery; consider longer for slow wells |
| Fault mode | Latched (DryWellFault state) | Requires manual reset or level recovery above a safe threshold |
| Starts per day | ≤100 | Per Franklin Electric guidance |
| Minimum run time | ≥1 minute per start | Prevents short-cycling damage |

Commercial dry-run protectors (Pumptec, Cycle Sensor, Symcom) typically trip in 2.5–5 seconds. Restart delays vary: Grundfos SQ pumps enforce ~5 minutes, Pumptec is adjustable from 2–120 minutes, and Cycle Sensor recommends 15–20 minutes with manual reset for cistern applications. This controller implements current-sag detection with a latched fault state that requires manual reset or automatic recovery only after the water level rises above a safe threshold and the cooldown delay expires.

## Documentation

- [Parts List](parts-list.md) — Components, specifications, and pricing
- [Definitions](definitions.md) — Glossary of terms and components
- Wiring Diagram:

![Wiring diagram](docs/wiring.svg)

## Status

**Design stage** — Firmware TBD. Hardware selection complete; wiring diagram drafted. No components purchased yet.
