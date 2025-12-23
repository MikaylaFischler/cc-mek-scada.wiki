> [!WARNING]
> This page's documentation and screenshots are currently being updated as part of [#680](https://github.com/MikaylaFischler/cc-mek-scada/issues/680). Most information here is incomplete.

# Pocket Configurator Tool

The Pocket configurator tool can be brought up any time from the terminal by running `configure` on a Pocket computer after installing the `pocket` application. It will automatically come up on application startup if there is no valid configuration present, as shown in the first screenshot below.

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
1. [Configure System](#configure-system)
   1. [Pocket UI Configuration](#pocket-ui-configuration)
   1. [Network Configuration](#network-configuration)
   1. [Logging Configuration](#logging-configuration)
   1. [Apply the Configuration](#apply-the-configuration)

## Main Menu

Below are two examples of the main menu. If the configurator is started by the Pocket app itself due to a lack of a valid configuration, the red warning text in the first example will be present. If any previous configuration is present, the view option will be enabled.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/1c4bd3d9-f3ff-43fd-9a42-ff6d4b97c182" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/f9cbd42e-0ca9-4d06-9bfb-9b1143baff99" />

## Change Log

There is an embedded configuration file change log that will show what fields have been changed, added, or removed. This will help you figure out why a previously valid configuration may no longer be valid.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/16539cdb-b630-4088-a5f6-42b05693f5fa" />

## View Configuration

This option shows the currently active configuration of the device. Facility authentication keys will be censored via asterisks, but can be shown via the unhide button.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/387e5314-2ddc-4d68-85ce-67064055704d" />

## Configure System

This option will walk you through configuring the Pocket computer. Fields will be pre-filled with existing configuration data if present, otherwise the defaults will be shown.

### Pocket UI Configuration

On these pages, you can choose between various UI format preferences. You can customize the temperature and energy scales and the color of plutonium and polonium pellet representations. The pellet colors changed after Mekanism 10.4+, so the waste coloring can be selected to match that.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/8374821e-4eed-4545-aa97-ab464fa108a9" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/5c137957-20ea-4090-98d0-940a38041bd7" />

### Network Configuration

You will first need to provide channel information. These are the channels you have chosen per [this page](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Networking), or they may be the defaults. Defaults are perfectly fine on single player, though not recommended on multiplayer if any other people may be using this project.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/6d6ef640-0b65-4d48-85bd-7197352a7a18" />

Next, continuing network configuration, there is the connection timeout that decides how many seconds to wait before assuming the connected device is no longer available. If your server is very laggy, you may need to increase this, but be wary of the RTTs that the Supervisor and Coordinator show on their front panel screens.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/7cd4a4ed-6d41-4e49-8d12-c485974d02d5" />

After that, for a very basic level of security/utility there is the connection range, which prevents the Coordinator from receiving any network packets that are beyond this distance away. A value of 0 disables this feature, allowing packets from any distance. Note, cross-dimensional packets (such as nether to overworld) have a nil distance, so with this feature enabled they will always be ignored.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/42ddafa0-26cf-4815-b21a-689591d1d488" />

Finally for network configuration is a more solid security feature (solid enough for a block game). You can provide a passkey as a facility key (same for every device on your network) that will be used to perform an HMAC-MD5 message authentication hash on each packet transmitted and received over a wireless network. This verifies packets received are authentic and from one of your devices. It does NOT encrypt your data (that takes far too long), but there should be no need for it to do so. This feature prevents others from connecting to or even controlling your system.

Please **DO NOT USE ONE OF YOUR REAL PASSWORDS**. This key is stored in plaintext (human readable), so anyone who has access to that computer or the server's filesystem (like admins) can see it.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/83a7e2e9-1ef7-4454-8965-2026ffd23db0" />

### Logging Configuration

Before reaching the summary page, you will configure logging. This is likely to be unmodified, unless you want to store log files on a separate disk in-game for storage size reasons. That would allow for larger log files.

- Log file modes are either "replace the log file each time the main Pocket program starts" (not recommended) or "append to the log file each time the main Coordinator program starts" (recommended)
- Log path should be a valid path to somewhere that a file can be created, otherwise the system will error on start
- Debug messages are only really valuable for finding bugs of course, so if you have a problem and can send more detailed logs by reproducing the problem with debug messages enabled, that's ideal. If you are out to break the program, you might as well enable debug messages before you attempt to do so so the logs are already there. Do be aware this results in significantly larger log files, which may cause them to be recycled (cleared and restarted) more often if there are space problems.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/733a0884-3a52-4b1a-bb3c-f82f9ffbda9b" />

### Apply the Configuration

Lastly, you will see an overview of all the configurations that are going to be applied. Auth keys are hidden in this view until you use the unhide button (this does not affect how they are stored).

<img width="300" alt="image" src="https://github.com/user-attachments/assets/6e68232e-7572-47ca-b078-9fce9342f9e5" />

Once you apply, you will see this screen.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/bcab5e4f-104b-45f0-bd82-69bc3e363f57" />

Or this one if there was somehow a problem saving the settings.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/40040f91-6849-4da4-ae05-0b1cda4bdc17" />
