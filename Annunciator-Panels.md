# Control Room Annunciator Panels

## Unit Annunciator

### Main Panel
* **Reactor SCRAM**: Reactor was SCRAMed, and that command is being applied continuously until the RPS is reset, enable not possible
* **Manual Reactor SCRAM**: Reactor was SCRAMed by the operator, this condition will also light up RPS Trip on the RPS panel
* **Auto Reactor SCRAM**: Reactor was SCRAMed by the facility process controller, see main display for cause

### RPS Panel
* **RPS Trip**: Reactor Protection System has tripped, see below items for the cause (or Manual/Auto trip on main panel)
* **Damage Critical**: The core has sustained at least 90% damage
* **Excess Heated Coolant**: The heated coolant level has exceeded 95% full, this is symptomatic of low coolant flow
* **Excess Waste**: The waste level has exceeded 80% full
* **Core Temperature High**: The core temperature has exceeded 1200K
* **No Fuel**: There is 0mB of fuel present
* **Coolant Level Low Low**: Cooled coolant (water or sodium) level is below 2%
* **PPM Fault**: A ComputerCraft peripheral problem has occurred, reactor SCRAM may not be possible
* **Tiemout**: The supervisor took too long to respond to the PLC
* **System Failure**: The reactor is not formed, cannot access interface (cannot SCRAM, but that shouldn't matter if it isn't formed anyway)

### RCS Panel
* **Turbine Trip**: Turbine has stopped moving during operation

