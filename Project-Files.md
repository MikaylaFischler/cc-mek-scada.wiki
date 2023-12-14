<!--```
cc-mek-scada/
  coordinator/
    session/
      apisessions.lua
      pocket.lua
    ui/
      components/
        boiler.lua
        imatrix.lua
        processctl.lua
        reactor.lua
        turbine.lua
        unit_detail.lua
        unit_overview.lua
      layout/
        main_view.lua
        unit_view.lua
      dialog.lua
      style.lua
    config.lua
    coordinator.lua
    iocontrol.lua
    process.lua
    renderer.lua
    sounder.lua
    startup.lua
  graphics/
    elements/
      animations/
        waiting.lua
      controls/
        hazard_button.lua
        multi_button.lua
        push_button.lua
        radio_button.lua
        sidebar.lua
        spinbox_numeric.lua
        switch_button.lua
        tabbar.lua
      indicators/
        alight.lua
        coremap.lua
        data.lua
        hbar.lua
        icon.lua
        led.lua
        ledpair.lua
        ledrgb.lua
        light.lua
        power.lua
        rad.lua
        state.lua
        trilight.lua
        vbar.lua
      colormap.lua
      displaybox.lua
      div.lua
      listbox.lua
      multipane.lua
      pipenet.lua
      rectangle.lua
      textbox.lua
      tiling.lua
    core.lua
    element.lua
    events.lua
    flasher.lua
  lockbox/
  pocket/
    ui/
      components/
        conn_waiting.lua
      pages
        boiler_page.lua
        home_page.lua
        reactor_page.lua
        turbine_page.lua
        unit_page.lua
      main.lua
      style.lua
    config.lua
    coreio.lua
    pocket.lua
    renderer.lua
    startup.lua
  reactor-plc/
    panel/
      front_panel.lua
      style.lua
    config.lua
    databus.lua
    plc.lua
    renderer.lua
    startup.lua
    threads.lua
  rtu/
    dev/
      boilerv_rtu.lua
      envd_rtu.lua
      imatrix_rtu.lua
      redstone_rtu.lua
      sna_rtu.lua
      sps_rtu.lua
      turbinev_rtu.lua
    panel/
      front_panel.lua
      style.lua
    config.lua
    databus.lua
    modbus.lua
    renderer.lua
    rtu.lua
    startup.lua
    threads.lua
  scada-common/
    comms.lua
    constants.lua
    crash.lua
    crypto.lua
    log.lua
    mqueue.lua
    ppm.lua
    psil.lua
    rsio.lua
    tcd.lua
    types.lua
    util.lua
  supervisor/
    panel/
      components/
        pdg_entry.lua
        rtu_entry.lua
      front_panel.lua
      pgi.lua
      style.lua
    session/
      rtu/
        boilerv.lua
        envd.lua
        imatrix.lua
        qtypes.lua
        redstone.lua
        sna.lua
        sps.lua
        turbinev.lua
        txnctrl.lua
        unit_session.lua
      coordinator.lua
      plc.lua
      pocket.lua
      rsctl.lua
      rtu.lua
      svqtypes.lua
      svsessions.lua
    config.lua
    databus.lua
    facility.lua
    renderer.lua
    startup.lua
    supervisor.lua
    unit.lua
    unitlogic.lua
  ccmsi.lua
  initenv.lua
  startup.lua
```-->
<!--https://tree.nathanfriend.io/?s=(%27opti9s!(%27fancy!true~fullPath!false~trailTgSlash!true~rootDot!false)~source!(%27source!%27cc-mek-scada%2FJG2EOapiEs8L*uiAM3R3processctl3V3IHdetailHoverview8layoutO0maT_viewHview8dialog5G*ioc9trol*process6sounder*F4graphics2ejmUsOanimati9sO0waitTg8c9trolsO0hazardBmultiBpushBradioBsidebar3spTbox_numeric3switchBtabbar8TdicatorsO0aYcoQmap3data3hbar3ic93jd3jdpair3jdrgb3Ypower3rad3state3triYvbar8colormap8displaybox8div8listbox8multipane8pipenet8Qctangj8textbox8tilTg*coQ*ejmU*evUs*flasher4lockbox%2FJL2uiAc9n_waitTg8KsJ000M_K3home_K3V_K3I_KHK8maT5coQio*L6F4V-plc2COW5Nplc6F*thQads472devOMvXenvdXRXQdst9eXsnaXspsXIv_7*COW5Nmodbus67*F*thQads4scada-comm92comms*c9stants*crash*crypto*log*mqueue*ppm*psil*rsio*tcd*types*util4Z2CApdg_Ury37_Ury8W8pgi8styj*EO7O0Mv3envd3R3qtypes3Qdst9e3sna3sps3Iv3txnctrlHE8G8plc8L8rsctl878svqtypes8svEs*c9fig*Nfacility6F*Z*unit*unitlogic4ccmsi4Titenv4F.lua%27)~versi9!%271%27)*400%20%202%2FJ03804.luaJ58styj*c9fig*6*QndeQr*7rtu8*09onAOcomp9UsO0B_butt93CpanelEsessi9Fsta7pGcoordTatorH3unit_IturbTeJ%5Cn0KpageLpocketMboijrNdatabus*O20QreRimatrixTinUentVQactorWfr9t_CX_78Ylight3Zsupervisorjle%01jZYXWVUTRQONMLKJIHGFECBA987654320*-->

