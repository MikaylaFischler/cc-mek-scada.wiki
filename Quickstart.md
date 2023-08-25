# Quick Setup Guide (Setup TL;DR)

Was the setup too long and you didn't want to read it?

1. The installer can be downloaded using `wget https://raw.githubusercontent.com/MikaylaFischler/cc-mek-scada/main/ccmsi.lua` from GitHub or download from pastebin with `pastebin get sqUN6VUb ccmsi.lua`. The installer help `ccmsi help` should give you the information you need to install the applications.

2. The config files are intended to be self-documenting, so you can likely figure them out. You still should probably check out the section on the [RTU config](https://github.com/MikaylaFischler/cc-mek-scada/wiki/System-Setup#rtu-configuration) though.

3. Once everything has been configured, the system can be started up and everything will connect if configured correctly.

Remember you can only have one coordinator and one supervisor in any given facility system, with a maximum of 4 reactor units (each with no more than 2 boilers and no more than 3 turbines).

I've made a basic setup/usage guide video for the beta software, which can be found linked below. Note, don't be dissuaded by the video length if you just want a quick setup, most of that is the usage part.

[![Beta Setup Guide](https://img.youtube.com/vi/TaxsKxPHBao/0.jpg)](https://www.youtube.com/watch?v=TaxsKxPHBao)

Most errors in configs and setup will be reported on their respective devices, but not all. If you're having issues, check out the full setup guide and jump to the areas you think might help, ask for help on the GitHub discussions, or ask on the Discord.

GLHF