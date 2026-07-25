# Supervisor Configurator Tool

The Supervisor configurator tool can be brought up any time from the terminal by running `configure` on a Supervisor after installing the `supervisor` application. It will automatically come up on application startup if there is no valid configuration present, as shown in the first screenshot below.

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
   1. [Facility Configuration](#facility-configuration)
      1. [Unit Setup](#unit-setup)
      1. [Facility Tanks](#facility-tanks)
         1. [All Tank Modes](#all-tank-modes)
      1. [Auxiliary Coolant](#auxiliary-coolant)
      1. [Extended Idling](#extended-idling)
      1. [Polonium Statistics](#polonium-statistics)
      1. [Combined Facility Waste](#combined-facility-waste)
      1. [Energy Storage System](#energy-storage-system)
   1. [Mekanism Configuration](#mekanism-configuration)
   1. [Network Configuration](#network-configuration)
   1. [Logging Configuration](#logging-configuration)
   1. [Color Options](#color-options)
      1. [Color Accessibility](#color-accessibility)
         1. [Color Modes](#color-modes)
      1. [Jump to Color Options](#jump-to-color-options)
   1. [Apply the Configuration](#apply-the-configuration)

## Main Menu

Below are two examples of the main menu. If the configurator is started by the Supervisor app itself due to a lack of configuration, the red warning text in the first example will be present. If a configuration is present, the view option and color options button will be enabled (unlike in the first example).

If a legacy `config.lua` file is present, the import option will be shown as seen below. 

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/4adbdabf-46a1-48b4-ab9b-194e1c9732d7">
<img width="500" alt="image" src="https://github.com/user-attachments/assets/f73a591f-e82f-490e-8959-27d58df9a1dc" />

## Change Log

There is an embedded configuration file change log that will show what fields have been changed, added, or removed. This will help you figure out why a previously valid configuration may no longer be valid.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/cd4dc8b2-280e-451b-aed0-8f90a12ce88e">

## View Configuration

This option shows the currently active configuration of the device. Facility authentication keys will be censored via asterisks, but can be shown via the unhide button.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/6ef6ba39-e991-4062-a72b-c80ae9e32c3c">
<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/a38ab939-28bf-4295-82b6-7e98da31d9ab">
<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/43fd0ffe-15b2-4349-8ab6-a608a3e0c055">

## Import Legacy `config.lua`

This option is only available if `Supervisor/config.lua` is found. Those settings will be attempted to be imported and then a summary will be shown before the settings are saved.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/3459c901-d763-4118-9d2c-0f56ff54646f">

Afterwards you will see this prompt.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/8fe44df7-77a2-4c0c-9c66-c46811a12b12">

Or this one if there was somehow a problem saving the settings.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/468ca409-5c76-4bd3-8eda-7a4328ea06c2">

## Configure System

This option will walk you through configuring the Supervisor. Fields will be pre-filled with existing configuration data if present, otherwise the defaults will be shown.

### Facility Configuration

Facility configuration begins with setting the number of reactor units present. The system currently supports 1 to 4 total units.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/d846eebf-8ed6-4296-935f-a3864c627650" />

#### Unit Setup

After setting the number of units, you will need to input the number of boilers and turbines each unit has in addition to if it has a connection to a dynamic tank used for emergency coolant. Each unit can have 0 to 2 boilers and 1 to 3 turbines. 

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/bd321040-b633-4cd5-a751-b36890976e61">

If you have indicated any units have dynamic tank connections, you will then be prompted about facility dynamic tanks. These are configured on an RTU as "for the facility" with an index (#1 for example). #1 would then translate to Tank F1 on the visualization used for dynamic tank mode selection described later.

If you choose to not use facility tanks, which is generally the path to take if you only have one reactor or have one tank per reactor, then the tanks connected to RTUs should be configured as "for a unit" with that unit's ID. If you mix and match these with facility tanks in facility tank mode, you will see these displayed on the right of the unit list as Tank U#, where Tank U1 would be the tank for unit 1.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/64dedc7d-e77f-4030-a917-419118a5b899">

More information about facility tank configuration can be found in the [Facility Tanks](#facility-tanks) section after the remainder of the facility configuration page discussion.

Depending on how you have tanks assigned, you can select if the tank is for sodium or water emergency coolant. Sodium emergency coolant is always supplied to the reactor, and you may need to remove excess sodium after activation of this safety feature. Water emergency coolant will go to the boiler or a water cooled reactor, and no excess draining will be necessary. You can only select sodium if all connected reactors to that unit/facility tank are sodium cooled, otherwise water will be the default and the option will be disabled.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/ad74a57a-21f5-4735-8824-f073a780bea0" />

Some users requested an option to minimize reactors flickering on/off when charge control is close to or reached the target charge level. You can configure behavior as described below.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/f75bbcaf-b6df-418b-bbaa-5c3308af30c6" />

#### Facility Tanks

When using dynamic tanks for emergency coolant, you have the option to assign them as facility devices rather than unit devices. Below, I have selected all four units as being connected to tanks in order to show the modes in full. If fewer than 4 tanks are selected, some modes will appear the same. If they appear the same, they will function the same.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/630fc8c2-6096-4396-b486-9a60a206e60d">
<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/e3f0b3ee-3a61-48aa-9c0f-1e0d40ecf6d6">

Once you have selected facility dynamic tanks, you can then pick which units are using facility tanks and which are using unit tanks, as shown in the first screen below. This allows mixing and matching of tanks in order to match whatever in-world connections are already present, as shown in the second screen below.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/bf2629a1-40bc-458c-8c88-f51d5dce3316">
<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/7c9c258e-734b-4fe7-a13c-60e805aa7dad">

There is an "About" button on this page that displays additional information and an example of how configuration works, which is shown below.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/60387e02-c2b9-4e72-af63-e6cbea5c76ef">

##### All Tank Modes

In order to demonstrate the different modes, this section contains previews for all of them when using 4 facility dynamic tanks. This was done using the below settings:

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/3fa79b1b-cfb6-4d0d-8025-654a72d733f9">

Below are the previews of all 8 of the different facility tank modes when using 4 facility dynamic tanks.

<details>
<summary><b>Click to expand.</b></summary>
<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/554b9526-6a22-4399-9f4e-78cf808d4459">
<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/7c7b703c-790e-44fc-9cdd-063049502de7">
<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/1b42b50b-3e86-4f4a-adfa-5bb3894536b5">
<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/91d9b9d4-2bf7-4722-b65c-fbf5971bccb8">
<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/0b1d4650-8866-45e3-851c-d559c2224564">
<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/8f195c52-de4c-4b91-916b-76353e729663">
<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/f0d37f4d-28de-4a3a-a2d5-69eb6e5f575c">
<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/b4a7fe48-9bad-4efa-90da-d5382d95d963">
</details>

#### Auxiliary Coolant

Next you may enable auxiliary coolant per-unit. Auxiliary water coolant is recommended as it will be used to pump in additional water while reactors ramp up to prevent the reactor or boiler water levels from dropping to low. Depending on how fast your auxiliary water supply can provide water, it still maybe bottom out in the reactor or boiler, but will at least allow recovery as water continues to flow.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/73370094-4cb8-4b91-9ae5-c0627f3fe4ae" />

#### Extended Idling

If you find your reactors turning on and off quicker than you would like while your charge level control sits near the setpoint, you can enable extended idling to let the reactors run longer at 0.01 mB/t before stopping. Do be aware that this will cause a bigger overshoot of the setpoint.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/12061fda-f7e3-45be-912d-a0c6f0499f63" />

#### Polonium Statistics

By default, SNAs are used for polonium statistics, but if you are not using SNAs (such as in Stoneblock), the system can estimate polonium based on burn rate and other data.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/8ebef076-acf0-42e7-b95c-7896913db617" />

#### Combined Facility Waste

The recommended setup includes waste processing per unit (centrifuges, SNAs, PRCs) to allow unit-by-unit plutonium fallback and selection of separate waste products. If you instead want to combine all your raw waste together into one stream through one waste processing setup, you can select Combined Facility Waste.

> [!WARNING]
> On the RTU Gateway, you MUST select `ALL_F_WASTE` or use the `F_WASTE_PU`, `F_WASTE_PO`, etc. redstone outputs when using Combined Facility Waste. The `U_WASTE` fields will only work when not using Combined Facility Waste. The same concept applies to SNAs; if using combined waste, you must set them all as facility SNAs, otherwise they must all be assigned to their respective units.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/874b88e9-9539-4bf0-b2e8-f13f8652876f" />

#### Energy Storage System

This system currently supports two options for an energy storage system (ESS). Select the one you are using here.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/eaa9e6bd-dff2-4a57-baa5-2dad081531f7" />

### Mekanism Configuration

This system performs calculations based on assumed configuration of your Mekanism mod. If you are using a pack that changed the settings from the default, or you or your pack creator changed them, you need to tell the Supervisor a subset of the configurations for it to perform as intended.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/9df468d5-5be5-4882-916f-45b6d6dcc105" />

In most cases, you should be using Default unless your modpack is listed. Select Custom and fill out the fields if you changed the Mekanism configuration yourself, or you are aware of altered settings. If you are using a popular modpack with known changes, open a GitHub issue and provide the settings and I'll add it to the profile list!

<img width="500" alt="image" src="https://github.com/user-attachments/assets/16aa8c80-58be-46a9-9c3d-24a32affc8eb" />

Additionally, you will need to specify the waste product ratios if you select Custom. Normally, 10 mB of Nuclear Waste make 1 mB of Plutonium or Polonium, but some modpacks change this.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/bb58b745-df1d-416b-b6a2-9dbf84b709b8" />

### Network Configuration

You can configure a wired and/or wireless modem for networking. If you select both, you can chose which devices can connect to which interfaces. Wireless networking is required for Pocket support.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/f3df0451-b6c5-4dd5-8ac5-733054165d9c" />

> [!WARNING]
> Do not select a wired modem connected to anything except a communications network. If you share peripherals across multiple devices, you may incorrectly configure the same peripheral for multiple devices.

If you select multiple interfaces, you need to specify on which different devices should be listened for. If you have devices connected only in one way, select the matching connection type, otherwise if you have them connected with both (or some one way and some another), select both.

For Pocket access, you need to enable that, and separate enable testing controls if you would like. Note that this allows arbitrary alarm tones to be played when the system is idle, so only enable this without a facility authentication key in single player or in a multiplayer world if you trust others to not mess with your system.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/769d1f36-517e-4f8c-b773-aa93f06e297d" />

You will need to provide channel information next. These are the channels you have chosen per [this page](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Networking), or they may be the defaults. Defaults are perfectly fine on single player, though not recommended on multiplayer if any other people may be using this project.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/cdc311f2-36cb-400c-9c81-de16f3da0bb2">

Next, continuing network configuration, there are some more options. There are the connection timeouts, which decides how many seconds to wait before assuming the connected devices are no longer available. If your server is very laggy, you may need to increase this, but be wary of the RTTs that the Supervisor shows on its front panel screens.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/58bce7ac-148d-4aca-9312-06a0d10d9032">

After that, for a very basic level of security/utility there is the connection range, which prevents the Supervisor from receiving any network packets that are beyond this distance away. A value of 0 disables this feature, allowing packets from any distance. Note, cross-dimensional packets (such as nether to overworld) have a nil distance, so with this feature enabled they will always be ignored. This is only applied on wireless connections, not wired ones.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/468a3cfd-2cbf-46dd-800a-81b3d2449ee2" />

Finally for network configuration is a more solid security feature (solid enough for a block game). You can provide a passkey as a facility key (same for every device on your network) that will be used to perform an HMAC-MD5 message authentication hash on each packet transmitted and received over a wireless network. This verifies packets received are authentic and from one of your devices. It does NOT encrypt your data (that takes far too long), but there should be no need for it to do so. This feature prevents others from connecting to or even controlling your system.

Please **DO NOT USE ONE OF YOUR REAL PASSWORDS**. This key is stored in plaintext (human readable), so anyone who has access to that computer or the server's filesystem (like admins) can see it.

> [!TIP]
> Wired communications do not use the authentication, so they have less overhead. If you select them as preferred, the wireless network would only be used on failure of the wired one, allowing you to minimize performance impacts while maintaining security.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/fa967bb7-a356-436f-ac87-7aaacdf18ec9" />

### Logging Configuration

Before reaching the summary page, you will configure logging. This is likely to be unmodified, unless you want to store log files on a separate disk in-game for storage size reasons. That would allow for larger log files.

- Log file modes are either "replace the log file each time the main Supervisor program starts" (not recommended) or "append to the log file each time the main Supervisor program starts" (recommended)
- Log path should be a valid path to somewhere that a file can be created, otherwise the system will error on start
- Debug messages are only really valuable for finding bugs of course, so if you have a problem and can send more detailed logs by reproducing the problem with debug messages enabled, that's ideal. If you are out to break the program, you might as well enable debug messages before you attempt to do so so the logs are already there. Do be aware this results in significantly larger log files, which may cause them to be recycled (cleared and restarted) more often if there are space problems.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/4d57ea0b-5c3d-4bba-9c3e-e4a407831c27">

### Color Options

With color options, you can customize themes and color accessibility options. The Supervisor has one theme option, which is for its front panel. Sandstone is the "light" theme (default), and Basalt is the "dark" theme.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/f9bfe820-db16-470c-be20-a3d074080627">

#### Color Accessibility

Clicking "Accessibility" will bring up the color accessibility options. Here you will find a set of color modes intended to help with different types of colorblindness, plus options to change indicators to be black when off or change greens to be blues. The three colorblindness modes always set indicators to be black when off and green indicators to be blue, in addition to shifting the other colors used for indicators. For all modes, a preview of what the indicators will look like is shown. Note that exact colors vary by the theme you have selected since contrast needs to be maintained.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/8a4608a9-0982-4d41-87bd-0a8db1dc4492">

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

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/95451e9f-3a6b-40b3-9a53-4961f61b86d7">

Once you apply, you will see this screen.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/e89deb6e-7975-4b1e-bb1a-66ebb08da212">

Or this one if there was somehow a problem saving the settings.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/8dd610b2-cce1-4735-a67f-43a557241f5f">

### Apply the Configuration

Lastly, you will see an overview of all the configurations that are going to be applied. Auth keys are hidden in this view until you use the unhide button (this does not affect how they are stored).

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/a8098d64-d774-4c1b-a2e4-e13f4bf40daa">

Once you apply, you will see this screen.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/c2c81b7b-ff41-4282-8d18-521e64fb95a5">

Or this one if there was somehow a problem saving the settings.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/ef96c018-9628-4dd7-8965-c3cac21da3b3">
