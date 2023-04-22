# Remote Terminal Unit Gateways

RTU gateways provide an interface to redstone and non-reactor peripherals for the SCADA system. Configurations are more complex for these devices, and the details can be found in the [setup guide](https://github.com/MikaylaFischler/cc-mek-scada/wiki/System-Setup).

## Front Panel

<img width="600" alt="image" src="https://user-images.githubusercontent.com/2926271/233794167-e625b338-3685-4ded-a48d-8ed2ca938296.png">
<img width="600" alt="image" src="https://user-images.githubusercontent.com/2926271/233794172-925d4e44-75b1-409b-af8e-b7d4ef6b412f.png">

### System Status

- POWER: decorative, always should be on
- HEARTBEAT: 0.5 Hz blink, 1s on 1s off if all timings are accurate (unlikely): indicates the main loop is running OK
- MODEM: green off if disconnected, green on if connected
- NETWORK: gray for no connection (always gray if networking is disabled), yellow if supervisor connection denied for collision, orange for version mismatch, green for successful link with supervisor
- RT ...: [co]routine thread statuses. green on if running, green off if not (thread stopped)

### RTU Statuses

- ##: RTU unit number (start of the line)
- RT: RTU unit [co]routine thread status. green on if running, green off if not (thread stopped). green off always if it's a redstone RTU since those run on the main thread
- DEVICE_TYPE: The second RTU status LED is labeled with the device type (detected) and its index (from the config file). at the end of the line is what the RTU is for (UNIT w/ ID or FACIL for facility)
  - red: disconnected
  - yellow: unformed
  - orange: faulted
  - green: OK