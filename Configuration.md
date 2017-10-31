# Documentation & Configuration
PT Feeder (PTF) works on its own but needs to feed a running PT Bot. It is able to feed one bot instance running on Bittrex and one running on Poloniex at the same time, though it's not needed to run it on both.

PTF doesn't need to run in any special directory or within the directory of PT. It just needs to know where the `trading` directory of PT is to copy over the generated configuration.

__When PTF generates config files for PT it completely overrides your existing configuration files in the `trading` folder. Be aware of that and create a backup copy before you start PTF.__

## Configuration files of PTF
All configuration files of PTF are located under the config folder. When updating PTF to a new version, be sure not to overwrite this folder. Depending on the changes from the last update, the configuration files may need to be altered. Please be sure to review the Changelog for notes on that.

---- 

## hostsettings.json
This is one of two basic configuration files for PTF. It contains some basic information:

`TrexPairsLocation`

The path to the location of your Bittrex `trading` folder. The folder where `pairs.properties` is located. (Optional, can be empty if you're not running a bot on Bittrex)

`PoloPairsLocation`

The same as TrexPairsLocation but for your Poloniex bots. (Optional, can be empty if you're not running a bot on Poloniex)

`TelegramBotId and TelegramChatId`

The BotId and ChatId of your Telegram Bot if you are going to use one. PTF will notify you of market changes via this bot.

`TwitterConsumerKey, ConsumerSecret, UserAccessToken and UserAccessSecret`

Your Twitter app data if you are using the Twitter sentiment feature.

`PythonCommand`

If you want to use the Google Trends feature you need to have Python installed on your OS. Additionally you will need to `pip install pytrends` which PTF will use to query Google for the trends.

`BoughtPriceOverrides`

In this section you can do some overrides for the BoughtPrice and Date. PTF will copy this to all your markets so you don't need to put it manually into all of your markets `pairs.properties`.

---- 
## appsettings.json
The appsettings.json file is the second file of PTF configuration. It contains all your important tuning values that you wish to act it upon. Be sure to set this all right to your likings.

The General section of this file sets some basic values that partly get overridden in the settings below.