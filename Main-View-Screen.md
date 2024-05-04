# Main View Screen

> [!TIP]
> The indicator lights in this project make extensive use of red vs yellow vs green. If you have a colorblindness, please set that when configuring your device. Details on this can be found [here](Color-Accessibility). Note that any green indicator light will be blue in any colorblind mode.

## Table of Contents

1. [Title Bar](#title-bar)
2. [Unit Overview](#unit-overview)
   1. [Reactor Status Tags](#reactor-status-tags)
   2. [Boiler Status Tags](#boiler-status-tags)
   3. [Turbine Status Tags](#turbine-status-tags)
3. [Facility and Process Control](#facility-and-process-control)
4. [Facility Waste Production](#facility-waste-production)
   1. [Waste Status Tags](#waste-status-tags)
   2. [Indicators](#indicators)
5. [Induction Matrix](#induction-matrix)
   1. [Induction Matrix Status Tags](#induction-matrix-status-tags)

## Title Bar

The left of the bar is the trip time to the supervisor. This should be in the low single or double digit milliseconds unless the server is very overloaded. The right of the bar shows the current server time and date.

<img width="1073" alt="image" src="https://user-images.githubusercontent.com/2926271/222629164-51b9d8b3-63ad-46ca-b086-71390203aabd.png">

## Unit Overview

<img width="841" alt="image" src="https://user-images.githubusercontent.com/2926271/221394734-56089e71-15fc-4ede-a530-1759c0178be4.png">

The top left block in the unit overview is the reactor status. This include the status tag, core temperature, burn rate, and heating rate. Four horizontal bars show fuel fill, cooled coolant fill, heated coolant fill, and waste fill percentages (from top to bottom).

If boilers are in use, the boiler block connects to the reactor and shows its status tag, internal temperature, and boil rate. Four vertical bars show heated coolant fill, water fill, steam fill, and cooled coolant fill (from left to right).

The final block(s) to the right are for the turbines, which show their status tag, power generation rate, and flow rate. A vertical bar shows the steam fill percentage, and on v0.12.2+ of the coordinator, there is also a bar that shows the current energy fill of the turbine. This would give advance warning of a potential turbine trip (see below).

<img width="400" alt="image" src="https://user-images.githubusercontent.com/2926271/222978418-c889986a-ca22-44fd-9a01-53117a99c525.png">

Note that for water cooled reactors, the coolant will appear as blue instead of the light blue used for sodium in most examples here. If heated coolant is present, white will show for steam and orange for superheated sodium.

![image](https://user-images.githubusercontent.com/2926271/222629094-4d1efbea-d0b2-4f9a-b0d1-aed529e206b6.png)

This display dynamically scales based on the number of boilers and turbines. The system in general supports a maximum of 2 boilers and 3 turbines, which is the amount of those required to run a max size reactor at the maximum safe burn rate. Examples of water cooled reactors are shown below.

<img width="748" alt="image" src="https://user-images.githubusercontent.com/2926271/221394890-17429b82-fad5-4b75-9f2f-f36bc13ad24f.png">

<img width="905" alt="image" src="https://user-images.githubusercontent.com/2926271/221394936-fb27a4f9-9002-487a-b305-ff6d076cfecc.png">

### Reactor Status Tags

* PLC OFF-LINE (yellow) → reactor PLC disconnected
* NOT FORMED (orange) → reactor not formed
* PLC FAULT (orange) → PPM fault on the reactor PLC
* DISABLED (gray) → reactor disabled, RPS not tripped or tripped manual
* ACTIVE (green) → reactor is running
* SCRAMMED (red) → RPS tripped
* FORCE DISABLED (red) → on servers with meltdowns disabled, the reactor is "force disabled" on meltdown

### Boiler Status Tags

* OFF-LINE (yellow) → boiler disconnected
* NOT FORMED (orange) → boiler not formed
* RTU FAULT (orange) → PPM fault
* IDLE (gray) → boil rate zero
* ACTIVE (green) → boil rate non-zero

### Turbine Status Tags

* OFF-LINE (yellow) → turbine disconnected
* NOT FORMED (orange) → turbine not formed
* RTU FAULT (orange) → PPM fault
* IDLE (gray) → flow rate < 100 mB/t
* ACTIVE (green) → flow rate ≥ 100 mB/t
* TRIP (red) → turbine trip (here this only means energy fill is ≥ 99%)

## Facility and Process Control

<img width="324" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/6e6ca58a-90ed-4659-850c-eb5f4daf33db">

Facility level SCRAM and alarm ACK (ack all alarms for all units) are to the left of the process controls, above the [facility annunciator](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Annunciator-Panels#facility-annunciator-panel). Facility radiation is displayed below, and the count of all connected RTUs is displayed next to that.

<img width="938" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/60a1f53b-0890-49e8-b08d-671e89f28aaf">

The three control target controls are at the top left of the process control. The burn target is a target burn rate that will be split amongst all the assigned units. The total burn rate of all assigned units is shown in the indicator in brown. The charge target is the induction matrix charge level in MFE to attempt to maintain with process control. The current charge of the induction matrix is shown in the indicator in brown. The generation target is the total induction matrix input rate to attempt to maintain. The current induction matrix input is shown in the indicator in brown. The selector for which mode is next to the burn target control.

* Monitored Max Burn: Run all assigned units at their burn limit. This provides the advantage over manual control of including auto SCRAM safety checks ("Monitored").
* Combined Burn Rate: Use all assigned units to attempt to meet the Burn Target.
* Charge Level: Use all assigned units to attempt to maintain the Charge Target.
* Generation Rate: Use all assigned units to attempt to maintain the Generation Target.

All unit limits are below the mode selector. The current burn rates of the units is shown in brown. Unit status indicators are shown to the right, including the ready state (all unit devices are online, OK, not tripped, have builds, have statuses, etc) and the degraded state (unit devices faulted, disconnected, etc).

Above the unit statuses are the waste modes for each unit. "Auto" lights up white if the unit is set to auto waste mode, and is off otherwise. To the right of that is the waste mode: Pu for plutonium, Po for polonium, and AM for anti-matter.

## Facility Waste Production

<img width="417" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/578c0896-3db7-4ba2-b1b5-ced8a6fad80a">
<img width="417" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/d0e7f752-0386-43f4-a664-b54427ffddff">

This interface controls all the units set to automatic waste mode. 3 waste products are available for production, in addition to enabling the option of "Pu Fallback". When set to Polonium or Antimatter with this option enabled, if the combined production rate of the connected SNAs for any given unit is insufficient to process the waste output of that unit, the system will switch to Plutonium production. This likely will only occur at night, but depending on your setup and conditions, storms may also cause the system to fallback to Plutonium. The main use case for this is to avoid waste buildup in pipes, but it's also a way to balance different waste product production with the day/night cycle.

### Waste Status Tags

* PLUTONIUM (green) → plutonium production active
* POLONIUM (cyan) → polonium production active
* ANTI MATTER (purple) → anti-matter production active

### Indicators

* **Fallback Active**: [white] Plutonium fallback is active, production has been switched temporarily to plutonium
* Plutonium Rate: Plutonium production rate, which is always the burn rate of units assigned to plutonium divided by 10
* Polonium Rate: Polonium production rate, which is always the burn rate of units assigned to polonium or antimatter divided by 10
* Antimatter Rate: Reported production rate from the SPS, converted to microbuckets per tick
* Linked SNAs: Total number of solar neutron activators connected to the system

## Induction Matrix

<img width="333" alt="image" src="https://user-images.githubusercontent.com/2926271/221395840-fae5485a-21a5-48ce-8cf1-aede4b44c375.png">

Most fields here are self-explanatory by their labels. Average charge is over 3 samples, and average inflow/outflows are over 6 samples. The tall vertical bar is charge, then the 'I' bar is input rate capacity and the 'O' bar is output rate capacity.

### Induction Matrix Status Tags

* OFF-LINE (yellow) → matrix disconnected
* NOT FORMED (orange) → matrix not formed
* RTU FAULT (orange) → PPM fault
* ONLINE (green) → matrix connected, charge OK
* LOW CHARGE (yellow) → charge level low (≤ 1%)
* HIGH CHARGE (red) → charge level high (≥ 99%)