# Project Directory Layout and File Overviews

> this is currently out-of-date

```
cc-mek-scada/                        = ComputerCraft Mekanism SCADA system
├── coordinator/                     = coordinator application
│   ├── session/                     = coordinator device sessions
│   │   ├── apisessions.lua          - session manager for API
│   │   └── pocket.lua               - pocket API session
│   ├── ui/                          = coordinator UI definitions
│   │   ├── components/              = coordinator UI componenets
│   │   │   ├── boiler.lua           - boiler display for overview
│   │   │   ├── imatrix.lua          - induction matrix display on main screen
│   │   │   ├── processctl.lua       - process control interface on main screen
│   │   │   ├── reactor.lua          - reactor display for overview
│   │   │   ├── turbine.lua          - turbine display for overview
│   │   │   ├── unit_detail.lua      - unit detail display on unit monitors
│   │   │   └── unit_overview.lua    - unit overview on primary monitor
│   │   ├── layout/                  = monitor UI layout files
│   │   │   ├── main_view.lua        - main screen on primary monitor
│   │   │   └── unit_view.lua        - unit screens on unit monitors
│   │   ├── dialog.lua               - functions for terminal dialogs
│   │   └── style.lua                - styling constants for coordinator UI
│   ├── config.lua                   - coordinator configuration file
│   ├── coordinator.lua              - coordinator core functions: comms, monitor configuration, dmesg helpers
│   ├── iocontrol.lua                - I/O data and PSIL for unit & facility statuses and build
│   ├── process.lua                  - process control functions and settings access
│   ├── renderer.lua                 - GUI renderer control
│   ├── sounder.lua                  - speaker sounder tone generation and control
│   └── startup.lua                  - main coordinator application
├── graphics/                        = graphics library
│   ├── elements/                    = all graphics elements
│   │   ├── animations/              = animated elements
│   │   │   └── waiting.lua          - loading spinning animation
│   │   ├── controls/                = control elements
│   │   │   ├── hazard_button.lua    - button with hazard pattern around it
│   │   │   ├── multi_button.lua     - multi-choice button
│   │   │   ├── push_button.lua      - push button, single press then releases
│   │   │   ├── radio_button.lua     - multi-choice vertical radio button
│   │   │   ├── sidebar.lua          - sidebar vertical tab selector
│   │   │   ├── spinbox_numeric.lua  - fixed-point number spinbox input
│   │   │   ├── switch_button.lua    - switch button, single press toggles state
│   │   │   └── tabbar.lua           - horizontal tab selector
│   │   ├── indicators/              = indicator elements
│   │   │   ├── alight.lua           - alarm light indicator (quad-state)
│   │   │   ├── coremap.lua          - reactor core map
│   │   │   ├── data.lua             - numerical data indicator w/ labels & units
│   │   │   ├── hbar.lua             - horizontal percentage bar
│   │   │   ├── icon.lua             - single character indicator w/ color
│   │   │   ├── led.lua              - tiny rectangle 'LED' indicator (on/off)
│   │   │   ├── ledpair.lua          - tiny rectangle 'LED' indicator (tri-state)
│   │   │   ├── ledrgb.lua           - tiny rectangle 'LED' indicator (n-state)
│   │   │   ├── light.lua            - square light indicator (on/off)
│   │   │   ├── power.lua            - numerical indicator for power (auto-scaled units)
│   │   │   ├── rad.lua              - numerical indicator for radiation (auto-scaled units)
│   │   │   ├── state.lua            - text + color state indicator
│   │   │   ├── trilight.lua         - square light indicator (tri-state)
│   │   │   └── vbar.lua             - vertical percentage bar
│   │   ├── colormap.lua             - color map (for testing, shows all colors in a row)
│   │   ├── displaybox.lua           - container element used as the root of the element tree, uses a window object as parent
│   │   ├── div.lua                  - container element, uses a normal element as its parent
│   │   ├── listbox.lua              - scrolling listbox
│   │   ├── multipane.lua            - multi-pane, to be used with a tab control to show multiple views in the same place
│   │   ├── pipenet.lua              - pipe network, used on main screen (as an example)
│   │   ├── rectangle.lua            - container element with an optional boarder, uses a normal element as its parent
│   │   ├── textbox.lua              - text box, supports text alignment and wrapping
│   │   └── tiling.lua               - alternating tiling pattern element
│   ├── core.lua                     - core graphics utilities
│   ├── element.lua                  - base "class" of all graphics elements
│   ├── events.lua                   - mouse/keyboard event handling
│   └── flasher.lua                  - handler for flashing indicators
├── lockbox/                         - select lua-lockbox files
├── pocket/                          = pocket computer application
│   ├── ui/                          = pocket UI definitions
│   │   ├── components/              = pocket UI componenets
│   │   │   └── conn_waiting.lua     - connection waiting spinners
│   │   ├── pages/                   = pocket tabbed pages
│   │   │   ├── boiler_page.lua      - boiler tab page
│   │   │   ├── home_page.lua        - home tab page
│   │   │   ├── reactor_page.lua     - reactor tab page
│   │   │   ├── turbine_page.lua     - turbine tab page
│   │   │   └── unit_page.lua        - unit overview tab page
│   │   ├── main.lua                 - main UI display
│   │   └── style.lua                - styling constants for pocket UI
│   ├── config.lua                   - pocket configuration file
│   ├── coreio.lua                   - core pocket I/O (PSIL and data)
│   ├── pocket.lua                   - pocket core functions: comms
│   ├── renderer.lua                 - GUI renderer control
│   └── startup.lua                  - main pocket application
├── reactor-plc/                     = reactor PLC application
│   ├── panel/                       = PLC front panel
│   │   ├── front_panel.lua          - PLC front panel UI
│   │   └── style.lua                - styling constants for PLC UI
│   ├── config.lua                   - PLC configuration file
│   ├── databus.lua                  - front panel PSIL
│   ├── plc.lua                      - PLC core functions: RPS and comms
│   ├── renderer.lua                 - GUI renderer control
│   ├── startup.lua                  - PLC startup application
│   └── threads.lua                  - PLC runtime "threads" (co-routines, main app)
├── rtu/                             = RTU gateway application
│   ├── dev/                         = RTU interfaces
│   │   ├── boilerv_rtu.lua          - boiler [valve] RTU interface
│   │   ├── envd_rtu.lua             - environment detector RTU interface
│   │   ├── imatrix_rtu.lua          - induction matrix RTU interface
│   │   ├── redstone_rtu.lua         - redstone RTU interface
│   │   ├── sna_rtu.lua              - solar neutron activator RTU interface
│   │   ├── sps_rtu.lua              - supercritical phase shifter RTU interface
│   │   └── turbinev_rtu.lua         - turbine [valve] RTU interface
│   ├── panel/                       = RTU front panel
│   │   ├── front_panel.lua          - RTU front panel UI
│   │   └── style.lua                - styling constants for RTU UI
│   ├── config.lua                   - RTU configuration file
│   ├── databus.lua                  - front panel PSIL
│   ├── modbus.lua                   - MODBUS comms protocol and I/O control handling
│   ├── renderer.lua                 - GUI renderer control
│   ├── rtu.lua                      - RTU core functions: comms and RTU unit init
│   ├── startup.lua                  - RTU startup application
│   └── threads.lua                  - RTU runtime "threads" (co-routines, main app)
├── scada-common/                    = common and system files
│   ├── comms.lua                    - system communications protocol and packet constructors
│   ├── constants.lua                - system-wide constants, safety thresholds, and conversion factors
│   ├── crash.lua                    - crash message handling
│   ├── crypto.lua                   - cryptographic engine
│   ├── log.lua                      - system logging
│   ├── mqueue.lua                   - message queue object
│   ├── ppm.lua                      - PPM - protected peripheral manager
│   ├── psil.lua                     - PSIL - publisher-subscriber interface layer
│   ├── rsio.lua                     - redstone I/O mappings and helper functions
│   ├── tcd.lua                      - TCD - timer callback dispatcher (call functions after a delay)
│   ├── types.lua                    - common data types and constructors
│   └── util.lua                     - system utility functions (prints, math, strings, clock & watchdog timers, etc)
├── supervisor/                      = supervisor application
│   ├── panel/                       = supervisor front panel
│   │   ├── components/              = front panel UI componenets
│   │   │   ├── pdg_entry.lua        - pocket diagnostics list entry
│   │   │   └── rtu_entry.lua        - RTU list entry
│   │   ├── front_panel.lua          - supervisor front panel UI
│   │   ├── pgi.lua                  - protected graphics interface for managing list elements
│   │   └── style.lua                - styling constants for supervisor UI
│   ├── session/                     = supervisor device sessions
│   │   ├── rtu/                     = RTU session individual unit handlers
│   │   │   ├── boilerv.lua          - boiler [valve] unit handler
│   │   │   ├── envd.lua             - environement detector unit handler
│   │   │   ├── imatrix.lua          - induction matrix unit handler
│   │   │   ├── qtypes.lua           - RTU queue data types
│   │   │   ├── redstone.lua         - redstone unit handler
│   │   │   ├── sna.lua              - solar neutron activator unit handler
│   │   │   ├── sps.lua              - supercritical phase shifter unit handler
│   │   │   ├── turbinev.lua         - turbine [valve] unit handler
│   │   │   ├── txnctrl.lua          - MODBUS transaction control handler
│   │   │   └── unit_session.lua     - RTU unit session generic base class
│   │   ├── coordinator.lua          - coordinator session handler
│   │   ├── plc.lua                  - PLC session handler
│   │   ├── pocket.lua               - pocket diagnostics session handler
│   │   ├── rsctl.lua                - redstone RTU session I/O controller
│   │   ├── rtu.lua                  - RTU gateway session handler
│   │   ├── svqtypes.lua             - supervisor session queue types
│   │   └── svsessions.lua           - supervisor session manager
│   ├── config.lua                   - supervisor configuration file
│   ├── databus.lua                  - front panel PSIL
│   ├── facility.lua                 - SCADA core facility management
│   ├── renderer.lua                 - GUI renderer control
│   ├── startup.lua                  - main supervisor application
│   ├── supervisor.lua               - supervisor core functions: comms
│   ├── unit.lua                     - SCADA core reactor unit management
│   └── unitlogic.lua                - reactor unit management functions (unit.lua would otherwise exceed 1000 lines)
├── ccmsi.lua                        - cc-mek-scada installer
├── initenv.lua                      - application environment initialization (for subdirectories)
└── startup.lua                      - core startup program ("bootloader")
```