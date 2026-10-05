# Pocket Computer

The Pocket computer application provides portable Coordinator-style functionality, along with added detail views and testing tools.

Documentation for the setup/configurator of the Pocket be found on the page for the GUI-based [Pocket Configurator](Pocket-Configurator) tool.

## Main Features

- Portable in-game access to a significant portion of the Wiki information
- Control of the SCADA system to the same level of the Coordinator
- Viewing of the SCADA system data to higher levels of detail than the Coordinator
- Alarm audio simulation testing

## Table of Contents

1. [Home Page and Navigation](#home-page-and-navigation)
   1. [Home Page](#home-pages)
   1. [Navigation](#navigation)
1. [Connecting and Connection Status](#connecting-and-connection-status)
1. [Main Applications](#main-applications)
   1. [Status Indicators](#status-indicators)
      1. [Reactor Status Indicators](#reactor-status-indicators)
      1. [Check Status Indicators](#check-status-indicators)
   1. [Units App](#units-app)
      1. [Overviews](#overviews)
      1. [Status Info Display](#status-info-display)
      1. [Reactor Protection System](#reactor-protection-system)
      1. [Reactor Details](#reactor-details)
      1. [Reactor Coolant System](#reactor-coolant-system)
      1. [Boilers](#boilers)
      1. [Turbines](#turbines)
      1. [Unit Dynamic Tank](#unit-dynamic-tank)
   1. [Facility App](#facility-app)
   1. [Control App](#control-app)
   1. [Process App](#process-app)
   1. [Waste App](#waste-app)
   1. [Guide App](#guide-app)
   1. [About App](#about-app)
   1. [Radiation App](#radiation-app)
1. [System Details and Testing Applications](#system-details-and-testing-applications)
   1. [Alarm App](#alarm-app)
      1. [Alarm Testing](#alarm-testing)
   1. [Computers App](#computers-app)

## Home Page and Navigation

The Pocket launches to an app home page like a smartphone or tablet regardless of connections. When you start an app that requires a Coordinator and/or Supervisor connection, you will see a loading screen for that connection. Some apps do not require a connection, most importantly the Guide app that lets you read information that might help you fix connection issues.

Within some apps, you'll find back/forward navigation arrows at the top of the screen that either let you navigate back to the prior page or switch between multiple options, like multiple reactors in the unit app.

### Home Page

The two screenshots below show the two app pages in the main home view. The pages can be switched between by dragging the mouse left or right a bit, as though you are swiping on a smartphone home page. You may also use the scroll wheel or press one of the page dots at the bottom. The current page dot is highlighted in white vs the gray other pages.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/2ada1b43-a9cc-4a3b-b373-fb8271487f37" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/7fb094a9-6043-46bc-8e92-df322b756312" />

### Navigation

There is always a back arrow in the bottom left of the screen that lets you go back to the prior page, or the home page. The green `#` tab button will always take you back to the home page.

The specific "back" implementation is generally more of an "up" navigation, where it goes to the parent pages all the way back to home, rather than tracking each page you open and going back to that.

## Connecting and Connection Status

A colored set of spinning squares are used on the connection loading views. You'll see the `S` at the top right indicate the Supervisor connection status and the `C` indicate the Coordinator connection status (`x` is disconnected, a bar is connected). The "signal" bar indicates RTT with the associated device, not actual connection "signal", since that isn't measurable. If things get a bit slow it'll go yellow or red just like RTT lists on the Coordinator and Supervisor.

> [!NOTE]
> "API" refers to the Coordinator's API, which currently only serves Pocket computers but may be expanded in the future.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/62717a7d-149a-4e3a-bf29-23de9564b3c3" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/19addcbe-9db9-46ee-abb6-36f7b2a0152b" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/e56b017b-e7be-4603-8d41-6a807dec6295" />

## Main Applications

There are numerous sub-applications present within the Pocket application, providing access to the functionality of the Coordinator, but with much more detail. Some apps are dependent on being connected to the Supervisor and/or Coordinator while others (like the guide app) can be launched without having set anything up. This is important for the guide app, as it will provide instructions for setup.

> [!NOTE]
> All apps only stream data while actively in view, and some only stream a subset of data when certain pages are visible. This reduces network traffic to the Supervisor and/or Coordinator. You may have to wait a moment before data refreshes upon re-opening an app.

### Status Indicators

The Pocket uses color coded symbol indicators rather than the colored lights the Coordinator uses. The symbols offer clarity on if something is good/okay/bad/etc regardless of color. Context based on your knowledge of how things work on the Coordinator and what the check itself is (so, what the expected good state is) should allow most if not all to be self explanatory. Below is a general list of the symbols, but some uses may be different than others.

> [!TIP]
> Make sure you understand these before reading on as they are not described in more detail, except for the less intuitive cases.

#### Reactor Status Indicators

| Indicator | Meaning |
| --- | --- |
| <img width="50" alt="image" src="https://github.com/user-attachments/assets/fe854809-cc38-405d-98cc-33b3b68c5eff" /> | Reactor disabled, but not SCRAM'd. |
| <img width="50" alt="image" src="https://github.com/user-attachments/assets/02951181-72fa-4f23-a442-e7a4f76e196c" /> | Reactor SCRAM'd. |
| <img width="50" alt="image" src="https://github.com/user-attachments/assets/8a1a66f1-f7f5-4a5e-b00f-1f0604f2d813" /> | Reactor active, manual control. |
| <img width="50" alt="image" src="https://github.com/user-attachments/assets/1b96745a-b1b8-4969-90e6-52b7218bcfb4" /> | Reactor active, automatic control. |

#### Check Status Indicators

| Indicator | Meaning |
| --- | --- |
| <img width="50" alt="image" src="https://github.com/user-attachments/assets/da59ae42-f1d9-4766-8b9c-4e8f0b3db5fb" /> | No data or neutral, unactivated state. |
| <img width="50" alt="image" src="https://github.com/user-attachments/assets/cdb55dfe-e19a-4cae-9d1d-2e0b0cdd805d" /> | A feature/function is available, such as emergency coolant. |
| <img width="50" alt="image" src="https://github.com/user-attachments/assets/c5c1be50-da7b-48bf-9860-d71b18d928d9" /> | A check failed. Red means this is an urgent warning. |
|  <img width="50" alt="image" src="https://github.com/user-attachments/assets/54d35e86-02d8-4d20-9685-28adb44ee703" />| A check failed or a fault occurred. Yellow means this is a less urgent warning. |
| <img width="50" alt="image" src="https://github.com/user-attachments/assets/cb721c95-c78e-47f6-84dd-9217bdcd13c8" /> | A hazard/caution symbol indicating an abnormal/warning state. |
| <img width="50" alt="image" src="https://github.com/user-attachments/assets/bce8c092-d32e-4527-b242-0f474acee5ad" /> | An aggregate check such as the RPS or RCS on the main page of the unit app has all its checks passing, or a feature/function has been activated, such as emergency coolant. |
|  <img width="50" alt="image" src="https://github.com/user-attachments/assets/c467c305-77a9-467e-9e15-e99b88a95a7a" />| A check is passing/OK. |
| <img width="50" alt="image" src="https://github.com/user-attachments/assets/4b379cb3-fc45-444e-b4ab-c4c930be4e9b" /> | An automatic operation is being conducted, such as plutonium fallback. |

### Units App

The Units app contains a vast detailed set of information about reactor units and their cooling systems. Controls are not found here, instead they are in the Process and Control apps.

This encompasses the information present on the Coordinator's unit monitors and adds additional details from the unit diagrams on the Coordinator's main view screen. Within the tabs in this app, you can find more detailed status information about the multiblocks belonging to the selected unit, along with a helpful diagnostics display listing the current status and any actions to fix problems.

#### Overviews

This view is the initial view and can be brought up by pressing the `U-#` button on the sidebar, where # is the current unit ID.

The unit overviews can be navigated between with yellow arrows if you have multiple units. These overviews show the current status of the reactor and its associated systems.

See [Reactor Status Indicators](#reactor-status-indicators) for details on the Control State symbols.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/bfac6d43-da27-4a68-8ecf-ac1b2a0c591c" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/311375ac-7973-4d22-84fb-c7a31e4ce083" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/8bc97a6c-a812-4d21-b750-eaa520d5ccab" />

#### Status Info Display

The status info display gives status information and more detailed info on problems when they occur. If you see a `?` next to an entry, you can click that to open the Guide app and show help information for that line item.

Green text is nominal operating state/idle operation, white is details, yellow is warnings, red is urgent warnings, and blue is recommended actions you should take. Some users may notice this is reminiscent of an [ECAM](https://en.wikipedia.org/wiki/Electronic_centralised_aircraft_monitor).

<img width="300" alt="image" src="https://github.com/user-attachments/assets/7c972b3a-efa6-4af5-9f93-352a5769c4a8" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/f787133f-1db4-454a-ae26-d5c14774fcc0" />

#### Reactor Protection System

This page is the Pocket view of the [Reactor Protection System annunicator panel](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Annunciator-Panels#rps-panel) on the Coordinator's unit displays, showing the current status of the unit's RPS. You can review that linked section for more information on the meanings of these indicators.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/5a7d1e72-5f42-4d1e-b73e-8782940071c8" />

#### Reactor Details

This page provides details on the reactor as shown on the Coordinator's [main display](Main-View-Screen#unit-overview) and [unit display](Unit-View-Screens#details-and-control-panel). You can review those linked sections for more information.

For further reactor details, you can click `MORE` at the bottom.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/3bc1472a-748b-4e2e-9db2-f52d21d036ac" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/24f19098-ee19-4061-9b22-a390b16e7058" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/09746164-7a6c-4130-bbdc-e9f0fe5a8bba" />

#### Reactor Coolant System

This provides the reactor coolant system annunicator information as shown on the Coordinator unit display's [RCS annunciator panel](Annunciator-Panels#rcs-panel). You can review that linked section for more information on the meanings of these indicators.

For emergency coolant available, a circle with a white background is used to indicate that an emergency coolant valve is connected to this unit, similar to the white light on the unit's RCS panel on the Coordinator. If a `-` is shown here instead, no valve is connected.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/7007fb7c-3725-40dc-a3b6-d8ef51cb1899" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/ad6b6564-fb58-4019-94d8-67356645cf61" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/029eb250-da24-46ae-8e36-ddd51cdb3751" />

#### Boilers

The boiler information from the Coordinator's [main view](Main-View-Screen#unit-overview) is shown here, along with boiler-related annunciator values from the unit's [RCS annunciator panel](Annunciator-Panels#rcs-panel). You can review those pages for additional information.

In addition to this data displayed on the Coordinator, more boiler stats are provided if you click `MORE`.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/0033c591-84bc-466a-a4a6-9a47a5fc7beb" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/5e109bff-06d7-4344-a59b-3dbdb9d8f952" />

#### Turbines

The turbine information from the Coordinator's [main view](Main-View-Screen#unit-overview) is shown here, along with turbine-related annunciator values from the unit's [RCS annunciator panel](Annunciator-Panels#rcs-panel). You can review those pages for additional information.

In addition to this data displayed on the Coordinator, more turbine stats are provided if you click `MORE`.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/ecc011ff-41c8-4499-989b-a180adea3b67" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/a0448439-8bb0-4bb2-ad74-ca2d5917f96f" />

#### Unit Dynamic Tank

The dynamic tank connected to the reactor can be viewed on the `DYN` page. You should be familiar with the [dynamic tank status displays](Main-View-Screen#facility-and-process-control) to understand this page.

If the unit has a unit tank assigned, it will be shown here. If it has a facility one configured for it, that will be shown instead. If no tank is configured for this unit, this tab won't be shown on the sidebar.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/4133c599-5117-456e-a24f-72a37f554681" />

### Facility App

This app provides views of facility assigned devices including the induction matrix, SPS, and dynamic tanks.

You should be familiar with the [facility annunciator](Main-View-Screen#facility-and-process-control), the [induction matrix view](Main-View-Screen#facility-and-process-control), and the [SPS status display](Valve-and-Flow-Screen#supercritical-phase-shifter) to understand these pages.

Review the earlier section on [unit overviews](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Pocket#overviews) for details on the Control State symbols.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/c86e176f-e35f-447c-a1b8-58ab7a8da769" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/85a2a3dd-69f0-46a1-b837-ca1e76ef8f3f" />

Induction matrix details are found on the `MTX` tab, with more info available with the `MORE` button at the bottom of that page.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/e1d99aa2-ff4f-41d2-b611-a483691caa47" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/a69f07b1-c544-45fd-bee0-020b55816fdc" />

SPS details are found on the `SPS` tab, with more info available with the `MORE` button at the bottom of that page.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/8eff6b42-6d6d-4113-a49f-8a6debcc3581" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/ccabb7a1-7718-4206-9a09-02742a5db97c" />

And lastly is the dynamic tank overview, which just shows the connection status of all the configured tanks. Open the unit app's [dynamic tank details](#unit-dynamic-tank) to see more information on a given tank.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/e981b864-be8f-4fbd-a10e-bed7fd8c203d" />

### Control App

This app provides the basic manual controls offered by the units, plus the facility SCRAM and ACK buttons on the Coordinator's main display. You can review those linked subsections of the Coordinator's [main display](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Main-View-Screen#facility-and-process-control) and [unit display](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Unit-View-Screens#details-and-control-panel) for more information.

Review the earlier section on [unit overviews](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Pocket#overviews) for details on the Control State symbols.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/d2c792fb-2c71-433f-80a8-da51479ebf4d" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/05e86542-0b42-4ffa-9d8d-0c2a0ab1ef76" />

### Process App

This app provides management for automatic control of the system. Throughout its pages, it provides the functionality found in the [Coordinator's process control UI](Main-View-Screen#facility-and-process-control), which you should refer to for details. Options and controls are similarly disabled when the system is running, so you must stop control to edit them as you would on the Coordinator. The system will attempt to sync the field values between the Coordinator and Pocket when applied. The rate limits can be found in the individual unit pages due to space constraints.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/d2720c14-3ad5-4fe3-a569-6950585ab96b" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/78bbdac2-a8ff-4b5c-a2f5-1a4d696acc6a" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/955cc5b9-d882-4fc4-9338-10693a42b881" />
<br/>
<img width="250" alt="image" src="https://github.com/user-attachments/assets/b6aed82c-f2dd-4cbe-bca2-92364aaca353" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/a55cc8eb-ee08-43e6-b7c7-bed18d04aa69" />
<br/>
<img width="250" alt="image" src="https://github.com/user-attachments/assets/7e85cd90-b3e3-4f70-b790-81b330746d52" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/ef8016ef-b952-4fb7-a54c-aa307c07956f" />

The unit automatic process control options and UI is also based off the Coordinator, except in this case it's the [unit monitor displays](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Unit-View-Screens#auto-control-assignment).

<img width="250" alt="image" src="https://github.com/user-attachments/assets/04592d7a-1692-43ed-b90c-f660f5d6c4f1" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/c2372f80-20fa-43e8-9eb1-057567c2382d" />

### Waste App

This app allows controlling and monitoring waste productions.

The main page `WST` provides some of the same controls and shows most of the same information as the [facility waste production](Main-View-Screen#facility-waste-production) on the Coordinator's main UI, so you can refer to that for more information. Fallback Active will be a `+` with a white background when active and a `-` with a gray background when inactive. SPS Disabled LC will be a `-` with a yellow background when disabling antimatter production at low charge and a `+` with a gray background when allowing antimatter production.

You can click `PROD RATES` to view information on waste production rates found on the Coordinator's flow monitor. The `SPS` tab shows the SPS related information also found on that monitor.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/598d09c7-fea3-471a-b47f-cc5947690ff1" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/87603ddb-4356-4d97-952e-0671f0f70274" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/4e720fb4-b67b-44a6-a100-ea7ceca8684d" />

The waste control options that don't fit on the `WST` tab are provided on the `OPT` tab.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/7496bf75-ffce-4b61-847a-74d12a55bb9e" />

If not using Combined Facility Waste, you can click between your units on the sidebar to see their individual waste details and check the SNA details with a button at the bottom of their pages.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/82ea4f44-c53b-4501-aa80-ee95b9d8a0d6" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/93e44eb5-94d3-4b28-b52d-a694dccaf3a6" />

If you are using Combined Facility Waste, you can click SNA to view facility SNA information.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/79b94a01-626d-4762-8b68-b02fdab10620" />

### Guide App

This app is effectively a portable in-game copy of the Wiki, though some sections contain more information or less information from the Wiki, so they work best together. The app takes a while to load due to how it renders all the sections and subsections, so you'll see information about which sections and subsections are being loaded as it goes. You'll only need to load this once per Pocket computer boot, not each time you open the app.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/eb5efddc-2a27-4691-b73d-84dae562fda5" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/11b35a85-0bcf-427f-a11d-a42e41029cd4" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/4679a241-0e3d-426b-a9e3-17d5b209db98" />

Within the Guide app, you can navigate through the sections and subsections or you can search for key words. You'll be able to find documentation for nearly everything, but if something is missing let me know!

Guide sections include text, headers, lists, indicator colored lists, and more to help make it more readable.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/dfe9bb3c-6518-4686-aaee-bcc8ae415f70" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/b963b24c-3b63-45a3-b793-7f4d601b8680" />
<br/>
<img width="250" alt="image" src="https://github.com/user-attachments/assets/9acd0be4-628b-40a1-b9c8-c6d01d0e9ab6" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/0bff0bb2-2762-4b6c-ae70-58886cb83574" />

### About App

This app provides information about the Pocket computer and network environment.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/3e2c24a8-798c-4e01-8f31-3a5dc20f3597" />

From the main page, you can open network details, firmware version details, and host environment details. Device addresses in the network details are formatted as `Computer ID:channel`.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/ba99b82f-1300-4949-b813-5861f50c929f" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/1ae8583d-fb98-48ce-b5c9-adea7fc76df8" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/c2dd0ff0-0e93-484d-be7f-16cbf582c5a4" />

### Radiation App

This app lists radiation readings for the facility and units as collected by environment detectors. The main page gives overviews of the max readings, then the facility and unit pages list all the connected environment detectors.

> [!NOTE]
> You can have multiple detectors per facility/unit assignment as long as they have unique IDs per facility/unit assignment. The maximum reading is always used for safety checks, but with this application you can look at all the different readings by ID.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/f1fa562e-6073-4f4f-b6cc-99cbf9689de6" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/d3c4f37b-0cea-4832-8924-d30718cfb97e" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/c76f0397-c6a3-481c-ae4c-99bc5aabb950" />

## System Details and Testing Applications

> [!IMPORTANT]
> In order to use any testing application __controls__ (indicators will still update), Pocket Testing must be enabled in the Supervisor configuration in addition to Pocket Access.

### Alarm App

This app provides the ability to simulate audio alarms. Indicators on the coordinator displays will not show these simulated alarms, and no actions will be taken as a result of them. Specific tones can be played, or specific alarms can be played. Layering alarms will still be subject to the [preemption](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Alarms#preemption) rules of alarm tones, but layering tones manually will not (careful what you wish for, be ready to press the stop button).

> [!IMPORTANT]
> In order to set tones or alarms using this interface, the system must be in a safe idle state. This means all units must have their Reactor PLCs connected, their reactors have to be stopped, the RPS cannot be tripped, and all of the unit alarms must be inactive.

```lua
-- check if the reactor is connected, is stopped, the RPS is not tripped, and no alarms are active
---@nodiscard
function public.is_safe_idle()
    -- can't be disconnected
    if self.plc_i == nil then return false end

    -- reactor must be stopped and RPS can't be tripped
    if self.plc_i.get_status().status or self.plc_i.get_db().rps_tripped then return false end

    -- alarms must be inactive and not tripping
    for _, alarm in pairs(self.alarms) do
        if not (alarm.state == AISTATE.INACTIVE or alarm.state == AISTATE.RING_BACK) then return false end
    end

    return true
end
```

#### Alarm Testing

Two pages and an information page are provided within this app. The `!!` page provides control by alarm and the music note page provides control by tone.

Each of the 8 tones can manually be enabled in the "Tones" list via the `TEST 1` through `TEST 8` buttons, then stopped with the `STOP` button (or the test button can be un-pressed).

"States" indicates the state of each of the 8 tones.

"Alarms" allows enabling particular alarms, which was described more in the prior section. They can be stopped with the `STOP !!` button.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/e8c5ed95-8864-48aa-b857-a07909e62693" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/da629080-df9b-4f27-a627-a7feeeaccb7d" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/919d1a30-6dff-4e32-bb75-444aeb704a1f" />

### Computers App

This app polls for data from the Supervisor for the computers connected to the SCADA network. The RTTs shown are recorded by the Supervisor, not the Pocket computer. The main page has the Supervisor and Coordinator connection status, the PLC page has the connected Reactor PLC computers, the RTU page has the connected RTU Gateway computers, and the PKT page has the connected Pocket computers.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/e59782e9-3a70-4797-bfae-7a587abe5306" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/45c13e9d-08e5-4db3-8e21-c9bf4e3c4e15" />
<br/>
<img width="250" alt="image" src="https://github.com/user-attachments/assets/a3f4e62d-006f-4435-8c6f-7b4ba4c7c501" />
<img width="250" alt="image" src="https://github.com/user-attachments/assets/af6525a2-eb23-4af9-91a5-14a4be2888ce" />
