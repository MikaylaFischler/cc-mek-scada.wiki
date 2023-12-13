### Installer
* ~~RTU `purge` uninstallation with the installer will fail to remove the log file if the RTU has already been uninstalled with `remove`. This can't be easily fixed until the new config architecture is implemented (see issue [#145](https://github.com/MikaylaFischler/cc-mek-scada/issues/145)).~~

### User Experience
* ComputerCraft versions prior to [this fix](https://github.com/cc-tweaked/CC-Tweaked/issues/1243) will not display 12-hour time correctly.

### Compatibility
* Beta versions of Advanced Peripherals may not have both radiation functions and therefor will not function with this system. Compatibility is unlikely to be patched.
* ~~There [appears to be issues with Advanced Peripherals interaction with Mekanism on Minecraft 1.20](https://github.com/MikaylaFischler/cc-mek-scada/issues/365) versions of those mods that causes a game crash. This is out of my hands, since my software simply runs in ComputerCraft and can't catch exceptions. It is recommended to see if there are updates or contact those mod authors. In the mean time, you won't be able to use environment detectors as radiation monitors.~~ Resolved by [AdvancedPeripherals #532](https://github.com/SirEndii/AdvancedPeripherals/issues/532)
