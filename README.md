# Well Pump Works

A cistern-fed well pump regulator using an ESP32 microcontroller, a DFRobot Gravity submersible pressure sensor, and a 2-pole DIN-rail contactor to automatically maintain water level in the cistern.

## Overview

This project uses a DFRobot Gravity submersible pressure (water level) sensor in the cistern to monitor water depth. An ESP32 microcontroller reads the sensor and controls a ShillehTek opto-isolated relay board. When the water level drops to the LOW setpoint, the relay energizes a Hofwgele HCH8s-25Z 2-pole 25A DIN-rail contactor via its 24V DC coil. The contactor switches L1 and L2 of the 240V supply to the well pump (through the pump's control box or motor overload). When the water reaches the HIGH setpoint, the pump turns off. Hysteresis between the setpoints prevents rapid cycling.

## How It Works

The signal chain from sensor to pump:

1. **Sensor reads water level** — The DFRobot Gravity submersible pressure sensor sits at the bottom of the cistern and outputs a 0–5V analog signal proportional to water depth (0–5 meters).

2. **Voltage divider scales signal** — A 10k/20k resistor divider scales the 0–5V sensor output down to 0–3.3V, safe for the ESP32's ADC input.

3. **ESP32 reads and decides** — The ESP32 reads the scaled voltage on an ADC pin, converts it to water depth, and compares against LOW and HIGH setpoints.

4. **GPIO triggers relay** — When level ≤ LOW setpoint, the ESP32 sets a GPIO HIGH, triggering the opto-isolated relay board's IN1 input.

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

### Sensor to ESP32

- Sensor signal (0–5V) → 10k resistor → ADC pin (GPIO 34, 35, 36, or 39)
- Junction of 10k/20k divider to ADC pin; 20k resistor to GND
- Sensor power (+12V to +36V) and GND from appropriate supply
- The DFRobot converter board can also be used to output 0–3.3V directly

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

## Documentation

- [Parts List](parts-list.md) — Components, specifications, and pricing
- Wiring Diagram:

![Wiring diagram](docs/wiring.svg)

## Status

**Design stage** — Firmware TBD. Hardware selection complete; wiring diagram drafted. No components purchased yet.
