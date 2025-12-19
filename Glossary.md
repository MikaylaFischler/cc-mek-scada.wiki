Here are some terms specific to this application in addition to general good-to-know terms.

# `cc-mek-scada` Glossary

## Abbreviations

* **ACK**: Alarm ACKnowledge. This indicates you (the Operator) understand an alarm occured and would like to stop the audio tone(s).
* **Auto**: Automatic.
* **CRD**: Coordinator. Abbreviation for the [Coordinator computer](Coordinator).
* **FP**: Front Panel. See [Terminology](Glossary#terminology).
* **Hi**: High.
* **Hi Hi**: Very high.
* **Lo**: Low.
* **Lo Lo**: Very low.
* **PID**: A Proportional Integral Derivative closed-loop controller.
* **PKT**: Pocket. Abbreviation for the pocket computer.
* **PLC**: [Programmable Logic Controller](https://en.wikipedia.org/wiki/Programmable_logic_controller). A device that not only reports data and controls outputs, but can also make decisions on its own.
* [**PPM**](PPM): Protected Peripheral Manager. This is an abstraction layer created specifically for this project that prevents failed peripheral calls from crashing applications, among other management enhancements.
* **RCP**: Reactor Coolant Pump. This is one of those things that is for real-world terminology with water-cooled reactors, here it just relates to the reactor coolant flow.
* **RCS**: Reactor Coolant System. This encompasses the whole cooling loop (reactor coolant levels, boilers, and turbines).
* **RPS**: [Reactor Protection System](https://en.wikipedia.org/wiki/Reactor_protection_system). This is the primary purpose of the Reactor PLC that monitors and protects the reactor from dangerous scenarios.
* **RT**: Co-**r**ou**t**ine. This is used to identify the status of core Lua co-routines on front panels.
* **RTU**: [Remote Terminal Unit](https://en.wikipedia.org/wiki/Remote_terminal_unit). Provides monitoring to and basic output from a SCADA system, interfacing with various types of devices/controls.
* **SCADA**: [Supervisory Control and Data Acquisition](https://en.wikipedia.org/wiki/SCADA). An architecture for managing control systems.
* **SN**: Serial Number. In this system, that is a unique (per world) device identifier, made up of the computer's ID and its device type.
* **SVR**: Supervisor. Abbreviation for the [supervisory computer](Supervisor).
* **UI**: User Interface

## Terminology

* **Assigned Unit**: A unit that is assigned to an automatic control group (not assigned to Manual).
* **Auxiliary Coolant**: A separate water input to the reactor or boiler to supplement return water from a turbine during initial ramp-up.
* **Emergency Coolant**: A dynamic tank or other water supply used when a reactor or boiler does not have enough water to stop a runaway reactor overheat.
* [**Fault**](https://en.wikipedia.org/wiki/Fault_(technology)): Something has gone wrong and/or failed to function.
* **Front Panel**: A basic interface on the front of a device for viewing and sometimes modifying its state. This is what you see when looking at a computer running one of the SCADA applications.
* **High High**: Very High.
* **Low Low**: Very Low.
* **Nominal**: Normal operation. Everything operating as intended.
* **Ringback**: An indication that an alarm had gone off so that you (the Operator) is aware, even if the alarm condition is no longer met.
* **SCRAM**: [Emergency] shut-down of a reactor by stopping the fission. In Mekanism and here, it isn't always for an emergency.
* **Transient**: A change in state from normal operation. Coolant levels dropping or core temperature rising above nominal values would be examples of [transients](https://en.wikipedia.org/wiki/Transient_response).
* **Trip**: A checked condition had occurred, see 'Tripped'.
* **Tripped**: An alarm condition has been met and is still met.
* **Tripping**: Alarm condition(s) is/are met, but has/have not reached the minimum time before the condition(s) is/are deemed a problem.
* **Turbine Trip**: The turbine stops, which prevents heated coolant from being properly cooled. In Mekanism, this would occur when a turbine cannot generate any more energy due to filling its buffer and having no output with any storage for energy left.

If you are curious, you can review [this Wikipedia page](https://en.wikipedia.org/wiki/Alarm_management) for details on alarm terminology.

# Software Terms

## Control System
* **br100**: This is the burn rate converted by `math.floor(burn_rate * 100.0)` to get it as an integer. This makes math/checks easier.