# Coordinator Computer

The Coordinator computer provides the main GUIs to coordinate control of the fission reactor facility. It utilizes a multitude of monitors, the setup of which are described in the [Coordinator displays](System-Setup#coordinator-displays) section of the setup guide.

Documentation for the setup/configurator of the Coordinator be found on the page for the GUI-based [Coordinator Configurator](Coordinator-Configurator) tool.

## Main Features

* View status of all connected reactors and other supported machines
* Provide a diagram of coolant and waste flows in addition to production rates
* Provide a centralized interface to command the Supervisor's operations for either manual system control or automatic system control
* Play alarm audio tones and provide an interface to acknowledge (silence) alarms
* Show an extensive set of status indicators to quickly identify transients in the system, color coded for severity

## Table of Contents

1. [Front Panel](#front-panel)
   1. [CRD Tab](#crd-tab)
      1. [System Status](#system-status)
      1. [Additional Peripherals](#additional-peripherals)
      1. [Hardware Labels](#hardware-labels)
   1. [PKT Tab](#pkt-tab)

## Front Panel

> [!NOTE]
> You can put the front panel on a monitor by following [these instructions](Monitor-Front-Panel).

> [!TIP]
> The indicator lights on front panels make use of red vs yellow vs green. If you have a colorblindness, please set that when configuring your device. Details on this can be found [here](Color-Accessibility). Note that any green indicator light will be blue in any colorblind mode.

> [!IMPORTANT]
> For round trip times (RTTs), the largest delay component is the 500ms loop timing of the Coordinator that determines the update rate of handling incoming packets. Depending on when exactly pings happen, this should be just around 500ms or less. On loaded multiplayer servers, it can be more. ≤1000ms is green, ≤1500ms is yellow, and greater than that is red.

### CRD Tab

This provides overview information of the status of the Coordinator computer.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/b834fed6-9ee5-4da8-b173-757c1a24c316" />

#### System Status

- `STATUS`: green if the monitors, speakers, and comms modem(s) are connected and all co-routines are running, red otherwise
- `HEARTBEAT`: 0.5s on 0.5s off if all timings are exact (unlikely): indicates the main loop is running OK
- `MODEM`: green off if disconnected, yellow if no link is detected, green on if connected
  - `WD MODEM`: if using wired and wireless, this is the wired modem status
  - `WL MODEM`: if using wired and wireless, this is the wireless modem status
- `NETWORK`: gray for no connection (always gray if networking is disabled), red if Supervisor connection denied generically, yellow if Supervisor connection denied for collision, orange for version mismatch, green for successful link with the Supervisor
- `RT ...`: [co]routine thread statuses. green on if running, green off if not (thread stopped)
  - `RT MAIN`: main loop event handling thread
  - `RT RENDER`: main render task handling thread

#### Additional Peripherals

- `SPEAKER`: green off if the speaker is disconnected, green on if it is connected
- `MAIN MONITOR`: green off if main monitor is disconnected, red if the display isn't rendered, green on if it is connected
- `FLOW MONITOR`: green off if flow monitor is disconnected, red if the display isn't rendered, green on if it is connected
- `UNIT X MONITOR`: green off if unit #X monitor is disconnected, red if the display isn't rendered, green on if it is connected

#### Hardware Labels

- `FW`: PLC firmware version
- `NT`: [network] communication protocol version
- `SN`: "serial number", the 3 digit computer ID followed by the "-PLC" device type identifier

### PKT Tab

This lists all currently connected Pocket computers, utilizing a scroll box to go through the list when lots of devices are connected. When a device disconnects, it is removed from the list. Items at the end of the list are those most recently connected.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/d21b05a2-dc40-416d-86e4-39933a2725c0" />

- `@ C ___`: pocket computer ID
- `FW`: pocket computer's firmware version
- `RTT`: round trip time between the coordinator and the pocket computer
