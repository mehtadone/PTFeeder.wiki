**THIS WIKI IS OBSOLETE AND ANYONE USING PT FEEDER 1.5 OR ABOVE, PLEASE SEE [THE NEW DOCS](https://wiki.ptfeeder.co/)**



In the config folder, there is a sub-folder for each market condition you have defined. This contains three files each, pairs.txt, dca.txt and indicator.txt. When the market condition changes, the content of this file is copied over to the corresponding .properties file in the Profit Trailer trading folder. 

Note that if you add something in here that PT Feeder also generates, then you will end up with the property in your PT properties file twice. 

### Common folder (From version 1.3.5)

A folder called "common" can be added in the config directory. This can contain pairs.txt, dca.txt and indicator.txt. Contents from these files will ALWAYS get copied to their corresponding PT properties files at the beginning, avoiding repeating in each of your market condition folders. 

### Footer folder (From version 1.4.0)

A folder called "footer" can be added in the config directory. This can contain pairs.txt, dca.txt and indicator.txt. Contents from these files will ALWAYS get copied to their corresponding PT properties files at the end, avoiding repeating in each of your market condition folders.

### Market condition named folders. 

#### pairs.txt

Things that can go in here are:

* SOM triggers
* Pending order properties
* Stop loss triggers

#### dca.txt

Things that should go in here are:

* Your DCA strategy. PT Feeder goes not generate any DCA strategy and buy triggers. 
* Pending order properties
* Stop loss properties

#### indicator.txt

PT Feeder does not generate any indicator properties. You will need add your indicators in here. Note that you can switch indicators per market condition