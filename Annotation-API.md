Annotopia supports exchange of annotation in Open Annotation format [1]

## REST API v0.1

## GET /annotation/
Returns the list of available Annotation Sets.

Parameter | Description | Default
----|------|----
apikey | The application assigned apikey. The API calls are available only for registered and authorized applications. | **Required** 
max |  The number of records to display per page | 10
offset | The page to be returned | 0
tgtUrl | If specified, this will limit the results to the Annotation Set that are targeting the specified URL | none
tgtExt | If true the results will include annotations of the same content but different URLs (known IDs and other techniques will be used to determine if the content is the same)| false
tgtIds | If specified, this will limit the results to the Annotation Set that are targeting content identified by known IDs. Multiple IDs can be specified as a map. | none

### Examples
1) Returns 10 Annotations targeting the resource http://www.jbiomedsem.com/content/2/S2/S4

GET /annotationset/<br/>
{ "tgtUrl":"http://www.jbiomedsem.com/content/2/S2/S4" }

2) Returns 10 Annotations targeting the resource http://www.jbiomedsem.com/content/2/S2/S4 and the other known manifestations of the same content

GET /annotation/<br/>
{ "tgtUrl":"http://www.jbiomedsem.com/content/2/S2/S4" , "tgtExt":"true" }

3) Returns 10 Annotations targeting the resource identified by the PubMed Central Id 'PMC3102893' and the other manifestations of the same content

GET /annotation/<br/>
{ "tgtIds":[{"pmcid":"PMC3102893"}] , "tgtExt":"true" }

## POST /annotation/
Creates a new Annotation Set.

**References** <br/>
[1] Sanderson R, Ciccarese P, Van de Sompel H. [Open Annotation Data Model Community Draft, 08 February 2013](http://www.openannotation.org/spec/core/)