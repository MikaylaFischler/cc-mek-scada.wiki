# Remote Terminal Unit Gateways

RTU Gateway computers provide an interface to redstone and non-reactor peripherals in the SCADA system. Configurations are more complex for these devices, and the details can be found in the documentation for the GUI-based [RTU Gateway Configurator](RTU-Gateway-Configurator) tool.

The current list of supported peripherals is below.

> [!WARNING]
> Quantities of a particular peripheral are per facility, NOT per RTU Gateway. RTU Gateways are technically capable of displaying up to 16 RTU entries (peripherals and redstone), but heavily loaded RTU Gateways on moderately to heavily loaded multiplayer servers may start to get behind on responding to Supervisor polls and commands. This would be indicated by spiking RTTs on the Supervisor's front panel or otherwise sluggish performance.

- Up to 2 **Thermoelectric Boilers** per reactor (referred to as 'boilers')
- Up to 3 **Industrial Turbines** per reactor (referred to as 'turbines')
- Up to 4 **Dynamic Tanks** (referred to as a 'tank' or 'dynamic tank')
- Up to 1 **Induction Matrix** or **Reinforced Induction Matrix** (referred to as a 'matrix' or 'imatrix')
- Up to 1 **Super-critical Phase Shifter** (referred to as an 'SPS')
- Any number of **Solar Neutron Activators** (referred to as 'SNA's)
- Any number of **Environment Detectors** (referred to as 'radiation monitors')

All listed peripherals are from Mekanism except for the following ones. Non-Mekanism devices may or may not work depending on how up-to-date your mod is. Only Mekanism devices are guaranteed to work for the [supported versions of Mekanism](FAQ-and-Common-Problems#what-version-of-minecraft-do-i-need). I am not tracking support for other mods.
- The Reinforced Induction Matrix is from the Mekanism Extras mod
- The Environment Detector is from the Advanced Peripherals mod

## Table of Contents

1. [Front Panel](#front-panel)
   1. [System Status](#system-status)
   1. [Hardware Labels](#hardware-labels)
   1. [RTU Statuses](#rtu-statuses)
      1. [LED States](#led-states)

## Front Panel

> [!NOTE]
> You can put the front panel on a monitor by following [these instructions](Monitor-Front-Panel).

> [!TIP]
> The indicator lights on front panels make use of red vs yellow vs green. If you have a colorblindness, please set that when configuring your device. Details on this can be found [here](Color-Accessibility). Note that any green indicator light will be blue in any colorblind mode.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/54bb25c8-6947-420d-a2ed-0dfb8b8ce009" />
<img width="800" alt="image" src="https://github.com/user-attachments/assets/8037a674-e423-445b-9b57-51838ade167a" />

### System Status

- `STATUS`: green if the comms modem(s) are connected and all co-routines are running, red otherwise
- `HEARTBEAT`: 0.5 Hz blink, 1s on 1s off if all timings are accurate (unlikely): indicates the main loop is running OK
- `MODEM`: green off if disconnected, yellow if no link is detected, green on if connected
  - `WD MODEM`: if using wired and wireless, this is the wired modem status
  - `WL MODEM`: if using wired and wireless, this is the wireless modem status
- `NETWORK`: gray for no connection acknowledged yet, red if Supervisor connection denied generically, orange for version mismatch, green for successful link with the Supervisor.
- `RT ...`: [co]routine thread statuses. green on if running, green off if not (thread stopped)
  - `RT MAIN`: main loop event handling thread
  - `RT COMMS`: communications queue handling thread

### Hardware Labels
- `FW`: RTU Gateway firmware version
- `NT`: [network] communication protocol version
- `SN`: "serial number", the 3 digit computer ID followed by the "-RTU" device type identifier

### RTU Statuses

Configured RTU entries are listed in the format `[#] [LED] RT [LED] [DEVICE_TYPE] [INDEX] → [ASSIGNMENT]` where:
- `##` is the RTU ID on this device (used in development and logging)
- `[LED] RT` indicates the status of the RTU's co-routine. Redstone entries do not have co-routines so this will never be lit on those. See the [LED States](#LED-States) section below.
- `[LED] [DEVICE_TYPE]` indicates the status of the peripheral. See the [LED States](#led-states) section below.
  - `UNKNOWN` → The peripheral configured for this unit is not connected (or is not compatible, which may happen if you tried to configure it manually and did so incorrectly).
  - `REDSTONE` → Redstone connection
  - `BOILER` → Thermoelectric Boiler
  - `TURBINE` → Industrial Turbine
  - `DYNAMIC TANK` → Dynamic Tank
  - `IND MATRIX` → Induction Matrix
  - `SPS` → Super-critical Phase Shifter
  - `SNA` → Solar Neutron Activator
  - `ENV DETECTOR` → Environment Detector
- `[INDEX]` gives the index of this device type assignment, such as being the #3 (`TURBINE 3`) turbine for a unit.
- `[ASSIGNMENT]` either the unit this is for (ex: `UNIT 1`) or the facility (ex: `FACIL`).

#### LED States

See the above section for details on what `[##]` and `[DEVICE_TYPE]` are.

- `[##]`: RTU unit number (start of the line)
- `RT`: RTU unit [co]routine thread status. green on if running, green off if not (thread stopped). green off always if it's a redstone RTU since those run on the main thread
- `[DEVICE_TYPE]`: The second RTU status LED is labeled with the device type (detected) and its index (from the config file). at the end of the line is what the RTU is for (UNIT w/ ID or FACIL for facility)
  - red: disconnected
  - yellow: unformed
  - orange: faulted
  - green: OK