[<< Back to Annotation](Annotation-API)

## GET /annotation/{id}
Returns the requested Annotation.

Parameter | Description | Default | Impl
----|------|----|----
**apiKey** | **The application assigned apikey. The API calls are available only for registered and authorized applications.** | **REQUIRED** | **YES**
outCmd | This determines the kind of JSON-LD post processing. Possible values are 'none', 'context', 'frame'. The framing algorithm is currently not supporting Named Graphs* and therefore 'frame' is currently incompatible with 'incGph' set to 'true' | none | yes
incGph | If true, this will include the metadata (provenance and more) of the graph that is wrapping the  Annotation | true | yes
flavor | If specified, this will influence the returned format. | OA | no

* JSON-LD Framing http://json-ld.org/spec/latest/json-ld-framing/#framing
Where OA is [Open Annotation Model](http://www.openannotation.org/spec/core/).

### Example of Usage

Example of request (see more examples [in the test section](TESTS-GET-annotation-id))

    curl -i -X GET http://localhost:8080/s/annotation/8620C5CB-D928-4649-AE1F-BD1B54BB71D9 \
        --header "Content-Type: application/json" \
        --data '{"apiKey":"testkey"}' \

#### Success (200)

Without context:

    {
        "@graph" : [ {
            "@id" : "http://localhost:8080/s/annotation/8620C5CB-D928-4649-AE1F-BD1B54BB71D9",
            "@type" : "http://www.w3.org/ns/oa#Annotation",
            "http://www.w3.org/ns/oa#hasBody" : {
                "@id" : "http://www.example.org/body1"
            },
            "http://www.w3.org/ns/oa#hasTarget" : {
                "@id" : "http://www.example.org/target1"
            }
        } ],
        "@id" : "http://annotopiaserver.org/annotationgraph/85"
    }

With context:

    curl -i -X GET http://localhost:8080/s/annotation/8620C5CB-D928-4649-AE1F-BD1B54BB71D9 \
    --header "Content-Type: application/json" \
    --data '{"apiKey":"testkey","incCtx":"true"}' \

Context is included and the properties are shaped accordingly:

    {
        "@graph" : [ {
            "@id" : "http://localhost:8080/s/annotation/8620C5CB-D928-4649-AE1F-BD1B54BB71D9",
            "@type" : "http://www.w3.org/ns/oa#Annotation",
            "hasBody" : "http://www.example.org/body1"
            "hasTarget" : "http://www.example.org/target1"
        } ],
        "@id" : "http://annotopiaserver.org/annotationgraph/85",
        "@context" : {
            "oa" : "http://www.w3.org/ns/oa#",
            ....
        }
    }

#### Not found (404)

    {
        "status":"notfound",
        "message":"The requested resource http://localhost:8080/storage/annotation/86 has not been found",
        "duration":"31ms"
    }
