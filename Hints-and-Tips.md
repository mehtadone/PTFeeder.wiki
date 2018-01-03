## What changes do I need to make?

If you've just purchased PT Feeder, and would like to know where to start, here are some hints and tips:

* Read the wikis. Both this wiki and the wiki for [Profit Trailer](https://wiki.profittrailer.io/doku.php) 
* Look at the generated .properties first to make sure PT Feeder is doing what you would like it to do. You can do this by copying your entire Profit Trailer directory to another one, and in hostsettings.json, point your PT Feeder to this duplicate directory. Now start up PT Feeder, let it do its things and after about 10 mins your should have your first set of files. Each pair will have comments above it to show what it has calculated. 
* The default settings are really conservative. This is to stop PT Feeder trading away and also, to show you everything that is possible with the tool. You do not need all the offset groupings. If you use them all, you will find you only have minimal trades per day. Remove the ones you don't agree with. The whole grouping section can be removed as long as the json is kept in tact. 
* You may find that after converting your Profit Trailer settings to PT Feeder appsettings and config, that you are having a much less trades or less profit per trade. This is PT Feeder doing its job. Its reduced the buy value, trailing buys, sell value and trailing profits. Look back at your appsettings.json and see where it has reduced or increased these values so you can make your adjustments. 

**If you've bought the tool thinking you can run it and it will make you more money than default Profit Trailer settings. Sorry. This will not be the case.**