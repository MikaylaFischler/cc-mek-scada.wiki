# Quick Setup Guide (Setup TL;DR)

Was the setup too long and you didn't want to read it?

The installer can be downloaded using `wget https://raw.githubusercontent.com/MikaylaFischler/cc-mek-scada/main/ccmsi.lua` from GitHub and I will likely add a link for pastebin to the README or in the wiki. The installer help `ccmsi help` should give you the information you need to install the applications.

The config files are intended to be self-documenting, so you can probably figure them out. You still should probably check out the section on the [RTU config](https://github.com/MikaylaFischler/cc-mek-scada/wiki/System-Setup#rtu-configuration) though.

Remember you can only have one coordinator and one supervisor in any given facility system, with a maximum of 4 reactor units (each with no more than 2 boilers and no more than 3 turbines).

Most errors in configs and setup will be reported on their respective devices, but not all. If you're having issues, check out the full setup guide and jump to the areas you think might help.

GLHF