# Coordinator Configurator Tool

The coordinator configurator tool can be brought up any time from the terminal by running `configure` on a coordinator. It will automatically come up if there is no valid configuration present, as shown in the first screenshot below.

General Tips:
- You can paste values into number/text fields
- You can navigate around with `tab` and `shift`+`tab` (and arrow keys where applicable)
- You can `ctrl`+`a` or double click number/text fields to select all
- When configuring the system, fields will be pre-filled with any valid existing configuration data
- You will be shown a summary of settings before any are saved

> This page is a work in progress. Some screenshots are for UNRELEASED FEATURES (temperature scale)


## Table of Contents

1. [Main Menu](#main-menu)
1. [Change Log](#change-log)
1. [View Configuration](#view-configuration)
1. [Import Legacy `config.lua`](#import-legacy-configlua)
1. [Configure System](#configure-system)
   1. [Network Configuration](#network-configuration)
   1. [Facility Configuration](#facility-configuration)
   1. [Monitor Configuration](#monitor-configuration)
   1. [Coordinator UI Configuration](#coordinator-ui-configuration)
   1. [Logging Configuration](#logging-configuration)
   1. [Apply the Configuration](#apply-the-configuration)


## Main Menu

Below are two examples of the main menu. If the configurator is started by the coordinator app itself due to a lack of configuration, the red warning text in the first example will be present. If a configuration is present, the view option will be enabled (unlike in the first example).

If a legacy `config.lua` file is present, the import option will be shown as seen below. 

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/1890f5f9-3a93-494a-a63b-61dd142f1a83">
<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/5e2192ba-2756-45b2-ba0c-97a7b9612323">

The coordinator app can also detect some monitor misconfigurations. If it does, it will launch the configurator and include a message within the red text, like below.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/daec4693-ee48-4b64-b800-c27f1aab6363">


## Change Log

There is an embedded configuration file change log that will show what fields have been changed, added, or removed. This will help you figure out why a previously valid configuration may no longer be valid.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/a58a6e53-481d-4e5e-a3b2-d248f5933369">

## View Configuration

This option shows the currently active configuration of the device. Facility authentication keys will be censored via asterisks, but can be shown via the unhide button.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/b53597fa-c749-4a87-b9fb-1ba05a034c6f">
<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/c82a9b85-7cbc-4e52-a355-4ee856b7a05b">

## Import Legacy `config.lua`

This option is only available if `coordinator/config.lua` is found. Those settings will be attempted to be imported and then a summary will be shown before the settings are saved.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/cb9fc439-3012-4552-92b5-042776e6e48a">

Afterwards you will see this prompt. You may notice the `coord.settings` file is not previously mentioned here. It was [previously used](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Legacy-Coordinator-Settings-File) to remember burn rate targets, limits, modes, waste configurations, etc that the user makes while using the system. This information is automatically brought into the new settings file `coordinator.settings`.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/f9912dce-c1a1-4ef5-b595-a8f03d6848fc">

Or this one if there was somehow a problem saving the settings.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/08a945fb-fde6-43d1-b6ec-9c86a1a45128">

## Configure System

This option will walk you through configuring the coordinator. Fields will be pre-filled with existing configuration data if present, otherwise the defaults will be shown.

### Network Configuration

You will need to provide channel information next. These are the channels you have chosen per [this page](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Networking), or they may be the defaults. Defaults are perfectly fine on single player, though not recommended on multiplayer if any other people may be using this project.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/bb83f3f5-3b40-4bdc-8437-547dd998b165">

Next, continuing network configuration, there are some more options. There are the connection timeouts, which decides how many seconds to wait before assuming the connected devices are no longer available. If your server is very laggy, you may need to increase this, but be wary of the RTTs that the supervisor shows on its front panel screens.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/04dccf4d-a371-4ed8-8125-13387971cd92">

After that, for a very basic level of security/utility there is the connection range, which prevents the coordinator from receiving any network packets that are beyond this distance away. A value of `0` disables this feature, allowing packets from any distance. Note, cross-dimensional packets (such as nether to overworld) have a nil distance, so with this feature enabled they will always be ignored. 

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/f202025d-9852-4422-9e14-a6c6047ba24e">

Finally for network configuration is a more solid security feature (solid enough for a block game). You can provide a passkey as a facility key (same for every device on your network) that will be used to perform an HMAC-MD5 message authentication hash on each packet. This verifies packets received are authentic and from one of your devices. It does NOT encrypt your data (that takes far too long), but there should be no need for it to do so. This feature prevents others from connecting to or even controlling your system.

Please **DO NOT USE ONE OF YOUR REAL PASSWORDS**. This key is stored in plaintext (human readable), so anyone who has access to that computer or the server's filesystem (like admins) can see it.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/9ab52fda-eec2-4067-a05d-1aff9036cc52">

### Facility Configuration

You have the option of loading reactor unit count and cooling configuration (number of boilers and turbines in this case) information from the supervisor. This allows this configurator to accurately calculate monitor requirements. If you choose to skip (skip button enables after a short delay), you'll need to enter the unit count manually, and the computed monitor requirements will have to estimate dimensions rather than give specifics. Estimations will be denoted with an asterisk (*).

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/aa929722-91ec-46e8-93ce-f4d2c4a5b7cf">

When you connect, you'll see this if it succeeds. If there was a problem, there will be a message shown. Note that just like with general connection issues, it could fail if you are using ender modems rather than wireless modems, your network channels are wrong, trusted ranges are too short (if enabled), or the facility keys do not match (if set).

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/92b23655-c252-448f-b850-7a8720a06de2">
<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/6ebc6554-ad42-4b0c-8189-da8709b71d40">

After connecting and clicking 'Next', you will be shown the summary of the recorded data received from the supervisor. 

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/7da18f9d-2886-4e90-a7ad-2423c40ceae4">

If you skip the connection, you'll need to manually enter the number of reactor units in the system. If this does not match the supervisor, the coordinator won't connect when you start up. By manually entering this rather than connecting to the supervisor, the cooling configuration won't be shared with the coordinator, so monitor size requirements on the next screen will be estimations rather than exact requirements.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/2ddc2714-bdac-42b1-ada9-d3a27994e959">

### Monitor Configuration

### Speaker Configuration

Here you can adjust the volume of the speaker used to play alarms. It is recommended to leave this at 1, which is the default.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/9f4fe3b4-6cd8-45c2-86be-f57dd5dc1276">

### Coordinator UI Configuration

On this page you can choose between various UI format preferences. First is the clock format used on the main and flow monitors, then next is the temperature scale to be used on the main and unit display monitors. All scales except for Kelvin will label units with a degree symbol, as per proper standards.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/e333d4ae-d411-4a81-86a3-226cf127dd61">

### Logging Configuration

Before reaching the summary page, you will configure logging. This is likely to be unmodified, unless you want to store log files on a separate disk in-game for storage size reasons. That would allow for larger log files.

- Log file modes are either "replace the log file each time the main coordinator program starts" (not recommended) or "append to the log file each time the main coordinator program starts" (recommended)
- Log path should be a valid path to somewhere that a file can be created, otherwise the system will error on start
- Debug messages are only really valuable for finding bugs of course, so if you have a problem and can send more detailed logs by reproducing the problem with debug messages enabled, that's ideal. If you are out to break the program, you might as well enable debug messages before you attempt to do so so the logs are already there. Do be aware this results in significantly larger log files, which may cause them to be recycled (cleared and restarted) more often if there are space problems.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/3bb32457-116d-4efd-90d0-4cdd0c7f4a0a">

### Apply the Configuration

Lastly, you will see an overview of all the configurations that are going to be applied. Auth keys are hidden in this view until you use the unhide button (this does not affect how they are stored).

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/fe11d855-0e9c-41fe-98a7-0a98f6d86d2e">

Once you apply, you will see this screen.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/62619395-6011-476d-b036-7b7c0158f487">

Or this one if there was somehow a problem saving the settings.

<img width="500" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/08a945fb-fde6-43d1-b6ec-9c86a1a45128">