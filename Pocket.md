> [!WARNING]
> This page's documentation and screenshots are currently being updated as part of [#680](https://github.com/MikaylaFischler/cc-mek-scada/issues/680). Most information here is incomplete.

# Pocket Computer

The Pocket computer application provides portable Coordinator-style functionality, along with added detail views and testing tools.

Documentation for the setup/configurator of the Pocket be found on the page for the GUI-based [Pocket Configurator](Pocket-Configurator) tool.

## Main Features

- TODO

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
   1. [Radiation App](#about-app)
1. [System Details and Testing Applications](#system-details-and-testing-applications)
   1. [Alarm App](#alarm-app)
      1. [Alarm Testing](#alarm-testing)
   1. [Computers App](#computers-app)

## Home Page and Navigation

The Pocket launches to an app home page like a smartphone or tablet regardless of connections. When you start an app that requires a Coordinator and/or Supervisor connection, you will see a loading screen for that connection. Some apps do not require a connection, most importantly the Guide app that lets you read information that might help you fix connection issues.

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

#### Reactor Status Indicators

#### Check Status Indicators

| Indicator | Meaning |
| --- | --- |
| <img width="56" height="27" alt="image" src="https://github.com/user-attachments/assets/b99f3ecc-424a-44a7-8d0b-d221d00065e2" /> | A `-` generally means a check failed or something is disabled. Red means this is an urgent warning or an abnormally disabled state. |
| <img width="53" height="27" alt="image" src="https://github.com/user-attachments/assets/29005540-f34b-4ed3-94eb-672da7699f6c" />| A yellow `-` is a lower urgency failed check or fault. |
| <img width="54" height="26" alt="image" src="https://github.com/user-attachments/assets/156c2acc-5afc-4ccf-81b5-3720ba951fdd" /> | A yellow triangle is a hazard/caution symbol indicating an abnormal/warning condition. |
| <img width="53" height="26" alt="image" src="https://github.com/user-attachments/assets/176511cd-eaed-403a-965b-7292a11d6005" /> | A green `+` generally indicates something is actively operating. |
| <img width="54" height="28" alt="image" src="https://github.com/user-attachments/assets/02c8a27b-707e-4109-a776-1ffbce488253" />| A gray `+` indicates a passed check. |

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

This page is the Pocket view of the [Reactor Protection System annunicator panel](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Annunciator-Panels#rps-panel) on the Coordinator's unit displays, showing the current status of the unit's RPS.

As described in [Check Status Indicators](#check-status-indicators), `+` is a passed check (no trip, all OK) and a `-` is a failed check. See that section for more details on symbology.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/5a7d1e72-5f42-4d1e-b73e-8782940071c8" />

#### Reactor Details

<img width="300" alt="image" src="https://github.com/user-attachments/assets/3bc1472a-748b-4e2e-9db2-f52d21d036ac" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/24f19098-ee19-4061-9b22-a390b16e7058" />

#### Reactor Coolant System

<img width="300" alt="image" src="https://github.com/user-attachments/assets/7007fb7c-3725-40dc-a3b6-d8ef51cb1899" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/ad6b6564-fb58-4019-94d8-67356645cf61" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/029eb250-da24-46ae-8e36-ddd51cdb3751" />

#### Boilers

<img width="300" alt="image" src="https://github.com/user-attachments/assets/0033c591-84bc-466a-a4a6-9a47a5fc7beb" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/5e109bff-06d7-4344-a59b-3dbdb9d8f952" />

#### Turbines

<img width="300" alt="image" src="https://github.com/user-attachments/assets/ecc011ff-41c8-4499-989b-a180adea3b67" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/a0448439-8bb0-4bb2-ad74-ca2d5917f96f" />

#### Unit Dynamic Tank

<img width="300" alt="image" src="https://github.com/user-attachments/assets/4133c599-5117-456e-a24f-72a37f554681" />

### Facility App

### Control App

### Process App

### Waste App

### Guide App

### About App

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

<img width="479" height="551" alt="image" src="https://github.com/user-attachments/assets/e8c5ed95-8864-48aa-b857-a07909e62693" />
<img width="480" height="552" alt="image" src="https://github.com/user-attachments/assets/da629080-df9b-4f27-a627-a7feeeaccb7d" />
<img width="481" height="550" alt="image" src="https://github.com/user-attachments/assets/919d1a30-6dff-4e32-bb75-444aeb704a1f" />

<img width="300" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/fc3819e2-6a10-4244-889f-cff432f52b49">

Each of the 8 tones can manually be enabled in the "Tones" list via the `TEST 1` through `TEST 8` buttons, then stopped with the `STOP` button (or the test button can be un-pressed). "States" indicates the state of each of the 8 tones.

"Alarms" allows enabling particular alarms, which is described more in the above section. They can be stopped with the `STOP !!` button.

### Computers App

<img width="481" height="552" alt="image" src="https://github.com/user-attachments/assets/e59782e9-3a70-4797-bfae-7a587abe5306" />
<img width="479" height="552" alt="image" src="https://github.com/user-attachments/assets/45c13e9d-08e5-4db3-8e21-c9bf4e3c4e15" />

<img width="480" height="552" alt="image" src="https://github.com/user-attachments/assets/a3f4e62d-006f-4435-8c6f-7b4ba4c7c501" />
<img width="481" height="553" alt="image" src="https://github.com/user-attachments/assets/af6525a2-eb23-4af9-91a5-14a4be2888ce" />

