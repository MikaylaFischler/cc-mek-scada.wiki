Here are some terms specific to this application in addition to general good-to-know terms.

# Control Room Terms

## Abbreviations

* **ACK**: Alarm ACKnowledge
* **PPM**: Protected Peripheral Manager
* **RCP**: Reactor Coolant Pump (this is one of those things that is for real-world terminology, here it just relates to the reactor coolant flow)
* **RCS**: Reactor Coolant System
* **RPS**: Reactor Protection System

## Terminology

* **Nominal**: Normal operation
* **Ringback**: An indication that an alarm had gone off so that the operator is aware, even if the alarm condition is no longer met.
* **Transient**: A change in state from normal operation.
* **Tripped**: An alarm condition has been met and is still met.
* **Tripping**: An alarm condition is met but has not met the minimum time before a condition is deemed a problem.
* **Turbine Trip**: The turbine stops, which prevents heated coolant from being properly cooled. In Mekanism, this would occur when a turbine cannot generate any more energy due to filling its buffer and having no output with any storage for energy left.

# Software Terms

## Control System
* **br100**: This is the burn rate converted by `math.floor(burn_rate * 100.0)` to get it as an integer. This makes math/checks easier.