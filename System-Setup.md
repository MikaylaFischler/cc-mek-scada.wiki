> [!WARNING]
> This page is currently being updated. Most information should still be accurate.

# Facility Setup Guide

> [!IMPORTANT]
> You will need to select 5 channels for use with the communications in this system. Please see [this page](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Networking) for details.

Here you will find detailed information on how to set up your SCADA system. If you want something brief, check out [this page](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Quickstart), then refer back to this page as needed.

If you find anything confusing after reviewing the available material, or are otherwise struggling with the instructions, feel free to reach out with [GitHub Discussions](https://github.com/MikaylaFischler/cc-mek-scada/discussions/new?category=support) or on [Discord](https://discord.gg/R9NSCkhcwt)!

For all setup, you should know how to [connect CC: Tweaked peripherals](https://tweaked.cc/module/peripheral.html). Placing wired modems on peripherals is not sufficient, you must also right click them. This will cause them to have a red border, indicating it is connected to the wired modem network.

> [!IMPORTANT]
> You should only connect devices via wired modems to computers that need those devices. Do not put everything on one network, as you'll likely end up with something going wrong.

> For example, Reactor PLCs control the first reactor they find, so if you have multiple reactors and reactor PLCs on a wired network, all PLCs may end up using the same single reactor. There will be a warning on the PLC if this is detected. The risk of this increases if you use wired communications between computer, so you should connect nothing except the SCADA computers on that wire.

| Not Connected | Connected|
| --- | --- |
| <img width="300" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/799a4208-ecc3-46e0-9e14-91e289b8cd15"> | <img width="300" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/948e666f-35ab-4835-a6f9-115d977d6ed1"> |


## Table of Contents

1. [Device Layout](#device-layout)
   1. [Device Requirements](#device-requirements)
   1. [Coordinator Displays](#coordinator-displays)
      1. [Monitor Sizing](#monitor-sizing)
         1. [Main Monitor](#main-monitor)
         1. [Flow Monitor](#flow-monitor)
1. [Connecting to Mekanism Machines](#connecting-to-mekanism-machines)
1. [Application Installation](#application-installation)
   1. [Storage Requirements](#storage-requirements)
   1. [Installation](#installation)
   1. [Updating](#updating)
   1. [Uninstalling](#uninstalling)
1. [Device Setup and Configuration](#device-setup-and-configuration)
   1. [Network Channels](#network-channels)
   1. [Reactor PLC Setup](#reactor-plc-setup)
   1. [RTU Gateway Setup](#rtu-gateway-setup)
   1. [Supervisor Setup](#supervisor-setup)
   1. [Coordinator Setup](#coordinator-setup)
1. [Initial Startup](#initial-startup)

## Device Layout

A common requirement for all devices is requiring at least one communications modem. You may configure a wireless (including Ender) modem or a wired modem. Most devices will not boot without at least one detected configured communications modem.

> [!NOTE]
> If you are only using the Reactor PLC as a safety regulator with no other computers, you can configure it to not be networked. In this mode, it can operate on its own as a safety system, replacing a basic redstone breaker circuit.

When using wireless networking, it is **HIGHLY** encouraged that you use an Ender modem rather than a standard wireless modem, as Ender modems have infinite range and work across dimensions (helpful for the Pocket Computer), while wireless modems have limited distances. If devices are not connecting, the cause may be using wireless modems too far away from each other.

A standard facility setup would have one Supervisor computer, one Coordinator computer, one Reactor PLC computer per reactor, and one or more RTU Gateway computers connected to the other machines (turbines, boilers, dynamic tanks, etc).

> [!TIP]
> There can only be one Supervisor and one Coordinator per system, and only one Reactor PLC per reactor. However, one RTU Gateway can be connected to multiple devices, such as all your turbines and boilers regardless of which reactor they are connected to, since the RTU Gateway configuration defines the actual assignments. You can also use multiple RTU Gateways if machines are far apart.

> [!WARNING]
> Overloading one RTU Gateway with 10+ devices may cause it to run slower on slow servers. In that case, you may want to use more than one. For further details and recommendations, see the [RTU Gateway](RTU-Gateway) page.

### Device Requirements

Each computer requires one communications modem (wired or wireless), not included in the list below.

| Type | For | Quantity | Purpose |
| --- | --- | --- | --- |
| Advanced Computer | Coordinator | 1 | Run the graphical user interface for controlling and monitoring the system. |
| Advanced Monitor | Coordinator | 3-6 | Provide the graphical user interface for controlling and monitoring the system. Note: 3-6 refers to assembled multi-blocks, which requires many more than 3-6 blocks. |
| Speaker | Coordinator | 1 | Play alarm tones in the control room. |
| Advanced Computer | Supervisor | 1 | Connect to all computers and manage the system with and without Coordinator instructions. |
| Advanced Computer | Reactor PLC | 1-4 | Interface with a single Fission Reactor and enforce safe operation. |
| Advanced Computer | RTU Gateway | 1+ | Connect to all other machines (besides the Fission Reactor) to the system and provide access to them to the Supervisor. |
| Speaker | RTU Gateway | 0+ | Play alarm tones elsewhere outside the control room. |

Below are the other devices supported and/or required. The quantity refers to per unit or per facility. For example, 1-3 turbines per unit means you can have a total of 12 turbines if you have 4 reactors, since you can have up to 3 turbines per reactor.

| Type | Connection Block | For | Quantity | Notes |
| --- | --- | --- | --- | --- |
| Fission Reactor | Logic Adapter | Unit | 1 |
| Industrial Turbine | Valve | Unit | 1-3 |
| Steam Boiler | Valve | Unit | 0-2 | Only required if you have sodium cooling for that particular reactor. |
| Solar Neutron Activator | N/A | Unit | 0+ | No limit, but if you have too many it will add excess network traffic, degrading performance. SNAs are highly efficient, since their output/production rate consumes **10x of the input**. For example, an output rate of 80 mB/t consumes 800 mB/t of waste. |
| Dynamic Tank | Valve | Unit | 0-1 | The total including facility tanks can't exceed 4. |
| Environment Detector | N/A | Unit | 0+ | Provided by the Advanced Peripherals mod. |
| Supercritical Phase Shifter | Port | Facility | 0-1 |
| Induction Matrix | Port | Facility | 1 | Required for automatic control. |
| Dynamic Tank | Valve | Facility | 0-4 | The total including unit tanks can't exceed 4. |
| Environment Detector | N/A | Facility | 0+ | Provided by the Advanced Peripherals mod. |

### Coordinator Displays

Each SCADA system will have 3 to 6 monitors. This includes 2 facility oriented overview monitors and 1-4 unit detail monitors for each unit.

1. The main display must be 8 blocks wide. The minimum height depends on the number of units, ranging from 4 to 6 blocks (see below table).
2. The waste and flow view display must be 8 blocks wide. The minimum height depends on the number of units, ranging from 3 to 6 blocks (see below table).
3. Each unit requires its own unit monitor, which is always a square of 4 blocks by 4 blocks.

If there is a problem with one or more required/configured monitors, the [Coordinator configurator](Coordinator-Configurator) will be launched. This will also occur if the monitors are missing or incorrectly sized.

#### Monitor Sizing

The below tables is provided to help you determine the heights of your main and flow monitors. These monitors are always 8 blocks wide, but have a variable minimum height.

##### Main Monitor

Terminology:
- 'row': Units #1 and #2 make up the top row, Units #3 and #4 make up the bottom row.
- 'distribution': 'Even' if the top row and bottom row have the same limitations, 'Biased' otherwise.

| Height | Total Units | Distribution | Supported Coolant Configurations |
| --- | --- | --- | --- |
| 4 | 1 - 2 | N/A | no more than 1 boiler per unit, no more than 2 turbines per unit |
| 5 | 1 - 2 | N/A | normal support (max 2 boilers, max 3 turbines) for all units |
| 5 | 3 - 4 | Even | any unit can have up to 1 boiler and up to 2 turbines |
| 5 | 3 - 4 | Biased | two units in the same row can have up to 2 boilers and 3 turbines, but the other row must have no boilers and only 1 turbine per unit |
| 6 | 1 - 4 | N/A | normal support (max 2 boilers, max 3 turbines) for all units |

##### Flow Monitor

| Height | Total Units |
| --- | --- |
| 3 | 1 |
| 4 | 1 - 2 |
| 5 | 1 - 3 |
| 6 | 1 - 4 |

## Connecting to Mekanism Machines

To connect Mekanism machines to PLCs and RTU Gateways, you can put a computer directly in contact with it or use ComputerCraft wired modems.

> [!IMPORTANT]
> When connecting devices via wired modems, make sure that the network cables don't combine different computer's peripherals, e.g. don't have a single network cable connecting multiple devices to multiple RTU Gateways. Each computer should only connect to the devices it uses.

**When connecting to Mekanism machines, if the multiblock you are interacting with has a Logic Adapter (e.g. Fission Reactor Logic Adapater), you need to connect to that. Otherwise, connect to a Port (e.g. Induction Port, SPS Port) or a Valve (e.g. Boiler Valve, Turbine Valve, Dynamic Tank Valve).** If it isn't a multiblock, you can just put the modem/computer next to the device on most sides, just not on top of a Solar Neutron Activator, as it will prevent it from getting sunlight.

## Application Installation

Due to the size of the applications, a single file installation program is available titled `ccmsi.lua` (cc-mek-scada installer) that can download all the application files. The installation process pulls down a file called `install_manifest.json`. Do not delete this, as it is required for updating or uninstalling an already installed application.

> [!IMPORTANT]
> If you don't have HTTP enabled, you will not be able to use this installer. It is highly recommended to enable this in the ComputerCraft config. Otherwise, you will need to use [alternative installation strategies](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Alternative-Installation-Strategies).

- To download the installer from GitHub using `wget`, use this command: `wget https://raw.githubusercontent.com/MikaylaFischler/cc-mek-scada/main/ccmsi.lua`
- To download the installer from pastebin, use this command: `pastebin get sqUN6VUb ccmsi.lua`

`ccmsi`, `ccmsi help`, or an invalid command will display this following help information.

<img width="476" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/f5eb23b2-78e0-4d73-9e19-0f65b48cf1f6">
> TODO: IMAGE REQUIRES UPDATING

Note that the tag/branch should generally be left alone as `main` provides the latest stable release. If you want specific tagged releases or to use the `devel` development branch, then you would specify that in the command. Note that running development code has a higher risk of encountering bugs or incomplete features.

<img width="476" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/d24e166a-698f-438b-8cc3-67a7756c6ac4">
> TODO: IMAGE REQUIRES UPDATING
<img width="479" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/d32fdf4a-c0da-4f4a-a3d2-839fc1b59163">
> TODO: IMAGE REQUIRES UPDATING

### Storage Requirements

The installation manifest file includes size information that allows the installer to verify there is sufficient space for installation. By default, files are downloaded to a temporary directory before copying them in the case a network error interrupts the process. This would leave the current application intact.

> [!NOTE]
> By default, ComputerCraft computers have 1 MB of space available.

If there is not enough space for a requested update, it will prompt for a mode that will delete/replace files one by one. If this is interrupted, the installation may be corrupt and should not be used until a successful update is completed.

> [!WARNING]
> Installation and updating will not delete your existing configurations. Un-installating an application will delete them.

### Installation

A command such as `ccmsi install reactor-plc` would install the respective application, which in that example is the Reactor PLC software.  Only one application can be installed at any one time.

### Updating

The easiest way to perform an update is `ccmsi update` which will automatically determine the installed application then update it. A command such as `ccmsi update reactor-plc` would specifically update the Reactor PLC application or fail if it isn't found.

The installer itself can be updating using `ccmsi update installer`. This is the only operation that 'installer' is a valid parameter to. If a new installer is found when installing/updating an application, you will be asked if you want to update it first. You'll need to retry that other install/update after the installer is updated.

If configuration options have changed, there will be a warning about a problem with the configuration on startup. You will have not lost configurations, you just need to proceed through it to fill out new information.

`update` will only update application components that are found to have newer versions.

### Uninstalling

Applications can be uninstalled with `ccmsi uninstall`. You may also specify the app with a command such as `ccmsi uninstall reactor-plc`, which would uninstall the Reactor PLC application or fail if it isn't found.

Uninstalling deletes all application files, **including the configuration and log files**.

*** PAGE UPDATE PROGRESS 2025.12.16 ***

## Device Setup and Configuration

> [!NOTE]
> The migration from legacy `config.lua` files to new `.settings` files is complete. At no point should you create a new `config.lua` file. If it is not present, then that means that application uses the new system and has a `configure` command available for the GUI-based configuration.

Note that any peripheral touching a computer can be on any side. Diagrams below show certain sides purely as an example. I personally think Ender modems look nice as computer hats, but place them however you want.

### Network Channels

As you set up your system, keep in mind (or write down) the [network channels](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Networking) you will be using. The defaults are listed below, and anywhere where their names are used in config files, the same number must be used.

* `SVR_CHANNEL` : default 16240, channel for supervisor communication (listened on by the supervisor)
* `PLC_CHANNEL` : default 16241, channel for reactor PLC communication (listened on by all reactor PLCs)
* `RTU_CHANNEL` : default 16242, channel for RTU gateway communication (listened on by all RTU gateways)
* `CRD_CHANNEL` : default 16243, channel for coordinator communication (listened on by the coordinator)
* `PKT_CHANNEL` : default 16244, channel for pocket computer communication (listened on by all pocket computers)

### Reactor PLC Setup

The Reactor PLC computer requires two peripherals, an Ender (or wireless) modem and a Fission Reactor Logic Adapter (NOT a Fission Reactor Port).

<img width="831" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/06c4238f-5e4b-4fc8-ba30-6e6914360e07">

The reactor PLC uses the [new GUI configurator interface](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Reactor-PLC-Configurator). This can be accessed by running `configure` on a reactor PLC. It no longer uses `reactor-plc/config.lua`, but the configurator supports importing one.

### RTU Gateway Setup

Your RTU gateway computers can connect to a multitude of different peripherals. These devices can be split across multiple RTUs or, depending on how many you have, just all be on one. Shown below are the different peripherals that can be connected. You can connect more than one of each to an RTU gateway, as you'll have to assign them all (except speakers) in the configuration.

Additionally, redstone can be put on any side of the computer (bundled and not bundled).

<img width="831" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/fb6e681e-49db-4856-9400-1e5f445a4e73">

For details on setting up waste control, see [this page](Waste-Setup#valve-setup)!

The RTU gateway uses the [new GUI configurator interface](https://github.com/MikaylaFischler/cc-mek-scada/wiki/RTU-Gateway-Configurator). This can be accessed by running `configure` on an RTU gateway. It no longer uses a `rtu/config.lua`, but the configurator supports importing one.

### Supervisor Setup

Your supervisor computer requires one peripheral, an Ender (or wireless) modem. This can be attached on any side. No other peripheral connections are required.

<img width="831" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/2e33c890-e29b-46f8-8f2c-3ba8ea74deca">

The supervisor uses the [new GUI configurator interface](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Supervisor-Configurator). This can be accessed by running `configure` on the supervisor. It no longer uses a `supervisor/config.lua`, but the configurator supports importing one.

Additional context on facility dynamic tank configuration can be found on that configurator page, or you can skim the [legacy config documentation section on this topic](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Supervisor-Legacy-Config#advanced-facility-dynamic-tank-configuration).

### Coordinator Setup

Your coordinator requires one main display, one flow monitor display, and one unit display per reactor unit in your system, per this earlier [section](#Coordinator-Displays). It also needs one wireless modem (Ender modem) and one speaker.

<img width="831" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/0e651fa3-005e-494e-b517-255ea58ce181">

The coordinator uses the [new GUI configurator interface](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Coordinator-Configurator). This can be accessed by running `configure` on the coordinator. It no longer uses a `coordinator/config.lua`, but the configurator supports importing one.

## Initial Startup

For all devices, if there is some big issue preventing boot, a reasonably detailed message will either be shown on the terminal or put into the log file. RTUs perform extensive validation of the config tables, so any errors there will be listed. Please be sure not to duplicate indexes on RTU entries or reactor unit IDs on PLCs. The former cannot always be detected, but the latter will result in collision replies to establish requests (which will be shown in the terminal, log file, and network light). The successful Reactor PLC and RTU Gateway front panels are shown below.

<img width="400" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/e85aef2f-1743-4b9e-b566-83dfd9944420">
<img width="400" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/c698f154-7a47-48f8-9fc6-c4dcd6cb578f">

The supervisor will list out all the connections in scroll boxes or static lists, depending on device type. Tabs and lists allow viewing all the connected types. Computer IDs are included for all devices, which are prefaced with an `@` sign wherever listed (except the coordinator that spells out "COMPUTER".

<img width="400" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/b678e07c-230e-4900-8fbe-75d358e83a10">
<img width="400" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/bac3e17f-ac56-424f-b33a-093093d7654a">

The coordinator gives a nice fancy output on its main monitor (including a nice little spinny line as it attempts to connect to the supervisor).

<img width="830" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/3eed32ae-4ba0-430e-a37a-de25baef1138">

Once everything's booted and connected, then you should be ready to go!

![image](https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/6b8297a4-9607-4462-bcb2-cf085797ecf1)

### Setup Failures

If your devices never connect and network lights stay off, check out [this page](FAQ-and-Common-Problems#my-computers-wont-connect-to-each-other). If you get a yellow light (or NT VERSION light) on any devices, make sure everything is up-to-date. If you see an orange light (or NT COLLISION) on the Reactor PLC, make sure none of your reactor PLC's have the same unit ID.

| Wrong Version | Duplicate Unit ID |
| --- | --- |
| <img width="350" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/c577904c-543e-474e-b609-a1ffa1236d4a"> | <img width="350" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/6a8665e9-e3f5-4e5f-9913-43d017eafbfc"> |

If your coordinator and supervisor have different settings for how many reactor units you have, you'll see this. You need to make sure both numbers match in their respective configurations.

![image](https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/a7deadfe-9f67-4b0d-ab90-131f7e2772f5)
