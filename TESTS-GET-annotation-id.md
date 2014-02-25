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