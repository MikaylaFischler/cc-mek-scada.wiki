# Reactor PLC Configurator Tool

The Reactor PLC configurator tool can be brought up any time from the terminal by running `configure` on a Reactor PLC after installing the `reactor-plc` application. It will automatically come up on application startup if there is no valid configuration present, as shown in the first screenshot below.

General Tips:
- You can paste values into number/text fields
- You can navigate around with `tab` and `shift`+`tab` (and arrow keys where applicable)
- You can `ctrl`+`a` or double click number/text fields to select all
- When configuring the system, fields will be pre-filled with any valid existing configuration data
- You will be shown a summary of settings before any are saved

## Table of Contents

1. [Main Menu](#main-menu)
1. [Change Log](#change-log)
1. [View Configuration](#view-configuration)
1. [Self-Check](#self-check)
1. [Import Legacy `config.lua`](#import-legacy-configlua)
1. [Configure System](#configure-system)
   1. [PLC Configuration Options](#plc-configuration-options)
   1. [Network Configuration](#network-configuration)
   1. [Logging Configuration](#logging-configuration)
   1. [Color Options](#color-options)
      1. [Color Accessibility](#color-accessibility)
         1. [Color Modes](#color-modes)
      1. [Jump to Color Options](#jump-to-color-options)
   1. [Apply the Configuration](#apply-the-configuration)

## Main Menu

Below are two examples of the main menu. If the configurator is started by the Reactor PLC app itself due to a lack of configuration, the red warning text in the first example will be present. If a configuration is present, the view option and color options button will be enabled (unlike in the first example).

If a legacy `config.lua` file is present, the import option will be shown as seen below. 

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/9d9ae292-7124-435d-ac20-de7e44f5f74e">
<img width="500" alt="image" src="https://github.com/user-attachments/assets/9f6b5afa-bd8c-4618-ad4e-a2c86f4fbdac" />

## Change Log

There is an embedded configuration file change log that will show what fields have been changed, added, or removed. This will help you figure out why a previously valid configuration may no longer be valid.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/c13ff620-d883-42d4-8ea4-471321c8a684">

## View Configuration

This option shows the currently active configuration of the device. Facility authentication keys will be censored via asterisks, but can be shown via the unhide button.

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/e1e9bac3-26d5-48d6-ab89-9d8a3646670e">

## Self-Check

The Reactor PLC configurator includes a self-check routine that can check your configuration and connections, providing instructions on how to fix various issues.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/c7671cb8-b43f-48a5-815a-1a235fa621fa" />

## Import Legacy `config.lua`

This option is only available if `reactor-plc/config.lua` is found. Those settings will be attempted to be imported and then a summary will be shown before the settings are saved.

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/9bb9f545-73bb-4e35-b311-34ac82c58ae7">

Afterwards you will see this prompt.

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/0a7672a8-c06e-4a84-bebe-2f584e56d688">

Or this one if there was somehow a problem saving the settings.

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/53176752-daa3-4eb4-b505-3e746238b6f1">

## Configure System

This option will walk you through configuring the Reactor PLC. Fields will be pre-filled with existing configuration data if present, otherwise the defaults will be shown.

### PLC Configuration Options

The first option is if this device should be configured as networked. In most cases you want to do this, but if you don't want to have a whole system, you can set it as not networked. When not networked, it will run as a standalone safety system that will provide all the safety checks a redstone setup could, and more! (plus emergency coolant control if configured later)

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/b9f26111-cdc0-42c3-b09e-80029f281d83">

Next you will set the Unit ID. If you have a networked reactor, you are currently limited to unit ID's 1 through 4. If not networked, this is more just for show or organization, so it supports 1 to 999.

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/3e1fe21a-0cfa-46e2-aa75-16ecab2ab95b">

Next you have the option to configure emergency coolant control. This is distinct from the Supervisor's emergency coolant control that operates through RTUs. This is recommended for non-networked PLCs, but you can also set it up with networked ones to. Just make sure that emergency coolant pipes allow flow with either this signal or a signal from the RTU Gateway, not both in sequence (since that would require both to be active, not providing any safety redundancy). For example, one water pipe could be controlled by the PLC and a separate pipe could be controlled by an RTU.

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/cb219b06-7d49-459f-bf32-ba115a9c4444">
<img width="500" alt="image" src="https://github.com/user-attachments/assets/8711f93b-c6c0-428d-a31e-4a6a02e139f7" />

If you have a non-standard connection, you may chose the advanced option of inverting this redstone output. Normally, pipes are closed with a redstone signal, so you should not invert this. If you have intermediate redstone components and need to invert it, you may do so here.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/f34d3e37-cf8e-4d8e-9169-3f19974b3ebf" />

The PLC performs burn rate ramping when requested by the Supervisor under automatic control. This now defaults to a fast ramp profile, which will start slow then accelerate after stabilizing at 40 mB/t. If your setup fails to keep up, make sure you have auxiliary coolant, or you will instead need to disable this feature. The accelerated rate is a percentage of the max burn, so lower burn rate reactors will not have a noticeable increase in ramp rate.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/00782c4e-b033-4a37-be4f-7457085cb3b3" />

The below warning is shown before you proceed to confirm your understanding.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/8ff043f9-a0cf-4fdb-b787-6c409013219a" />

Next, you can configure another automatic control setting. Fuel based maximum burn rate limiting enables the PLC's ability to limit the maximum burn rate to match fuel input levels after dropping below 30% fuel fill during auto control. If you have bursty injection of fuel, like with an Applied Energistics 2 export bus, the burn rate will fluctuate but will still try to follow the overall input rate. This works best with smooth injection from a Mekanism pipe. The minimum rate it will slow to is 0.01 mB/t.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/2b92c59b-6b87-459f-bc51-1670ebe6f696" />

For diagnostics (or curiosity), a diagnostics panel is available on the Reactor PLC's front panel. The button to access this is only shown if you enable it here. Note that this panel involves rapid updating of data, so it is better to not use it when you don't need it. This means pressing BACK before you escape out of the computer view. If you leave it up and walk away, it will still have a performance penalty.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/bfb35201-6887-4a4f-87bb-57b7be108e32" />

### Network Configuration

For networked Reactor PLCs, you will need to provide channel information next. These are the channels you have chosen per [this page](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Networking), or they may be the defaults. Defaults are perfectly fine on single player, though not recommended on multiplayer if any other people may be using this project.

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/d42d62cc-e32c-4a91-92ce-759aea0f30de">

You can configure a wired and/or wireless modem for networking. If you select both, you can chose if the wireless modem should be preferred, otherwise the wired one will be. The preferred interface is the connection that will be maintained when available, only using the other when it is not.

> [!CAUTION]
> Do not select a wired modem connected to anything except a communications network. If you connect it to a cable with other fission reactors, the Reactor PLC may pick another one even if that one is used by another Reactor PLC, leaving some unprotected.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/a408c490-2d31-4b51-a51b-f04165b37f20" />

Next, continuing network configuration, there are some more options. There is the connection timeout, which decides how many seconds to wait before assuming the Supervisor is no longer available (resulting in a SCRAM if the reactor was running). If your server is very laggy, you may need to increase this, but be wary of the RTTs that the Supervisor shows on its front panel screens.

Second, for a very basic level of security/utility there is the connection range, which prevents the PLC from receiving any network packets that are beyond this distance away. A value of `0` disables this feature, allowing packets from any distance. Note, cross-dimensional packets (such as nether to overworld) have a nil distance, so with this feature enabled they will always be ignored. This is only applied on wireless connections, not wired ones.

> [!NOTE]
> This may be changed in the future to block packets with nil distance if a max range is configured.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/7401de5e-40d1-4462-9fad-33d47520e664" />

Finally for network configuration is a more solid security feature (solid enough for a block game). You can provide a passkey as a facility key (same for every device on your network) that will be used to perform an HMAC-MD5 message authentication hash on each packet transmitted and received over a wireless network. This verifies packets received are authentic and from one of your devices. It does NOT encrypt your data (that takes far too long), but there should be no need for it to do so. This feature prevents others from connecting to or even controlling your system.

Please **DO NOT USE ONE OF YOUR REAL PASSWORDS**. This key is stored in plaintext (human readable), so anyone who has access to that computer or the server's filesystem (like admins) can see it.

> [!TIP]
> Wired communications do not use the authentication, so they have less overhead. If you select them as preferred, the wireless network would only be used on failure of the wired one, allowing you to minimize performance impacts while maintaining security.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/604852db-e2c5-4c30-8dcd-b83c88f1bec9" />

### Logging Configuration

Before reaching the summary page, you will configure logging. This is likely to be unmodified, unless you want to store log files on a separate disk in-game for storage size reasons. That would allow for larger log files.

- Log file modes are either "replace the log file each time the main PLC program starts" (not recommended) or "append to the log file each time the main PLC program starts" (recommended)
- Log path should be a valid path to somewhere that a file can be created, otherwise the system will error on start
- Debug messages are only really valuable for finding bugs of course, so if you have a problem and can send more detailed logs by reproducing the problem with debug messages enabled, that's ideal. If you are out to break the program, you might as well enable debug messages before you attempt to do so so the logs are already there. Do be aware this results in significantly larger log files, which may cause them to be recycled (cleared and restarted) more often if there are space problems.

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/5332f450-2ccc-4e9b-880f-3bf267d8b28a">

### Color Options

With color options, you can customize themes and color accessibility options. The Reactor PLC has one theme option, which is for its front panel. Sandstone is the "light" theme (default), and Basalt is the "dark" theme.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/0d42b689-3076-4fa2-99bb-961ff83e1dd1">

#### Color Accessibility

Clicking "Accessibility" will bring up the color accessibility options. Here you will find a set of color modes intended to help with different types of colorblindness, plus options to change indicators to be black when off or change greens to be blues. The three colorblindness modes always set indicators to be black when off and green indicators to be blue, in addition to shifting the other colors used for indicators. For all modes, a preview of what the indicators will look like is shown. Note that exact colors vary by the theme you have selected since contrast needs to be maintained.

Non-standard color modes split up the NETWORK light on the front panel for clarity.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/b9c4e8f1-dac6-433f-b514-73dba7eda552">

See [this page](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Color-Accessibility) for details on colorblindness modes.

##### Color Modes
- `Standard`: Standard green/yellow/red shades with color tinted backgrounds.
- `Deuteranopia`: Colorblindness mode targeted for Deuteranopia that uses modified blue/yellow/red shades with black backgrounds. This has the same blue shade as Protanopia, but red and yellow are different.
- `Protanopia`: Colorblindness mode targeted for Protanopia that uses modified blue/yellow/red shades with black backgrounds. This has the same blue shade as Deuteranopia, but red and yellow are different.
- `Tritanopia`: Colorblindness mode targeted for Tritanopia that uses modified blue/yellow/red shades with black backgrounds.
- `Blue for 'Good'`: Swaps blue in place of green in indicators. Uses standard shades for yellow and red, and maintains color tinted backgrounds.
- `Standard + Black`: Same as `Standard`, except indicators have black backgrounds.
- `Blue + Black`: Same as `Blue for 'Good'`, except indicators have black backgrounds.

#### Jump to Color Options

If you jump to the color options from the main page, you will be able to apply the settings right away afterwards.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/d0b6df36-4791-4203-adee-9d57510f4651">

Once you apply, you will see this screen.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/b9a7cdc7-46ba-4591-81de-6eeff47be9f5">

Or this one if there was somehow a problem saving the settings.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/246df923-0801-42f7-aa6c-7d57980b929e">

### Apply the Configuration

Lastly, you will see an overview of all the configurations that are going to be applied. Auth keys are hidden in this view until you use the unhide button (this does not affect how they are stored).

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/8aa7aa94-16c4-4021-a007-3d0f2b05cfbc">

Once you apply, you will see this screen.

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/6feb754b-728d-45e6-b5c9-355263365b9a">

Or this one if there was somehow a problem saving the settings.

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/53176752-daa3-4eb4-b505-3e746238b6f1">