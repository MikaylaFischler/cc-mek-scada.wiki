# cc-mek-scada
This project is a configurable ComputerCraft SCADA system for multi-reactor control of Mekanism fission reactors with a GUI, automatic safety features, waste processing control, and more! 

Welcome to the cc-mek-scada wiki!

> [!IMPORTANT]
> Most of the information on this wiki is still accurate, but as part of [#680](https://github.com/MikaylaFischler/cc-mek-scada/issues/680) it is being combed through and updated with new screenshots and new feature information. Pages with data pending updates are flagged with a warning at the top referencing that GitHub issue.

### Helpful Shortcuts

[`System Setup`](wiki/System-Setup) [`RTU Configuration`](wiki/RTU-Gateway-Configurator) [`FAQ/Common Problems`](FAQ-and-Common-Problems) [`Redstone`](wiki/RSIO) [`Annunciator Panels`](wiki/Annunciator-Panels) [`Alarms`](wiki/Alarms) [`View Screens`](wiki/System-Views)

> [!TIP]
> Setup guides for the devices can be found in this [YouTube playlist](https://www.youtube.com/playlist?list=PLPTRLQjcSlD1cbCCdECJIZGFbLwicCzFm).

### [Join](https://discord.gg/R9NSCkhcwt) the Discord!

![Discord](https://img.shields.io/discord/1129075839288496259)

<!--<img width="1274" alt="image" src="https://user-images.githubusercontent.com/2926271/221392236-611d0db6-0fb9-45bd-9cc4-721b7913a494.png">-->
<img width="1124" alt="image" src="https://github.com/MikaylaFischler/cc-mek-scada/assets/2926271/38b35099-cecc-4bff-98bc-96b0b3e74abd">

## Released Component Versions

![Installer](https://img.shields.io/endpoint?url=https%3A%2F%2Fmikaylafischler.github.io%2Fcc-mek-scada%2Finstaller.json)


![Bootloader](https://img.shields.io/endpoint?url=https%3A%2F%2Fmikaylafischler.github.io%2Fcc-mek-scada%2Fbootloader.json)
![Common](https://img.shields.io/endpoint?url=https%3A%2F%2Fmikaylafischler.github.io%2Fcc-mek-scada%2Fcommon.json)
![Comms](https://img.shields.io/endpoint?url=https%3A%2F%2Fmikaylafischler.github.io%2Fcc-mek-scada%2Fcomms.json)
![Graphics](https://img.shields.io/endpoint?url=https%3A%2F%2Fmikaylafischler.github.io%2Fcc-mek-scada%2Fgraphics.json)
![Lockbox](https://img.shields.io/endpoint?url=https%3A%2F%2Fmikaylafischler.github.io%2Fcc-mek-scada%2Flockbox.json)


![Reactor PLC](https://img.shields.io/endpoint?url=https%3A%2F%2Fmikaylafischler.github.io%2Fcc-mek-scada%2Freactor-plc.json)
![RTU](https://img.shields.io/endpoint?url=https%3A%2F%2Fmikaylafischler.github.io%2Fcc-mek-scada%2Frtu.json)
![Supervisor](https://img.shields.io/endpoint?url=https%3A%2F%2Fmikaylafischler.github.io%2Fcc-mek-scada%2Fsupervisor.json)
![Coordinator](https://img.shields.io/endpoint?url=https%3A%2F%2Fmikaylafischler.github.io%2Fcc-mek-scada%2Fcoordinator.json)
![Pocket](https://img.shields.io/endpoint?url=https%3A%2F%2Fmikaylafischler.github.io%2Fcc-mek-scada%2Fpocket.json)

## Requirements

Mod Requirements:
- CC: Tweaked
- Mekanism v10.1+

Mod Recommendations:
- Advanced Peripherals (adds the capability to detect environmental radiation levels)
- Immersive Engineering (provides bundled redstone, though any mod containing bundled redstone will do)
  - If you can't get Immersive Engineering, some users have turned to MoreRed for bundled redstone

v10.1+ is required due to the complete support of CC:Tweaked added in Mekanism v10.1