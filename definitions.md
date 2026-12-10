# Definitions

A glossary of terms and components used in this project, written for a smart homeowner who isn't an electrical or plumbing specialist.

## Components

**1N4007 diode** — A common rectifier diode rated for 1 amp and 1000 volts. In this project, it's used as a flyback diode across the contactor coil to absorb the voltage spike that occurs when the coil turns off, protecting the relay contacts from damage.

**Breaker (circuit breaker)** — A safety switch in your electrical panel that automatically trips (turns off) if too much current flows through it. The 2-pole breaker used here controls both hot wires (L1 and L2) of the 240V circuit feeding the pump.

**Cable gland** — A fitting that provides a watertight seal where a cable enters an enclosure. Keeps moisture and dust out of the control box.

**Coil** — The electromagnetic winding inside a contactor or relay. When electricity flows through it, it creates a magnetic field that pulls the contacts closed. The HCH8s-25Z contactor has a 24V DC coil with terminals labeled A1 (+) and A2 (−).

**Contactor** — A heavy-duty electrically controlled switch designed to handle high currents. The Hofwgele HCH8s-25Z is a 2-pole, 25-amp contactor that switches both legs of 240V power to the pump. It's controlled by a 24V DC coil and mounts on a DIN rail.

**Control box (pump control box)** — An enclosure containing the starting capacitor and thermal overload protection for a submersible pump motor. Required for 3-wire submersible pumps; it starts the motor and shuts it off if it overheats.

**DFRobot Gravity level sensor (KIT0139)** — A submersible pressure sensor that measures water depth from 0 to 5 meters. It outputs a 4–20 mA current signal and includes the SEN0262 converter board. The sensor sits at the bottom of the cistern.

**DIN rail** — A standardized metal rail used to mount industrial control equipment like contactors, power supplies, and terminal blocks inside enclosures. Makes installation neat and components easy to replace.

**Enclosure (NEMA 4X)** — A weatherproof box that houses all the control electronics. NEMA 4X rating means it's protected against water spray, rain, and corrosion—suitable for outdoor or wet locations.

**ESP32** — A low-cost microcontroller with built-in Wi-Fi and Bluetooth. In this project, the ESP32-DevKitC-32E reads the water level sensor, decides when to run the pump, and controls the relay. It's the "brain" of the system.

**Ferrule** — A small metal sleeve crimped onto the end of a stranded wire. Makes the wire easier to insert into screw terminals and prevents fraying.

**Float switch** — A simple mechanical switch activated by a float that rises and falls with water level. Used here as a backup safety: a normally-closed high-level float in series with the contactor coil will shut off the pump if the cistern overfills, even if the controller fails.

**Flyback diode** — A diode wired across an inductive load (like a relay coil) to suppress the voltage spike that occurs when the coil turns off. Without it, the spike can damage nearby electronics. The stripe on the diode (cathode) points toward the positive terminal.

**Fuse** — A protective device that melts and breaks the circuit if current exceeds a safe level. The 1A fuse on the 24V line protects the low-voltage wiring from shorts.

**Mean Well HDR-15-24 / HDR-15-5** — DIN-rail-mount power supplies that convert 120V or 240V AC to regulated DC. The HDR-15-24 provides 24V for the contactor coil and sensor loop; the HDR-15-5 provides 5V for the ESP32 and relay board.

**Motor overload** — A thermal protection device (often built into the control box) that shuts off the pump motor if it draws too much current or overheats. Protects against burnout from locked rotor or dry-running.

**Opto-isolated relay board** — A relay module where the control circuit and switching circuit are electrically separated by an optocoupler (a chip that uses light internally). This protects the ESP32 from electrical noise and voltage spikes from the relay. The ShillehTek board used here has two channels and triggers from 3.3V or 5V logic.

**Relay** — An electrically operated switch. The relay board in this project switches 24V DC to control the contactor; it's triggered by a low-voltage signal from the ESP32's GPIO pin.

**SEN0262** — DFRobot's current-to-voltage converter board, included with the KIT0139 sensor. It converts the sensor's 4–20 mA signal to 0–3.3V, which the ESP32 can read directly on an ADC pin. The 24V supply powers the sensor loop through this converter.

**Terminal block** — A modular connector that allows multiple wires to be joined together securely. Mounts on a DIN rail and makes wiring organized and easy to troubleshoot.

## Electrical Terms

**4–20 mA** — An industrial standard for transmitting sensor readings as a current signal. 4 mA represents the minimum reading (empty cistern) and 20 mA represents the maximum (full at 5 meters). Current signals are resistant to electrical noise and can travel long distances without losing accuracy.

**240V circuit** — A two-phase electrical circuit that provides 240 volts, used for high-power appliances like well pumps, water heaters, and dryers. It has two hot wires (L1 and L2), a neutral (sometimes), and a ground.

**ADC (analog-to-digital converter)** — A circuit inside the ESP32 that converts a voltage (like 0–3.3V from the sensor converter) into a digital number the microcontroller can process. The ESP32 has several ADC-capable pins (GPIO 34, 35, 36, 39).

**AWG (American Wire Gauge)** — A standard for measuring wire thickness. Lower numbers mean thicker wire. 12 AWG is used for the 240V pump circuit; 18 AWG for low-voltage sensor and signal wiring.

