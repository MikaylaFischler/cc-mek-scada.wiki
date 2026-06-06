### User Experience

* ComputerCraft versions prior to [this fix](https://github.com/cc-tweaked/CC-Tweaked/issues/1243) will not display 12-hour time correctly.
* Monitors [have been found to freeze under some circumstances](https://github.com/cc-tweaked/CC-Tweaked/issues/1560) in newer versions of CC: Tweaked. So far, it appears chunkloading the monitors & computers avoids this issue, but always make sure the clocks on the main and flow monitors are updating and that the PLC Heartbeat on the unit monitors are blinking. Those indications mean that the data you see is being refreshed. This is resolved by [CC-Tweaked #1560](https://github.com/cc-tweaked/CC-Tweaked/issues/1560).

### Compatibility

* Beta versions of Advanced Peripherals may not have both radiation functions and therefor will not function with this system. Compatibility will not be patched.
* There [appears to be issues with Advanced Peripherals interaction with Mekanism on Minecraft 1.20](https://github.com/MikaylaFischler/cc-mek-scada/issues/365) versions of those mods that causes a game crash. This is out of my hands, since my software simply runs in ComputerCraft and can't catch exceptions. It is recommended to update your version of the mod if it is out of date. Otherwise, you won't be able to use environment detectors as radiation monitors. This is resolved by [AdvancedPeripherals #532](https://github.com/SirEndii/AdvancedPeripherals/issues/532)
* ComputerCraft 1.114.0 has a [bug that prevents monitor touch events from working correctly](https://github.com/cc-tweaked/CC-Tweaked/issues/2010), so this system will not be usable on that version.
* Large SNAs from versions of Mekanism: More Machine prior to this fix https://github.com/lostmyself8/Mekanism-MoreMachine/issues/149 will not work.
* Large SNAs from versions of Mekanism: More Machine prior to this fix https://github.com/lostmyself8/Mekanism-MoreMachine/issues/177 will not display peak production rate correctly.
