The appsettings.json file is the second file of PTF configuration. It contains all your important tuning values that you wish to act it upon. Be sure to set this all right to your likings.

### Section: General

The General section of this file sets some basic values that partly get overridden and or mofidied in market or coin related sections later in the file.

#### BaseCurrency

    "BaseCurrency": "BTC"

The Currency/Market your Bot is trading on. Should match the MARKET = BTC value in your PAIRS.properties file for ProfitTrailer

#### Cost

    "Cost": "0.003"

The Base value for cost per trade. It will be modified later by market conditions but this is the Base value for these modifications.