#### Comment on a full resource (no graph)

    curl -i -X POST http://localhost:8080/s/annotation \
        -H "Content-Type: application/json" \
        -d'{"apiKey":"testkey", "validate":"ON", "flavor":"OA", "item":{"@context":"https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json" ,"@id" : "urn:temp:001","@type" : "http://www.w3.org/ns/oa#Annotation","motivatedBy":"oa:commenting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-02-17T09:46:11EST","serializedBy":"urn:application:domeo","serializedAt":"2014-02-17T09:46:51EST", "hasBody" : {"@type" : ["cnt:ContentAsText", "dctypes:Text"],"cnt:chars": "This is Paolo Ciccarese''s CV","dc:format": "text/plain"},"hasTarget" : "http://www.example.org/target3"}}'
    
#### Comment on a text fragment (no graph)

#### Highlight on a text fragment (no graph)

#### Comment on a full resource (graph)

    curl -i -X POST http://localhost:8080/s/annotation \
        -H "Content-Type: application/json" \
        -d'{"apiKey":"testkey", "validate":"ON", "flavor":"OA", "item":{"@context":"https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json" ,"@graph" : [ {"@id" : "urn:temp:001","@type" : "http://www.w3.org/ns/oa#Annotation","motivatedBy":"oa:commenting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-02-17T09:46:11EST","hasBody" : {"@type" : ["cnt:ContentAsText", "dctypes:Text"],"cnt:chars": "This is Paolo Ciccarese''s CV","dc:format": "text/plain"},"hasTarget" : "http://www.example.org/target3"} ],"@id" : "urn:temp:002"}}'

#### Comment on a text fragment (graph)

    


#### Highlight on a text fragment (graph)

    curl -i -X POST http://localhost:8080/s/annotation \
        -H "Content-Type: application/json" \
        -d '{"apiKey":"testkey", "item":{"@context": "https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@graph": [{"@id": "urn:temp:6","@type": "rdf:Graph","@graph": {"@id": "urn:temp:7","@type": "oa:Annotation","motivatedBy":"oa:highlighting","hasTarget": {"@id": "urn:temp:8","@type": "oa:SpecificResource","hasSelector": {"@type": "oa:TextQuoteSelector","exact":"senior scientist and software engineer","prefix":"I am a","suffix":", working in the bio-medical informatics field since the year 2000"},"hasSource": {"@id": "http://paolociccarese.info","@type": "dctypes:Text"}}}}]}}'

Result (Sucess)<br/>
Note that the following URNs have been swapped with URIs

    urn:temp:7    --> http://localhost:8080/s/annotation/C63A00EF-60AD-487B-84A7-1E5620F11CEA
    urn:temp:8    --> http://localhost:8080/s/resource/90F17B3B-5E91-4E9A-9EDA-50EBF0A69CF9
    default graph --> http://localhost:8080/s/graph/F908671D-EC2F-43F6-A82E-125B7F118519

Here is the full result: 

    {
    "status": "saved",
    "result": {
        "duration": "133ms",
        "item": [
            {
                "@graph": [
                    {
                        "@id": "_:b0",
                        "@type": "http://www.w3.org/ns/oa#TextQuoteSelector",
                        "http://www.w3.org/ns/oa#exact": "senior scientist and software engineer",
                        "http://www.w3.org/ns/oa#prefix": "I am a",
                        "http://www.w3.org/ns/oa#suffix": ", working in the bio-medical informatics field since the year 2000"
                    },
                    {
                        "@id": "http://paolociccarese.info",
                        "@type": "http://purl.org/dc/dcmitype/Text"
                    },
                    {
                        "@id": "http://localhost:8080/s/annotation/C63A00EF-60AD-487B-84A7-1E5620F11CEA",
                        "@type": "http://www.w3.org/ns/oa#Annotation",
                        "http://purl.org/pav/createdAt": "2014-02-17T10:32:09EST",
                        "http://purl.org/pav/lastUpdatedOn": "2014-02-17T10:32:09EST",
                        "http://www.w3.org/ns/oa#hasBody": {
                            "@id": "urn:temp:5"
                        },
                        "http://www.w3.org/ns/oa#hasTarget": {
                            "@id": "http://localhost:8080/s/resource/90F17B3B-5E91-4E9A-9EDA-50EBF0A69CF9"
                        },
                        "http://www.w3.org/ns/oa#motivatedBy": {
                            "@id": "http://www.w3.org/ns/oa#highlighting"
                        }
                    },
                    {
                        "@id": "http://localhost:8080/s/resource/90F17B3B-5E91-4E9A-9EDA-50EBF0A69CF9",
                        "@type": "http://www.w3.org/ns/oa#SpecificResource",
                        "http://www.w3.org/ns/oa#hasSelector": {
                            "@id": "_:b0"
                        },
                        "http://www.w3.org/ns/oa#hasSource": {
                            "@id": "http://paolociccarese.info"
                        }
                    }
                ],
                "@id": "http://localhost:8080/s/graph/F908671D-EC2F-43F6-A82E-125B7F118519",
                "@type": "http://www.w3.org/1999/02/22-rdf-syntax-ns#Graph"
            }
        ]
    }}

