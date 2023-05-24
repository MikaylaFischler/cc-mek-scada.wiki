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
<!--https://tree.nathanfriend.io/?s=(%27opEs!(%27fancy!wue~fullPath!false~wailTgSlash!wue~rootDot!false)~Z(%27Z%27cc-mek-scada3c63*sQi73*ui3*YF*AC69HileVc654C6%20comms2m7itW9Vio85*4I%2FO%20data2PSILHoBall%20unit2facility%20Rtus2buildsVprocQF4ProcQ%208HuncEs2settTgsJccQVreXKKFAGUI%20reXKeB8VNXKF4SpeakeBNXeBt7e%20genKaE28VqF4MaTJpplicaE0graphics3lockbox3pocket3reactW-plc3rtu3scada-comm73supKvisW3test3ccmsi50imgen.py0Titenv50TRll_manifest.js70q5%27)~vKsi7!%271%27)*%20%200%5Cn*2JX%203%2F04%20A5.lua6oWdTatW7on8c7wol9%20YuraEA%3A%20Br%20Eti7F5**H%20fJ%20aKerNsouQessRstaTinV0*WorXndYc7figZNrce!qRrtupwtr%01wqZYXWVTRQNKJHFEBA987654320*-->

# Project Directory Layout and File Overviews

```
cc-mek-scada/
├── coordinator/
│   ├── session/
│   │   ├── api.lua         : Pocket API session
│   │   └── apisessions.lua : Session manager for API
│   ├── ui/
│   │   ├── components/     : UI element components
│   │   ├── layout/         : Display layouts (main and unit)
│   │   ├── dialog.lua      : Functions for terminal dialogs
│   │   └── style.lua       : Stylesheet for coordinator UI formatting
│   ├── config.lua          : Coordinator configuration file
│   ├── coordinator.lua     : Coordinator comms and monitor configuration
│   ├── iocontrol.lua       : I/O data and PSIL for all unit and facility status and builds
│   ├── process.lua         : Process control functions and settings access
│   ├── renderer.lua        : GUI renderer control
│   ├── sounder.lua         : Speaker sounder tone generation and control
│   └── startup.lua         : Main application
├── graphics/
├── lockbox/
├── pocket/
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