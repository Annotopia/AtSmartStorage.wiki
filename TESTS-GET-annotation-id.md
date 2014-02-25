[<< Back to Annotation](Annotation-API)<br/>
[<< Back to GET /annotation/{id}](GET--annotation-{id})

Get the annotation identified by the given URI

    curl -i -X GET http://localhost:8080/s/annotation/880C576A-CC9F-45CF-AF32-24AB137A76DB \
        -H "Content-Type: application/json" \
        -d '{"apiKey":"testkey"}'


#### Success (200)
    
    {
        "@graph": [
        {
            "@id": "http://localhost:8080/s/annotation/880C576A-CC9F-45CF-AF32-24AB137A76DB",
            "@type": "http://www.w3.org/ns/oa#Annotation",
            "http://www.w3.org/ns/oa#hasBody": {
                "@id": "http://www.paolociccarese.info/"
            },
            "http://www.w3.org/ns/oa#hasTarget": {
                "@id": "http://www.jbiomedsem.com/content/2/S2/S4"
            }
        }
        ],
        "@id": "http://localhost:8080/s/annotationgraph/001"
    }

#### Not Found (404)

If an Annotation with the requested URI is not available:

    {
        "message": "Annotation http://localhost:8080/s/annotation/8620C5CB-D928-4649-AE1F-BD1B54BB79 has not been found",
        "duration": "36ms",
        "status": "notfound"
    }