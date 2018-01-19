### [If you're a Windows User find our new Windows specified Installation Page here](https://github.com/mehtadone/PTFeeder/wiki/Install-PT-Feeder-on-Windows)

PT Feeder runs on all major Operating Systems including but not only Windows, macOS and Linux. Follow these easy steps to get up and running PT Feeder. Be aware that you still need to configure it to your needs before you run it.

**NOTE THAT YOU NEED AT LEAST 2GB OF RAM TO RUN BOTH PT AND PTF ON THE SAME MACHINE**

It is highly reccommended that you run Profit Trailer and PT Feeder on a VPS. We personally are a fan of [Vultr](https://www.vultr.com/?ref=7310967) (this is a referral link)

For those of you who want to setup on your own, following are the steps.

- #### Install .Net for your Platform
    Install .Net SDK (2.0.3 or later) for your Operating System . **This is a mandatory pre-requisite**

* [Instructions for Installing dotNET SDK for Linux](https://www.microsoft.com/net/learn/get-started/linuxredhat)
* [Instructions for Installing dotNET SDK  Windows](https://www.microsoft.com/net/learn/get-started/windows)
* [Instructions for Installing dotNET SDK  MacOS](https://www.microsoft.com/net/learn/get-started/macos)


- #### 1. Install PT Feeder

     Download the latest version of the application from the [Releases](https://github.com/mehtadone/PTFeeder/releases) section of github. 

     Extract the zip file containing the PT Feeder package to a directory of your choice. 

     If you are on Linux, Make sure pt-feeder.dll is executable by setting the system rights accordingly (chmod on macOS/linux)

- #### 2. Configure PT Feeder to your needs

    __Important!__ Be sure to have your configuration set according to the documentation and your personal needs. 

    **This is your responsibility!** Read all the documentation on the wiki. If you have questions, ask your reseller. The included example configuration is **not meant to be running as is.** It is written to show all possibilities of the tool and running as is will result in minimal buys. 

- #### 3. Start PT Feeder

    The following pre-requisites are **mandatory for PT-Feeder to work correctly**

    ***

    1. You must configure the  [hostsettings.json](https://github.com/mehtadone/PTFeeder/wiki/hostsettings.json) file with the correct PT Trading folder path. 
    2. You must register your Exchange API with the PT Feeder Telegram Bot. [How to activate your license](https://github.com/mehtadone/PTFeeder/wiki/License-Registration-and-Activation)

    ***

    If you have done, the above 2 steps, you may start PT Feeder as follows. You can also use pm2, screen or tmux

    Start the program by executing `dotnet pt-feeder.dll` or use [pm2](http://pm2.keymetrics.io/) to manage the process easily. A .json file to easily integrate it into pm2 is included in the release zip file.

    #### For Windows Users

    Please make sure PTFeeder runs nicely without issues. You do that by opening a Command Prompt and navigate to the folder your PT Feeder is in. If you're not sure how to do this have a look at Google or this [this explanation](https://www.computerhope.com/issues/chusedos.htm).

    When you're in that folder simply start ptfeeder by running `dotnet pt-feeder.dll`

    Only if everything runs well you can create a Batch-File to have an easier option to start PTF in the future. Here's how you do that:

    1. Please open notepad and write `dotnet pt-feeder.dll`.
    2. Save this file as pt-feeder.bat
    3. Copy this file into the folder where you extracted the contents of the ptf release zip file. 
    4. Double click on the pt-feeder.bat file. You should see pt-feeder running

    #### For Linux Users (running as a System Service)

    1. vi /etc/systemd/system/ptf.service
    2. Hit i key to get into insert mode and then paste the following

         Description=PT-Feeder

         [Service]
         WorkingDirectory=/profitbot/pt-feeder
         ExecStart=/usr/bin/dotnet pt-feeder.dll
         Type=Simple
         User=profitbot
         SyslogIdentifier=pt-feeder
     
         [Install]
         WantedBy=multi-user.target

    3. Press the ESC key, and type `:wq!` to save and exit
   
    Please ensure that WorkingDirectory points to the folder you extracted ptf a
    Please change the User= line above to match the name of the system user you will be using to run ptf
  
    4. You can start and stop ptf now, using the following commands.
          sudo systemctl start ptf
          sudo systemctl stop ptf
    
 #### For OSX Users

   1. Download and install Node.js at from https://nodejs.org/en/

   2. Start your Teminal and install PM2 by typing: sudo npm install pm2@latest -g

   3. When it is installed, in Terminal, navigate to your PT-Feeder folder (where you put it on YOUR Mac) by typing: cd and the folder adress i.e.: (cd /Profittrailer/PT-Feeder) 

  4.Type pm2 start pm2-PT-Feeder.json and hit enter

Now it should be running and you can follow what happens in your log file in PT-Feeder/Logs

- #### 4. Monitor PT Feeder

    **You should be able to see the log file in logs folder**

    Now watch the log output, it will tell you a bit about what the program is doing. As soon as you hit Ctrl-C (PC) or CMD+C (macOS) the Program will stop. If you want to keep it running in the background, you can use [Screen](https://www.gnu.org/software/screen/manual/screen.html) or [tmux](https://github.com/tmux/tmux/wiki)

    If you're using pm2 just start `pm2 monit` to monitor all your processes started with pm2 and see their console outputs.

### Debian Users

[Segmentation fault](https://github.com/mehtadone/PTFeeder/issues/22#issuecomment-355781839)

For future reference, any debian users can use the following script to update their native .so files after building the natives as suggested in the dotnet issue:

`#!/bin/bash`
`IFS=$'\n'`
`bin_dir=~/src/corefx/bin/Linux.x64.Debug/native`

`#files=($(find $bin_dir -type f | sed -r 's/.*\/([^\/]+)/\1/g'))`
`files=('System.Security.Cryptography.Native.OpenSsl.so')`

`echo "[INFO ] Running updatedb"`
`sudo updatedb`

`for fn in ${files[@]}; do`
    `echo "[INFO ] Updating File: $fn"`
    `files=($(locate "$fn" | grep -E '^/usr'))`

    `if [[ ${#files[@]} -lt 1 ]]; then`
        `echo "[INFO ] No files found to replace."`
    `else`
        `for fn_target in ${files[@]}; do`
            `echo "[INFO ] Replacing $fn_target"`
            `sudo cp -fv "$bin_dir/$fn" "$fn_target"`
        `done`
    `fi`
`done`

### Testing

We encourage you test the output of the properties files before going live with PT Feeder. You can do this by creating a copy of your Profit Trailer installation and pointing PT Feeder to the trading directory within that copy. You do this by editing your hostsettings.json in PT Feeder. Then start PT Feeder and once its completes its first run, you can view the .properties files it has generated. 
