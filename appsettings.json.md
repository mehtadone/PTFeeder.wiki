The appsettings.json file is the second file of PTF configuration. It contains all your important tuning values that you wish to act it upon. Be sure to set this all right to your likings.

### Important: Offset Calculation

From the documentation below you will find that the whole configuration is based on base values and calculated Offsets. Different values are modified that way depending on the situation of the market or single coins. To understand what values result from this, you need to understand the way they are calculated. 

##### Offset Calculation Formula:

`DefaultBuyValue + (DefaultBuyValue * (BuyValueOffset/100))`

Here are some examples:

    DefaultBuyValue: "-10"
    BuyValueOffset: "-10"
    Result: -9 (-10 -10% or -10 + (-10 * (-10/100))

another one

    DefaultBuyValue: "10"
    BuyValueOffset: "-10"
    Result: 9 (10 - 10% or -10 + (-10 * (-10/100))

and one more with a positive offset

    DefaultBuyValue: "40"
    BuyValueOffset: "10"
    Result: 44 (40 + 10% or 40 + (40 * (10/100))

So please be careful especially when using a negative DefaultBuyValue as your offset work the other way around in comparison to using a positive DefaulBuyValue.

### Section: General

The General section of this file sets some basic values that partly get overridden and or mofidied in market or coin related sections later in the file. It is worth noting that PT Feeder generates coin specific overrides which in turn makes majority of the ALL_ properties obsolete. Only the ALL properties that not been overriden will have an impact on PT and they can be added in pairs.txt. 

Before reading these, you should be familiar with the Profit Trailer properties that they get translated to. These can be found [here](https://wiki.profittrailer.io/doku.php)

#### BaseCurrency

    "BaseCurrency": "BTC"

The Currency/Market your Bot is trading on. Should match the MARKET = BTC value in your PAIRS.properties file for ProfitTrailer. It is translated to the MARKET property. 

#### Cost

    "Cost": "0.003"

The Base value for cost per trade. It will be modified later by market conditions but this is the Base value for these modifications. It is translated to the ALL_max_cost property in pairs.properties. If UseMaxCostPercentage in hostsettings.json is set to true, then this should be a a percentage value. 

#### BuyStrategy

    "BuyStrategy": "LOWBB"

This the strategy to use for buying and all values should be entered that relate to this strategy. e.g A DefaultBuyValue of 50 makes no sense for SMASPREAD. It is translated to the ALL_buy_strategy property. 

#### BuyValue

    "BuyValue": "30"

This is the default value to base the BuyValueOffset off and is used for the ALL_buy_value property.  

**WARNING!** If a negative value is used for DefaultBuyValue you will need to reverse all occurrences of BuyValueOffset in the config! Since the actual buy value is calculated as DefaultBuyValue + DefaultBuyValue * BuyValueOffset/100, when using negative DefaultBuyValue, it will make the calculated value higher when using a negative offset and vice versa. 

Example: 

DefaultBuyValue: "-10"

BuyValueOffset: "-10"

This will result in the calculated buy_value of -9 (because -10% of -10 is 1 and -10 plus 1 is -9) which is probably not what you want if you wanted to lower the value. Thus, for this to correctly work, you will have to swap the BuyValueOffset to +10 instead. 
**Don't forget to change it back once you change the DefaultBuyValue to positive again!**

#### SellValue

    "SellValue": "1"

This is the default value to base the SellValueOffset off and is used for the ALL_sell_value property. 
 
#### DcaEnabled

    "DcaEnabled": "false"

This is the default value for DCA enabled. False always takes precedence, so if any value is false, DCA Enabled will always be false. It is translated to the ALL_DCA_enabled property. This can also be a negative value to trigger DCA after a percentage drop of price. The corresponding offset is DcaEnabled. 

#### DcaEnabled

    "DcaEnabled": "false"

This is the default value for DCA enabled. False always takes precedence, so if any value is false, DCA Enabled will always be false. It is translated to the ALL_DCA_enabled property. This can also be a negative value to trigger DCA after a percentage drop of price. The corresponding offset is DcaEnabled. 

#### MinBuyBalance

    "MinBuyBalance": "0.02"

This is the property that gets translated to ALL_min_buy_balance. If UseMinBuyBalancePercentage is set to true, this should be a percentage value. 

#### MaxTrailingBuy

    "MaxTrailingBuy": "0.25"

This is the maximum value the trailing buy can be. All TrailingBuyOffset are based off this value. It is translated to the ALL_trailing_buy property. 

#### MaxTrailingProfit

    "MaxTrailingProfit": "0.25"

This is the maximum value the trailing profit can be. All TrailingProfitOffset are based off this value. It is translated to the ALL_trailing_profit property. 

#### MinTrailingBuy

    "MinTrailingBuy": "0.05"

This is the minimum value the trailing buy can be. 

#### MinTrailingProfit

    "MinTrailingProfit": "0.05"

This is the minimum value the trailing profit can be. 

#### DcaTrailingBuy

    "DcaTrailingBuy": "0.15"

This is the base value of the DCA trailing buy. All DcaTrailingBuyOffset will be applied to this value. It is translated to 

#### DcaTrailingProfit

    "DcaTrailingProfit": "0.15"

This is the base value of the DCA trailing profit. All DcaTrailingProfit will be applied to this value. 

#### MinBuyVolume

    "MinBuyVolume": "10"

This is minimum volume for pairs to be used in creating overrides. It is translated to the ALL_min_buy_volume property. 

#### MinPrecision

    "MinPrecision": "7"

This is the number of trailing zeros before the first number in a price. It is used to spot low satoshi coins. For example, a coin with a price of 0.000000001 will not be generated as its min precision is 8. It is translated to the  ALL_min_buy_price, and a value of 7 will set this to 0.00000001.

#### DefaultNumberOfPairs

    "DefaultNumberOfPairs": "60"

This is the default number of pairs to base MaxPairsOffset off. It is translated to ALL_max_trading_pairs property. 

#### TopCurrenciesToCheck

    "TopCurrenciesToCheck": "50"

When measuring top coins trend, this is how many top coins to check by volume. In this example, the top 50 coins will be checked and their price change over the MinutesToMeasureTrend property and the average change calculated. This average is used for the MaxTopCoinAverageChange property. 

#### MinutesToMeasureTrend

    "MinutesToMeasureTrend": "120"

This is how many minutes to measure the trend, up to a maximum of 1440. It is used to measure top coins trends, BTC trend and the trend of each individual coin. 