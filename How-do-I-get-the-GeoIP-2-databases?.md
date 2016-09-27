The GeoIP databases are sold by [MaxMind](https://www.maxmind.com). MaxMind sells different databases, each with different amounts and types of information.

Currently country and city databases are supported by this plugin, and can be used to determine the location of an IP address with different amounts granularity:

The country database can only tell you the country of an IP address.
The city database can tell you the country, region, city, postal code, geographic coordinates (latitude/longitude) and area code of an IP address.

You can find more information on the commercial databases [here](https://www.maxmind.com/en/geoip2-databases).

MaxMind also provides two free databases that are less accurate than the commercial ones. One of the free databases can only be used to determine an IP address’ country. The other, called GeoLite City, can be used to determine the same information as the commercial city database.

Needless to say, we recommend using one of the city databases.

Keep in mind that geolocation data will eventually become out of date. It is recommended you update your databases at least once a month.* The free databases are updated once a month on the first Tuesday.

Once you get the database you want to use copy it to Piwik’s path/to/piwik/misc/ subdirectory. Make sure you rename it to correct name:
* GeoIP2-City.mmdb
* GeoLite2-City.mmdb
* GeoIP2-Country.mmdb
* GeoLite2-Country.mmdb

