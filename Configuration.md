PT Feeder (PTF) is a companion App to the Profit Trailer bot. It is able to feed one bot instance running on Bittrex and one running on Poloniex at the same time, though it's not needed to run it on both.

PTF doesn't need to run in any special directory or within the directory of PT. It just needs to know where the `trading` directory of PT is to copy over the generated configuration.

__When PTF generates config files for PT it completely overwrites your existing configuration files in the `trading` folder. Be aware of that and create a backup copy before you start PTF if you think it would be good to keep them.__

## Configuration files of PTF

All configuration files of PTF are located within the `config` sub folder. When updating PTF to a new version, be sure not to overwrite this folder. Depending on the changes from the last update, the configuration files may need to be altered. Please be sure to review the Changelog for notes on that and/or also review the config files included in the download package to make sure you have everything important in your config.

**Note**: Changes to configuration files are automatically recognized by PTF while it is running and will be used automatically after a few minutes. This feature is called Hotconfig reload and isn't perfected yet so you sometimes may have to manually reload PT Feeder.