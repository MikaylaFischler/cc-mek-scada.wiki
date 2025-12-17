Was the setup too long and you didn't want to read it?

1. The installer can be downloaded using `wget https://raw.githubusercontent.com/MikaylaFischler/cc-mek-scada/main/ccmsi.lua` from GitHub or download from pastebin with `pastebin get sqUN6VUb ccmsi.lua`. The installer help `ccmsi help` should give you the information you need to install the applications.

2. All devices are configured by a toold that can be accessed by running `configure`, or just run `startup` and that will launch automatically.

3. Once everything has been set up, the system can be started and everything will connect if configured and connected correctly.

You can only have one Coordinator and one Supervisor in any one facility system with a maximum of 4 reactor units (each with no more than 2 boilers and no more than 3 turbines).

I've made a basic setup/usage guide video for the beta software, which can be found linked below. Don't be dissuaded by the video length if you just want a quick setup, most of that is the usage part and timestamp links are in the description.

> [!WARNING]
> This video is out-of-date, as configuration has migrated to graphical interfaces. See the YouTube channel for newer videos on those interfaces.

[![Beta Setup Guide](https://img.youtube.com/vi/TaxsKxPHBao/0.jpg)](https://www.youtube.com/watch?v=TaxsKxPHBao)

Most errors in configurations and setup will be automatically detected reported on their respective devices, but not all. If you're having issues, check out the full setup guide and jump to the areas you think might help, ask for help on the GitHub discussions, or ask on the Discord. You can also run the Self-Check in the Reactor PLC or RTU Gateway configurator to check configurations and connections of the respective devices.

GLHF