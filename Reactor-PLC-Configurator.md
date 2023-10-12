# Reactor PLC Configurator Tool

The reactor PLC tool can be brought up any time from the terminal by running `configure` on a reactor PLC. It will automatically come up if there is no valid configuration present, as shown in the first screenshot below.

General Tips:
- You can paste values into number/text fields
- You can navigate around with `tab` and `shift`+`tab` (and arrow keys where applicable)
- You can `ctrl`+`a` or double click number/text fields to select all
- When configuring the system, fields will be pre-filled with any valid existing configuration data
- You will be shown a summary of settings before any are saved

### Menu

Below is an example of the main menu. If the configurator is started by the reactor PLC app itself due to a lack of configuration, the red warning text in this example will be present. If a configuration is present, the view option will be enabled (unlike in the example). 

If a legacy `config.lua` file is present, the import option will be shown as seen below. 

<img width="478" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/9dc4eced-8010-4df6-987a-8fc55698a5e5">

### View Configuration

This option shows the currently active configuration of the device. Facility authentication keys will be censored via asterisks, but can be shown via the unhide button.

<img width="476" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/e1e9bac3-26d5-48d6-ab89-9d8a3646670e">

### Import Legacy `config.lua`

This option is only available if `reactor-plc/config.lua` is found. Those settings will be attempted to be imported and then a summary will be shown before the settings are saved.

<img width="476" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/9bb9f545-73bb-4e35-b311-34ac82c58ae7">

Afterwards you will see this prompt.

<img width="475" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/0a7672a8-c06e-4a84-bebe-2f584e56d688">

### Configure System

This option will walk you through configuring the reactor PLC. Fields will be pre-filled with existing configuration data if present, otherwise the defaults will be shown instead.

#### PLC Configuration Options

The first option is if this device should be configured as networked.

<img width="476" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/b9f26111-cdc0-42c3-b09e-80029f281d83">

