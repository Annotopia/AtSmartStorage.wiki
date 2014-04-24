Annotopia supports exchange of annotation in Open Annotation format [1]

## REST API v0.1

## GET /annotation/
Returns the list of available Annotations.

Parameter | Description | Default | Impl 
----|------|----|----
**apiKey** | **The application assigned apikey. The API calls are available only for registered and authorized applications.** | **REQUIRED** | **YES**
max |  The number of records to display per page  | 10 | yes
offset | The page to be returned  | 0 | yes
tgtUrl | If specified, this will limit the results to the Annotations that are targeting the specified URL | none | yes
tgtFgt | If true, this will include in the results the Annotations that are targeting a fragment of the specified URL | true | yes
outCmd | This determines the kind of JSON-LD post processing. Possible values are 'none', 'context', 'frame'. The framing algorithm is currently not supporting Named Graphs* and therefore 'frame' is currently incompatible with 'incGph' set to 'true' | none | yes
incGph | If true, this will include the metadata (provenance and more) of the graph that is wrapping the  Annotation | true | no
tgtExt | If true the results will include annotations of the same content but different URLs (known IDs and other techniques will be used to determine if the content is the same) | false | no
tgtIds | If specified, this will limit the results to the Annotations that are targeting content identified by known IDs. Multiple IDs can be specified as a map. | none | no
flavor | If specified, this will influence the returned format. | OA | no

* JSON-LD Framing http://json-ld.org/spec/latest/json-ld-framing/#framing

More: [GET /annotation/](GET--annotation)<br/>
Tests: [TESTS GET /annotation/](TESTS-GET-annotation)

## GET /annotation/{id}
Returns the requested Annotations.

Parameter | Description | Default | Impl
----|------|----|----
**apiKey** | **The application assigned apikey. The API calls are available only for registered and authorized applications.** | **REQUIRED** | **YES**
outCmd | This determines the kind of JSON-LD post processing. Possible values are 'none', 'context', 'frame'. The framing algorithm is currently not supporting Named Graphs* and therefore 'frame' is currently incompatible with 'incGph' set to 'true' | none | yes
incGph | If true, this will include the metadata (provenance and more) of the graph that is wrapping the  Annotation | true | no
flavor | If specified, this will influence the returned format. | OA | no

* JSON-LD Framing http://json-ld.org/spec/latest/json-ld-framing/#framing

More: [GET /annotation/{id}](GET--annotation-{id}) <br/>
Tests: [TESTS GET /annotation/{id}](TESTS-GET-annotation-id)

## POST /annotation/
Creates a new Annotation.

Parameter | Description | Default | Impl
----|------|----|----
**apiKey** | **The application assigned apikey. The API calls are available only for registered and authorized applications.** | **REQUIRED** | **YES**
**item** |  **The Annotation content**  | **REQUIRED** | **YES**
outCmd | It determines the kind of JSON-LD post processing. Possible values are 'none', 'context', 'frame'. In the case of the POST the framing is applied to the response which will send the updated annotation back to the client | none | yes
incGph | If true, this will include the metadata (provenance and more) of the graph that is wrapping the  Annotation | true | yes
validate | If 'ON' the software will go through the appropriate validation algorithm before being stored | OFF | no
flavor | If specified, this will influence the validation process. | OA | no

More: [POST /annotation/](POST-annotation) <br/>
Tests: [TESTS POST /annotation/](TESTS-POST-annotation)

## PUT /annotation/{id}
Updates an existing Annotations.

Parameter | Description | Default | Impl
----|------|----|----
**apiKey** | **The application assigned apikey. The API calls are available only for registered and authorized applications.** | **REQUIRED** | **YES**
**item** |  **The Annotation content**  | **REQUIRED** | **YES**
outCmd | It determines the kind of JSON-LD post processing. Possible values are 'none', 'context', 'frame'. In the case of the POST the framing is applied to the response which will send the updated annotation back to the client | none | yes
incGph | If true, this will include the metadata (provenance and more) of the graph that is wrapping the  Annotation | true | yes
validate | If 'ON' the software will go through the appropriate validation algorithm before being stored | OFF | no
flavor | If specified, this will influence the validation process. | OA | no

More: [PUT /annotation/](PUT-annotation) <br/>
Tests: [TESTS PUT /annotation/](TESTS-PUT-annotation)

**References** <br/>
[1] Sanderson R, Ciccarese P, Van de Sompel H. [Open Annotation Data Model Community Draft, 08 February 2013](http://www.openannotation.org/spec/core/)