**COM, NO, NC** — Relay terminal labels. COM is the common terminal, NO (normally open) connects to COM only when the relay is energized, and NC (normally closed) connects to COM when the relay is off. This project uses NO so the pump runs only when actively triggered.

**Current sag** — A drop in electrical current. When a submersible pump runs dry, it draws less current because it's no longer doing work against water. The controller detects this current sag to identify a dry-run condition.

**GND (ground)** — The reference point for electrical circuits, typically at 0 volts. All the low-voltage circuits (5V, 24V, sensor) share a common ground so signals are measured correctly.

**GPIO (general-purpose input/output)** — Pins on a microcontroller that can be configured as inputs (to read sensors or buttons) or outputs (to control relays or LEDs). In this project, one GPIO pin drives the relay board.

**IP66, IP68** — Ingress Protection ratings indicating resistance to dust and water. IP68 (the sensor) means it's dust-tight and can be submerged continuously; IP66 (the enclosure) means it's dust-tight and protected against powerful water jets.

**L1, L2, T1, T2** — Terminal labels on the contactor. L1 and L2 are the line (input) terminals from the breaker; T1 and T2 are the load (output) terminals going to the pump. On the HCH8s-25Z, these are numbered 1, 3 (line) and 2, 4 (load).

**Opto-isolated** — A design where circuits are electrically separated using light (an LED and photo-sensor inside a chip). This prevents noise, spikes, or faults in one circuit from damaging another.

**VCC** — The positive supply voltage for a circuit, typically 5V or 3.3V for logic circuits. The relay board's VCC connects to the 5V supply.

**Voltage** — Electrical pressure, measured in volts. This project uses 5V (logic), 24V (contactor coil and sensor), and 240V (pump power).

## Plumbing and Well Terms

**Cistern** — A tank that stores water, often filled by a well pump or rainwater collection. In this project, the cistern is the buffer between the well and the house, and the controller keeps it filled.

**Dry-run (dry-running)** — Operating a pump with no water flowing through it. This is dangerous for submersible pumps because the pumped water normally cools the motor and lubricates the bearings. A dry pump can overheat and fail within seconds.

**Inlet** — Where water enters the cistern from the well pump. The level sensor should be positioned away from the inlet to avoid turbulence that could cause erratic readings.

**Probe** — The sensing element of the level sensor, which sits at the bottom of the cistern. It measures the pressure of the water column above it to determine depth.

**Submersible pump (well pump)** — A pump designed to operate underwater, typically installed deep inside a well. It pushes water up to the surface. This project controls a 240V submersible pump rated up to about 2 HP.

**Water depth / water level** — How deep the water is above the sensor probe, measured in meters or as a percentage of the cistern's usable range. The controller starts the pump at ≤80% and stops it at ≥100%.

## Controller Logic

**Cooldown** — A controller state entered after pumping stops. The pump cannot restart until the cooldown delay expires (typically 15–30 minutes). This prevents rapid cycling, which wears out the pump, and gives the well time to recover.

**DryWellFault** — A controller state indicating the well has run dry. This is a latched fault: the pump is forced off and stays off until manually reset or until the water level recovers above a safe threshold and the cooldown period passes. This is the highest-priority stop condition.

**Firmware** — The software programmed into the ESP32 microcontroller that implements the control logic. For this project, firmware is TBD (to be developed).

**Hysteresis** — The gap between the turn-on and turn-off thresholds. The pump starts at ≤80% and stops at ≥100%, so there's a 20% hysteresis band. This prevents the pump from cycling on and off rapidly when the level hovers near a single setpoint.

**Idle** — The normal resting state when the cistern level is between 80% and 100%. The pump is off, waiting for the level to drop.

**Latched fault** — A fault condition that stays active until explicitly cleared, either by manual reset or by meeting specific recovery conditions. The DryWellFault is latched to prevent the pump from automatically restarting and running dry again.

**Max run-time** — A safety limit on how long the pump can run continuously. If the pump runs longer than this limit without filling the cistern, something is wrong (possibly a dry well or a leak), and the controller stops the pump.

**Preempt** — To take priority over another action. In this controller, stop conditions are always evaluated first and preempt any start command. For example, if the level is low but a dry-well fault is active, the pump won't start.

**Pumping** — The controller state when the well pump is running and filling the cistern. The controller monitors for stop conditions (level ≥100%, max run-time exceeded, or current sag indicating dry-run).

**Restart delay** — The minimum time the controller waits after stopping the pump before allowing it to start again. This gives the well time to recover water and prevents excessive cycling. Typical delays are 15–30 minutes.

**Setpoint** — A threshold value that triggers an action. The LOW setpoint (≤80%) triggers pumping; the HIGH setpoint (≥100%) stops it.

**State machine** — A way of organizing control logic as a set of states (like Idle, Pumping, Cooldown, DryWellFault) with defined transitions between them. Each state has specific behaviors, and the controller moves between states based on sensor readings and timers.

## Documentation

**.dot file** — A plain-text file format used by Graphviz to describe diagrams. The `.dot` files in this project define the wiring and state machine diagrams and are rendered to SVG for display.

**Graphviz** — An open-source tool for creating diagrams from text descriptions. It reads `.dot` files and produces images in formats like SVG or PNG. Used here to generate the wiring diagram and state machine diagram.

**SVG (Scalable Vector Graphics)** — An image format that uses mathematical descriptions of shapes rather than pixels. SVG images stay sharp at any size and can be edited as text. The diagrams in this project are stored as SVG files.
