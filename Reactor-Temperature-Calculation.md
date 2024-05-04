> [!NOTE]
> Work in progress page

# Finding a Better Reactor Temperature High Threshold

Before [this](https://github.com/MikaylaFischler/cc-mek-scada/issues/455) was completed, the reactor temperature high threshold was always 1150K, which was not great for anyone running max size reactors at just under 1200K. In order to solve this, I utilized my [simulator tool](https://github.com/MikaylaFischler/Mekanism-Sim) and associated new Mekanism knowledge determined to find an equation to approximate the temperature that would accurately indicate that the reactor is hotter than it should be with the given coolant and maximum safe burn rate.

Here is the Excel spreadsheet used throughout this page: [burn temp by capacity.xlsx](https://github.com/MikaylaFischler/cc-mek-scada/files/15144388/burn.temp.by.capacity.xlsx)

<img width="800" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/c860f6de-2f6e-4928-a6a2-9a50127cf3e7">

<img width="800" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/8e1c2ebe-64a0-4d24-a41b-28cb0e36b286">

<img width="800" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/21b77127-2d73-4d21-bf15-feeae038f3cd">

After reviewing multiple reactors with my [simulator](https://github.com/MikaylaFischler/Mekanism-Sim), I concluded that:
- Environmental loss and ambient temperature have minimal effect (<0.1K) on temperatures
- The approximate conversion function from mB to temperature when water cooled is `burn_rate * 2 *  (1,000,000 * (heat_capacity ^ -1)) + 373.15` or without the `* 2` for sodium cooled

I am deducing the `1,000,000` is `energyPerFissionFuel` from the Mekanism config, and I know for sure that `373.15` is `HeatUtils.BASE_BOIL_TEMP` from Mekanism. The 2 vs 1 for sodium vs water is due to water having a thermal efficiency of 0.5 while sodium has an efficiency of 1.