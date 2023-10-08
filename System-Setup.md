# Facility Setup Guide

Here you will find detailed information on how to set up your system. If you want something brief, check out [this page](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Quickstart).

- For all setup, you should know how to [connect CC: Tweaked peripherals](https://tweaked.cc/module/peripheral.html)

### **You will need to select 5 channels for use with the wireless modems in the system, please see [this page](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Networking) for details.**

## Table of Contents

1. [Device Layout](#device-layout)
   1. [Coordinator Displays](#coordinator-displays)
      1. [Monitor Sizing](#monitor-sizing)
         1. [Main Monitor](#main-monitor)
         1. [Flow Monitor](#flow-monitor)
1. [Application Installation](#application-installation)
   1. [Space Requirements](#space-requirements)
   1. [Installation](#installation)
   1. [Updating](#updating)
   1. [Uninstalling](#uninstalling)
1. [Config Files](#config-files)
   1. [Common Configuration](#common-configuration)
   1. [Network Channels](#network-channels)
   1. [Reactor PLC Configuration](#reactor-plc-configuration)
   1. [RTU Configuration](#rtu-configuration)
      1. [Facility Devices](#facility-devices)
   1. [Supervisor Configuration](#supervisor-configuration)
      1. [Advanced Facility Dynamic Tank Configuration](#advanced-facility-dynamic-tank-configuration)
   1. [Coordinator Configuration](#coordinator-configuration)
1. [Initial Startup](#initial-startup)

## Device Layout

One common thing with all devices is that they each require one wireless modem to allow connections. The comms code as currently written *requires* the use of a wireless modem (devices will not operate without one, except for the reactor PLC which can run in a standalone mode). The `TRUSTED_RANGE` configuration option offers some of the security that using wired modems for comms would offer without the headache of dealing with CC: Tweaked network cables.

A typical setup would have a reactor PLC per reactor, one or more RTUs connected to the turbines (and boilers if present), one supervisor, and one coordinator. There can ONLY be one supervisor and one coordinator per system. There can ONLY be one reactor PLC per reactor. One RTU can be connected to multiple devices, such as all your turbines and boilers regardless of which reactor they are connected to since the RTU config file lets you declare which is which. More than one RTU can be of course used as well.

### Coordinator Displays

1. There is one main system display, which will need to be the maximum monitor width of 8 monitor blocks. The height depends on the number of units configured, ranging from 4 to 6 blocks (see below table).
2. The flow monitor display that also must be 8 blocks wide. Height also depends on the number of units configured, ranging from 3 to 6 blocks  (see below table). In the beta, this can be disabled in the config to support legacy setups.
3. Each unit will additionally require its own unit monitor, which is always a square 4 blocks by 4 blocks.

If one or more displays are not assigned to a unit, main, or flow display, an interactive prompt will appear in the terminal to assign the displays. You will only be able to assign displays not already assigned to other units/the main monitor. If you wish to change or unassign these, you can edit the `/coord.settings` [file](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Coordinator-Config-File).

#### Monitor Sizing

The below tables can assist you in determining the heights of your main and flow monitors. These monitors are always 8 blocks wide, but the height varies.

##### Main Monitor

Terminology:
- row: units #1 and #2 make up the top row, units #3 and #4 make up the bottom row
- distribution: even if the top row and bottom row have the same limitations, biased otherwise

| Height | Total Units | Distribution | Supported Coolant Configurations |
| --- | --- | --- | --- |
| 4 | 1 - 2 | N/A | no more than 1 boiler per unit, no more than 1 turbine per unit |
| 5 | 1 - 2 | N/A | normal support (max 2 boilers, max 3 turbines) for all units |
| 5 | 3 - 4 | Even | any units can have up to 1 boiler and up to 2 turbines
| 5 | 3 - 4 | Biased | two units in the same row can have up to 2 boilers and 3 turbines, but the other row must have no boilers and max 1 turbine per unit |
| 6 | 1 - 4 | N/A | normal support (max 2 boilers, max 3 turbines) for all units |

##### Flow Monitor

| Height | Total Units |
| --- | --- |
| 3 | 1 unit supported |
| 4 | 1 - 2 units supported |
| 5 | 1 - 3 units supported |
| 6 | 1 - 4 units supported |

## Application Installation

This project has a whole lot of files, so the typical use of a single `wget` or pastbin download is not recommended. Therefor, a single file installation program is available titled `ccmsi.lua` (cc-mek-scada installer). The installation process pulls down a file called `install_manifest.json`. Do not delete this as it is required for updating or uninstalling an already installed application.

- To download the installer from GitHub using wget, use this command: `wget https://raw.githubusercontent.com/MikaylaFischler/cc-mek-scada/main/ccmsi.lua`
- To download the installer from pastebin, use this command: `pastebin get sqUN6VUb ccmsi.lua`

`ccmsi` or `ccmsi help` (or an invalid command) will display this following help information. 

<img width="476" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/f5eb23b2-78e0-4d73-9e19-0f65b48cf1f6">

Note that the tag/branch should generally be left alone as `main` would provide the most up-to-date released code. If you want specific tagged releases or to use the `devel` development branch, then you would specify that in the command. `latest` is another likely use of this option, which will (sometimes, depending on when it's updated) provide newer code, usually with lest rigorous testing completed.

<img width="476" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/d24e166a-698f-438b-8cc3-67a7756c6ac4">
<img width="479" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/d32fdf4a-c0da-4f4a-a3d2-839fc1b59163">

### Space Requirements

The installation manifest file includes size information that allows the installer to verify there is sufficient space for installation. By default, files are downloaded to a temporary directory before copying them in in the case a network error interrupts the process. This would leave the current application intact.

If there is not space and an update is requested, the user has the option to try deleting/replacing files one by one. If this fails in the end, the installation may be corrupt and should not be used until an update is successful. If there isn't space, it's generally best to just delete the log file.

### Installation

Following the help info shown above, a command like `ccmsi install reactor-plc` would install the reactor PLC application. Installation overwrites any existing config file. Only one application can be installed at any one time.

### Updating

Following the help info shown above, a command like `ccmsi update reactor-plc` would update the reactor PLC application. Updating does not touch the existing config file or the log file. If configuration options have changed in terms of the architecture, then there should be a warning about the config missing a field on startup. Also note that `update` will only update application components that are found to have newer versions.

Additionally, the installer itself can be updating using `ccmsi update installer`. This is the only operation that 'installer' is a valid parameter to.

### Uninstalling

Two types of uninstalls can be performed; `remove` and `purge` (`ccmsi remove reactor-plc` for example). Remove deletes the application but leaves the config file and log file intact. Purge deletes all application files include the config and log files.

## Config Files

These are intended to be self-documenting by the comments, but here are the example ones and I'll attempt to explain details. These files are imported into the lua code and are not parsed. If there is invalid lua code in here the system won't start. Validation of field types/data is performed when possible. The `config.lua` file can be found in the program directory (such as `/rtu/` or `/reactor-plc/` or `/coordinator/`).

### Common Configuration

These fields (except for `COMMS_TIMEOUT`) are used for all devices in their configurations.

* `TRUSTED_RANGE` this should be an integer ≥ 1 if you want to use range limiting. This prevents devices from accepting messages from devices outside of this distance (in blocks).
* `COMMS_TIMEOUT` this is the time before an existing connection is closed due to no messages being received. Sometimes it will use a different name depending on if a device has more than one connection type.
* `AUTH_KEY` this is a string pass-key or nil. Do not use a password that you use for anything else, as these are stored in plain text and therefor viewable by anyone with access to the computer or the server's filesystem. When a string is provided, it is used as the authentication key for HMAC message authentication, preventing message packets from being accepted by that device if they fail authentication. Note, this is not encryption, data is still readable by anyone. What it does protect against is control messages or interference by devices without your authentication key.
* `LOG_PATH` the path to the log file to use. This file will be created if not present, and will be 'recycled' if it runs out of disk space (cleared and started fresh).
* `LOG_MODE` determines of log files should be `1` cleared on application start or `0` appended to.

### Network Channels

As you set up your system, keep in mind (or write down) the [network channels](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Networking) you will be using. The defaults are listed below, and anywhere where their names are used in config files, the same number must be used.

* `SVR_CHANNEL` : default 16240, channel for supervisor communication (listened on by the supervisor)
* `PLC_CHANNEL` : default 16241, channel for PLC communication (listened on by all PLCs)
* `RTU_CHANNEL` : default 16242, channel for RTU communication (listened on by all RTUs)
* `CRD_CHANNEL` : default 16243, channel for coordinator communication (listened on by the coordinator)
* `PKT_CHANNEL` : default 16244, channel for pocket computer communication (listened on by all pocket computers)

### Reactor PLC Configuration

> The reactor PLC no longer uses a `config.lua` file. Please see the page on the [Reactor PLC Configurator](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Reactor-PLC-Configurator).

The reactor ID is the unit ID and should increment one per reactor. `EMERGENCY_COOL` can be enabled and set to control a Mekanism pressurized tube via redstone sensitivity to allow/prevent emergency coolant flow when reactor coolant is low.

```lua
local config = {}

-- set to false to run in offline mode (safety regulation only)
config.NETWORKED = true
-- unique reactor ID
config.REACTOR_ID = 1

-- for offline mode, this redstone interface will turn off (open a valve)
-- when emergency coolant is needed due to low coolant
-- config.EMERGENCY_COOL = { side = "right", color = nil }

-- supervisor comms channel
config.SVR_CHANNEL = 16240
-- PLC comms channel
config.PLC_CHANNEL = 16241
-- max trusted modem message distance (0 to disable check)
config.TRUSTED_RANGE = 0
-- time in seconds (>= 2) before assuming a remote device is no longer active
config.COMMS_TIMEOUT = 5
-- facility authentication key (do NOT use one of your passwords)
-- this enables verifying that messages are authentic
-- all devices on the same network must use the same key
-- config.AUTH_KEY = "SCADAfacility123"

-- log path
config.LOG_PATH = "/log.txt"
-- log mode
--  0 = APPEND (adds to existing file on start)
--  1 = NEW (replaces existing file on start)
config.LOG_MODE = 0
-- true to log verbose debug messages
config.LOG_DEBUG = false

return config
```

### RTU Configuration

These are the most complicated configuration files. 

```lua
local rsio = require("scada-common.rsio")

local config = {}

-- supervisor comms channel
config.SVR_CHANNEL = 16240
-- RTU/MODBUS comms channel
config.RTU_CHANNEL = 16242
-- max trusted modem message distance (0 to disable check)
config.TRUSTED_RANGE = 0
-- time in seconds (>= 2) before assuming a remote device is no longer active
config.COMMS_TIMEOUT = 5
-- facility authentication key (do NOT use one of your passwords)
-- this enables verifying that messages are authentic
-- all devices on the same network must use the same key
-- config.AUTH_KEY = "SCADAfacility123"

-- log path
config.LOG_PATH = "/log.txt"
-- log mode
--  0 = APPEND (adds to existing file on start)
--  1 = NEW (replaces existing file on start)
config.LOG_MODE = 0
-- true to log verbose debug messages
config.LOG_DEBUG = false

-- RTU peripheral devices (named: side/network device name)
config.RTU_DEVICES = {
    {
        name = "boilerValve_0",
        index = 1,
        for_reactor = 1
    },
    {
        name = "turbineValve_0",
        index = 1,
        for_reactor = 1
    },
    {
        name = "bottom",
        index = 1,
        for_reactor = 1
    }
}
-- RTU redstone interface definitions
config.RTU_REDSTONE = {
    {
        for_reactor = 1,
        io = {
            {
                port = rsio.IO.WASTE_PO,
                side = "top",
                bundled_color = colors.red
            },
            {
                port = rsio.IO.WASTE_PU,
                side = "top",
                bundled_color = colors.orange
            },
            {
                port = rsio.IO.WASTE_POPL,
                side = "top",
                bundled_color = colors.yellow
            },
            {
                port = rsio.IO.WASTE_AM,
                side = "top",
                bundled_color = colors.lime
            }
        }
    }
}

return config
```

The most important part of an RTU config file is the `RTU_DEVICES` and `RTU_REDSTONE` tables. In the above example, the `RTU_DEVICES` lists a boiler connected via wired modem (which why it has a network name not a side), a turbine connected via a wired modem, and an environment detector at the bottom of the computer. Note that you can use the computercraft `peripherals` command in the computer terminal to see the list of peripheral names on a wired network. On boot, the PPM info messages in the logs will list the peripherals in the format of `type (interface)` where type is the reported peripheral type and the interface would be either the side if its in direct contact or the network name if its on a wired network.

The index field defines which number device this is. If you have two turbines for one reactor, then one would be `index = 1` and the other would be `index = 2`. This would be used to identify it on the [annunciator](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Annunciator-Panels#rcs-panel) or define its vertical ordering shown on the coordinator [unit overview](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Unit-View-Screens).

The `RTU_REDSTONE` definition above allows [full waste routing using the four waste valves](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Waste-Setup). The outer block contains the two fields `for_reactor` and `io` which declare the `io` table is for a particular reactor (or the facility). The `io` table lists the redstone `port`, the `side` of the redstone output, and optionally the `color`. The color is used for bundled redstone, which requires additional mods (such as Immersive Engineering). This makes wiring for valve controls *much* easier, so it or another mod with bundled redstone is encouraged.

All of these shown in the above example are for unit #1 (`for_reactor = 1`). Devices can also be configured for the facility in general (not unit specific), like for an induction matrix or facility radiation detector.

#### Facility Devices

Devices and redstone entries for the facility (not a specific reactor) use a `for_reactor` option of '0' as shown below for the facility induction matrix and the facility SCRAM.

```lua
config.RTU_DEVICES = {
    {
        name = "back",
        index = 1,
        for_reactor = 0
    }
}

config.RTU_REDSTONE = {
    {
        for_reactor = 0,
        io = {
            {
                port = rsio.IO.F_SCRAM,
                side = "left"
            }
        }
    }
}
```

### Supervisor Configuration

This config file includes all 5 networking channels as the supervisor is the center of all the action. It therefor has four `COMMS_TIMEOUT`-like fields, one per each device type that can connect.

Here you must define the number of reactors (4 in the below example) and their cooling configurations. This system supports a maximum of 2 boilers and 3 turbines per unit, because as per the Mekanism documentation, this is what is required to operate a max size reactor. If you have more than this, that isn't supported as of now. Additionally, you may specify if this unit has a dynamic tank used for emergency cooling. If your tanks aren't per unit, see the advanced facility dynamic tank configuration below.

This example is for four units, so with two for example you would only have two rows in `REACTOR_COOLING`. This configuration is sent to the coordinator on connection establish so that the coordinator knows how many units there are and how they are cooled, so it knows what to render.

```lua
local config = {}

-- supervisor comms channel
config.SVR_CHANNEL = 16240
-- PLC comms channel
config.PLC_CHANNEL = 16241
-- RTU/MODBUS comms channel
config.RTU_CHANNEL = 16242
-- coordinator comms channel
config.CRD_CHANNEL = 16243
-- pocket comms channel
config.PKT_CHANNEL = 16244
-- max trusted modem message distance 
-- (0 to disable check)
config.TRUSTED_RANGE = 0
-- time in seconds (>= 2) before assuming a remote
-- device is no longer active
config.PLC_TIMEOUT = 5
config.RTU_TIMEOUT = 5
config.CRD_TIMEOUT = 5
config.PKT_TIMEOUT = 5
-- facility authentication key 
-- (do NOT use one of your passwords)
-- this enables verifying that messages are authentic
-- all devices on this network must use this key
-- config.AUTH_KEY = "SCADAfacility123"

-- expected number of reactors
config.NUM_REACTORS = 4
-- expected number of devices for each unit
config.REACTOR_COOLING = {
-- reactor unit 1
{ BOILERS = 1, TURBINES = 1, TANK = false },
-- reactor unit 2
{ BOILERS = 1, TURBINES = 1, TANK = false },
-- reactor unit 3
{ BOILERS = 1, TURBINES = 1, TANK = false },
-- reactor unit 4
{ BOILERS = 1, TURBINES = 1, TANK = false }
}
-- advanced facility dynamic tank configuration
-- (see wiki for details)
-- by default, dynamic tanks are for each unit
config.FAC_TANK_MODE = 0
config.FAC_TANK_DEFS = { 0, 0, 0, 0 }

-- log path
config.LOG_PATH = "/log.txt"
-- log mode
--  0 = APPEND (adds to existing file on start)
--  1 = NEW (replaces existing file on start)
config.LOG_MODE = 0
-- true to log verbose debug messages
config.LOG_DEBUG = false

return config
```

#### Advanced Facility Dynamic Tank Configuration

> Note: this is not released yet.

```lua
-- advanced facility dynamic tank configuration
-- (see wiki for details)
-- by default, dynamic tanks are for each unit
config.FAC_TANK_MODE = 0
config.FAC_TANK_DEFS = { 0, 0, 0, 0 }
```

These two options allow assigning dynamic tanks as facility devices, then indicating which units they are connected to. There are a total of 8 facility tank modes, not including mode `0`, which is just unit-only tanks. Each mode defines both how many dynamic tanks are expected, and which units are connected to which. There are limits to how the modes work, since devices need to be in order to allow them to be rendered properly, so you may have to re-index your units if you have creative cooling layouts.

> Example layout: A A B C

That defines that there are 3 total facility tanks (A, B, C) and facility tank 1 (A) is connected to units 1 & 2. Tank 2 (B) is connected to unit 3, then tank 3 is connected to unit 4.

The tank modes are as follows ('Mode' is the value to use for `FAC_TANK_MODE`):

| Mode | Total Facility Tanks | Layout |
| --- | --- | --- |
| `1` | 1 | `A A A A` |
| `2` | 2 | `A A A B` |
| `3` | 2 | `A A B B` |
| `4` | 2 | `A B B B` |
| `5` | 3 | `A A B C` |
| `6` | 3 | `A B B C` |
| `7` | 3 | `A B C C` |
| `8` | 4 | `A B C D` |

For the `FAC_TANK_DEFS`, it must be a table with the same length as the number of units. Each entry defines how that unit should be connected, so in conjunction with the mode, the system is then able to determine your layout.

- A `0` means that unit has no connection to any dynamic tank. 
- A `1` means that unit is connected to its own tank. This can be done for any unit in any facility mode.
- A `2` means that unit is connect to a facility dynamic tank.

For example, if Unit 1 in mode 2 is set to `1` and the rest are set to `2`, the system would interpret that as one dynamic tank for reactor 1, then two dynamic tanks for the facility. Facility tank 1 would connect to units 2 and 3, and tank 2 would connect to unit 4. That would look like:

```lua
config.FAC_TANK_MODE = 2
config.FAC_TANK_DEFS = { 1, 2, 2, 2 }
```

### Coordinator Configuration

`NUM_UNITS` here is used to validate the number of displays before a supervisor connection has been established, which provides the final ruling on how many units there actually are. `SOUNDER_VOLUME` is used for `speaker.play()` for the alarm sounder, this defaults to `1.0`. If you want things to be extra loud or quite, feel free to change it here. `TIME_24_HOUR` allows you to selected 24-hour or 12-hour time for the coordinator's main clock display. Do note, there [is a bug](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Known-Issues#user-experience) with 12-hour time formatting on older versions of CC: Tweaked.

There is an optional field to disable the flow view monitor for legacy setups that do not have space for a new monitor. Setting `DISABLE_FLOW_VIEW` to true will disable this view and the requirement for having that additional monitor.

```lua
local config = {}

-- supervisor comms channel
config.SVR_CHANNEL = 16240
-- coordinator comms channel
config.CRD_CHANNEL = 16243
-- pocket comms channel
config.PKT_CHANNEL = 16244
-- max trusted modem message distance (0 to disable check)
config.TRUSTED_RANGE = 0
-- time in seconds (>= 2) before assuming a remote device is no longer active
config.SV_TIMEOUT = 5
config.API_TIMEOUT = 5
-- facility authentication key (do NOT use one of your passwords)
-- this enables verifying that messages are authentic
-- all devices on the same network must use the same key
-- config.AUTH_KEY = "SCADAfacility123"

-- expected number of reactor units, used only to require that number of unit monitors
config.NUM_UNITS = 4

-- alarm sounder volume (0.0 to 3.0, 1.0 being standard max volume, this is the option given to to speaker.play())
-- note: alarm sine waves are at half saturation, so that multiple will be required to reach full scale
config.SOUNDER_VOLUME = 1.0

-- true for 24 hour time on main view screen
config.TIME_24_HOUR = true

-- disable flow view (for legacy layouts)
config.DISABLE_FLOW_VIEW = false

-- log path
config.LOG_PATH = "/log.txt"
-- log mode
--  0 = APPEND (adds to existing file on start)
--  1 = NEW (replaces existing file on start)
config.LOG_MODE = 0
-- true to log verbose debug messages
config.LOG_DEBUG = false

return config
```

## Initial Startup

For all devices, if there is some big issue preventing boot, a reasonably detailed message will either be shown on the terminal or put into the log file. RTUs perform extensive validation of the config tables, so any errors there will be listed. Please be sure not to duplicate indexes on RTUs or reactor unit IDs on PLCs. The former cannot always be detected, but the latter will result in collision replies to establish requests (which will be shown in the terminal and log file). The successful RTU and PLC front panels are shown below.

![image](https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/6a0d395e-c6ec-4eae-8bdc-43050283e35a)
![image](https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/4635d47f-e385-4c8d-8dc3-481718d132b5)

The supervisor will list out all the connections in scroll boxes or static lists, depending on device type. Tabs and lists allow viewing all the connected types. Computer IDs are included for all devices, which are prefaced with an `@` sign wherever listed (except the coordinator that spells out "COMPUTER".

<img width="400" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/ba20f330-9d04-4e86-b67c-1defd45b4de7.png">
<img width="400" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/01626b74-a4e1-44d0-bbed-4979a2bf9274.png">

The coordinator gives a nice fancy output on its main monitor (including a nice little spinny line as it attempts to connect to the supervisor).

<img width="830" alt="image" src="https://user-images.githubusercontent.com/2926271/221736223-3e34952c-0436-4bf2-a883-d5c2d95f092a.png">

Once everything's booted and connected, then you should be ready to go!
