[< Reference Model](Model-Reference)

Annotopia supports the [XML Schema 1.0 xsd:dateTime](http://www.schemacentral.com/sc/xsd/t-xsd_dateTime.html). 

> 2014-02-17T09:46:11 <br/>
> Means February 17th, 2014 at 9.46m.11s

It represents a specific date and time in the format CCYY-MM-DDThh:mm:ss, which is a concatenation of the date and time forms, separated by a literal letter "T". All of the same rules that apply to the [XML Schema 1.0 date](http://www.schemacentral.com/sc/xsd/t-xsd_date.html) and [XML Schema 1.0 time](http://www.schemacentral.com/sc/xsd/t-xsd_time.html) types are applicable to xsd:dateTime as well.

### Specifying a Time Zone

An optional time zone expression may be added at the end of the value. The letter Z is used to indicate Coordinated Universal Time (UTC). 

> 2014-02-17T09:46:11-5000 <br/>
> Means February 17th, 2014 at 9.46m.11s EST

All other time zones are represented by their difference from Coordinated Universal Time in the format +hhmm, or -hhmm. These values may range from -1400 to 1400. For example, US Eastern Standard Time, which is five hours behind UTC, is represented as -0500. If no time zone value is present, it is considered unknown; it is not assumed to be UTC.