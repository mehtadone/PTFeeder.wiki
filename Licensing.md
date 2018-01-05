Each PT Feeder license can be used with up to 4 Profit Trailer api keys. Each PT Feeder instance will generate config files for all 3 exchanges provided they are on the same market. (BTC, ETH, USDT for example)

Your reseller will have provided you with a PT Feeder license key. This needs to be added into [hostsettings.json](https://github.com/mehtadone/PTFeeder/wiki/hostsettings.json) in the license key section. It will look like this: 1234-1234-1234-1234-1234-1234-1234

Next you will need to associate your exchange api key with that PT Feeder license key. This is the **default_apiKey** in your Profit Trailer **application.properties** file and the same one your added to the Profit Trailer license bot. 

This can be done via the PT Feeder license bot [here](https://t.me/ptfeederlicensebot) and typing /manage.

Only then will PT Feeder start correctly. 