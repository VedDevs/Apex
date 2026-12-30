# Apex 

A scratch-built, modular **500 g CanSat** featuring a custom dual-deck **5×6 cm perfboard avionics stack**, multi-bus telemetry/logging, and a hand-calculated parachute recovery system.

---

## Overview

**Apex** is designed around simplicity, serviceability, and tight internal volume constraints without relying on a 3D printer or commercial PCB fab.

* **Target Mass:** 500 g
* **Avionics Form Factor:** Dual 5×6 cm perfboards inside a 9 cm stacked bay
* **Enclosure / Mounting:** Custom 3-shelf chipboard/cardboard rack (boards slide in like removable decks, eliminating screw standoffs while insulating underside solder joints)
* **Telemetry & Recovery:** Long-range LoRa link, GPS tracking, onboard SD card logging, and calculated parachute descent

---

## Hardware Architecture

| Bus / Interface | Module | Function |
| :--- | :--- | :--- |
| **I²C** | MPU-6050 | 6-axis IMU (acceleration & gyro) |
| **I²C** | BMP280 (or BMP180) | Barometric pressure & altitude |
| **I²C / Digital** | DHT11 | Temperature & humidity |
| **UART** | NEO-6M | GPS positioning |
| **SPI** | LoRa | Wireless ground telemetry |
| **SPI** | MicroSD Card Reader | Onboard flight data logging |

### Mechanical & Board Notes
* **Modular Headers:** Female header strips allow individual sensors and modules to be swapped or debugged without desoldering.
* **Custom Rack:** The horizontal shelves act as both mechanical guides and electrical insulation between boards.
* **Wire Routing:** Back-side jumper routing and pass-through notches keep power and antenna lines clean across decks.

---

## Parachute & Recovery Calculations

Using the terminal velocity drag balance:

$$mg = \frac{1}{2} \rho v_t^2 C_d A \implies v_t = \sqrt{\frac{2mg}{\rho C_d A}}$$

* **Assumed Mass ($m$):** 500 g (0.5 kg)
* **Parachute Area ($A$):** ~0.37 m² (annular geometry)
* **Calculated Terminal Velocity ($v_t$):** ~5.11 m/s

---

## Build Progress

- [x] Hand-calculate parachute area and terminal velocity for 500 g mass
- [x] Map sensor buses (I²C, UART, SPI), power rails, and 9 cm bay dimensions
- [x] Cut two 5×6 cm perfboards, solder female headers, and route jumpers
- [x] Build custom 3-shelf chipboard/cardboard internal rack
- [ ] Run continuity & VCC-to-GND short-circuit checks on bare boards
- [ ] Verify 3.3 V / 5 V power rails before seating sensors
- [ ] Cut pass-through notches for inter-deck wiring & add front board retainers
- [ ] Bench-test each bus individually (I²C scanner, UART GPS stream, SPI SD + LoRa)
- [ ] Dummy-weight (500 g) parachute drop test to verify ~5.11 m/s descent
- [ ] Full integration & flight test

---

## Safety & Pre-Flight Checklist

1. **Always check continuity** between VCC and GND before applying power to a newly soldered perfboard.
2. **Confirm logic levels (3.3 V vs. 5 V)** on each header rail before inserting sensors like BMP280 or LoRa.
3. **Static pressure vents:** Ensure the outer CanSat shell has vent holes near the barometer shelf so the BMP280 tracks ambient altitude accurately.
4. **Secure boards & shock cord:** Add removable tape/retainers across the rack front and reinforce upper side walls before drop or launch testing.

---

## License

Open-source hardware/documentation — feel free to fork, build, and adapt.
