# Reactor Programmable Logic Controller

Unlike the RTUs, this device both provides an interface to a peripheral (the reactor) to the supervisor, but also takes actions on its own. This application offers:

* The Reactor Protection System (RPS)
* Communications interface with the supervisor for manual and automatic control and reporting of build and status information
* Burn rate setpoint ramping
* [Crash-resilient "threaded" application](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Threading)

Documentation for the setup/configurator of Reactor PLC's can be found on the page for the GUI-based [Reactor PLC Configurator](Reactor-PLC-Configurator) tool.

## Table of Contents

1. [Front Panel](#front-panel)
   1. [System Status](#system-status)
   1. [Reactor Status](#reactor-status)
   1. [Controls](#controls)
   1. [Versions](#versions)
1. [Standalone vs Networked Mode](#standalone-vs-networked-mode)
1. [Reactor Protection System](#reactor-protection-system)
   1. [RPS SCRAM Conditions](#rps-scram-conditions)
1. [Emergency Coolant Control](#emergency-coolant-control)

## Front Panel

> [!TIP]
> The indicator lights on front panels make use of red vs yellow vs green. If you have a colorblindness, please set that when configuring your device. Details on this can be found [here](Color-Accessibility). Note that any green indicator light will be blue in any colorblind mode.

<img width="800" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/e85aef2f-1743-4b9e-b566-83dfd9944420">

The front panel of the PLC should provide all the information you need to see what it's up to. This front panel is designed to look industrial, not a beautiful modern display screen. It uses "LEDs" to indicate states, and is color themed to look like an industrial automation device.

### System Status
- STATUS: green if initialized OK, red otherwise
- HEARTBEAT: 1 Hz blink, 0.5s on 0.5s off if all timings are accurate (unlikely): indicates the main loop is running OK
- REACTOR: red if reactor is not connected, yellow if it is not formed, green if it is formed & connected
- MODEM: green off if disconnected, green on if connected (in gray, the computer ID is shown next to this indicator)
- NETWORK: gray for no connection (always gray if networking is disabled), red if supervisor connection denied generically, yellow if supervisor connection denied for collision, orange for version mismatch, green for successful link with supervisor.
- RT ...: [co]routine thread statuses. green on if running, green off if not (thread stopped)

### Reactor Status
- RCT ACTIVE: reactor running (green on for on, green off for off)
- RPS TRIP: RPS trip status, red flashing if tripped, red off for not tripped
- RPS trip conditions shown on the right, red on if tripped, red off if not

### Controls
- SCRAM: SCRAM the reactor (manual trip)
- RESET: reset the RPS

### Versions
- FW: PLC firmware version
- NT: [network] communication protocol version

## Standalone vs Networked Mode

Unlike every other application, the reactor PLC can be valuable by itself. While in standalone (non-networked) mode, the RPS can still function as a safety system without having a full facility set up. To do this, instead of continuously holding the reactor in SCRAM on a safety problem, the RPS SCRAMs the reactor ONCE, then resets the RPS. The user is now able to use the start button in the reactor's GUI (Mekanism) unlike in networked mode where the supervisor has to send the RESET RPS command.

In standalone mode, the system will also boot successfully (not in a degraded state) if the wireless modem is not present.

## Reactor Protection System

The RPS checks for unsafe conditions and then SCRAMs the reactor if those conditions are met. Even if someone tries to re-enable the reactor through the Mekanism interface, it will re-SCRAM the reactor until it is RESET (unless it is in manual mode).

### RPS SCRAM Conditions

* High Reactor Damage
* High Core Temperature
* Low Coolant
* Excess Waste
* Excess Heated Coolant
* No Fuel
* PPM Fault
* Supervisor Connection Timeout (if in networked mode)
* Manual SCRAM via Supervisor (if in networked mode)
* Automatic SCRAM via Supervisor (if in networked mode)
* PLC System Failure (reactor not formed)
* Force Disabled (reactor force disabled by Mekanism itself due to having "melted down" on a server with meltdowns disabled)

High damage is defined in `scada-common/constants.lua` as 90% damage.

High core temperature is defined in `scada-common/constants.lua` as 1200K.

Low coolant (Coolant Level Low Low on annuncaitor) is defined in `scada-common/constants.lua` as <10% coolant fill.

Excess waste is defined in `scada-common/constants.lua` as > 95% waste fill.

## Emergency Coolant Control

![image](https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/dfb5ca88-eb04-4133-8cc7-3e0030f25e52)

The reactor PLC has an independent control option for a redstone output to toggle emergency coolant flow to a reactor. This is enabled (redstone off) when the RPS detects low coolant, and deactivated (redstone on) otherwise. When configured, a new LED will appear on the front panel below the reactor active indicator. Yellow off indicates emergency coolant is not opened, yellow on indicates emergency coolant has been opened.

This feature is only enabled if a valid emergency coolant configuration is found in the config, which looks like the following:

```lua
-- for offline mode, this redstone interface will turn off (open a valve)
-- when emergency coolant is needed due to low coolant
config.EMERGENCY_COOL = { side = "right", color = nil }
```

This sets up a redstone output on the right to be used. If color is set to a valid color (`colors.red` for example), then a bundled output signal can be used on that side and that channel (red as example) will be used.

Functionality is:
- Redstone active = valve closed
- Redstone inactive = valve opened