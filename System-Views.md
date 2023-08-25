# System View Screens

## Main View

### Title Bar

The left of the bar is the trip time to the supervisor. This should be in the low single or double digit milliseconds unless the server is very overloaded. The right of the bar shows the current server time and date.

<img width="1073" alt="image" src="https://user-images.githubusercontent.com/2926271/222629164-51b9d8b3-63ad-46ca-b086-71390203aabd.png">

### Unit Overview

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

#### Reactor Status Tags

* PLC OFF-LINE (yellow) → reactor PLC disconnected
* NOT FORMED (orange) → reactor not formed
* PLC FAULT (orange) → PPM fault on the reactor PLC
* DISABLED (gray) → reactor disabled, RPS not tripped or tripped manual
* ACTIVE (green) → reactor is running
* SCRAMMED (red) → RPS tripped
* FORCE DISABLED (red) → on servers with meltdowns disabled, the reactor is "force disabled" on meltdown

#### Boiler Status Tags

* OFF-LINE (yellow) → boiler disconnected
* NOT FORMED (orange) → boiler not formed
* RTU FAULT (orange) → PPM fault
* IDLE (gray) → boil rate zero
* ACTIVE (green) → boil rate non-zero

#### Turbine Status Tags

* OFF-LINE (yellow) → turbine disconnected
* NOT FORMED (orange) → turbine not formed
* RTU FAULT (orange) → PPM fault
* IDLE (gray) → flow rate < 100 mB/t
* ACTIVE (green) → flow rate ≥ 100 mB/t
* TRIP (red) → turbine trip (here this only means energy fill is ≥ 99%)

### Facility and Process Control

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

### Facility Waste Production

<img width="417" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/578c0896-3db7-4ba2-b1b5-ced8a6fad80a">
<img width="417" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/d0e7f752-0386-43f4-a664-b54427ffddff">

This interface controls all the units set to automatic waste mode. 3 waste products are available for production, in addition to enabling the option of "Pu Fallback". When set to Polonium or Antimatter with this option enabled, if the combined production rate of the connected SNAs for any given unit is insufficient to process the waste output of that unit, the system will switch to Plutonium production. This likely will only occur at night, but depending on your setup and conditions, storms may also cause the system to fallback to Plutonium. The main use case for this is to avoid waste buildup in pipes, but it's also a way to balance different waste product production with the day/night cycle.

#### Waste Status Tags

* PLUTONIUM (green) → plutonium production active
* POLONIUM (cyan) → polonium production active
* ANTI MATTER (purple) → anti-matter production active

#### Indicators

* **Fallback Active**: [white] Plutonium fallback is active, production has been switched temporarily to plutonium
* Plutonium Rate: Plutonium production rate, which is always the burn rate of units assigned to plutonium divided by 10
* Polonium Rate: Polonium production rate, which is always the burn rate of units assigned to polonium or antimatter divided by 10
* Antimatter Rate: Reported production rate from the SPS, converted to microbuckets per tick
* Linked SNAs: Total number of solar neutron activators connected to the system

### Induction Matrix

<img width="333" alt="image" src="https://user-images.githubusercontent.com/2926271/221395840-fae5485a-21a5-48ce-8cf1-aede4b44c375.png">

Most fields here are self-explanatory by their labels. Average charge is over 3 samples, and average inflow/outflows are over 6 samples. The tall vertical bar is charge, then the 'I' bar is input rate capacity and the 'O' bar is output rate capacity.

#### Induction Matrix Status Tags

* OFF-LINE (yellow) → matrix disconnected
* NOT FORMED (orange) → matrix not formed
* RTU FAULT (orange) → PPM fault
* ONLINE (green) → matrix connected, charge OK
* LOW CHARGE (yellow) → charge level low (≤ 1%)
* HIGH CHARGE (red) → charge level high (≥ 99%)

## Valve and Flow Monitoring View

<img width="1124" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/3e982515-6162-492b-bcac-b6e6e23a6157">


## Unit Detail Views

