> [!NOTE]
> This page is a work-in-progress.

When you are unable to have HTTP enabled on a multiplayer server, you will need to revert to other installation methods.

1. Having an admin/mod/someone with permissions load the files directly onto your computers in the server (and optionally redistribute with disks)
2. Drag-and-drop the folders/files onto the computers (and optionally redistribute with disks)

Installations can be copied from computer to computer via disks, though you will need to increase the size of the disks in the ComputerCraft configuration, as the default size as of writing this is far too small. This is intended for those who are unable to use the installer due to HTTP being disabled in servers where they cannot enable it or successfully request it to be enabled, but are able to get the disk size increased. Alternatively, folders can be drag-and-dropped into ComputerCraft (if your version of ComputerCraft supports that).

Currently, the following folders would need to be copied and transferred via disks:
- `scada-common`
- `graphics`
- `lockbox`
- the app directory (`reactor-plc`, `rtu`, `supervisor`, `coordinator` or `pocket`)

Then, the following files must be copied as well from the root directory:
- `startup.lua`
- `initenv.lua`
- `configure.lua`

If your disk is named 'disk', you can run the following command from a computer with an installed app. A `reactor-plc` app is used as an example, so you would replace that below with the app you are transferring. You could store all the apps on one disk if there is space, and only copy back the ones you need. The three common directories (`scada-common`, `graphics`, `lockbox`) are shared by each app so you would only need one copy of them.

For apps still using legacy config.lua files, it is suggested to make sure you aren't redistributing to others a non-default config.lua file, only a default one from a fresh, unconfigured install.

`cp scada-common graphics lockbox reactor-plc startup.lua initenv.lua configure.lua /disk/`