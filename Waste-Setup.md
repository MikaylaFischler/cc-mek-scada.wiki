# Redstone Waste Routing Control

In order to produce plutonium, polonium, and antimatter pellets, 4 valves are required. The redstone outputs are as follows: `WASTE_PU` (waste plutonium pellets), `WASTE_PO` (waste polonium), `WASTE_AM` (waste anti-matter pellets), `WASTE_POPL` (waste polonium pellets).

## Setup and Operation

The valve positions are shown below. Redstone valve outputs are active low, meaning that they apply a redstone signal when the valve is supposed to be closed. Redstone sensitive Mekanism pipes allow flow when no redstone signal is applied, so this "active low" state means it allows flow when the RTU outputs no redstone signal. Position the redstone outputs in the locations of the diagonal labelled lines shown below in order to correctly route waste. For setups missing certain parts of the production, valves can be omitted.

<img width="710" alt="image" src="https://user-images.githubusercontent.com/2926271/221696823-0cc913b9-584a-4151-85bb-77150eeb4827.png">

### Valve Commands

These are the actions performed by the system based on the intended waste routing mode.

* Plutonium: open `WASTE_PU`, close `WASTE_PO`, close `WASTE_POPL`, close `WASTE_AM`
* Polonium: close `WASTE_PU`, open `WASTE_PO`, open `WASTE_POPL`, close `WASTE_AM`
* Anti-Matter: close `WASTE_PU`, open `WASTE_PO`, close `WASTE_POPL`, open `WASTE_AM`
