> [!WARNING]
> This page's documentation and screenshots are currently being updated as part of [#680](https://github.com/MikaylaFischler/cc-mek-scada/issues/680). Some information may be inaccurate.

# Supervisory Computer

Documentation for the setup/configurator of the Supervisor be found on the page for the GUI-based [Supervisor Configurator](Supervisor-Configurator) tool.

## Main Features

* Open and closed loop controllers for automatic facility process control
* Induction matrix integration: automatic control mode safeties to SCRAM on high charge and restore once charge gets below the threshold
* Automatic SCRAM both at a facility and unit level based on alarm conditions
* Emergency coolant valve control
* [Turbin' trip](https://www.youtube.com/watch?v=nemYBeT4aQY) handling; one of the most common problems you'll run into
* Waste routing with redstone control of Mekanism tubes
* Estimation of time until 100% damage is reached once a reactor starts taking damage
* Numerous safety alarms to identify system problems
* Extensive annunciator panels reflecting data from the reactors, turbines, boilers and more
* Radiation monitoring with environment detectors

## Table of Contents

1. [Front Panel](#front-panel)
   1. [SVR Tab](#svr-tab)
   1. [PLC Tab](#plc-tab)
   1. [RTU Tab](#rtu-tab)
   1. [CRD Tab](#crd-tab)
   1. [PKT Tab](#pkt-tab)

## Front Panel

> The indicator lights on front panels make use of red vs yellow vs green. If you have a colorblindness, please set that when configuring your device. Details on this can be found [here](Color-Accessibility). Note that any green indicator light will be blue in any colorblind mode.

The supervisor front panel utilizes a tabbed display due to the large amount of devices that connect to the supervisor.

> Note on RTTs below: The largest delay here is the 150ms loop timing of the supervisor that determines the update rate of handling incoming packets. Depending on when exactly pings happen, this should be just around 150ms or less. On loaded multiplayer servers, it can be more. ≤300ms is green, ≤500ms is yellow, and greater than that is red.

### SVR Tab

This is supervisor information, which is not much.

![image](https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/8db6f357-c9f5-48e9-81fc-d488cfeae8d3)

* STATUS: green, currently nothing can turn it red
* HEARTBEAT: 0.3s on 0.3s off if all timings are exact (unlikely): indicates the main loop is running OK
* MODEM: green off if disconnected, green on if connected
  * WD MODEM: if using wired and wireless, this is the wired modem status
  * WL MODEM: if using wired and wireless, this is the wireless modem status

### PLC Tab

This tab lists all the PLCs connected. The number of units is used to determine how many entries are present. There will always be that number of entries present regardless of what is connected, unlike the RTU and PKT tabs.

![image](https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/9a001ceb-69aa-4c23-b87f-b921085939e5)

* UNIT X: indicates which reactor unit this PLC is for
* LINK: green on if PLC is connected, off if not
* @ ___: PLC computer ID or '---' if disconnected
* FW: PLC's firmware version
* RTT: round trip time between the supervisor and the PLC

### RTU Tab

This lists all currently connected RTUs, utilizing a scroll box to go through the list when lots of devices are connected. When a device disconnects, it is removed from the list. Items at the end of the list are those most recently connected.

![image](https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/dc0fea10-debb-4e39-94d7-9e46c56a71c1)

* @ C ___: RTU computer ID
* UNITS: number of (non-virtual, aka successfully initialized) RTU units on the connected RTU gateway
* FW: RTU's firmware version
* RTT: round trip time between the supervisor and the RTU

### CRD Tab

This gives information for the coordinator. There can only be one of these, so one entry is always present. A 'CONNECTED' indicator indicates if it is connected.

![image](https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/20ccaddc-97ef-497c-bcf2-8c1d39d79f66)

* COMPUTER ___: coordinator computer ID or '---' if disconnected
* FW: coordinator's firmware version
* RTT: round trip time between the supervisor and the coordinator

### PKT Tab

This lists all currently connected pocket computers, utilizing a scroll box to go through the list when lots of devices are connected. When a device disconnects, it is removed from the list. Items at the end of the list are those most recently connected.

![image](https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/0fbc335e-7dc4-42aa-8d56-1f77e465523b)

* @ C ___: pocket computer ID
* FW: pocket computer's firmware version
* RTT: round trip time between the supervisor and the pocket computer
