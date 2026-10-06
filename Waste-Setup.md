# Redstone Waste Routing Control

In order to produce plutonium, polonium, and antimatter pellets, 4 'valves' are required. The term 'valves' used in this project, excluding multiblock valves, refers to redstone sensitive pressurized tubes or mechanical pipes. Those can be made redstone sensitive by right-clicking them with a Mekanism Configurator.

The redstone outputs used for waste routing are as follows: `U_WASTE_PU` (waste plutonium pellets), `U_WASTE_PO` (waste polonium), `U_WASTE_AM` (waste anti-matter pellets), `U_WASTE_POPL` (waste polonium pellets).

If you are using Combined Facility Waste, these will instead be the outputs `F_WASTE_PU`, `F_WASTE_PU`, `F_WASTE_AM`, and `F_WASTE_POPL`.

> [!IMPORTANT]
> Using Combined Facility Waste reduces the functionality of this system as individual units can no longer be managed based on their waste production and processing states, and it also prevents you from being able to set multiple waste products manually for parallel production. Generally you should be using unit waste unless you already are using **multiple** units in a single waste processing system and do not want to change your in-world setup (single unit facilities should not be configured for combined waste).

## Setup and Operation

### Valve Requirements

- If you have plutonium pellet production, you always need a `WASTE_PU` valve
- Additionally, if you have polonium pellet production and...
   - ...don't have antimatter production, you need `WASTE_PO`
   - ...do have antimatter production, you need `WASTE_PO`, `WASTE_POPL`, and `WASTE_AM`

### Valve Setup

The valve positions are shown below. Redstone valve outputs are active low, meaning that they apply a redstone signal when the valve is supposed to be closed. Redstone sensitive Mekanism pipes allow flow when no redstone signal is applied, so this "active low" state means it allows flow when the RTU outputs no redstone signal. Position the redstone outputs in the locations of the diagonal labelled lines shown below in order to correctly route waste. For setups missing certain parts of the production, certain valves can be omitted as described in the previous section.

> [!TIP]
> If you have a non-standard redstone setup, you can manually invert redstone outputs to change these to active high in the RTU Gateway Configurator.

<img width="710" alt="image" src="https://user-images.githubusercontent.com/2926271/221696823-0cc913b9-584a-4151-85bb-77150eeb4827.png">

Below is an example with bundled control using the Immersive Engineering mod. Red controls `WASTE_PU`, orange controls `WASTE_PO`, yellow controls `WASTE_POPL`, and lime controls `WASTE_AM`. This setup in the screenshot is currently commanding anti-matter production.

<img width="710" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/9a6e9600-2be4-45df-a2c2-c8796c2ff84b">

It is important with Immersive Engineering to place a Redstone **Interface** Connector on the computer and Redstone Connectors on the pipes. 

> [!WARNING]
> Normal Redstone Connectors on a computer will not be able to transmit bundled signals.

Pipes are right clicked with a Mekanism Configurator to set them to be redstone sensitive, then an Immersive Engineering screwdriver is used to configure the colors of the connectors and set them as outputs (they default to inputs).

<img width="600" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/e721b93c-ed75-4122-ad1c-45a1ec689ac8">
<img width="600" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/65af8341-bfb5-49ef-aa2a-0e95e3e486d4">
<img width="600" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/47d105b6-648a-4afe-8ba2-23824c4e1737">
<img width="600" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/1279102d-f041-4758-9ae0-4921849b399b">

### Valve Commands

These are the valve states set by the system per each waste product mode.

| Product | `WASTE_PU` | `WASTE_PO` | `WASTE_POPL` | `WASTE_AM` |
| --- | --- | --- | --- | --- |
| Plutonium | OPEN | CLOSED | CLOSED | CLOSED |
| Polonium | CLOSED | OPEN | OPEN | CLOSED |
| Anti-Matter | CLOSED | OPEN | CLOSED | OPEN |