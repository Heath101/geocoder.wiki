# Freegeoip Discontinuation

Freegeoip has been deprecated in favor of Ipstack. ( see [Important Announcement](https://github.com/apilayer/freegeoip/)) ).

If you are using the default configuration, no changes should be necessary. If you have specified `:freegeoip` in your configuration as the `ip_lookup` you MUST update your configuration to use a different lookup, regardless of the version of geocoder you are using.

#  Upgrade Instructions

## Option 1: Use new Ipstack lookup

If you would like to continue with the least amount of changes to your code, switch to using the new `:ipstack` lookup, which has been implemented to use the new api.

**Update your `initializer.rb` file, or where your configuration is defined**
```ruby
# initializer.rb

Geocoder.configure(
  # ip_lookup: :ipstack,      # name of IP address geocoding service (symbol)
)
```

**Replace any instances of `:freegeoip` with `:ipstack`**

### Notes
For backwards compatibility the results returned by Ipstack look the same as those returned by Freegeoip, with one exception.  Ipstack does not provide a `metro_code` in its responses, so this will no longer work.

For the new api documentation, please visit [https://ipstack.com/](https://ipstack.com/)

## Option 2: Use a different lookup

Choose a different ip address lookup from the available options [here](https://github.com/alexreisner/geocoder/blob/master/README.md#ip-address-services)
