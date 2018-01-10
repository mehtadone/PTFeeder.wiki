PT Feeder is an add-on to Profit Trailer. It works by running along side Profit Trailer. You need both running. Think of it as IFTTT (an automator or helper) for Profit Trailer. 

PT Feeder automatically generates the following three files in your Profit Trailer installation.

* PAIRS.properties
* INDICATORS.properties
* DCA.properties

It does this by automatically generating some properties described on this wiki or by copy and pasting them from your config folder.  

It generates these every few mins, which is configurable. If you change these above files manually, **your changes will be lost**. 

PT Feeder decides what to put in these files from two places:

1. Automatically generated properties from appsettings.json
2. Copy and paste properties from config/bear , config/superbear etc folders in files called dca.txt, pairs.txt and indicators.txt. 

You can add anything to the txt files and they will be copied over when PT Feeder spots a market change. 

**Warning. If there are properties in these files that PT Feeder generates, then you will end up with these twice.  **