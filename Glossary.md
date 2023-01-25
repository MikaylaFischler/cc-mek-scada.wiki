Here are some terms specific to this application in addition to general good-to-know terms.

# Control Room Terms

## Abbreviations

* **ACK**: Alarm ACKnowledge
* **Nominal**: Normal operation
* **PPM**: Protected Peripheral Manager
* **RCP**: Reactor Coolant Pump (not a literal component, using real-world terminology to describe coolant flow
* **RCS**: Reactor Coolant System
* **RPS**: Reactor Protection System

## Terminology

* **Ringback**: An indication that an alarm had gone off so that the operator is aware, even if the alarm condition is no longer met
* **Transient**: A change in state from normal operation

# Software Terms

## Control System
* **br10**: This is the burn rate converted by `math.floor(burn_rate * 10.0)` to get it as an integer. This makes math/checks easier.