PT Feeder runs on all major Operating Systems including but not only Windows, macOS and Linux. Follow these easy steps to get up and running PT Feeder. Be aware that you still need to configure it to your needs before you run it.

- #### Install .Net for your Platform
    Install .Net core (2.0 or later) for your Operating System following the [official Instructions by Microsoft](https://www.microsoft.com/net/learn/get-started/linuxredhat), to up installing of the SDK. Version 2.0+ of the SDK is a prerequisite of PT Feeder. 

- #### Install PT Feeder

    Extract the zip file containing the PT Feeder package to a directory of your choice. 
    Make sure pt-feeder.dll is executable by setting the system rights accordingly (chmod on macOS/linux)

- #### Configure PT Feeder to your needs

    __Important!__ Be sure to have you configuration set according to the documentation and your personal needs. 
    **This is your responsibility!** The included example configuration is not meant to be running as is.

- #### Start PT Feeder

    Start the program by executing `dotnet pt-feeder.dll` or use [pm2](http://pm2.keymetrics.io/) to manage the process easily. A .json file to easily integrate it into pm2 is included in the release zip file.

- #### Monitor PT Feeder

    Now watch the log output, it will tell you a bit about what the program is doing. As soon as you hit Ctrl-C (PC) or CMD+C (macOS) the Program will stop. If you want to keep it running in the background, you can use [Screen](https://www.gnu.org/software/screen/manual/screen.html) or [tmux](https://github.com/tmux/tmux/wiki)

    If you're using pm2 just start `pm2 monit` to monitor all your processes started with pm2 and see their console outputs.
