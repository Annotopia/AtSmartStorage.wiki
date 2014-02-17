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
        -d '{"apiKey":"testkey", "item":{"@context": "https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@graph": [{"@id": "urn:temp:6","@type": "rdf:Graph","@graph": {"@id": "urn:temp:7","@type": "oa:Annotation","motivatedBy":"oa:highlighting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-02-17T09:46:11EST","serializedBy":"urn:application:domeo","serializedAt":"2014-02-17T09:46:51EST","hasTarget": {"@id": "urn:temp:8","@type": "oa:SpecificResource","hasSelector": {"@type": "oa:TextQuoteSelector","exact":"senior scientist and software engineer","prefix":"I am a","suffix":", working in the bio-medical informatics field since the year 2000"},"hasSource": {"@id": "http://paolociccarese.info","@type": "dctypes:Text"}}}}]}}'

Result (Sucess)<br/>

    {
    "status": "saved",
    "result": {
        "duration": "165ms",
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
                        "@id" : "http://orcid.org/0000-0002-5156-2703",
                        "@type" : "http://xmlns.com/foaf/0.1/Person",
                        "http://xmlns.com/foaf/0.1/name" : "Paolo Ciccarese"
                    },
                    {
                        "@id": "http://paolociccarese.info",
                        "@type": "http://purl.org/dc/dcmitype/Text"
                    },
                    {
                        "@id": "http://localhost:8080/s/annotation/457DB8F2-ECCF-46E8-9B57-60E161BCC04C",
                        "@type": "http://www.w3.org/ns/oa#Annotation",
                        "http://www.w3.org/ns/oa#annotatedAt" : "2014-02-17T09:46:11EST",
                        "http://www.w3.org/ns/oa#annotatedBy" : {
                             "@id" : "http://orcid.org/0000-0002-5156-2703"
                        },
                        "http://www.w3.org/ns/oa#serializedAt" : "2014-02-17T09:46:51EST",
                        "http://www.w3.org/ns/oa#serializedBy" : {
                             "@id" : "urn:application:domeo"
                        }
                        "http://purl.org/pav/createdAt": "2014-02-17T10:37:51EST",
                        "http://purl.org/pav/lastUpdatedOn": "2014-02-17T10:37:51EST",
                        "http://www.w3.org/ns/oa#hasTarget": {
                            "@id": "http://localhost:8080/s/resource/F4932778-ABDC-4B52-8EDE-E7556017CD9D"
                        },
                        "http://www.w3.org/ns/oa#motivatedBy": {
                            "@id": "http://www.w3.org/ns/oa#highlighting"
                        }
                    },
                    {
                        "@id": "http://localhost:8080/s/resource/F4932778-ABDC-4B52-8EDE-E7556017CD9D",
                        "@type": "http://www.w3.org/ns/oa#SpecificResource",
                        "http://www.w3.org/ns/oa#hasSelector": {
                            "@id": "_:b0"
                        },
                        "http://www.w3.org/ns/oa#hasSource": {
                            "@id": "http://paolociccarese.info"
                        }
                    }
                ],
                "@id": "http://localhost:8080/s/graph/5631B34D-9AB1-4D92-B1BB-CAA79299E032",
                "@type": "http://www.w3.org/1999/02/22-rdf-syntax-ns#Graph"
            }
        ]
    }}


**Note that** 

1) The following URNs have been swapped with persistent URIs (where localhost would be your server name):

    urn:temp:7    --> http://localhost:8080/s/annotation/457DB8F2-ECCF-46E8-9B57-60E161BCC04C
    urn:temp:8    --> http://localhost:8080/s/resource/F4932778-ABDC-4B52-8EDE-E7556017CD9D
    default graph --> http://localhost:8080/s/graph/5631B34D-9AB1-4D92-B1BB-CAA79299E032

2) The provenance properties below have been injected by the server for the Annotation item:
 
    // Creation date on the server
    "http://purl.org/pav/createdAt": "2014-02-17T10:37:51EST"
    // Last update on the server (updated after edits)
    "http://purl.org/pav/lastUpdatedOn": "2014-02-17T10:37:51EST"

3) The motivation for the annotation is set to 'highlighting':

    "http://www.w3.org/ns/oa#motivatedBy": {
        "@id": "http://www.w3.org/ns/oa#highlighting"
    }