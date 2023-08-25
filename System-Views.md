# System View Screens

## [Main View](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Main-View-Screen)

## [Valve and Flow Monitoring View](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Valve-and-Flow-Screen)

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
