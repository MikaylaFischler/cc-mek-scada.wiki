## Table of Contents

1. [Frequently Asked Questions](#frequently-asked-questions)
   1. [Where can I download this mod?](#where-can-i-download-this-mod)
   1. [What version of Minecraft do I need?](what-version-of-minecraft-do-i-need)
1. [Common Problems](#common-problems)
   1. [My computers won't connect to each other!](#my-computers-wont-connect-to-each-other)
   1. [My additional turbine/boiler isn't showing up.](#my-additional-turbineboiler-isnt-showing-up)
   1. [My valves aren't working.](#my-valves-arent-working)
   1. [My waste control isn't working.](#my-waste-control-isnt-working)

# Frequently Asked Questions

### Where can I download this mod?

It's not a mod, it's ComputerCraft Lua code. It needs at least Mekanism 10.1, which is first available on Minecraft 1.16.5. CC: Tweaked on 1.16.5 and later will work. Follow the setup guides on this Wiki or YouTube for what to do next.

### What version of Minecraft do I need?

Mekanism 10.1 came out for Minecraft 1.16.5, which has CC: Tweaked builds 1.97.0 through 1.101.3. I recommend using at least CC: Tweaked 1.101.3. Any Minecraft versions after 1.16.5 with any newer versions of those two mods will work!

> [!WARNING]
> There are bugs in various versions of CC: Tweaked and Advanced Peripherals that cause different problems. Please refer to [this page](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Known-Issues) for known issues.

# Common Problems

### My computers won't connect to each other!

This is always caused by one of the following:
1. **Use of Wireless Modems rather than Ender Modems.** Wireless Modems have limited range, so I always recommend using Ender Modems.
2. **Wrong channels.** All network channels with the same name must match across all devices in your network.
3. **Trusted range is too short.** Trusted ranges should either be zero to disable the functionality, or set large enough that all your devices can talk to each other.
4. **Facility authentication keys don't match.** Facility authentication keys need to be set on all or none of the devices in the network. If set, they need to all match. Please double check them.
5. **Communication protocol versions don't match.** If you see a yellow network light (or a lit NT VERSION light in color accessibility modes), then make sure all your devices on your network are up-to-date. Use `ccmsi update` to update your app.
6. **Duplicated computers.** In creative mode, middle clicking on a block lets you place more of that block. Doing this on a ComputerCraft computer will duplicate that computer, meaning every copy you place will have the same ID and therefore same files. This will cause seemingly mysterious issues and a generally non-functioning system.

There are specific cases as well (usually apply after things had been previously working, or some did connect):
1. Reactor PLC's with the same reactor unit ID will not connect if another Reactor PLC with that ID is already connected. Make sure you only have one Reactor PLC configured per reactor.
2. Devices with different communications protocol versions (can occur if not all devices are up-to-date) will not be able to talk to each other. Make sure all devices are up-to-date.

### My additional turbine/boiler isn't showing up.

If you didn't configure your Supervisor for that number of turbines/boilers, they won't show up on the main display. Adding peripherals you didn't initially configure the Supervisor to expect will nto make them appear. The Supervisor needs to know ahead of time what the facility setup is, including the number of units, turbines, boilers, dynamic tanks, and more.

### My valves aren't working.

Many misconfigurations can cause valve failures. First, make sure you see the valve on the Flow Monitor. If you didn't configure emergency coolant on the Supervisor for a unit, it won't work and won't show up.

<img width="150" alt="image" src="https://github.com/user-attachments/assets/79ca3dfc-1747-4213-9272-5b61e0005df7" />

If the valve is configured and the RTU Gateway has a redstone configuration for it and successfully connected to the Supervisor, the indicator with the valve name will turn on as shown above. The `PVxx-NAME` indicator is used for connection status. The `OPEN` light will turn on when the valve is commanded to open, and turn off when its commanded to close. If the valve state does not match this indicator, something is wrong with how you set it up.

Common causes include:
- The redstone or interface connector is placed on a different side than you configured.
- You selected different bundled colors than you set in-world.
- The pressurized tube or mechanical pipe was not right clicked with a Mekanism configurator tool to make it redstone sensitive.

When using bundled redstone from Immersive Engineering:
- Redstone Connectors must be set as output and with the correct color matching your configuration.
- Redstone Interface Connectors must be used for the computer end of the connection. **Placing a non-interface Redstone Connector on the computer won't transmit the bundled signals.**


### My waste control isn't working.

Multiple things can cause issues with waste management. Ensure all the redstone signals are configured correctly on the RTU Gateway (U_WASTE_ ports for normal mode, or F_WASTE_ ports **only** if you specifically enabled combined facility waste).

If you haven't followed it already, here is the [Redstone Waste Setup Guide](Waste-Setup).

You can check if the redstone signals are correct by using redstone lamps and trying different output modes (bundled or unbundled) on the RTU Gateway to find the source of the problem.

Common causes include:
- The RTU Gateway is not connected to the Supervisor.
- The redstone or interface connector is placed on a different side than you configured.
- You selected different bundled colors than you set in-world.
- You picked `F_WASTE_` when you should have used `U_WASTE_` or vice versa (`F_WASTE_` only when using Combined Facility Waste).
- The pressurized tube was not right clicked with a Mekanism configurator tool to make it redstone sensitive.

When using bundled redstone from Immersive Engineering:
- Redstone Connectors must be set as output and with the correct color matching your configuration.
- Redstone **Interface** Connectors must be used for the computer end of the connection. **Placing a non-interface Redstone Connector on the computer won't transmit the bundled signals.**