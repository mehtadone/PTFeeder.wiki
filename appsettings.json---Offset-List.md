**THIS WIKI IS OBSOLETE AND ANYONE USING PT FEEDER 1.5 OR ABOVE, PLEASE SEE [THE NEW DOCS](https://wiki.ptfeeder.co/)**


Each of the following offsets are optional. They can be added to any grouping or market condition and are applied as per this page. For full details on what the Profit Trailer property does, [see here](https://wiki.profittrailer.io/doku.php/pairs.properties)

## Pair Specific Offsets. 

### BuyValueOffset

`"BuyValueOffset": "50"`

Offsets the default BuyValue and gets translated to XXX-XXX_buy_value

### BuyValueLimitOffset

`"BuyValueLimitOffset": "50"`

Offsets the default BuyValueLimit and gets translated to XXX-XXX_buy_value_limit. Only used for spread and cross strategies. 

### CostOffset

`"CostOffset": "4"`

Offsets the default Cost and gets translated to XXX-XXX_max_cost or XXX-XXX_max_cost_percentage depending on your UseMaxCostPercentage in hostsettings.json

### DcaEnabled

`"DcaEnabled": "-5" / "DcaEnabled": "false"` 

Offsets the default DcaEnabled if the value is a number or it can be true or false. This is why this one is NOT called offset, as it can be a simple replace or an offset depending if its a number or true/false. If it is true or false, and there is another offset which is also true or false, then false always takes precedence. It gets translated to XXX-XXX_DCA_enabled. 

### MaxBuySpreadOffset

`"MaxBuySpreadOffset": "50"`

Offsets the default MaxBuySpread and gets translated to XXX-XXX_max_buy_spread

### MaxPairsOffset

`"MaxPairsOffset": "50"`

Offsets the default NumberOfPairs and gets translated to XXX-XXX_max_trading_pairs

### MinBuyBalanceOffset

`"MinBuyBalanceOffset": "50"`

Offsets the default MinBuyBalance and gets translated to XXX-XXX_min_buy_balance if in your hostsettings.json you have it set to use absolute values, or XXX-XXX_min_buy_balance_percentage if you have it set to use percentages. 

### MinProfitOffset

`"MinProfitOffset": "50"`

Offsets the default MinProfit and gets translated to XXX-XXX_min_profit. Note that this is only used for the HIGHBB sell strategy. 

### SellOnlyMode

`"SellOnlyMode": "true"`

If this is set, then this property is set: XXX-XXX_sell_only_mode = true

### SellValueOffset

`"SellValueOffset": "50"`

Offsets the default SellValue and gets translated to XXX-XXX_sell_value.

### TrailingBuyOffset

`"TrailingBuyOffset": "50"`

Offsets the default MaxTrailingBuy and gets translated to XXX-XXX_trailing_buy.

### TrailingProfitOffset

`"TrailingProfitOffset": "50"`

Offsets the default MaxTrailingProfit and gets translated to XXX-XXX_trailing_profit.

### MinBuyVolumeOffset

`"MinBuyVolumeOffset": "50"`

Offsets the default MinBuyVolume and gets translated to XXX-XXX_min_buy_volume.

### BuyAvailableVolumeTriggerOffset (from v1.4.0)

`"BuyAvailableVolumeTriggerOffset": "50"`

Offsets the default BuyAvailableVolumeTrigger and gets translated to XXX-XXX_min_buy_price.

### RebuyTimeoutOffset (from v1.4.0)

`"RebuyTimeoutOffset": "50"`

Offsets the default RebuyTimeout and gets translated to XXX-XXX_buy_available_volume_trigger.