<img width="574" alt="image" src="https://user-images.githubusercontent.com/2926271/221396459-07513778-b4da-4733-9143-a804a411f56c.png">

The unit detail views show the majority of reactor unit information. For details on the annunciator panel sections, see the [unit annunciator panel page](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Annunciator-Panels#unit-annunciator-panels). For details on the alarms panel, see the [alarms page](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Alarms#alarm-panel).

### Core Map

<img width="172" alt="image" src="https://user-images.githubusercontent.com/2926271/221396484-314f6701-f7ea-4fdc-b785-f0d9676c1db7.png">

The reactor core map is mostly there because it looks cool (well, because actual nuclear power plants have them). The shape will match the width/length of the reactor, but the location of fuel assemblies just assumes an optimal layout is used. Colors are defined as follows:
* ≤ 300K = GRAY
* ≤ 350K = BLUE
* < 600K = GREEN
* < 1000K = YELLOW
* < 1200K = ORANGE
* < 1300K = RED
* ≥ 1300K = PINK

### Unit Status Messages

<img width="285" alt="image" src="https://user-images.githubusercontent.com/2926271/221396706-43e42f7e-dc87-4887-a3ec-86b3aff772ee.png">

For all unit status messages, see the status message page.

### Details and Control Panel

<img width="500" alt="image" src="https://user-images.githubusercontent.com/2926271/221396741-38091b0b-38a5-4546-85d0-52157581e1ce.png">
<img width="500" alt="image" src="https://user-images.githubusercontent.com/2926271/221396806-41892090-e295-4468-bcaa-cd7aa47721c8.png">

This region includes reactor status information and controls. The four bars to the left are the fuel fill, coolant fill, heated coolant fill, and waste fill percentages (from left to right). The commanded burn rate (set burn rate) and burn rate (actual burn rate, which is 0 if inactive) are shown separately. If an environment detector is connected and assigned to this unit, the radiation level is shown here.

<img width="129" alt="image" src="https://user-images.githubusercontent.com/2926271/222629345-37dca190-cbd9-4ee0-8f72-54b4bfb3eb60.png">

Note that with water cooled reactors, the coolant bar is blue instead of the light blue used for sodium. If heated coolant is present, white will show for steam and orange for superheated sodium.

When set to manual control (in auto control assignment), the burn rate can be set manually by the operator using the spinbox control then pressing SET.

<img width="500" alt="image" src="https://user-images.githubusercontent.com/2926271/221396809-f92bf634-fab9-4848-8479-a43b0e91821b.png">

The START and RESET buttons enable/disable depending on state. For example, if the reactor is running or in auto control, the start button is disabled (cannot be pressed, turns gray). If the RPS is tripped, the RESET button is enabled (can be pressed). The SCRAM and ACK buttons can always be pressed. SCRAM will trigger a manual RPS trip. ACK will acknowledge (mute) all [alarms](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Alarms) for just this unit.

### Auto Control Assignment

<img width="142" alt="image" src="https://user-images.githubusercontent.com/2926271/221397090-a5fb3f1d-dd25-4f4f-9e2d-c11bd373daf2.png">

This panel is used to assign a unit to auto control groups. "Manual" allows for manual control of start/stop and the burn rate. All other modes lock out that operation and allow for auto process control of this unit. Press SET to change this mode, but this cannot be done if the reactor is actively running in auto mode. "Prio. Group" shows the acknowledged state of the control, which means it shows what the supervisor thinks its assignment is. "Ready" indicates if all unit devices are ready for auto control (not tripped, online, not faulted, has builds, has statuses, etc). "Standby" blinks white if the reactor is not active at the moment but it is part of a running process control loop.

### Waste Processing Routing

<img width="333" alt="image" src="https://user-images.githubusercontent.com/2926271/221397212-c12267d7-6df5-4dd7-9e10-d91599e8b19c.png">

Depending on redstone connections, this allows routing reactor waste to different production systems.

* Auto: Control production through the facility waste control interface
* Pu: Plutonium pellet production
* Po: Polonium pellet production
* AM: Antimatter production
