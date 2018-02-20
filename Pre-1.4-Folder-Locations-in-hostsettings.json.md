#### Prior to version 1.4

##### TrexPairsLocation

    "TrexPairsLocation": "/opt/bot/trex/trading"

The path to the location of your Bittrex `trading` folder. The folder where `pairs.properties` is located. (Optional, should be empty if you're not running a bot on Bittrex). Note that windows path will need \\, for example `C:\\Users\\HeMan\\Desktop\\trex\\PT\\trading`

Optional: You can set the path to your application.properties file separately from the Pairs location. Just in case you need it. If you don't know if you need it then you most likely won't.

    "TrexApplicationPropertiesLocation": "/wherever/you/want/your/application.properties",

##### PoloPairsLocation

    "PoloPairsLocation": "/opt/bot/polo/trading",

The same as TrexPairsLocation but for your Poloniex bots. (Optional, should be empty if you're not running a bot on Poloniex). or example `C:\\Users\\HeMan\\Desktop\\polo\\PT\\trading`

Optional: You can set the path to your application.properties file separately from the Pairs location. Just in case you need it. If you don't know if you need it then you most likely won't.

    "PoloApplicationPropertiesLocation": "/wherever/you/want/your/application.properties",

##### BinancePairsLocation

    "BinancePairsLocation": "/opt/bot/binance/trading",

The same as PoloPairsLocation but for your Binance bots. (Optional, should be empty if you're not running a bot on Binance). or example `C:\\Users\\HeMan\\Desktop\\binance\\PT\\trading`

Optional: You can set the path to your application.properties file separately from the Pairs location. Just in case you need it. If you don't know if you need it then you most likely won't.

    "BinanceApplicationPropertiesLocation": "/wherever/you/want/your/application.properties",