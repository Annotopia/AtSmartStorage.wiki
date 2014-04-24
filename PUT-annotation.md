[<< Back to Annotation](Annotation-API)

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
