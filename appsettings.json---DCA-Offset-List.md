**THIS WIKI IS OBSOLETE AND ANYONE USING PT FEEDER 1.5 OR ABOVE, PLEASE SEE [THE NEW DOCS](https://wiki.ptfeeder.co/)**


Each of the following offsets are optional. They can ONLY be applied to the market condition section as DCA is not pair specific. They are written to the DCA.properties files. 

**Note that if you have DCAEnabled as false anywhere in your appsettings.json, your DCAEnabled will be false.**

## DCA Specific Offsets. 

### DcaEnabled

`"DcaEnabled": "50"`

DCAEnabled can be an offset value, so something like 50 to increase the trigger by 50%. It can also be true or false. Note that if any of your DCAEnabled are set to false, then DCAEnabled will be false. 

### DcaMaxBuySpreadOffset

`"DcaMaxBuySpreadOffset": "50"`

Offsets the default DcaMaxBuySpread and gets translated to max_buy_spread

### DcaMaxBuyTimesOffset

`"DcaMaxBuyTimesOffset": "50"`

Offsets the default DcaMaxBuyTimes and gets translated to max_buy_times

### DcaMaxCostOffset

`"DcaMaxCostOffset": "50"`

Offsets the default DcaMaxCost and gets translated to max_cost

### DcaMinBuyBalanceOffset

`"DcaMinBuyBalanceOffset": "50"`

Offsets the default DcaMinBuyBalance and gets translated to min_buy_balance

### DcaSellValueOffset

`"DcaSellValueOffset": "50"`

Offsets the default DcaSellValue and gets translated to sell_value.

### DcaTrailingBuyOffset

`"DcaTrailingBuyOffset": "50"`

Offsets the default DcaTrailingBuy and gets translated to trailing_buy.

### DcaTrailingProfitOffset

`"DcaTrailingProfitOffset": "50"`

Offsets the default DcaTrailingProfit and gets translated to trailing_profit.

### DcaSellTriggerOffset

`"DcaSellTriggerOffset": "50"`

Offsets the default DcaSellTrigger and gets translated to sell_trigger. Only used for HIGHBB sell strategy.

### DcaRebuyTimeoutOffset (from v1.4)

`"DcaRebuyTimeoutOffset": "50"`

Offsets the default DcaRebuyTimeout and gets translated to rebuy_timeout.

### DcaBuyAvailableVolumeTriggerOffset (from v1.4)

`"DcaBuyAvailableVolumeTriggerOffset": "50"`

Offsets the default DcaBuyAvailableVolumeTrigger and gets translated to buy_available_volume_trigger.