# Documentation & Configuration
PT Feeder (PTF) works on its own but but all it does is feeding an existing PT Bot. It is able to feed one bot instance running on Bittrex and one running on Poloniex at the same time, though it's not needed to run it on both.

PTF doesn't need to run in any special directory or within the directory of PT. It just needs to know where the `trading` directory of PT is to copy over the generated configuration.

__When PTF generates config files for PT it completely overrides your existing configuration files in the `trading` folder. Be aware of that and create a backup copy before you start PTF.__

## Configuration files of PTF

All configuration files of PTF are located under the config folder. When updating PTF to a new version, be sure not to overwrite this folder. Depending on the changes from the last update, the configuration files may need to be altered. Please be sure to review the Changelog for notes on that.

**Note**: some changes to configuration files are automatically recognized by PTF and will be used automatically when PTF queries the markets again.