# Parts List

Prices checked December 9, 2026, before shipping and tax. Nothing has been purchased.

| # | Part | Qty | Key spec | What it does | Price / where |
|---|---|---|---|---|---|
| 1 | [DFRobot Gravity submersible level sensor (KIT0139)](https://www.dfrobot.com/product-1863.html) | 1 | 0–5 m, IP68, 4–20 mA, 12–36V power, converter included | Sits at the bottom of the cistern and senses how deep the water is | $43.90 + shipping, DFRobot |
| 2 | [Espressif ESP32-DevKitC-32E](https://www.digikey.com/en/products/result?keywords=ESP32-DevKitC-32E) | 1 | ESP32-WROOM-32E, Wi-Fi + Bluetooth | The small computer that reads the water level and decides when the pump runs | $10.00, DigiKey |
| 3 | [ShillehTek 2-channel 5V relay module](https://shillehtek.com/products/2-channel-5v-relay-module?variant=50798327595295) | 1 | Opto-isolated, 3.3V/5V trigger | A switch the computer flips to turn the contactor's 24V on and off, keeping the computer safely separated | $6.25, ShillehTek |
| 4 | [Hofwgele HCH8s-25Z 2-pole contactor](https://www.amazon.com/dp/B0C24RZ5JP) | 1 | 25A, 24V DC coil, DIN rail | The heavy-duty switch that actually connects 240V power to the pump | $14.50, Amazon |
| 5 | [Mean Well HDR-15-24](https://www.amazon.com/dp/B084WMNNK3) | 1 | 24V, 0.63A, DIN rail | Turns house power into the 24V that switches the contactor on | $10.51, Amazon |
| 6 | [Mean Well HDR-15-5](https://www.amazon.com/dp/B06XWQSJGW) | 1 | 5V, 2.4A, DIN rail | Turns house power into the 5V that runs the computer and relay board | $9.46, Amazon |
| 7 | [Altelix 10x8x6 NEMA 4X DIN-rail enclosure](https://nemasupply.com/products/altelix-10x8x8-fiberglass-weatherproof-nema-4x-enclosure-with-quick-release-latches-copy-1?variant=51912171651353) (cheaper option: [Altelix 10x8x6 NEMA 4X, no rails](https://www.amazon.com/dp/B079HG77S6), $74.99) | 1 | Fiberglass, IP66, 2 DIN rails included | The weatherproof box everything mounts in | $149.99, Nema Supply |
| 8 | [Square D Homeline HOM220CP 20A 2-pole breaker](https://www.amazon.com/dp/B00002N7N2) | 1 | 20A, 120/240V; must match your panel brand and pump amps | Cuts the power if too much current flows, protecting wires and pump | $18.24, Amazon |
| 9 | [Franklin 2801084915 control box, 1 HP 230V](https://www.supplyhouse.com/Little-Giant-2801084915-Standard-Submersible-Motor-Control-Box-1-HP-230V-1-Phase) | 1 | 3-wire motors; check your pump first | Starts the pump motor and shuts it off if it overheats or strains | $152.00, SupplyHouse |
| 10 | [Nxtop 10 m cable float switch](https://www.amazon.com/dp/B07LBX8VL1) | 1 | NO + NC contacts; use NC in series with the coil | A backup that shuts the pump off if the water gets too high, even if the computer fails | $16.99, Amazon |
| 11 | [Eoppen inline fuse holder + fuse kit](https://www.amazon.com/dp/B0DSBT9FL6) | 1 set | Includes 1A fuses | Blows to protect the 24V wiring if something shorts | $9.99, Amazon |
| 12 | [ASEMI 1N4007 diodes, 100 pcs](https://www.amazon.com/dp/B08148QJCK) | 1 pack | 1A, 1000V | Soaks up the voltage spike when the contactor turns off so it doesn't damage the relay | $3.99, Amazon |
| 13 | [EDGELEC 10K resistors](https://www.amazon.com/dp/B07HDGX5LM) and [EDGELEC 20K resistors](https://www.amazon.com/dp/B07HDGCGB3) | 1 pack each | 1/4W, 1% metal film | Scales the sensor's signal down so it's safe for the computer to read | $5.49 each, Amazon |
| 14 | [Southwire 12/2 UF-B with ground, 50 ft](https://www.amazon.com/dp/B000VHDRDO) | 1 roll | 12 AWG, 600V, direct burial | Carries the high-power electricity from the breaker through the contactor to the pump | $68.95, Amazon |
| 15 | [FPC 18/4 low-voltage cable, 50 ft](https://www.amazon.com/dp/B01MTCGJDQ) | 1 roll | 18 AWG, 4-conductor | Thin wires for the low-voltage signals and the sensor run | $32.97, Amazon |
| 16 | [Erayco DIN terminal block kit](https://www.amazon.com/dp/B0HDB9582X), [YUWEIC ferrule kit with crimper](https://www.amazon.com/dp/B0GVQDR6KK), [NineLeaf cable glands, 20-pack](https://www.amazon.com/dp/B08DR3N6XF) | 1 each | Terminal kit includes 2 ground blocks | Tidy, secure connection points and watertight holes for wires entering the box | $22.99 + $16.99 + $9.99, Amazon |

**Totals** (priced items, before shipping and tax):
- $608.69 with the Altelix DIN-rail enclosure
- $533.69 with the cheaper enclosure (add a DIN rail)
- $456.69 without the control box, if the pump already has one
