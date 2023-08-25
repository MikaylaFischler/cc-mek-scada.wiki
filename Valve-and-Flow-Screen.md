<img width="1124" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/3e982515-6162-492b-bcac-b6e6e23a6157">
<img width="842" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/1a97ad9a-a010-45d5-a9c1-966c8d1e7da8">

## Coolant System

### Dynamic Tanks

Dynamic tanks are identified by either `F-#` or `U-#` where F is for facility, U is for unit, and # is the identifier. Facility tanks' identifiers will always count up from 1 starting from the top down to the bottom, whereas unit tanks will have an identifier matching the unit identifier. Unit tanks will always be drawn right next to the row for that particular unit, whereas facility tanks will be listed as early as they can be, based on the facility tank configuration. 

> Note, these facility identifiers will match up to the RTU configuration's `index` field for those particular tanks, so be sure to match the config to where the screen shows the tank should be (e.g. index 1 = `F-1`). For unit tanks, the index will always be 1.

The dynamic tanks on the screen begin with a status tag, similar to other blocks on the main monitor, which are listed in the next section. Below the tag is fill information. This includes the fill percentage and the actual quantity in mB. Below that is the water level, which is a blue-on-gray horizontal bar. Next are two indicators (white is on, gray is off) that show if the tank is allowing itself being filled and/or itself being empty. These line up to the "Fill", "Empty", and "Both" container modes that the dynamic tank has. Both lights are on for both, then the respective lights are on for the other two modes.

> In most situations it is recommended to have the tanks set to "Empty" or "Both". If an event occurs where the supervisor determines it needs to dump in emergency coolant, it will change the tank mode to "Both" if the mode was previously "Fill" in order to get access to the stored water.

#### Dynamic Tank Status Tags

* OFF-LINE (yellow) → dynamic tank disconnected
* NOT FORMED (orange) → dynamic tank not formed
* RTU FAULT (orange) → PPM fault
* ONLINE (green) → connected, but not low fill or full (see below)
* LOW FILL (yellow) → fill percent < 20%
* FULL (green) → fill percent >= 99%

### Coolant Valves

### Coolant Pipes

## Waste Processing

### Supercritical Phase Shifter

#### SPS Status Tags

* OFF-LINE (yellow) → SPS disconnected
* NOT FORMED (orange) → SPS not formed
* RTU FAULT (orange) → PPM fault
* IDLE (green) → process rate is 0
* ACTIVE (green) → process rate is greater than 0