# Coolant and Waste Valve and Flow Screen

> [!TIP]
> The indicator lights in this project make extensive use of red vs yellow vs green. If you have a colorblindness, please set that when configuring your device. Details on this can be found [here](Color-Accessibility). Note that any green indicator light will be blue in any colorblind mode.

## Table of Contents

1. [Valve Brief](#valve-brief)
2. [Coolant System](#coolant-system)
   1. [Cooling Loop](#cooling-loop)
      1. [Water / Steam Loop](#water--steam-loop)
      1. [Sodium Cooling Loop](#sodium-cooling-loop)
   2. [Dynamic Tanks](#dynamic-tanks)
      1. [Dynamic Tank Status Tags](#dynamic-tank-status-tags)
   3. [Emergency Coolant Valves](#emergency-coolant-valves)
   4. [Auxiliary Coolant Valves](#auxiliary-coolant-valves)
3. [Waste Processing](#waste-processing)
   1. [Waste Routing Valves and Flow](#waste-routing-valves-and-flow)
   2. [Solar Neutron Activators](#solar-neutron-activators)
   3. [SPS](#supercritical-phase-shifter)
      1. [SPS Status Tags](#sps-status-tags)
   4. [Waste Processing Sums](#waste-processing-sums)
   5. [Combined Facility Waste](#combined-facility-waste)

## Examples

### 2 Water Cooled Units With Dynamic Tanks

<img width="800" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/3e982515-6162-492b-bcac-b6e6e23a6157">

### 2 Sodium Cooled Units With Dynamic Tanks & Auxiliary Coolant

<img width="800" alt="image" src="https://github.com/user-attachments/assets/2174013f-3983-4e2e-b3c9-229227140b8f" />

### 4 Sodium Cooled Units Without Dynamic Tanks

<img width="800" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/1a97ad9a-a010-45d5-a9c1-966c8d1e7da8">

### 4 Sodium Cooled Units Without Dynamic Tanks and With Combined Facility Waste

<img width="800" alt="image" src="https://github.com/user-attachments/assets/4a0e405c-f17c-407a-bbf0-942f8c2af5e8" />

## Valve Brief

<img width="139" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/77d2f669-0610-4104-8eef-2fc8033367c9">

Valves on this display are shown with a `><` icon. This is meant to match the standard symbols used on P&ID's (process/piping & instrumentation diagram). All valves except the turbine relief valves have the valve name/identifier next to a green light to indicate the connection, then a white on/off light to indicate the OPEN state of the valve (white/on = open).

<img width="162" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/9a8e9bed-42d8-4426-97bf-c23d0b7bd953">

For each configured turbine, there will be a `PRVXX` entry. PRV stands for pressure relief valve, which in this case is used to indicate the steam dumping mode of the turbine, as that in a sense is for steam pressure relief. The steam relief valves that the turbines have get hashed icons to the right of the valve, as I could not with much accuracy re-create actual pressure relief valve symbols used in real-world diagrams with the limited character set used in ComputerCraft. These do not have a connection light due to space constraints to fit up to three of them, but the connection is implied by the turbine being connected. These lights are tri-state, and match the turbine's [`Steam Relief Valve Open` annunciator indicator](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Annunciator-Panels#rcs-panel).

## Coolant System

### Cooling Loop

<img width="977" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/eca48831-2fc3-425f-965f-02356d6601ab">

<img width="977" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/fc59c5cf-eb30-427d-a5ad-a9812b07b0e0">

The cooling loop display is reminiscent of the main unit overview on the main view screen, as it shows the reactor, the boilers, and the turbines. Due to space constraints, 1 to 2 boilers are displayed as one block, and the 1 to 3 turbines are displayed as another single block. For all the pipes flow rates, when there is more than device involved, the sum of all of those values is indicated. For example, if there are three turbines, the flow rate of water return is the sum of the flow rates of all three turbines.

To assist in indicating the direction of flow, the blocks in the cooling loop contain arrow markings where pipes originate to indicate flow direction.

These blocks can be clicked on to open the [Flow Detail Views](Flow-Detail-Views) if enabled in the configurator.

#### Water / Steam Loop

<img width="779" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/bfdc91dd-4190-4997-87f6-fa200d949017">

For both water and sodium cooling, the water/steam loop is present and indicated by the pair of white + blue pipes connected to the turbine. The blue (top) pipe is for water, and is labeled with the turbine's flow rate. The white (bottom) pipe is for water, which when the reactor is water cooled is labeled with the reactor's heating rate, and when sodium cooled is labeled with the boiler's boil rate. Comparing these two numbers is what the software does when determining if there is a [`Steam Feed Mismatch` transient](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Annunciator-Panels#rcs-panel).

#### Sodium Cooling Loop

<img width="1203" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/65fdb127-7a87-44bd-8b11-17a573105613">

In the sodium cooling configuration, the light blue (top) pipe is for cooled coolant and labeled with the boiler's boil rate * 10 flowing back towards the reactor. Below that is the orange (bottom) pipe for heated coolant, which is labeled with the reactor's heating rate. Comparing these two numbers is what the software does when determining if there is a [`Boil Rate Mismatch` transient](https://github.com/MikaylaFischler/cc-mek-scada/wiki/Annunciator-Panels#rcs-panel).

### Dynamic Tanks

<img width="296" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/8395945b-b22e-4a5f-bd0f-c899a846ebfb">
<img width="291" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/95b9097d-f527-4ad8-b7ac-31e0762eded4">

Dynamic tanks are identified by either `F-#` or `U-#` where F is for facility, U is for unit, and # is the identifier. Facility tanks' identifiers will always count up from 1 starting from the top down to the bottom, whereas unit tanks will have an identifier matching the unit identifier. Unit tanks will always be drawn right next to the row for that particular unit, whereas facility tanks will be listed as early as they can be, based on the facility tank configuration. 

> [!IMPORTANT]
> These facility identifiers will match up to the RTU configuration's `index` field for those particular tanks, so be sure to match the config to where the screen shows the tank should be (e.g. index 1 = `F-1`). For unit tanks, the index will always be 1.

The dynamic tanks on the screen begin with a status tag, similar to other blocks on the main monitor, which are listed in the next section. Below the tag is fill information. This includes the fill percentage and the actual quantity in mB. Below that is the water level, which is a blue-on-gray horizontal bar. Next are two indicators (white is on, gray is off) that show if the tank is allowing itself being filled and/or itself being empty. These line up to the "Fill", "Empty", and "Both" container modes that the dynamic tank has. Both lights are on for both, then the respective lights are on for the other two modes.

> [!TIP]
> In most situations it is recommended to have the tanks set to "Empty" or "Both". If an event occurs where the supervisor determines it needs to dump in emergency coolant, it will change the tank mode to "Both" if the mode was previously "Fill" in order to get access to the stored water.

#### Dynamic Tank Status Tags

* OFF-LINE (yellow) → dynamic tank disconnected
* NOT FORMED (orange) → dynamic tank not formed
* RTU FAULT (orange) → PPM fault
* ONLINE (green) → connected, but not low fill or full (see below)
* LOW FILL (yellow) → fill percent < 20%
* FULL (green) → fill percent >= 99%

### Emergency Coolant Valves

<img width="236" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/dcd565db-3796-4842-8d70-861ed103ba5b">

Emergency coolant valves enable flow from dynamic tanks to the water supply in a reactor cooling loop. Flow should be entering at the point of water return from the turbine(s), which then routes back into either the reactor or the boiler, depending on cooling type. The valves identifiers are as follows: unit 1 = `PV05-EMC`, unit 2 = `PV10-EMC`, unit 3 = `PV15-EMC`, and unit 4 = `PV20-EMC`.

### Auxiliary Coolant Valves

<img width="301" alt="image" src="https://github.com/user-attachments/assets/1c414be4-7c0e-48f8-bf8c-32b866e29dc7" />

Due to the inertia of the turbines, when they spin up they don't immediately provide water back to the boiler(s)/reactor. To augment the return water feed, you can configure auxiliary coolant valve control that will open that valve when the boiler(s)/reactor water levels drop below 60% fill. This will be held open until the tanks fill to full again. You can provide auxiliary coolant via a pump, kitchen sink, or other supply of your choosing.

## Waste Processing

### Waste Routing Valves and Flow

<img width="163" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/0aba1415-f9a0-4c12-b85f-44611047e268">

The waste route begins at the reactor, where unprocessed waste is indicated with the brown pipe, labeled with the waste production rate (current actual reactor burn rate). This is followed by a split through two valves. The plutonium valve (unit 1: `PV01-PU`, unit 2: `PV06-PU`, unit 3: `PV11-PU`, unit 4: `PV16-PU`) controls routing waste through your centrifuge(s). The polonium valve (unit 1: `PV02-PO`, unit 2: `PV07-PO`, unit 3: `PV12-PO`, unit 4: `PV17-PO`) controls routing waste through your SNA(s).

<img width="327" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/e3d985fe-07b4-4a37-a884-fd163ab41a27">

The plutonium waste route then shows the unprocessed waste traveling through the centrifuge(s), at which point the pipe is then colored green, indicating plutonium. Then, it routes into the pressurized reaction chamber(s), and out as spent waste. The rate of plutonium flow used for pellet production is labeled below the green pipe near the PRC for plutonium.

<img width="728" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/d47d49f1-5818-4507-bba2-49f9e5b80637">

The polonium waste route shows the unprocessed waste traveling through the SNA(s), at which the pipe is then colored cyan, indicating polonium. The output from the SNA(s) has the flow rate of polonium right below the pipe to the right of the SNA(s). Then, it splits off using two other valves. The polonium pellets valve (unit 1: `PV03-PL`, unit 2: `PV08-PL`, unit 3: `PV13-PL`, unit 4: `PV18-PL`) controls routing waste through to polonium pellet production via the pressurized reaction chamber(s), and out as spent waste. The rate of that polonium flow used for pellet production is labeled below the cyan pipe right by the PRC block. The polonium to antimatter valve (unit 1: `PV04-AM`, unit 2: `PV09-AM`, unit 3: `PV14-AM`, unit 4: `PV19-AM`) controls routing waste through to the SPS for antimatter production. The flow rate of polonium to the SPS is labeled below the cyan pipe after that valve.

<img width="326" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/c844c541-2012-4cff-bb6a-c8a5d6f41976">

Spent waste flow is labeled by the black lines before the "SPENT WASTE" block shown below.

<img width="191" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/687bf8c7-1b4d-40eb-865a-68762f730d26">

### Solar Neutron Activators

<img width="169" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/cf4aea81-0fb8-48ae-aba3-509e7acf0a55">

An overview of all solar neutron activators (SNAs) assigned to a unit are displayed in a block for that unit's waste processing.

- `ACTIVE`: [green] on while the sum production rate of all SNAs for that unit is greater than 0
- `CNT`: indicates the total count of SNAs for that unit
- `PEAK`: peak sum production possible for the assigned SNAs in optimal conditions (daylight, clear weather). This is the output rate, the peak input rate is this number times 10
- `MAX`: current max sum production possible for the assigned SNAs. This is the output rate, the max input rate is this number times 10
- `IN`: current input rate from reactor waste output if input valve is open

### Supercritical Phase Shifter

<img width="307" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/570c0962-e069-4b6d-94ab-43097d1831df">

The SPS block is used to indicate the status of the supercritical phase shifter. This begins with a status tag, listed in the next section, then is followed by an input rate and production rate. The input rate is the polonium production rate of all units assigned to antimatter production, and the production rate is the process rate reported by the SPS. This is displayed in microbuckets and may or may not match the input rate. This is due to the SPS rate sometimes rapidly flipping ±1 microbuckets (you can see this by looking at the UI of your SPS), whereas the input in millibuckets is much larger proportionally, so it has more displayed precision. The SPS does not report fractional microbuckets of process rate.

#### SPS Status Tags

* OFF-LINE (yellow) → SPS disconnected
* NOT FORMED (orange) → SPS not formed
* RTU FAULT (orange) → PPM fault
* IDLE (green) → process rate is 0
* ACTIVE (green) → process rate is greater than 0

### Waste Processing Sums

<img width="257" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/497d2714-6ce0-4ebd-bf0b-638a614a7ced">

"Proc. Waste" displays the sum totals of all units waste production. Pu is the total plutonium, Po is the total polonium (including when routed to the SPS), and PoPl is the total polonium being routed to pellet production, NOT the SPS.

"Spent Waste" displays the sum total of spent waste produced by all units. Spent waste is generated when producing plutonium or polonium pellets.

### Combined Facility Waste

The standard mode of operation is waste controlled on a unit by unit basis, allowing you to set some units to produce different waste products than others. If you have multiple units combining their raw waste together, then processing that, that would qualify as combined waste processing. In this case, you would select that on the Supervisor and the Flow view would be updated to show the waste out from each unit, then a separate indication of your combined waste processing at the bottom of the display.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/20559625-77a6-4b70-a315-1dcaf89679b0" />

Each unit will show the raw waste produced on a brown pipe followed by a right arrow. Then an incoming right arrow into brown pipes of the waste processing diagram shows the sum of all of those other values.

<img width="331" alt="image" src="https://github.com/user-attachments/assets/b20544cb-8eb6-4b32-b2be-8567eabdb9d2" />
