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
