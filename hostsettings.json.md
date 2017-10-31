# hostsettings.json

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

