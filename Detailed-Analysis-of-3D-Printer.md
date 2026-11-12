# Electricity consumption of each component:

| Component | Voltage | Approx.power |
| :--- | :--- | :-- |
| Arduino/Control board | 5-12V | 2-5W |
| NEMA 17 stepper motor (X-axis) | 12-24V | 5-10W |
| NEMA 17 stepper motor (Y-axis) | 12-24V | 5-10W |
| NEMA 17 stepper motor (Z-axis) | 12-24V | 5-10W |
| Extruder stepper motor | 12-24V | 5-10W |
| Hotend heating cartridge | 12-24V | 30-40W |
| Hotend thermistor | Low voltage | Negligible |
| Cooling fan | 12-24V | 1-3W |
| Heat-break fan | 12-24V | 1-2W |
| 12864 LCD display | 5V | 0.5-1W |
| MicroSD card module | 3.3-5V | 0.1-0.5W |
| Endstop switches | 3.3-5V | Negligible |
| X-axis endstop | 3.3-5V | Negligible |
| Y-axis endstop | 3.3-5V | Negligible |
| Z-axis endstop | 3.3-5V | Negligible |
| Power supply losses | Depends on PSU | 5-10% of total electricity consumed |


# Power consumption of each component:

| Component group | Estimated power |
| :--- | :--- |
| Five stepper motors | 30-50W |
| Hotend heater | 30-40W |
| Control Bed | 5-10W |
| Two fans | 2-5W |
| Sensors and endstops | Negligible |
| **Total** | 77-105W |

# Electricity consumption options for heated bed:

| Factors | **12V** | **24V** |
| :--- | :--- | :--- |
| Current requirement | Higher | Lower |
| Heating performance | Slower at same resistance | Faster at same resistance |
| Wiring losses | Higher at same power and wire size | Lower at same power and wire size |
| Motor operation | Suitable | Suitable with compatible drivers |
| Printer suitability | Good | Better |

## Our preference:
 We prefer 24V as it is more time efficient and wastage of resources decrease when compared to 12V. 
 If the power load is 120W,
 At 12V, 10A current is required. 
 whereas at 24V, 5A current is required (i.e Half the current which saves current).


