Freegeoip has been [deprecated](https://github.com/apilayer/freegeoip/) and will be discontinued on July 1st, 2018.

Due to this discontinuation, the default ip lookup has been changed to `:ipinfo_io`.  If you are using the default configuration, no changes to your code are necessary.  It is advised that you read the requirements for `:ipinfo_io` found [here](https://github.com/alexreisner/geocoder#ipinfoio-ipinfo_io).  One notable difference is the commercial restrictions for IPInfo.io.

If you have specified `:freegeoip` in your configuration, you must switch to a different ip lookup.  Please review the options available [here](https://github.com/alexreisner/geocoder#ip-address-services).
