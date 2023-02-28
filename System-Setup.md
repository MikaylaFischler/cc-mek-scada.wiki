# Facility Setup Guide

Here you will find information on how to set up your system.

## Device Layout

### Coordinator Displays

## Application Installation

### Installation

### Updating

### Uninstalling

## Config Files

These are intended to be self-documenting by the comments, but here are the example ones and I'll attempt to explain details. These files are imported into the lua code and are not parsed. If there is invalid lua code in here the system won't start. Validation of field types/data is performed when possible. The `config.lua` file can be found in the program directory (such as `/rtu/` or `/reactor-plc/` or `/coordinator/`).

### Common Configuration

These fields (except for `COMMS_TIMEOUT`) are used for all devices in their configurations.

* `TRUSTED_RANGE` this should be an integer ≥ 1 if you want to use range limiting. This prevents devices from accepting messages from devices outside of this distance (in blocks).
* `COMMS_TIMEOUT` this is the time before an existing connection is closed due to no messages being received.
* `LOG_PATH` the path to the log file to use. This file will be created if not present, and will be 'recycled' if it runs out of disk space (cleared and started fresh).
* `LOG_MODE` determines of log files should be `1` cleared on application start or `0` appended to.

### Reactor PLC Configuration

The reactor ID is the unit ID and should increment one per reactor. `SERVER_PORT` should be the device listening channel on the supervisor, and `LISTEN_PORT` can be any unique modem channel.

```lua
local config = {}

-- set to false to run in offline mode (safety regulation only)
config.NETWORKED = true
-- unique reactor ID
config.REACTOR_ID = 1

-- port to send packets TO server
config.SERVER_PORT = 16000
-- port to listen to incoming packets FROM server
config.LISTEN_PORT = 14001
-- max trusted modem message distance (0 to disable check)
config.TRUSTED_RANGE = 0
-- time in seconds (>= 2) before assuming a remote device is no longer active
config.COMMS_TIMEOUT = 5

-- log path
config.LOG_PATH = "/log.txt"
-- log mode
--  0 = APPEND (adds to existing file on start)
--  1 = NEW (replaces existing file on start)
config.LOG_MODE = 0

return config
```

### RTU Configuration

These are the most complicated configuration files. `SERVER_PORT` and `LISTEN_PORT` rules are the same as for the PLC (to clarify, NOT the same listening ports!). 

```lua
local rsio = require("scada-common.rsio")

local config = {}

-- port to send packets TO server
config.SERVER_PORT = 16000
-- port to listen to incoming packets FROM server
config.LISTEN_PORT = 15001
-- max trusted modem message distance (0 to disable check)
config.TRUSTED_RANGE = 0
-- time in seconds (>= 2) before assuming a remote device is no longer active
config.COMMS_TIMEOUT = 5

-- log path
config.LOG_PATH = "/log.txt"
-- log mode
--  0 = APPEND (adds to existing file on start)
--  1 = NEW (replaces existing file on start)
config.LOG_MODE = 0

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

The most important part of an RTU config file is the `RTU_DEVICES` and `RTU_REDSTONE` tables. In the above example, the `RTU_DEVICES` lists a boiler connected via wired modem (which why it has a network name not a side), a turbine connected via a wired modem, and an environment detector at the bottom of the computer. The index field defines which number device this is. If you have two turbines for one reactor, then one would be `index = 1` and the other would be `index = 2`. This would be used to identify it on the [annunciator](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Annunciator-Panels#rcs-panel) or define its vertical ordering shown on the coordinator [unit overview](https://github.com/MikaylaFischler/cc-mek-scada/wiki/System-Views#unit-overview).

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