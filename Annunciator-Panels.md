# Control Room Annunciator Panels

## Facility Annunciator Panel
<img width="300" alt="image" src="https://user-images.githubusercontent.com/2926271/221378549-4fcc9a01-2b00-4d6e-b437-7d3864c78683.png">

* **Unit Systems Online**: [green] All unit systems (reactors, boilers, and turbines) are connected
* **Induction Matrix**: [green] The induction matrix is connected
* **Radiation Monitor**: [green] The facility radiation monitor is connected
* **Configured Units Ready**: [green] All units configured for auto control are ready for auto control
* **Process Active**: [green] Automatic process control is active
* **Process Ramping**: [white, blinking] Automatic process control is performing an initial ramp-up of the reactors for later PID control (generation and charge mode)
* **Min/Max Burn Rate**: [yellow] Auto control has either commanded 0 mB/t or the maximum total burn rate available
* **Automatic SCRAM**: [red] Process control triggered an automatic SCRAM of all assigned units
* **Matrix Disconnected**: [red] Automatic SCRAM occurred to loss of induction matrix connection
* **Matrix Charge High**: [red] Automatic SCRAM occurred to induction matrix charge exceeding acceptable limit
* **Unit Critical Alarm**: [red] Automatic SCRAM occurred to critical level unit alarm
* **Facility Radiation High**: [red] Automatic SCRAM occurred to high facility radiation levels
* **Gen. Control Fault**: [red] Automatic SCRAM occurred to a loss of an assigned units


## Unit Annunciator Panels

### Main Panel
<img width="400" alt="image" src="https://user-images.githubusercontent.com/2926271/221377084-0fa9f085-3594-4f58-841d-818969225d90.png">
<img width="406" alt="image" src="https://user-images.githubusercontent.com/2926271/221377096-5af8a181-22e8-4792-9819-929703e86968.png">

* **PLC Online**: [green] Reactor PLC is connected
* **PLC Heartbeat**: [white] Switches between white and off about once a second as status messages are received
* **Radiation Monitor**: [green] Radiation monitor is connected
* **Active**: [green] Reactor is active
* **Automatic Control**: [white] Reactor is under control of the automatic process control system
* **Reactor SCRAM**: [red] Reactor was SCRAMed, and that command is being applied continuously until the RPS is reset, enable not possible
* **Manual Reactor SCRAM**: [red] Reactor was SCRAMed by the operator, this condition will also light up RPS Trip on the RPS panel
* **Auto Reactor SCRAM**: [red] Reactor was SCRAMed by the facility process controller, see main display for cause
* **Radiation Warning**: Radiation levels are above normal background radiation (> 10 uSv/hr)
* **RCP Trip**: Reactor coolant "pump" trip (RPS tripped on excess heated coolant or no coolant)
* **RCS Flow Low**: [yellow] Reactor cooled coolant level is falling by more than 2 mB/t
* **Coolant Level Low**: [yellow] Reactor cooled coolant level is less than 40% full
* **Reactor Temp High**: Reactor temperature is greater than 1000K
* **Reactor High Delta T**: Reactor temperature is rising by more than 50K per second
* **Fuel Input Rate Low**: Reactor fuel level is falling by more than 1 mB/t or is less than or equal to 5% full
* **Waste Line Occlusion**: Reactor waste level is rising by more than 1 mB/t or is greater than or equal to 85% full
* **Startup Rate High**: System computes this burn rate requires that extra coolant is buffered in pipes in order to not overheat (see the page on this for more information)

### RPS Panel
<img width="526" alt="image" src="https://user-images.githubusercontent.com/2926271/221377225-ee922e87-db9c-4195-87d0-7c7d68943273.png">

* **RPS Trip**: Reactor Protection System has tripped, see below items for the cause (or Manual/Auto trip on main panel)
* **Damage Critical**: The core has sustained at least 90% damage
* **Excess Heated Coolant**: The heated coolant level has exceeded 95% full, this is symptomatic of low coolant flow
* **Excess Waste**: The waste level has exceeded 80% full
* **Core Temperature High**: The core temperature has exceeded 1200K
* **No Fuel**: There is 0% fuel available
* **Coolant Level Low Low**: Cooled coolant (water or sodium) level is below 10%
* **PPM Fault**: A ComputerCraft peripheral problem has occurred, reactor SCRAM may not be possible
* **Connection Timeout**: The supervisor took too long to respond to the PLC
* **System Failure**: The reactor is not formed, cannot access interface (cannot SCRAM, but that shouldn't matter if it isn't formed anyway)

### RCS Panel
<img width="338" alt="image" src="https://user-images.githubusercontent.com/2926271/221378481-ac91720a-788f-48e1-be02-d4fb5183d3ef.png">

* **Turbine Trip**: Turbine has stopped moving during operation

