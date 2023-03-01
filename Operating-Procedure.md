# System Operation

Most of the operation should be straight-forward, but here you will find the details. 

## Mode Selection

<img width="142" alt="image" src="https://user-images.githubusercontent.com/2926271/221397090-a5fb3f1d-dd25-4f4f-9e2d-c11bd373daf2.png">

The auto mode selection defines how you will use the system.

## Manual Operation

There are 4 main button controls in addition to the burn rate spinbox control. This allows for basic "on/off" functionality, with the ability to set the burn rate before and during operation. Note that the operator has the ability to provide a rate with 1/10ths of decimal precision, but the automatic control utilizes 1/100ths of decimal precision.

### Setting the Burn Rate

While the reactor auto control mode is set to "Manual", the burn rate can be changed via the up/down arrows. The rate is not set until the SET button is pressed. If this succeeds, you will see the "Commanded Burn Rate" show the new rate. If the reactor is active, the "Burn Rate" should also show this rate.

### Starting and Stopping the Reactor

The RPS is tripped via either manual SCRAM with the SCRAM button or a detected safety issue. Before starting, the RPS needs to be reset using the red RESET button. If the hazard condition is still present, it will trip again. While it is tripped, the START button will be disabled. Once everything is all set and the reactor auto control mode is set to "Manual", then the START button will be enabled, turning blue. Once started, that button will again be disabled.

To stop the reactor manually, press the SCRAM button. This will trip the RPS, stopping reactor operation. The "Manual Reactor SCRAM" indicator will light up on the [reactor annunciator panel](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Annunciator-Panels#main-panel).

## Alarm Panel

<img width="301" alt="image" src="https://user-images.githubusercontent.com/2926271/221391025-4ee79c61-6a32-47c8-bcb9-0b31f7f710b7.png">

This panel displays and allows acknowledging or resetting the reactor unit alarms. For more details, see the [alarms](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Alarms) page.

## Automatic Process Control Operation