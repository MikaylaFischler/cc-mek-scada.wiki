# Control Room Terms

* **RPS**: Reactor Protection System
* **RCP**: Reactor Coolant Pump (not a literal component, using real-world terminology to describe coolant flow
* **RCS**: Reactor Coolant System
* **ACK**: Alarm ACKnowledge
* **PPM**: Protected Peripheral Manager

* **Transient**: A change in state from normal operation

# Software Terms

## Control System
`br10` is the burn rate converted by `math.floor(burn_rate * 10.0)` to get it as an integer. This makes math/checks easier.