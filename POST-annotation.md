[<< Back to Annotation](Annotation-API)

## POST /annotation/

### Description
Creates a new Annotation.

Parameter | Description | Default | Impl
----|------|----|----
**apiKey** | **The application assigned apikey. The API calls are available only for registered and authorized applications.** | **REQUIRED** | **YES**
**item** |  **The Annotation content**  | **REQUIRED** | **YES**
outCmd | It determines the kind of JSON-LD post processing. Possible values are 'none', 'context', 'frame'. In the case of the POST the framing is applied to the response which will send the updated annotation back to the client | none | yes
incGph | If true, this will include the metadata (provenance and more) of the graph that is wrapping the  Annotation | true | yes
validate | If 'ON' the software will go through the appropriate validation algorithm before being stored | OFF | no
flavor | If specified, this will influence the validation process. | OA | no

Where OA is [Open Annotation Model](http://www.openannotation.org/spec/core/).

### Example of Usage

Example of request (see more examples [in test section](TESTS-POST-annotation))

    curl -i http://localhost:8080/s/annotation \
        -X POST \
        -H "Content-Type: application/json" \
        -d '{"apiKey":"testkey", "validate":"ON", "flavor":"OA", "item":{"@context":"https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json" ,"@graph" : [ {"@id" : "http://www.example.org/ann1","@type" : "http://www.w3.org/ns/oa#Annotation","http://www.w3.org/ns/oa#hasBody" : {"@type" : ["cnt:ContentAsText", "dctypes:Text"],"cnt:chars": "content","dc:format": "text/plain"},"http://www.w3.org/ns/oa#hasTarget" : "http://www.example.org/target3"} ],"@id" : "http://annotopiaserver.org/annotationset/92"}}'

Where the data is, in this case, a simple example of annotation in Open Annotation format:

     {
        "@context": "https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json",
        "@graph": [
            {
                "@id": "urn:temp:001",
                "@type": "http://www.w3.org/ns/oa#Annotation",
                "http://www.w3.org/ns/oa#hasBody": {
                    "@type": [
                        "cnt:ContentAsText",
                        "dctypes:Text"
                    ],
                    "cnt:chars": "content",
                    "dc:format": "text/plain"
                },
                "http://www.w3.org/ns/oa#hasTarget": "http://www.example.org/target3"
            }
        ],
        "@id": "urn:temp:002"
    }

Note: the URNs or URIs of the Annotation and Annotation Graph are replaced with stable URis by the server.

#### Success (200)

Saved

    {
        "status": "success",
        "result": {
            "duration": "57ms",   // Total duration of the task
            "total": "0",         // Total saved items
            "item": [
                ... item ...     // Saved item with updated IDs
            ]
        }
    }

Where the item of the above example becomes:

    {
        "@context": "https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json",
        "@graph": [
        {
            "http://www.w3.org/ns/oa#hasBody": {
                "@type": [
                    "cnt:ContentAsText",
                    "dctypes:Text"
                ],
                "dc:format": "text/plain",
                "cnt:chars": "content"
            },
            "@type": "http://www.w3.org/ns/oa#Annotation",
            "@id": "http://localhost:8080/s/annotation/3460B378-8128-4185-9CED-08D874278149",
            "http://www.w3.org/ns/oa#hasTarget": "http://www.example.org/target3"
        }],
        "@id": "http://localhost:8080/s/graph/8059B1A1-690B-4003-B0F3-1C1260BE0A47"
    }

If data is not included or if the data don't contain any annotations:

    curl -i http://localhost:8080/s/annotation \
        -X POST \
        -H "Content-Type: application/json" \
        -d '{"apiKey":"testkey", "validate":"ON", "flavor":"OA", "item":{}}'

Returns: No content

    {
        "status":"nocontent",
        "duration":"1ms",
        "message":"The request does not carry the payload or payload cannot be read"
    }

