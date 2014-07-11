[<< Back to Annotation](Annotation-API)

## GET /annotation/

### Description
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
tgtIds | If specified, this will limit the results to the Annotations that are targeting content identified by known IDs. Multiple IDs can be specified as a map. | none | yes
flavor | If specified, this will influence the returned format. | OA | no

* JSON-LD Framing http://json-ld.org/spec/latest/json-ld-framing/#framing
Where OA is [Open Annotation Model](http://www.openannotation.org/spec/core/).

### Example of Usage
   
Example of request (see more examples [in the tests section](GET--annotation))

    curl -i -X GET http://localhost:8080/s/annotation/ \
         --header "Content-Type: application/json" \
         --data '{"apiKey":"testkey"}' \

#### Success (200)

With Results

    {
        "status": "results",
        "result": {
            "duration": "57ms",   // Total duration of the task
            "total": "0",         // Total items in the repository
            "offset": "0",        // Current result page
            "max": "10",          // Max results per page
            "items": [            // Items in JSON-LD format 
                {
                    "@graph" : [ {
                         "@id" : "http://localhost:8080/s/annotation/001",
                         "@type" : "http://www.w3.org/ns/oa#Annotation",
                         "http://www.w3.org/ns/oa#hasBody" : {
                             "@id" : "http://www.paolociccarese.info/"
                         },
                         "http://www.w3.org/ns/oa#hasTarget" : {
                             "@id" : "http://www.jbiomedsem.com/content/2/S2/S4"
                         }
                    }],
                    "@id" : "http://localhost:8080/s/annotationgraph/001"
                }
           ]
        }
    }

No Results

    {
         "status":"nocontent",
         "message":"No results with the chosen criteria" , 
         "result": {
              "total":"0", 
              "pages":"0", 
              "duration": "15ms", 
              "offset": "0", 
              "max": "1", 
              "items":[]
          } 
    }

#### Rejected (401)

##### Missing API key

Request

    curl -i -X GET http://localhost:8080/s/annotation

Response

    {
         "status":"rejected",
         "message":"Api Key missing or invalid"
    }

##### Wrong pagination

Response

    {
         "status":"rejected",
         "duration":"31ms",
         "message":"The requested page 2 does not exist, the page index limit is 1"
    }