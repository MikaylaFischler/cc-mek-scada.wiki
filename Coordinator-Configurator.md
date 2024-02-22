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
