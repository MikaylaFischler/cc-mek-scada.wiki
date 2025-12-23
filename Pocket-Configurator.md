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
   1. [Facility Configuration](#facility-configuration)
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

On these pages, you can choose between various UI format preferences. You can customize the clock format used on the main and flow monitors, the temperature and energy scales, and the color of plutonium and polonium pellet representations. The pellet colors changed after Mekanism 10.4+, so the waste coloring can be selected to match that.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/5c137957-20ea-4090-98d0-940a38041bd7" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/8374821e-4eed-4545-aa97-ab464fa108a9" />

## Images

<img width="480" height="551" alt="image" src="https://github.com/user-attachments/assets/6d6ef640-0b65-4d48-85bd-7197352a7a18" />

<img width="479" height="552" alt="image" src="https://github.com/user-attachments/assets/7cd4a4ed-6d41-4e49-8d12-c485974d02d5" />

<img width="478" height="551" alt="image" src="https://github.com/user-attachments/assets/42ddafa0-26cf-4815-b21a-689591d1d488" />

<img width="477" height="551" alt="image" src="https://github.com/user-attachments/assets/83a7e2e9-1ef7-4454-8965-2026ffd23db0" />

<img width="477" height="551" alt="image" src="https://github.com/user-attachments/assets/733a0884-3a52-4b1a-bb3c-f82f9ffbda9b" />

<img width="479" height="549" alt="image" src="https://github.com/user-attachments/assets/6e68232e-7572-47ca-b078-9fce9342f9e5" />

<img width="479" height="551" alt="image" src="https://github.com/user-attachments/assets/bcab5e4f-104b-45f0-bd82-69bc3e363f57" />

<img width="478" height="552" alt="image" src="https://github.com/user-attachments/assets/40040f91-6849-4da4-ae05-0b1cda4bdc17" />
