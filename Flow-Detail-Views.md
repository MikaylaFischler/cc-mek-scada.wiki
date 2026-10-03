# Flow Monitor Detail Windows

## Table of Contents

1. [Detail View Overview](#detail-view-overview)
   1. [Switcher Control](#switcher-control)
2. [Reactor Detail View](#reactor-detail-view)
3. [Boiler Detail View](#boiler-detail-view)
4. [Turbine Detail View](#turbine-detail-view)

## Detail View Overview

If enabled in the Coordinator UI configuration, Reactor, Boiler, and Turbine blocks on the flow monitor can be expanded into windows with full detail views of those components.

All boilers for a unit and all turbines for a unit are displayed together when you open boilers or turbines, so this can increase monitor height requirements if you have more than one boiler or turbine even if you only have one or two units.

Clicking any of the below blocks after this feature is enabled in the Coordinator's configurator will bring up the associated detail views.

<img width="150" alt="image" src="https://github.com/user-attachments/assets/8daedbae-360c-4361-9804-a2bbbaaa5846" />
<img width="150" alt="image" src="https://github.com/user-attachments/assets/f7c81c50-c839-4b11-8621-4a509a6026cb" />
<img width="150" alt="image" src="https://github.com/user-attachments/assets/098ef4d1-2efd-47a2-bbf4-8b23119cf698" />

### Switcher Control

If enabled in configuration, a button window switcher control will be shown in the bottom right to help switch windows if you can't reach the whole screen.

<img width="150" alt="image" src="https://github.com/user-attachments/assets/c497e7f9-43e5-41b5-b286-4e6a2189c93b" />

## Reactor Detail View

Most fields should be self-explanatory with their labeling. Some more specific fields will be described below.

The peak operating temperatures are computed based on the reactor's build running at the maximum possible burn rate of that build. This can help you determine if sodium cooling is required to keep the reactor below the critical temperature of 1200K, or if you cannot run at the maximum burn rate. This value is only accurate if your Mekanism configuration matches that entered on the Supervisor. These values are used for some high temperature warnings.

_The simulation technical details pressures and flow rates are estimated values with a lot of assumptions mapping Mekanism to real-world reactors, purely there for some immersion._

<img width="900" alt="image" src="https://github.com/user-attachments/assets/6e5debdb-7e08-43dc-b23f-d55eaa2b72cf" />

## Boiler Detail View

Most fields should be self-explanatory with their labeling. Some more specific fields will be described below.

The feedwater minimum is the minimum supply of water this boiler needs to maintain the current temperature without runaway to keep up with the reactor. This likely will be higher than the water return rate during turbine ramp up, at which point you should have auxiliary coolant provide extra water.

_The simulation technical details pressures and flow rates are estimated values with a lot of assumptions mapping Mekanism to real-world reactors, purely there for some immersion._

<img width="900" alt="image" src="https://github.com/user-attachments/assets/915e4dc1-7022-45e8-9ac0-b01a0195091e" />

## Turbine Detail View

Most fields should be self-explanatory with their labeling. Some more specific fields will be described below.

The response tau values indicate the time delay of the turbine at its current (or max) flow rate to changes in the flow rate. Turbines with low response tau values respond faster to changes in flow rate, meaning that during ramp up they can supply water faster to the reactor or boiler. However, this requires high vent to volume ratios, which means less turbine rotor and less efficient energy generation.

The efficiency and energy multiplier indicate how much power you're getting out of your steam flow. Some versions of Mekanism will not meet 100% due to some rounding in the values returned to ComputerCraft. 99.99% and 9.9988 respectively should be considered the same as 100% and 10 in that case. For the most energy efficient setup, you'll need a 14 high rotor with 28 blades.

_The simulation technical details pressures and flow rates are estimated values with a lot of assumptions mapping Mekanism to real-world reactors, purely there for some immersion._

<img width="900" alt="image" src="https://github.com/user-attachments/assets/a7b1ec32-c8aa-411c-abf6-45938e895c19" />
