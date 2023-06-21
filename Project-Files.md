```
cc-mek-scada/
  coordinator/
    session/
      api.lua         : Pocket API session
      apisessions.lua : Session manager for API
    ui/
      components/     : UI element components
      layout/         : Display layouts (main and unit)
      dialog.lua      : Functions for terminal dialogs
      style.lua       : Stylesheet for coordinator UI formatting
    config.lua          : Coordinator configuration file
    coordinator.lua     : Coordinator comms and monitor configuration
    iocontrol.lua       : I/O data and PSIL for all unit and facility status and builds
    process.lua         : Process control functions and settings access
    renderer.lua        : GUI renderer control
    sounder.lua         : Speaker sounder tone generation and control
    startup.lua         : Main application
  graphics/
  lockbox/
  pocket/
  reactor-plc/
  rtu/
  scada-common/
  supervisor/
  test/
  ccmsi.lua
  imgen.py
  initenv.lua
  install_manifest.json
  startup.lua
```
<!--https://tree.nathanfriend.io/?s=(%27opKs!(%27fancy!true~fullPath!fXse~trailNgSlash!true~rootDot!fXse)~wrce!(%27wrce!%27cc-mek-scada6c56*sJi76Bapi4B2Pocket%20APZsJi70BapisJi7s4zSJi7%20manage8fo8APIVui6BR%2F2UZelemqt%20R0Blayout%2FB2Display%20layouts%20%7BmaN3unit%7D0BdiXog4B*9FuncKsEo8tTmNX%20diXogs0Bstyle4*2StylesheetEo8c5%20UIEormattNgVQ4BB*9C5%20QuraKEileVc542C5%20comms3m7ito8QuraKVioH4*2I%2FO%20data3PSILEo8Xl%20unit3facility%20statuses3buildsVprocJ4B2ProcJ%20HEuncKs3settNgsYccJVrqdTT4BB9GUZrqdTe8HVwndT4B2Speake8wnde8t7e%20gqTaK3HVWB2MaNYpplicaK0graphics6lockbox6pocket6reactor-plc6rtu6scada-comm76supTvisor6test6ccmsi40imgq.py0Nitqv40NstXl_manifest.js70W%27)~vTsi7!%271%27)*%20%200%5Cn*2Bz3Ynd%204.lua5oordNator6%2F07on8rz%3A%20B**E%20fHc7trolJessKti7NinQc7figRcomp7qtsTerV0*Wstartup4XalY%20aZI%20qenwsouz%209%01zwqZYXWVTRQNKJHEB987654320*-->

# Project Directory Layout and File Overviews

```
cc-mek-scada/
├── coordinator/
│   ├── session/
│   │   ├── apisessions.lua : Session manager for API
│   │   └── pocket.lua      : Pocket API session
│   ├── ui/
│   │   ├── components/     : UI element components/
│   │   │   ├── boiler.lua
│   │   │   ├── imatrix.lua
│   │   │   ├── processctl.lua
│   │   │   ├── reactor.lua
│   │   │   ├── turbine.lua
│   │   │   ├── unit_detail.lua
│   │   │   └── unit_overview.lua
│   │   ├── layout/         : Display layouts (main and unit)/
│   │   │   ├── main_view.lua
│   │   │   └── unit_view.lua
│   │   ├── dialog.lua      : Functions for terminal dialogs
│   │   └── style.lua       : Stylesheet for coordinator UI formatting
│   ├── config.lua          : Coordinator configuration file
│   ├── coordinator.lua     : Coordinator comms and monitor configuration
│   ├── iocontrol.lua       : I/O data and PSIL for unit & facility statuses and builds
│   ├── process.lua         : Process control functions and settings access
│   ├── renderer.lua        : GUI renderer control
│   ├── sounder.lua         : Speaker sounder tone generation and control
│   └── startup.lua         : Main coordinator application
├── graphics/
│   ├── elements/
│   │   ├── animations/
│   │   │   └── waiting.lua            - loading spinning animation
│   │   ├── controls/
│   │   │   ├── hazard_button.lua      - button with hazard pattern around it
│   │   │   ├── multi_button.lua       - multi-choice button
│   │   │   ├── push_button.lua        - push button, single press then releases
│   │   │   ├── radio_button.lua       - multi-choice vertical radio button
│   │   │   ├── sidebar.lua            - sidebar vertical tab selector
│   │   │   ├── spinbox_numeric.lua    - fixed-point number spinbox input
│   │   │   ├── switch_button.lua      - switch button, single press toggles state
│   │   │   └── tabbar.lua             - horizontal tab selector
│   │   ├── indicators/
│   │   │   ├── alight.lua             - alarm light indicator (quad-state)
│   │   │   ├── coremap.lua            - reactor core map
│   │   │   ├── data.lua               - numerical data indicator w/ labels & units
│   │   │   ├── hbar.lua               - horizontal bar 'plot' (single bar)
│   │   │   ├── icon.lua               - single character indicator w/ color
│   │   │   ├── led.lua                - tiny rectangle 'LED' indicator (on/off)
│   │   │   ├── ledpair.lua            - tiny rectangle 'LED' indicator (tri-state)
│   │   │   ├── ledrgb.lua             - tiny rectangle 'LED' indicator (n-state)
│   │   │   ├── light.lua              - square light indicator (on/off)
│   │   │   ├── power.lua              - numerical indicator for power (auto-scaled units)
│   │   │   ├── rad.lua                - numerical indicator for radiation (auto-scaled units)
│   │   │   ├── state.lua
│   │   │   ├── trilight.lua
│   │   │   └── vbar.lua
│   │   ├── colormap.lua
│   │   ├── displaybox.lua
│   │   ├── div.lua
│   │   ├── listbox.lua
│   │   ├── multipane.lua
│   │   ├── pipenet.lua
│   │   ├── rectangle.lua
│   │   ├── textbox.lua
│   │   └── tiling.lua
│   ├── core.lua            : Core graphics utilities
│   ├── element.lua         : Base "class" of all graphics elements
│   ├── events.lua          : Mouse/keyboard event handling
│   └── flasher.lua         : Handler for flashing indicators
├── lockbox/                : Select lua-lockbox files
├── pocket/
│   ├── ui/
│   │   └── components/
│   │       └── conn_waiting.lua
│   ├── config.lua          : Pocket configuration file
│   ├── coreio.lua          : I/O data and PSIL for pocket
│   ├── pocket.lua          : Pocket comms
│   ├── renderer.lua        : GUI renderer control
│   └── startup.lua         : Main pocket application
├── reactor-plc/
├── rtu/
├── scada-common/
├── supervisor/
├── test/
├── ccmsi.lua
├── imgen.py
├── initenv.lua
├── install_manifest.json
└── startup.lua
```