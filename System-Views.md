# System View Screens

## Main View

### Unit Overview

<img width="841" alt="image" src="https://user-images.githubusercontent.com/2926271/221394734-56089e71-15fc-4ede-a530-1759c0178be4.png">

The top left block in the unit overview is the reactor status. This include the status tag, core temperature, burn rate, and heating rate. Four horizontal bars show fuel fill, cooled coolant fill, heated coolant fill, and waste fill percentages (from top to bottom).

If boilers are in use, the boiler block connects to the reactor and shows its status tag, internal temperature, and boil rate. Four vertical bars show heated coolant fill, water fill, steam fill, and cooled coolant fill (from left to right).

The final block(s) to the right are for the turbines, which show their status tag, power generation rate, and flow rate. A vertical bar shows the steam fill percentage.

<img width="748" alt="image" src="https://user-images.githubusercontent.com/2926271/221394890-17429b82-fad5-4b75-9f2f-f36bc13ad24f.png">

This display dynamically scales based on the number of boilers and turbines. The system in general supports a maximum of 2 boilers and 3 turbines, which is the amount of those required to run a max size reactor at the maximum safe burn rate. Examples of water cooled reactors are shown below.

<img width="904" alt="image" src="https://user-images.githubusercontent.com/2926271/221394934-574700af-3f79-4c20-a5ed-defbf36ec8f8.png">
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

<img width="265" alt="image" src="https://user-images.githubusercontent.com/2926271/221395747-80206d35-4adf-41a7-8451-77f5b1e9db17.png">

Facility level SCRAM and alarm ACK (ack all alarms for all units) are to the left of the process controls, above the [facility annunciator](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Annunciator-Panels#facility-annunciator-panel). Facility radiation is displayed below, and the count of all connected RTUs is displayed next to that.

<img width="751" alt="image" src="https://user-images.githubusercontent.com/2926271/221395739-1f54eaa4-305e-4356-a85c-4c74033837b9.png">

The three control target controls are at the top left of the process control. The burn target is a target burn rate that will be split amongst all the assigned units. The total burn rate of all assigned units is shown in the indicator in brown. The charge target is the induction matrix charge level in MFE to attempt to maintain with process control. The current charge of the induction matrix is shown in the indicator in brown. The generation target is the total induction matrix input rate to attempt to maintain. The current induction matrix input is shown in the indicator in brown. The selector for which mode is next to the burn target control.

* Monitored Max Burn: Run all assigned units at their burn limit. This provides the advantage over manual control of including auto SCRAM safety checks ("Monitored").
* Combined Burn Rate: Use all assigned units to attempt to meet the Burn Target.
* Charge Level: Use all assigned units to attempt to maintain the Charge Target.
* Generation Rate: Use all assigned units to attempt to maintain the Generation Target.

All unit limits are below the mode selector. The current burn rates of the units is shown in brown. Unit status indicators are shown to the right, including the ready state (all unit devices are online, OK, not tripped, have builds, have statuses, etc) and the degraded state (unit devices faulted, disconnected, etc).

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

## Unit Detail Views
