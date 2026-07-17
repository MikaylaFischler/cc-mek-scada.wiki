# Reactor Programmable Logic Controller

The Reactor PLC computer provides a peripheral interface to the Supervisor for the reactor, but unlike an RTU, it also performs actions on its own. This application provides:

- The Reactor Protection System (RPS)
- Communications interface with the Supervisor
  - Manual and automatic control
  - Reporting of reactor multiblock details and status information
  - Reporting of the RPS status and allowing for a remote RPS reset or SCRAM
- Burn rate setpoint ramping
- Burn rate limiting under low fuel conditions to match fuel input rate
- [Crash-resilient "threaded" application](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Threading)

Documentation for the setup/configurator of Reactor PLCs can be found on the page for the GUI-based [Reactor PLC Configurator](Reactor-PLC-Configurator) tool.

## Table of Contents

1. [Front Panel](#front-panel)
   1. [System Status](#system-status)
   1. [Reactor Status](#reactor-status)
   1. [Controls](#controls)
   1. [Hardware Labels](#hardware-labels)
1. [Standalone vs Networked Mode](#standalone-vs-networked-mode)
1. [Reactor Protection System](#reactor-protection-system)
   1. [RPS SCRAM Conditions](#rps-scram-conditions)
1. [Emergency Coolant Control](#emergency-coolant-control)
1. [Diagnostics Panel](#diagnostics-panel)

## Front Panel

> [!NOTE]
> You can put the front panel on a monitor by following [these instructions](Monitor-Front-Panel).

> [!TIP]
> The indicator lights on front panels make use of red vs yellow vs green. If you have a colorblindness, please set that when configuring your device. Details on this can be found [here](Color-Accessibility). Note that any green indicator light will be blue in any colorblind mode.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/b65c33ec-b566-491d-8956-112abf2b4d5a" />

The front panel of the Reactor PLC provide system status information, designed to match industrial hardware designs using "LEDs" to indicate state.

### System Status
- `STATUS`: green if the reactor and comms modem(s) are connected and all co-routines are running, red otherwise
- `HEARTBEAT`: 1 Hz blink, 0.5s on 0.5s off if all timings are accurate (unlikely): indicates the main loop is running OK
- `AUTO CONTROL`: green on if the Supervisor has this PLC actively running under automatic control
- `REACTOR`: red if reactor is not connected, yellow if it is not formed, green if it is formed & connected
- `MODEM`: green off if disconnected, yellow if no link is detected, green on if connected
  - `WD MODEM`: if using wired and wireless, this is the wired modem status
  - `WL MODEM`: if using wired and wireless, this is the wireless modem status
- `NETWORK`: gray for no connection (always gray if networking is disabled), red if Supervisor connection denied generically, yellow if the Supervisor connection denied for collision, orange for version mismatch, green for successful link with the Supervisor.
- `RT ...`: [co]routine thread statuses. green on if running, green off if not (thread stopped)
  - `RT MAIN`: main loop event handling thread
  - `RT RPS`: reactor protection system thread
  - `RT COMMS TX`: comms packet transmit queue handler thread
  - `RT COMMS RX`: comms received packet queue handler thread
  - `RT SPCTL`: setpoint ramping control thread

### Reactor Status
- `REACTOR ACTIVE`: reactor running (green on for on, green off for off)
- `EMERG. COOLANT`: yellow off if configured but not activated, yellow on if activated (not shown if not configured, see [Emergency Coolant Control](#emergency-coolant-control))
- `RPS TRIP`: RPS trip status, red flashing if tripped, red off for not tripped
- RPS trip conditions shown on the right, red on if tripped, red off if not (see [RPS SCRAM Conditions](#rps-scram-conditions))

### Controls
- `SCRAM`: SCRAM the reactor (manual trip)
- `RESET`: reset the RPS

### Hardware Labels
- `FW`: PLC firmware version
- `NT`: [network] communication protocol version
- `SN`: "serial number", the 3 digit computer ID followed by the "-PLC" device type identifier

## Standalone vs Networked Mode

Unlike the other applications, the Reactor PLC can perform functions by itself. While in standalone (non-networked) mode, the RPS can still function as a safety system without having a full facility set up with a Supervisor. Checks still operate normally, except a Supervisor timeout check is not performed due to not being networked. The user needs to press the RESET button on the front panel to RESET the RPS before trying to enable again.

> [!NOTE]
> If the front panel failed to initialize, instead of continuously keeping the reactor SCRAM'd when the RPS is tripped, it SCRAMs the reactor **once**, then resets the RPS so the user can enable the reactor again.

## Reactor Protection System

The RPS checks for unsafe conditions and then SCRAMs the reactor if those conditions are detected. Even if someone tries to re-enable the reactor through the Mekanism interface, it will re-SCRAM the reactor until it is RESET.

### RPS SCRAM Conditions

- `MANUAL` Manual SCRAM
- `AUTOMATIC` Automatic SCRAM via Supervisor (if in networked mode)
- `TIMEOUT` Supervisor Connection Timeout (if in networked mode)
- `PLC FAULT` PPM Fault
- `RCT FAULT` PLC System Failure (reactor not formed)
- `HI DAMAGE` High Reactor Damage
- `HI TEMP` High Core Temperature
- `LO FUEL` No Fuel
- `HI WASTE` Excess Waste
- `LO CCOOLANT` Low Coolant
- `HI HCOOLANT` Excess Heated Coolant
- Force Disabled (reactor force disabled by Mekanism itself due to having "melted down" on a server with meltdowns disabled)

Thresholds are defined in [`scada-common/constants.lua`](https://github.com/MikaylaFischler/cc-mek-scada/blob/main/scada-common/constants.lua). Review that file for the most up-to-date values. Below are values that may or may not be current:
- High damage is defined as 90% damage.
- High core temperature is defined as 1200K.
- Low coolant (Coolant Level Low Low on annunciator) is defined as <10% coolant fill.
- Excess waste is defined as > 95% waste fill.

## Emergency Coolant Control

<img width="800" alt="image" src="https://github.com/user-attachments/assets/317181c2-4b1c-4f49-9629-b8763e2a9fde" />

The Reactor PLC has an independent control option for a redstone output to toggle emergency coolant flow to a reactor. This is enabled (redstone off) when the RPS detects low coolant, and deactivated (redstone on) otherwise. When configured, a new LED will appear on the front panel below the reactor active indicator. Yellow off indicates emergency coolant is not opened, yellow on indicates emergency coolant has been opened.

If you need non-standard inverted redstone behavior, this can be selected in the configurator 'Advanced' options button when configuring emergency coolant.

> [!IMPORTANT]
> This feature is only enabled if enabled via the Reactor PLC configurator app and the EMER COOLANT indicator is shown.

Functionality is:
- Redstone active = valve closed
- Redstone inactive = valve opened

## Diagnostics Panel

If you enabled the diagnostics panel in the Reactor PLC configurator, you will see a new DIAG button on the front panel, shown below.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/c3159d0b-03a1-4806-a08e-acf4c28ae78c" />

This panel provides detailed debugging-oriented diagnostics information about the ramp control and burn rate limiting logic within the PLC. Refer to the code in [`reactor-plc/spctl.lua`](https://github.com/MikaylaFischler/cc-mek-scada/blob/main/reactor-plc/spctl.lua) for details on what each indicator/number is for.

Note that TPS and tick time are from separate tests to later average, so they may not equate to the same TPS.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/4750d711-4ce8-4dbf-9c83-f818e0daeae6" />
