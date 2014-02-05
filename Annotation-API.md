Annotopia supports exchange of annotation in Open Annotation format [1]

### REST API v0.1

**GET /annotation/**<br/>
Returns the list of available Annotation Sets.

Parameter | Description | Default
----|------|----
max |  The number of records to display per page | 10
offset | The page to be returned | 0
tgtUrl | If specified, this will limit the results to the Annotation Set that are targeting the specified URL | none
tgtExt | If true the results will include annotations of the same content but different URLs (known IDs and other techniques will be used to determine if the content is the same)| false
tgtIds | If specified, this will limit the results to the Annotation Set that are targeting content identified by known IDs. Multiple IDs can be specified as a map. | none



**POST /annotation/**<br/>
Creates a new Annotation Set.

**References** <br/>
[1] Sanderson R, Ciccarese P, Van de Sompel H. [Open Annotation Data Model Community Draft, 08 February 2013](http://www.openannotation.org/spec/core/)