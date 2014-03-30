Annotopia supports the [XML Schema 1.0 xsd:dateTime](http://www.schemacentral.com/sc/xsd/t-xsd_dateTime.html). 

> YYYY-MM-DDTHH:mm:ss

It represents a specific date and time in the format CCYY-MM-DDThh:mm:ss, which is a concatenation of the date and time forms, separated by a literal letter "T". All of the same rules that apply to the [XML Schema 1.0 date](http://www.schemacentral.com/sc/xsd/t-xsd_date.html) and [XML Schema 1.0 time](http://www.schemacentral.com/sc/xsd/t-xsd_time.html) types are applicable to xsd:dateTime as well.

### Specifying a Time Zone

An optional time zone expression may be added at the end of the value. The letter Z is used to indicate Coordinated Universal Time (UTC). All other time zones are represented by their difference from Coordinated Universal Time in the format +hhmm, or -hhmm. These values may range from -14:00 to 14:00. For example, US Eastern Standard Time, which is five hours behind UTC, is represented as -05:00. If no time zone value is present, it is considered unknown; it is not assumed to be UTC.