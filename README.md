# CanSat

A 500g CanSat comprising a bespoke 5x6cm dual perf-board avionics assembly, multi-bus telemetry and data-logging facilities, and a manually-derived parachute deployment system.

## Overview

Apex does not utilise 3D printing or commercial PCB production facilities.

- Mass: 500g
- Avionics: Two 5x6cm perf-boards within a 9cm stacked bay
- Rack: Custom 3-tier chipboard/cardboard rack (boards slide in; no screw stand-offs; bottom-board solder connections protected)
- Telemetry & Recovery: Long-range LoRa, GPS, SD-card data-logging, and computed parachute deployment

## Hardware

| Bus/Interface | Module | Function |
| :--- | :--- | :--- |
| I²C | MPU-6050 | 6-axis accelerometer/gyroscope |
| I²C | BMP280 (or BMP180) | Barometric pressure & height |
| I²C/Digital | DHT11 | Temperature & relative humidity |
| UART | NEO-6M | GPS |
| SPI | LoRa | Ground telemetry |
| SPI | Micro-SD Card Reader | Data-logging (for flight) |

### Notes

Female headers allow plugging in and testing individual sensors without desoldering. The 3-tier rack provides physical and electrical separation between perf-boards. Jumper wires and notches in the rack organise power and antenna cabling between tiers.

## Parachute

$$mg = \frac{1}{2}\rho v_t^2 C_d A \rightarrow v_t = \sqrt{\frac{2mg}{\rho C_d A}}$$

- Mass ($m$): 500g (0.5kg)
- Parachute area ($A$): ≈ 0.37m² (annular shape)
- Calculated terminal velocity ($v_t$): ≈ 5.11 m/s

## Progress

- [x] Determined parachute area and terminal velocity (for 500g mass).
- [x] Identified I²C, UART, and SPI interfaces, power supplies, and 9cm bay size.
- [x] Cut two 5x6cm perf-boards, soldered female headers, and routed jumper wires.
- [x] Constructed a 3-tier chipboard/cardboard rack.
- [ ] Performed continuity and VCC-GND short-circuit tests on the perf-boards.
- [ ] Checked 3.3V and 5V power supplies prior to fitting sensors (e.g., BMP280, LoRa).
- [ ] Cut notches in the rack for cabling between tiers and fitted front-board retainers.
- [ ] Individually tested I²C, UART (GPS), and SPI (SD+LoRa) interfaces.
- [ ] Performed a dummy-loaded (500g) parachute drop test to confirm ≈ 5.11 m/s terminal velocity.
- [ ] Completed assembly and performed flight testing.

## Safety

- Prior to powering a freshly-soldered perf-board, check continuity between VCC and GND.
- Prior to fitting sensors (e.g., BMP280, LoRa), confirm 3.3V and/or 5V supplies on the appropriate header rails.
- Ensure vent holes on the external CanSat casing near the barometer tier so the BMP280 reads outside air height.
- Secure the rack and attach a shock cord: apply cross-wise tape/retainers at the front and strengthen the top of the side walls before drop/flight testing.

## License

Apex hardware and documentation are open-source; fork, construct, and modify freely.
