## Common errors

**1. Anything that says "Bad Json"**

Your hostsettings.json or appsettings.json has some incorrect syntax in it. Copy the contents of the file into a site like [this](jsonlint.com) and see where it notices any errors. 

**2. Api key errors.**

Check that the correct api key is registered with the PT Feeder api bot. It needs to be the default_apikey from your application.properties in your PT installation directory. The key in hostsettings.json of PT feeder is the one given to you by your reseller. 

**3. Sequence contains no element / Could not get BTC price change form all exchanges. returning a massive value so you end up in superbear error**

Check that the timezone and time on your machine/vps is correct. PT uses your computer time to get prices from the exchange. If this is wrong, then the wrong prices will be queried from the exchange. 

**4. PT Feeder is overriting my pairs.properites.**

THIS IS WHAT PT FEEDER DOES. Please read the wiki again and watch any youtube videos on what it does. 

**5. How do I set up hodl coins?**

Add your pair to ' "ExcludedPairs": "" in appsettings.json and restart PT Feeder. Wait for it create pairs.properties. No config will be generated for these pairs and default All_trading_enabled will be false so these coins will not be traded. 

**6. All my pairs are in watchmode**

Most likley, you have entered your PT folder location in the wrong exchange path in hostsettings.json. If you want binance, then your PT folder location needs to go into "BinancePairsLocation" not "TrexPairsLocation"

**7. Kestral Error

This means the port in "ServerUrls" in hostsettings.json is already in use. Please change to another one and restart PT Feeder