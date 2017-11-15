This is one of two basic configuration files for PTF. It contains some basic information:


### Section: Host

The config file is split into sections All these sections are surrounded by curly brackets like this

    "Host": {
      "TrexPairsLocation": "...",
      "PoloPairsLocation": "...",
      "HostName": "BTC",
      ...
    },

The Host section is the first one containing these variables:

#### TrexPairsLocation

    "TrexPairsLocation": "/opt/bot/trex/trading"

The path to the location of your Bittrex `trading` folder. The folder where `pairs.properties` is located. (Optional, can be empty if you're not running a bot on Bittrex)

#### PoloPairsLocation

    "PoloPairsLocation": "/opt/bot/polo/trading"

The same as TrexPairsLocation but for your Poloniex bots. (Optional, can be empty if you're not running a bot on Poloniex)

#### HostName

    "HostName": "BTC"

The Name of your instance. When running multiple instances this helps to separate them in Telegram Messages.

#### ServerUrls

    "ServerUrls": "http://localhost:5010;http://123.456.78.9:5010",

This needs to contain IP addresses or localhosts in URL format including a port where PTF starts its Webserver. This is not used but will later be used for monitoring. Select a free port and add your localhost and/or external to start the Server for. Important: Domain names won't work here thought they will work to access the server. When running multiple instances change the ports for every instance.

#### CalculateTrailingValues

    "CalculateTrailingValues": "true"

PT Feeder by default calculates the optimal trailing buy and profit based on historic candles. Several settings use this calculation as a base for the configured offsets (see appsettings.json). 

If `CalculateTrailingValues` is set to `false`, the value set in `MaxTrailingBuy` (appsettings.json) is used as the base and the values from candles are not used. 

If set to `true` the candles are used and the `MaxTrailingBuy` value will define define the cap that this value can get to. The same is true for `MaxTrailingProfit`

#### TelegramBotId and TelegramChatId`

    "TelegramBotId": "4178xxx:AAxxxxxxxxxxxxxxTY",
    "TelegramChatId": "1xxxxx6",

The BotId and ChatId of your Telegram Bot if you are going to use one. PTF will notify you of market changes via this bot. Keep this secret.

#### TwitterConsumerKey, ConsumerSecret, UserAccessToken and UserAccessSecret`

    "TwitterConsumerKey": "",
    "TwitterConsumerSecret": "",
    "TwitterUserAccessToken": "",
    "TwitterUserAccessSecret": "",

Your Twitter app data if you are using the Twitter sentiment feature.

### Section: BoughtPriceOverrides

    "BoughtPriceOverrides": [
      {
        "Coin": "IOC",
        "BoughtPrice": "0.00005",
        "BoughtDate": "2017-01-01"
      },
    ],

In this section you can do some overrides for the BoughtPrice and Date. PTF will copy this to all your markets so you don't need to put it manually into all of your markets `pairs.properties`.

### Section: Serilog

    "Serilog": {
      "MinimumLevel": "Information"
    },

Defines the log level. When set to `Debug` more information is logged to the console. Might help tracking down problems but usually `Information` should be good.