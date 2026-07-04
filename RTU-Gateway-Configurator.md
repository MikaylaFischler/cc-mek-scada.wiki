# RTU Gateway Configurator Tool

The RTU Gateway configurator tool can be brought up any time from the terminal by running `configure` on an RTU Gateway after installing the `rtu` application. It will automatically come up on application startup if there is no valid configuration present, as shown in the first screenshot below.

General Tips:
- You can paste values into number/text fields
- You can navigate around with `tab` and `shift`+`tab` (and arrow keys where applicable)
- You can `ctrl`+`a` or double click number/text fields to select all
- When configuring the system, fields will be pre-filled with any valid existing configuration data
- You will be shown a summary of settings before any are saved


## Table of Contents

1. [Main Menu](#main-menu)
1. [Change Log](#change-log)
1. [View Gateway Configuration](#view-gateway-configuration)
1. [Self-Check](#self-check)
1. [Import Legacy `config.lua`](#import-legacy-configlua)
1. [Configure System](#configure-system)
   1. [RTU Gateway Configuration Options](#rtu-gateway-configuration-options)
   1. [Network Configuration](#network-configuration)
   1. [Logging Configuration](#logging-configuration)
   1. [Color Options](#color-options)
      1. [Color Accessibility](#color-accessibility)
         1. [Color Modes](#color-modes)
      1. [Jump to Color Options](#jump-to-color-options)
   1. [Apply the Configuration](#apply-the-configuration)
1. [Peripheral Connections](#peripheral-connections)
1. [Redstone Connections](#redstone-connections)
1. [Generated Settings File](#generated-settings-file)

## Main Menu

Below are two examples of the main menu. If the configurator is started by the RTU Gateway app itself due to a lack of configuration, the red warning text in the first example will be present. If a configuration is present, the view gateway configuration, peripheral connections, redstone connections, and color options buttons will be enabled (unlike in the first example).

If a legacy config.lua file is present, the import option will be shown as seen below.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/84f42b01-dac9-4c63-a6b4-1db1421fb577">
<img width="500" alt="image" src="https://github.com/user-attachments/assets/6d0adee4-a3dd-4668-b35b-6a116164a3a2" />

## Change Log

There is an embedded configuration file change log that will show what fields have been changed, added, or removed. This will help you figure out why a previously valid configuration may no longer be valid.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/0be33d56-b7dc-48d2-9e71-6f1d7bb76411">

## View Gateway Configuration

Here you can view the current configuration of the RTU Gateway itself. This does not include configurations of the peripherals connected.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/b23a5193-a1ec-46e5-bb73-bdc7bd05d6c1">

## Self-Check

The RTU Gateway configurator includes a self-check routine that can check your configuration and connections, providing instructions on how to fix various issues.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/3ed10638-8ed2-4f79-ad25-396be4205ad2" />
<img width="500" alt="image" src="https://github.com/user-attachments/assets/f106f470-34a2-4d18-9659-876debb56eb4" />

## Import Legacy `config.lua`

This option is only available if rtu/config.lua is found. Those settings will be attempted to be imported and then a summary will be shown before the settings are saved.

It is strongly encouraged to only do this while all your peripherals are connected. Otherwise, you will see the below warning.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/50f5ef4c-34ab-4087-a04a-5e98b440df37">

If you choose to continue or you have all your devices connected, you will next see this screen summarizing the basic RTU Gateway configurations.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/4dec4469-83df-4e4c-9461-fde10e227edf">

Next is the import of peripheral configurations. If all devices are connected and existing configurations were valid, you should see a list of all your devices with the message 'validated':

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/4c8e99ae-97b6-449d-a1c5-96d58b027c23">

If some are disconnected or existing configurations are invalid, you will see these messages:

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/5959b7e2-d15e-447a-9a87-f287c0d5d968">

Next you will import the redstone configurations. This will show the input/output direction with an arrow, the redstone port name, the side and color, and the assignment (unit 1, facility, etc).

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/203028cc-7b24-4205-a275-6ba39f4a25d5">

If that all looks good, you should press apply and then you will see this screen.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/43c7f08f-0930-4f80-8a04-f41e275a86a5">

Or this one if there was somehow a problem saving the settings.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/9320443c-ad23-477b-b9a4-7f85dc77d37c">

## Configure System

This option will walk you through configuring the RTU Gateway. Fields will be pre-filled with existing configuration data if present, otherwise the defaults will be shown.

### RTU Gateway Configuration Options

The first and only gateway specific setting is the volume to use with the connected speakers. It is recommended to leave this at 1.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/c7333faf-5dd0-494b-8da1-1df0ad2b248f">

### Network Configuration

You can configure a wired and/or wireless modem for networking. If you select both, you can chose if the wireless modem should be preferred, otherwise the wired one will be. The preferred interface is the connection that will be maintained when available, only using the other when it is not.

> [!WARNING]
> Do not select a wired modem connected to anything except a communications network. If you share peripherals across multiple devices, you may incorrectly configure the same peripheral for multiple devices.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/8d0c1055-7943-46a6-bc1a-5a1fffdb833d" />

You will need to provide channel information next. These are the channels you have chosen per [this page](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Networking), or they may be the defaults. Defaults are perfectly fine on single player, though not recommended on multiplayer if any other people may be using this project.

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/5a96a194-0b7d-4b87-acab-9ddc83048e3f">

Next, continuing network configuration, there are some more options. There is the connection timeout, which decides how many seconds to wait before assuming the Supervisor is no longer available. If your server is very laggy, you may need to increase this, but be wary of the RTTs that the Supervisor shows on its front panel screens.

Second, for a very basic level of security/utility there is the connection range, which prevents the RTU Gateway from receiving any network packets that are beyond this distance away. A value of `0` disables this feature, allowing packets from any distance. Note, cross-dimensional packets (such as nether to overworld) have a nil distance, so with this feature enabled they will always be ignored. This is only applied on wireless connections, not wired ones.

> [!NOTE]
> This may be changed in the future to block packets with nil distance if a max range is configured.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/75ee1b0f-0dd8-4eee-be37-944580676db9" />

Finally for network configuration is a more solid security feature (solid enough for a block game). You can provide a passkey as a facility key (same for every device on your network) that will be used to perform an HMAC-MD5 message authentication hash on each packet transmitted and received over a wireless network. This verifies packets received are authentic and from one of your devices. It does NOT encrypt your data (that takes far too long), but there should be no need for it to do so. This feature prevents others from connecting to or even controlling your system.

Please **DO NOT USE ONE OF YOUR REAL PASSWORDS**. This key is stored in plaintext (human readable), so anyone who has access to that computer or the server's filesystem (like admins) can see it.

> [!TIP]
> Wired communications do not use the authentication, so they have less overhead. If you select them as preferred, the wireless network would only be used on failure of the wired one, allowing you to minimize performance impacts while maintaining security.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/8c4c0646-870d-4aac-93ad-a3ccb2f5f081" />

### Logging Configuration

Before reaching the summary page, you will configure logging. This is likely to be unmodified, unless you want to store log files on a separate disk in-game for storage size reasons. That would allow for larger log files.

- Log file modes are either "replace the log file each time the main RTU Gateway program starts" (not recommended) or "append to the log file each time the main RTU Gateway program starts" (recommended)
- Log path should be a valid path to somewhere that a file can be created, otherwise the system will error on start
- Debug messages are only really valuable for finding bugs of course, so if you have a problem and can send more detailed logs by reproducing the problem with debug messages enabled, that's ideal. If you are out to break the program, you might as well enable debug messages before you attempt to do so so the logs are already there. Do be aware this results in significantly larger log files, which may cause them to be recycled (cleared and restarted) more often if there are space problems.

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/819d755c-e4a4-41ba-9901-921e28fc5660">

### Color Options

With color options, you can customize themes and color accessibility options. The RTU Gateway has one theme option, which is for its front panel. Sandstone is the "light" theme (default), and Basalt is the "dark" theme.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/a23420d4-5882-4cbf-94a3-8be746262cf1">

#### Color Accessibility

Clicking "Accessibility" will bring up the color accessibility options. Here you will find a set of color modes intended to help with different types of colorblindness, plus options to change indicators to be black when off or change greens to be blues. The three colorblindness modes always set indicators to be black when off and green indicators to be blue, in addition to shifting the other colors used for indicators. For all modes, a preview of what the indicators will look like is shown. Note that exact colors vary by the theme you have selected since contrast needs to be maintained.

Non-standard color modes split up the NETWORK light on the front panel for clarity.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/e17b9b55-e073-418b-a67f-9bf0233c09d0">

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

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/8520590f-93a3-4a2e-af1a-2700e24c6d2a">

Once you apply, you will see this screen.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/270d7a5e-5fce-4078-8b12-5813862f4f2b">

Or this one if there was somehow a problem saving the settings.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/471654a4-2509-4b6c-9c67-4ba698eb59cb">

### Apply the Configuration

Lastly, you will see an overview of all the configurations that are going to be applied. Auth keys are hidden in this view until you use the unhide button (this does not affect how they are stored).

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/bf5f8a05-e9bb-4d37-8812-e4082202176d">

Once you apply, you will see this screen.

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/cb8c1b25-746a-49ba-b001-0cd6a7c78a63">

Or this one if there was somehow a problem saving the settings.

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/9320443c-ad23-477b-b9a4-7f85dc77d37c">

## Peripheral Connections

Here you can configure all the RTU peripherals you have. First, you will see a list of your currently configured devices. From here, you can edit an entry or delete an entry. Editing will bring up the same prompt as was used to initially create the peripheral entry.

Changes, BEFORE being applied, can be reverted with the `Revert Changes` button to the last peripherals configuration that was applied. Changes can be applied by using the `Apply` button.

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/a2bd073d-20b4-4246-8350-92ee6b7d3e0b">

If settings save successfully, you will see this first screen. If it fails, you will see this second screen.

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/8925f2e6-6d56-42bc-a0e6-6272674e200e">
<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/50dfd3a9-950e-481b-8aaf-678972288968">

Back to talking about that main menu. From there, you can add new peripherals with `Add +`. If peripherals are connected, supported, and not already configured, you will see them listed.

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/7be11822-2baf-4338-b551-feef79b9362a">

If you don't see your device, you can click `I don't see my device!` and you will see the below screen.

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/a261cd87-1544-4147-a33f-ecf7168fd45f">

If you know your device identifier and its type, you can manually add it with `Manual +`. If you think it is connected but it isn't showing up, then you should re-check the connection instead of using this option. This is intended if you are going to hook up a device later but already know its ID.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/38fed031-8c9e-4852-9f99-d29ba4ad35b6" />

After adding a device either from the connected device list or manually, you will see the associated form for that device type. All of these are listed below. For devices that need a reactor unit, you will be prompted for that (prefixed by `unit #`). For devices that need an index, you will be prompted for that as well (prefixed with the `#` symbol at the start of a configuration line). If a device can be either for the facility or for a unit, you will be able to select one or the other.

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/542b1f5d-f617-4569-a576-c09038778a5d">
<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/f9c729b5-f31a-4225-ba8a-76382d0c0089">
<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/5560cfb7-a657-4896-851c-874f95737ed8">
<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/b8266030-59a1-48c2-9424-f80e8c4fa167">
<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/8a75107f-5181-4ed4-8876-1f4633485fb8">
<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/b7db3320-4d48-44c7-b6da-473391a34468">

> [!IMPORTANT]
> For SNAs, you MUST select "the facility" when using Combined Facility Waste. If you aren't using Combined Facility Waste, you MUST select "reactor unit" and specify the unit. If you select the wrong option, it won't be found by the Supervisor.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/5a230265-8569-4a91-a319-9be9b3ad62a2" />
<img width="500" alt="image" src="https://github.com/user-attachments/assets/1689bbe5-dbb0-4261-896d-a333ce9551f8" />

You can then confirm the input and will be sent back to the main peripheral configuration page.

## Redstone Connections

Here you can configure all the RTU redstone connections you have. You can configure redstone both on the RTU Gateway computer itself and on any number of redstone relay peripherals.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/cc75925c-453a-4442-bea9-ece4914aa24c" />

If a redstone relay you previously configured can't be found, you can still configure it, but it won't work until reconnected.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/8881356e-d1c5-45f3-89db-40aa8d07b5d4" />

If a redstone relay you connected isn't showing up, you can click "I don't see my relay!" for tips on connecting it.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/0fe6074b-8298-4c20-8a99-1c205e63b5af" />

After selecting the computer (local) or redstone relay CONFIG button, you will see a list of your currently configured inputs and outputs (I/O). From here, you can edit an entry or delete an entry. Editing will bring up the same prompt as was used to initially create the I/O entry.

Changes, BEFORE being applied, can be reverted with the `Revert Changes` button to the last redstone configuration that was applied. Changes can be applied by using the `Apply` button.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/2fbcc8d0-15d7-46ec-8063-0e473413a3c6" />

If settings save successfully, you will see this first screen. If it fails, you will see this second screen.

<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/2adf3df1-b240-4096-927c-2c2140406ca1">
<img width="500" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/0d4c5a3a-8a47-4704-8e69-98e38c575de7">

On the config menu of an interface, you can add new redstone entries with `New +`. On the creation page shown below, you can select ashortcut (in green), one of the inputs denoted by `in` and colored yellow, or one of the outputs denoted by `out` and colored blue.

ALL_U_WASTE and ALL_F_WASTE create 4 new entries for each waste control output. The first generates per-unit waste redstone outputs and the second generates combined facility waste redstone outputs.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/c8d2d7df-08cc-421c-a5fc-aeeb3553a36a" />

> [!IMPORTANT]
> There are both F_WASTE and U_WASTE waste control outputs, which only work with and without combined facility waste selected on the Supervisor, respectively. Pressing `U_WASTE vs F_WASTE` will show you a screen with more information.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/fc1a0f01-8f86-4372-8679-35b452036c50" />

If you choose to use an `ALL_X_WASTE` shortcut, you will see one of the following screens. It indicates what action will be taken on creation, but I'll repeat that here. You can pick a side and select bundled, which will add 4 entries for that side under the colors red, orange, yellow, and lime. You can modify these later with `EDIT` on the main redstone configuration page shown previously. If you instead do not want to or cannot use bundled redstone, your side selection will be ignored and 4 entries with default sides left, back, right, and front.

Additionally, you need to set which reactor unit ID this waste processing is for if you selected `ALL_U_WASTE`.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/cd60dbcf-787f-4268-8ad9-a9f3927db98d" />
<img width="500" alt="image" src="https://github.com/user-attachments/assets/f05566db-2bdf-4f6d-8568-68fe0caa234b" />

Below is an example of an input, `F_SCRAM`, being configured as a bundled input from the top with the color magenta. Since this is a facility input, the Unit ID field is not present. If it was a unit input, then a Unit ID field would be present. This is shown in the second example below, `R_ACTIVE`, configured as an output to the bottom side.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/efdde393-8d7f-412a-9fca-0a87b2a55848" />
<img width="500" alt="image" src="https://github.com/user-attachments/assets/6ebf1df5-bd19-4d23-891b-23bedabb3271" />
