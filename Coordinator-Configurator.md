# Coordinator Configurator Tool

The Coordinator configurator tool can be brought up any time from the terminal by running `configure` on a Coordinator after installing the `coordinator` application. It will automatically come up on application startup if there is no valid configuration present, as shown in the first screenshot below.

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
1. [Import Legacy `config.lua`](#import-legacy-configlua)
1. [Configure System](#configure-system)
   1. [Network Configuration](#network-configuration)
   1. [Facility Configuration](#facility-configuration)
   1. [Coordinator UI Configuration](#Coordinator-ui-configuration)
   1. [Monitor Configuration](#monitor-configuration)
      1. [Monitor Requirements](#monitor-requirements)
      1. [Legacy Options](#legacy-options)
      1. [Monitor Assignment](#monitor-assignment)
   1. [Logging Configuration](#logging-configuration)
   1. [Color Options](#color-options)
      1. [Color Accessibility](#color-accessibility)
         1. [Color Modes](#color-modes)
      1. [Jump to Color Options](#jump-to-color-options)
   1. [Apply the Configuration](#apply-the-configuration)

## Main Menu

Below are two examples of the main menu. If the configurator is started by the Coordinator app itself due to a lack of configuration, the red warning text in the first example will be present. If a configuration is present, the view option and color options button will be enabled (unlike in the first example).

If a legacy `config.lua` file is present, the import option will be shown as seen below. 

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/dc596c70-614d-422e-95bf-1235e551981d">
<img width="500" alt="image" src="https://github.com/user-attachments/assets/b61ee3e2-d098-4a3c-980f-821214b63518" />

You can jump directly to the color options using the Color Options button.

The Coordinator can also detect some monitor misconfigurations. If it does, it will launch the configurator and include a message within the red text, like below.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/572b2976-8b52-4e14-a57c-b759db68415f" />

## Change Log

There is an embedded configuration file change log that will show what fields have been changed, added, or removed. This will help you figure out why a previously valid configuration may no longer be valid.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/dd572fa9-d16c-46e3-8326-165a6be6aa56">

## View Configuration

This option shows the currently active configuration of the device. Facility authentication keys will be censored via asterisks, but can be shown via the unhide button.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/b53597fa-c749-4a87-b9fb-1ba05a034c6f">
<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/c82a9b85-7cbc-4e52-a355-4ee856b7a05b">

## Import Legacy `config.lua`

This option is only available if `Coordinator/config.lua` is found. Those settings will be attempted to be imported and then a summary will be shown before the settings are saved.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/cb9fc439-3012-4552-92b5-042776e6e48a">

Afterwards you will see this prompt. You may notice the `coord.settings` file is not previously mentioned here. It was [previously used](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Legacy-Coordinator-Settings-File) to remember burn rate targets, limits, modes, waste configurations, etc that the user makes while using the system. This information is automatically brought into the new settings file `Coordinator.settings`.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/f9912dce-c1a1-4ef5-b595-a8f03d6848fc">

Or this one if there was somehow a problem saving the settings.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/08a945fb-fde6-43d1-b6ec-9c86a1a45128">

## Configure System

This option will walk you through configuring the Coordinator. Fields will be pre-filled with existing configuration data if present, otherwise the defaults will be shown.

### Network Configuration

You can configure a wired and/or wireless modem for networking. If you select both, you can chose if the wireless modem should be preferred, otherwise the wired one will be. The preferred interface is the connection that will be maintained when available, only using the other when it is not. Wireless networking is required for Pocket support.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/126d9b45-a5c9-484c-8f59-9260ae477c53" />

> [!WARNING]
> Do not select a wired modem connected to anything except a communications network. If you share peripherals across multiple devices, you may incorrectly configure the same peripheral for multiple devices.

If you chose both wired and wireless, you can select preference on the next page. The preferred interface is the connection that will be maintained when available, only using the other when it is not.

You may also chose to enable Pocket computer access, which will allow any Pocket computer connecting to the network to view information and change the system state (start/stop, edit setpoints, etc).

<img width="500" alt="image" src="https://github.com/user-attachments/assets/da9d55e8-014d-4b4a-91e8-e817bdcba1d6" />

If you selected wired networking only, that is automatically the preference and Pocket access is not possible.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/2c11cb47-bb79-43cf-b027-4be59d08b7bb" />

You will need to provide channel information next. These are the channels you have chosen per [this page](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Networking), or they may be the defaults. Defaults are perfectly fine on single player, though not recommended on multiplayer if any other people may be using this project.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/bb83f3f5-3b40-4bdc-8437-547dd998b165">

Next, continuing network configuration, there are some more options. There are the connection timeouts, which decides how many seconds to wait before assuming the connected devices are no longer available. If your server is very laggy, you may need to increase this, but be wary of the RTTs that the Supervisor shows on its front panel screens.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/04dccf4d-a371-4ed8-8125-13387971cd92">

After that, for a very basic level of security/utility there is the connection range, which prevents the Coordinator from receiving any network packets that are beyond this distance away. A value of `0` disables this feature, allowing packets from any distance. Note, cross-dimensional packets (such as nether to overworld) have a nil distance, so with this feature enabled they will always be ignored. This is only applied on wireless connections, not wired ones.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/3e235ad0-d97d-4bc9-a6cd-93e4c0a03db7" />

Finally for network configuration is a more solid security feature (solid enough for a block game). You can provide a passkey as a facility key (same for every device on your network) that will be used to perform an HMAC-MD5 message authentication hash on each packet transmitted and received over a wireless network. This verifies packets received are authentic and from one of your devices. It does NOT encrypt your data (that takes far too long), but there should be no need for it to do so. This feature prevents others from connecting to or even controlling your system.

Please **DO NOT USE ONE OF YOUR REAL PASSWORDS**. This key is stored in plaintext (human readable), so anyone who has access to that computer or the server's filesystem (like admins) can see it.

> [!TIP]
> Wired communications do not use the authentication, so they have less overhead. If you select them as preferred, the wireless network would only be used on failure of the wired one, allowing you to minimize performance impacts while maintaining security.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/4fce6902-ddf3-4f69-9198-064283e7f42b" />

### Facility Configuration

You have the option of loading reactor unit count and cooling configuration (number of boilers and turbines in this case) information from the Supervisor. This allows this configurator to accurately calculate monitor requirements. If you choose to skip (skip button enables after a short delay), you'll need to enter the unit count manually, and the computed monitor requirements will have to estimate dimensions rather than give specifics. Estimations will be denoted with an asterisk (*).

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/aa929722-91ec-46e8-93ce-f4d2c4a5b7cf">

When you connect, you'll see this if it succeeds. If there was a problem, there will be a message shown. Note that just like with general connection issues, it could fail if you are using ender modems rather than wireless modems, your network channels are wrong, trusted ranges are too short (if enabled), or the facility keys do not match (if set).

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/92b23655-c252-448f-b850-7a8720a06de2">
<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/6ebc6554-ad42-4b0c-8189-da8709b71d40">

After connecting and clicking 'Next', you will be shown the summary of the recorded data received from the Supervisor. 

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/7da18f9d-2886-4e90-a7ad-2423c40ceae4">

If you skip the connection, you'll need to manually enter the number of reactor units in the system. If this does not match the Supervisor, the Coordinator won't connect when you start up. By manually entering this rather than connecting to the Supervisor, the cooling configuration won't be shared with the Coordinator, so monitor size requirements on the next screen will be estimations rather than exact requirements.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/2ddc2714-bdac-42b1-ada9-d3a27994e959">

### Coordinator UI Configuration

On this page you can choose between various UI format preferences. You can customize the clock format used on the main and flow monitors, the temperature and energy scales, and the color of plutonium and polonium pellet representations. The pellet colors changed after Mekanism 10.4+, so the waste coloring can be selected to match that.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/84d05548-f1f8-4223-a9eb-e6a5c91fbe37" />

The flow monitor includes optional detailed pop-up window views for reactors, boilers, and turbines. Enabling these may negatively impact performance. This may increase flow monitor height requirements, which will be computed for you and shown later in the Monitor Configuration section.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/75fd1603-2922-4390-ae83-d908806e90f0" />

Lastly for the UI, you can disable the splash screens shown at startup. It's recommended to keep these on, but if you want to see the GUI elements render and the main view screen's log outputs, you can disable this.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/748dd07b-b45a-46d8-8af7-5e3199fc6020" />

### Monitor Configuration

#### Monitor Requirements

Based on prior selections and Supervisor cooling information, the Coordinator configurator tool will attempt to calculate monitor requirements. If you manually entered your reactor unit count, the main view monitor calculation could be inaccurate, at which point an asterisk (*) would appear next to it.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/69f75e67-d70f-454b-9640-d45ce41099cc">

Note that sometimes it will say "at least" for main or flow view monitors as you can always make them taller (up to 6 high) than the requirement (though that will result in just empty space).

#### Legacy Options

For now there is one option if you click "Legacy Options" on the requirements screen. This option is shown below, and disables the requirement for a flow monitor display. This is highly discouraged, as this functionality will be removed at some point before this code exits its beta release state and has a full release. This is meant for facilities that were built in the past with aesthetics in mind that do not have space for a flow monitor. At some point you'll need to upgrade, but for now you still have time.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/a80646a6-516b-404a-8994-6964f3d9b8ea">

#### Monitor Assignment

On this page you will see a list of connected monitors, their current assignment (or 'Unused'), and their dimensions (width x height). This page will automatically update if you connect, disconnect, or resize monitors. Note that the "UNSET" buttons are only enabled once you have configured that particular monitor.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/c24ec462-f90f-4609-bf83-50e4a5fa27ab">

When you hit set, you'll see a screen for assigning that monitor. Be sure to read the text on that screen, as it is dynamic based on the size of the monitor you selected. The tool will identify what that monitor can fit and let you know. Below I selected an 8x6 monitor, which per the prior requirements screen can fit a main or flow display. Based on your assignments, the tool will pre-select the expected assignment. If you have assigned a main monitor and either your flow monitor or main monitor would fit a screen, it'll be smart enough to pre-select the flow monitor instead of pre-selecting a screen you already set. Note that that only applies if monitor sizes make sense. The default if none fit will just be main since there isn't an option for none :)

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/1a0d9186-3966-4ac1-96fb-f99fc36ef702">

If you make an invalid selection, you'll get a warning, as shown below.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/e1622e26-a01f-4b48-8a35-fa5148c11e20">

Setting it as Main, you'll end up back at the list again, but with that assignment updated. You can go back to the prior step if you want in order to check the requirements again if you wish.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/2b5d7d70-1def-47cd-946e-5a9ac33e5c5f">

Next I resized the flow monitor to fit (note that the previously shown height of 7 is not actually possible in-game, but it was with the CraftOS-PC app on my computer).

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/0dc949b2-62fb-4f14-8237-7f9db0cb06e6">

Now that it fits I can assign it as my flow monitor, and since I already assigned a main monitor, it'll pre-select that.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/b95e460f-ef9f-4c73-99fc-1b678967a75a">

Lastly (order doesn't matter) I set all the unit displays except for Unit 4. If you miss any screens, you'll see a message at the bottom telling you which one (if multiple, it will just tell you one of them).

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/cffca4e9-27e4-45aa-8cef-d9efc43958db">

Assigning Unit 4 and hitting next will then allow me to continue on with configuration.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/9a394cc8-3ea6-4a6d-b6bb-3493288a6f81">

### Speaker Configuration

Here you can adjust the volume of the speaker used to play alarms. It is recommended to leave this at 1, which is the default.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/9f4fe3b4-6cd8-45c2-86be-f57dd5dc1276">

### Logging Configuration

Before reaching the summary page, you will configure logging. This is likely to be unmodified, unless you want to store log files on a separate disk in-game for storage size reasons. That would allow for larger log files.

- Log file modes are either "replace the log file each time the main Coordinator program starts" (not recommended) or "append to the log file each time the main Coordinator program starts" (recommended)
- Log path should be a valid path to somewhere that a file can be created, otherwise the system will error on start
- Debug messages are only really valuable for finding bugs of course, so if you have a problem and can send more detailed logs by reproducing the problem with debug messages enabled, that's ideal. If you are out to break the program, you might as well enable debug messages before you attempt to do so so the logs are already there. Do be aware this results in significantly larger log files, which may cause them to be recycled (cleared and restarted) more often if there are space problems.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/3bb32457-116d-4efd-90d0-4cdd0c7f4a0a">

### Color Options

With color options, you can customize themes and color accessibility options. The Coordinator has two different themes it uses. The main UI theme is used for the main, flow, and unit display monitors. The front panel theme is used for the Coordinator's front panel. The top options, Smooth Stone and Sandstone, are the "light" themes (default). The bottom options, Deepslate and Basalt, are the "dark" themes.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/5dfba6b1-468b-41b8-a7fe-dadb5fd83213">

#### Color Accessibility

Clicking "Accessibility" will bring up the color accessibility options. Here you will find a set of color modes intended to help with different types of colorblindness, plus options to change indicators to be black when off\* or change greens to be blues. The three colorblindness modes always set indicators to be black when off\* and green indicators to be blue, in addition to shifting the other colors used for indicators. For all modes, a preview of what the indicators will look like is shown. Note that exact colors vary by the theme you have selected since contrast needs to be maintained.

Non-standard color modes split up the NETWORK light on the front panel for clarity. Note that front panel LEDs have color tinted backgrounds while indicators on the Coordinator displays use gray or black.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/355a0049-7ab6-4269-a24c-b8848dfa3386">

See [this page](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Color-Accessibility) for details on colorblindness modes.

##### Color Modes
- `Standard`: Standard green/yellow/red shades with gray backgrounds (color tinted on front panel).
- `Deuteranopia`: Colorblindness mode targeted for Deuteranopia that uses modified blue/yellow/red shades with black backgrounds\*. This has the same blue shade as Protanopia, but red and yellow are different.
- `Protanopia`: Colorblindness mode targeted for Protanopia that uses modified blue/yellow/red shades with black backgrounds\*. This has the same blue shade as Deuteranopia, but red and yellow are different.
- `Tritanopia`: Colorblindness mode targeted for Tritanopia that uses modified blue/yellow/red shades with black backgrounds\*.
- `Blue for 'Good'`: Swaps blue in place of green in indicators. Uses standard shades for yellow and red, and maintains gray backgrounds (color tinted on front panel).
- `Standard + Black`: Same as `Standard`, except indicators have black backgrounds\*.
- `Blue + Black`: Same as `Blue for 'Good'`, except indicators have black backgrounds\*.

\* \- Indicator background is black, except when the background the indicator is on is black.

#### Jump to Color Options

If you jump to the color options from the main page, you will be able to apply the settings right away afterwards.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/bef7a143-ea1b-4020-ab95-bb856704de1a">

Once you apply, you will see this screen.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/1e963ebf-8682-41e8-8a68-67281d26782b">

Or this one if there was somehow a problem saving the settings.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/4c979a2c-b8da-4065-8ab2-da9af9d9dbf1">

### Apply the Configuration

Lastly, you will see an overview of all the configurations that are going to be applied. Auth keys are hidden in this view until you use the unhide button (this does not affect how they are stored).

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/fe11d855-0e9c-41fe-98a7-0a98f6d86d2e">

Once you apply, you will see this screen.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/62619395-6011-476d-b036-7b7c0158f487">

Or this one if there was somehow a problem saving the settings.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/08a945fb-fde6-43d1-b6ec-9c86a1a45128">