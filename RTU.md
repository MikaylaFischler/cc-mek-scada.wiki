# Remote Terminal Unit Gateways

RTU gateways provide an interface to redstone and non-reactor peripherals for the SCADA system. Configurations are more complex for these devices, and the details can be found in the documentation for the GUI-based [RTU Gateway Configurator](wiki/RTU-Gateway-Configurator) tool.

## Table of Contents

1. [Front Panel](#front-panel)
   1. [System Status](#system-status)
   1. [RTU Statuses](#rtu-statuses)

## Front Panel

![image](https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/8b7c97de-1f7f-440a-8abe-a5b3384a3ddf)
![image](https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/f5bd7635-9539-43a8-bde7-a4c7cc9e7968)

### System Status

- POWER: decorative, always should be on
- HEARTBEAT: 0.5 Hz blink, 1s on 1s off if all timings are accurate (unlikely): indicates the main loop is running OK
- MODEM: green off if disconnected, green on if connected (in gray, the computer ID is shown next to this indicator)
- NETWORK: gray for no connection acknowledged yet, red if supervisor connection denied generically, orange for version mismatch, green for successful link with supervisor.
- RT ...: [co]routine thread statuses. green on if running, green off if not (thread stopped)

### RTU Statuses

- ##: RTU unit number (start of the line)
- RT: RTU unit [co]routine thread status. green on if running, green off if not (thread stopped). green off always if it's a redstone RTU since those run on the main thread
- DEVICE_TYPE: The second RTU status LED is labeled with the device type (detected) and its index (from the config file). at the end of the line is what the RTU is for (UNIT w/ ID or FACIL for facility)
  - red: disconnected
  - yellow: unformed
  - orange: faulted
  - green: OK