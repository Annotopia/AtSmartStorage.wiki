[<< Back to Annotation](Annotation-API) <br/>
[<< Back to POST /annotation/](POST-annotation)

#### 1. Comment on a full resource (no graph)

    curl -i -X POST http://localhost:8080/s/annotation \
        -H "Content-Type: application/json" \
        -d'{"apiKey":"testkey", "validate":"ON", "flavor":"OA", "item":{"@context":"https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json" ,"@id" : "urn:temp:001","@type" : "http://www.w3.org/ns/oa#Annotation","motivatedBy":"oa:commenting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-02-17T09:46:11EST","serializedBy":"urn:application:domeo","serializedAt":"2014-02-17T09:46:51EST", "hasBody" : {"@type" : ["cnt:ContentAsText", "dctypes:Text"],"cnt:chars": "This is Paolo Ciccarese''s CV","dc:format": "text/plain"},"hasTarget" : "http://paolociccarese.info"}}'
    
Result (Success 200)

    {
    "status": "saved",
    "result": {
        "duration": "165ms",
        "item": [
            {
                "@context": "...",
                "@graph": [
                    {
                        "@id": "_:b0",
                        "@type": [
                            "http://www.w3.org/2011/content#ContentAsText",
                            "http://purl.org/dc/dcmitype/Text"
                        ],
                        "http://purl.org/dc/elements/1.1/format": "text/plain",
                        "http://www.w3.org/2011/content#chars": "This is Paolo Ciccareses CV"
                    },
                    {
                        "@id": "http://localhost:8080/s/annotation/1983F597-49F5-4E5C-A3F9-E76B569A32F9",
                        "@type": "http://www.w3.org/ns/oa#Annotation",
                        "http://purl.org/pav/createdAt": "2014-02-17T11:06:56EST",
                        "http://purl.org/pav/lastUpdatedOn": "2014-02-17T11:06:56EST",
                        "http://www.w3.org/ns/oa#annotatedAt": "2014-02-17T09:46:11EST",
                        "annotatedBy": "http://orcid.org/0000-0002-5156-2703",
                        "hasBody": "_:b0",
                        "hasTarget": "http://paolociccarese.info",
                        "motivatedBy": "http://www.w3.org/ns/oa#commenting",
                        "http://www.w3.org/ns/oa#serializedAt": "2014-02-17T09:46:51EST",
                        "serializedBy": "urn:application:domeo"
                    },
                    {
                        "@id": "http://orcid.org/0000-0002-5156-2703",
                        "@type": "http://xmlns.com/foaf/0.1/Person",
                        "http://xmlns.com/foaf/0.1/name": "Paolo Ciccarese"
                    }
                ],
                "@id" : "http://localhost:8080/s/graph/EF118768-9662-4001-BBF9-0757D0708545"
            }
        ]
    }}

**Note that** 

1) The following URNs have been swapped with persistent URIs (where localhost would be your server name):

    urn:temp:1    --> http://localhost:8080/s/annotation/1983F597-49F5-4E5C-A3F9-E76B569A32F9

2) The provenance properties below have been injected by the server for the Annotation item:
 
    // Creation date on the server
    "http://purl.org/pav/createdAt": "2014-02-17T11:06:56EST"                   
    // Last update on the server (updated after edits)
    "http://purl.org/pav/lastUpdatedOn": "2014-02-17T11:06:56EST"

3) The Annotation has been wrapped in a Named Graph 

    Graph URI      --> http://localhost:8080/s/graph/EF118768-9662-4001-BBF9-0757D0708545

#### 2. Comment on a text fragment (no graph)

    curl -i -X POST http://localhost:8080/s/annotation \
        -H "Content-Type: application/json" \
        -d '{"apiKey": "testkey","item": {"@context": "https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id": "urn:temp:7","@type": "oa:Annotation","motivatedBy": "oa:commenting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-02-17T09:46:11EST","serializedBy":"urn:application:domeo","serializedAt":"2014-02-17T09:46:51EST","hasBody" : {"@type" : ["cnt:ContentAsText", "dctypes:Text"],"cnt:chars": "This is Paolo Ciccarese''s CV","dc:format": "text/plain"},"hasTarget": {"@id": "urn:temp:8","@type": "oa:SpecificResource","hasSelector": {"@type": "oa:TextQuoteSelector","exact": "senior scientist and software engineer", "prefix": "I am a","suffix": ", working in the bio-medical informatics field since the year 2000"},"hasSource": {"@id": "http://paolociccarese.info","@type": "dctypes:Text"}}}}'

Result (success 200)

    {
    "status": "saved",
    "result": {
        "duration": "190ms",
        "item": [
            {
                "@graph": [
                    {
                        "@id": "_:b0",
                        "@type": [
                            "http://www.w3.org/2011/content#ContentAsText",
                            "http://purl.org/dc/dcmitype/Text"
                        ],
                        "http://purl.org/dc/elements/1.1/format": "text/plain",
                        "http://www.w3.org/2011/content#chars": "This is Paolo Ciccareses CV"
                    },
                    {
                        "@id": "_:b1",
                        "@type": "http://www.w3.org/ns/oa#TextQuoteSelector",
                        "http://www.w3.org/ns/oa#exact": "senior scientist and software engineer",
                        "http://www.w3.org/ns/oa#prefix": "I am a",
                        "http://www.w3.org/ns/oa#suffix": ", working in the bio-medical informatics field since the year 2000"
                    },
                    {
                        "@id": "http://localhost:8080/s/annotation/537E9993-3D85-488B-942B-62F0D70F164F",
                        "@type": "http://www.w3.org/ns/oa#Annotation",
                        "http://purl.org/pav/createdAt": "2014-02-17T12:44:51EST",
                        "http://purl.org/pav/lastUpdatedOn": "2014-02-17T12:44:51EST",
                        "http://www.w3.org/ns/oa#annotatedAt": "2014-02-17T09:46:11EST",
                        "http://www.w3.org/ns/oa#annotatedBy": {
                            "@id": "http://orcid.org/0000-0002-5156-2703"
                        },
                        "http://www.w3.org/ns/oa#hasBody": {
                            "@id": "_:b0"
                        },
                        "http://www.w3.org/ns/oa#hasTarget": {
                            "@id": "http://localhost:8080/s/resource/DB4EE16D-CF09-4EAF-8066-4D06559CD5A0"
                        },
                        "http://www.w3.org/ns/oa#motivatedBy": {
                            "@id": "http://www.w3.org/ns/oa#commenting"
                        },
                        "http://www.w3.org/ns/oa#serializedAt": "2014-02-17T09:46:51EST",
                        "http://www.w3.org/ns/oa#serializedBy": {
                            "@id": "urn:application:domeo"
                        }
                    },
                    {
                        "@id": "http://localhost:8080/s/resource/DB4EE16D-CF09-4EAF-8066-4D06559CD5A0",
                        "@type": "http://www.w3.org/ns/oa#SpecificResource",
                        "http://www.w3.org/ns/oa#hasSelector": {
                            "@id": "_:b1"
                        },
                        "http://www.w3.org/ns/oa#hasSource": {
                            "@id": "http://paolociccarese.info"
                        }
                    },
                    {
                        "@id": "http://orcid.org/0000-0002-5156-2703",
                        "@type": "http://xmlns.com/foaf/0.1/Person",
                        "http://xmlns.com/foaf/0.1/name": "Paolo Ciccarese"
                    },
                    {
                        "@id": "http://paolociccarese.info",
                        "@type": "http://purl.org/dc/dcmitype/Text"
                    }
                ],
                "@id": "http://localhost:8080/s/graph/B9678873-DC53-4D1E-B7C8-886694618ED0"
            }
        ]
    }}

**Note that** 

1) The following URNs have been swapped with persistent URIs (where localhost would be your server name):

    urn:temp:7    --> http://localhost:8080/s/annotation/F3112EF0-0BF2-4389-9565-3DE58235B87A
    urn:temp:8    --> http://localhost:8080/s/resource/DB4EE16D-CF09-4EAF-8066-4D06559CD5A0
    
2) The provenance properties below have been injected by the server for the Annotation item:
 
    // Creation date on the server
    "http://purl.org/pav/createdAt": "2014-02-17T12:44:51EST"               
    // Last update on the server (updated after edits)
    "http://purl.org/pav/lastUpdatedOn": "2014-02-17T12:44:51EST"

3) The Annotation has been wrapped in a Named Graph 

    Graph URI      --> http://localhost:8080/s/graph/B9678873-DC53-4D1E-B7C8-886694618ED0

#### 3. Highlight on a text fragment (no graph)

    curl -i -X POST http://localhost:8080/s/annotation \
    -H "Content-Type: application/json" \
    -d '{"apiKey": "testkey","item": {"@context": "https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id": "urn:temp:7","@type": "oa:Annotation","motivatedBy": "oa:highlighting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-02-17T09:46:11EST","serializedBy":"urn:application:domeo","serializedAt":"2014-02-17T09:46:51EST","hasTarget": {"@id": "urn:temp:8","@type": "oa:SpecificResource","hasSelector": {"@type": "oa:TextQuoteSelector","exact": "senior scientist and software engineer", "prefix": "I am a","suffix": ", working in the bio-medical informatics field since the year 2000"},"hasSource": {"@id": "http://paolociccarese.info","@type": "dctypes:Text"}}}}'

Result (success 200)

    {
    "status": "saved",
    "result": {
        "duration": "86ms",
        "item": [
            {
                "@context": {...},
                "@graph": [
                    {
                        "@id": "_:b0",
                        "@type": "http://www.w3.org/ns/oa#TextQuoteSelector",
                        "http://www.w3.org/ns/oa#exact": "senior scientist and software engineer",
                        "http://www.w3.org/ns/oa#prefix": "I am a",
                        "http://www.w3.org/ns/oa#suffix": ", working in the bio-medical informatics field since the year 2000"
                    },
                    {
                        "@id": "http://localhost:8080/s/annotation/8D99FE52-969A-458E-BDFA-4C50A5880C4F",
                        "@type": "http://www.w3.org/ns/oa#Annotation",
                        "http://purl.org/pav/createdAt": "2014-02-17T11:42:21EST",
                        "http://purl.org/pav/lastUpdatedOn": "2014-02-17T11:42:21EST",
                        "http://www.w3.org/ns/oa#annotatedAt": "2014-02-17T09:46:11EST",
                        "annotatedBy": "http://orcid.org/0000-0002-5156-2703",
                        "hasTarget": "http://localhost:8080/s/resource/6B08BF33-05B7-4B0E-A5CB-AE9890FE8335",
                        "motivatedBy": "http://www.w3.org/ns/oa#highlighting",
                        "http://www.w3.org/ns/oa#serializedAt": "2014-02-17T09:46:51EST",
                        "serializedBy": "urn:application:domeo"
                    },
                    {
                        "@id": "http://localhost:8080/s/resource/6B08BF33-05B7-4B0E-A5CB-AE9890FE8335",
                        "@type": "http://www.w3.org/ns/oa#SpecificResource",
                        "hasSelector": "_:b0",
                        "hasSource": "http://paolociccarese.info"
                    },
                    {
                        "@id": "http://orcid.org/0000-0002-5156-2703",
                        "@type": "http://xmlns.com/foaf/0.1/Person",
                        "http://xmlns.com/foaf/0.1/name": "Paolo Ciccarese"
                    },
                    {
                        "@id": "http://paolociccarese.info",
                        "@type": "http://purl.org/dc/dcmitype/Text"
                    }
                ],
                "@id" : "http://localhost:8080/s/graph/EF118768-9662-4001-BBF9-0757D0708555"
            }
        ]
    }}

**Note that** 

1) The following URNs have been swapped with persistent URIs (where localhost would be your server name):

    urn:temp:7    --> http://localhost:8080/s/annotation/8D99FE52-969A-458E-BDFA-4C50A5880C4F
    urn:temp:8    --> http://localhost:8080/s/resource/6B08BF33-05B7-4B0E-A5CB-AE9890FE8335

2) The provenance properties below have been injected by the server for the Annotation item:
 
    // Creation date on the server
    "http://purl.org/pav/createdAt" : "2014-02-17T11:42:21EST"                   
    // Last update on the server (updated after edits)
    "http://purl.org/pav/lastUpdatedOn" : "2014-02-17T11:42:21EST"

3) The Annotation has been wrapped in a Named Graph 

    Graph URI      --> http://localhost:8080/s/graph/EF118768-9662-4001-BBF9-0757D0708555

#### 4. Comment on a full resource (graph)

    curl -i -X POST http://localhost:8080/s/annotation \
        -H "Content-Type: application/json" \
        -d '{"apiKey":"testkey", "validate":"ON", "flavor":"OA", "item":{"@context":"https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json" , "@graph": [{"@id" : "urn:temp:001","@type" : "http://www.w3.org/ns/oa#Annotation","motivatedBy":"oa:commenting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-02-17T09:46:11EST","serializedBy":"urn:application:domeo","serializedAt":"2014-02-17T09:46:51EST", "hasBody" : {"@type" : ["cnt:ContentAsText", "dctypes:Text"],"cnt:chars": "This is Paolo Ciccarese''s CV","dc:format": "text/plain"},"hasTarget" : "http://paolociccarese.info"}],"@id" : "urn:temp:003"}}'

Result (success 200)
 
    {
    "status": "saved",
    "result": {
        "duration": "2603ms",
        "item": [
            {
                "@context": {
                    "previousVersion": {
                        "@id": "http://purl.org/pav/previousVersion",
                        "@type": "@id"
                    }
                },
                "@graph": [
                    {
                        "@id": "_:b0",
                        "@type": [
                            "http://www.w3.org/2011/content#ContentAsText",
                            "http://purl.org/dc/dcmitype/Text"
                        ],
                        "http://purl.org/dc/elements/1.1/format": "text/plain",
                        "http://www.w3.org/2011/content#chars": "This is Paolo Ciccareses CV"
                    },
                    {
                        "@id": "http://localhost:8080/s/annotation/FFA624E3-0D3E-4E83-8EDE-99CE094DD11E",
                        "@type": "http://www.w3.org/ns/oa#Annotation",
                        "http://purl.org/pav/createdAt": "2014-02-18T07:33:36EST",
                        "http://purl.org/pav/lastUpdatedOn": "2014-02-18T07:33:36EST",
                        "http://purl.org/pav/previousVersion": "urn:temp:001",
                        "http://www.w3.org/ns/oa#annotatedAt": "2014-02-17T09:46:11EST",
                        "http://www.w3.org/ns/oa#annotatedBy": {
                            "@id": "http://orcid.org/0000-0002-5156-2703"
                        },
                        "http://www.w3.org/ns/oa#hasBody": {
                            "@id": "_:b0"
                        },
                        "http://www.w3.org/ns/oa#hasTarget": {
                            "@id": "http://paolociccarese.info"
                        },
                        "http://www.w3.org/ns/oa#motivatedBy": {
                            "@id": "http://www.w3.org/ns/oa#commenting"
                        },
                        "http://www.w3.org/ns/oa#serializedAt": "2014-02-17T09:46:51EST",
                        "http://www.w3.org/ns/oa#serializedBy": {
                            "@id": "urn:application:domeo"
                        }
                    },
                    {
                        "@id": "http://orcid.org/0000-0002-5156-2703",
                        "@type": "http://xmlns.com/foaf/0.1/Person",
                        "http://xmlns.com/foaf/0.1/name": "Paolo Ciccarese"
                    }
                ],
                "@id": "http://localhost:8080/s/graph/168138B9-7C89-47CD-B112-D62D33B3F12A",
                "http://purl.org/pav/previousVersion": "urn:temp:003"
            }
        ]
    }}

#### 5. Highlight on a text fragment (graph)

    curl -i -X POST http://localhost:8080/s/annotation \
    -H "Content-Type: application/json" \
    -d '{"apiKey": "testkey","item": {"@context": "https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@graph": [{"@id": "urn:temp:7","@type": "oa:Annotation","motivatedBy": "oa:highlighting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-02-17T09:46:11EST","serializedBy":"urn:application:domeo","serializedAt":"2014-02-17T09:46:51EST","hasTarget": {"@id": "urn:temp:8","@type": "oa:SpecificResource","hasSelector": {"@type": "oa:TextQuoteSelector","exact": "senior scientist and software engineer", "prefix": "I am a","suffix": ", working in the bio-medical informatics field since the year 2000"},"hasSource": {"@id": "http://paolociccarese.info","@type": "dctypes:Text"}}}],"@id" : "urn:temp:003"}}'

#### 6. Annotation of full resource with two bodies expressed as graphs

    curl -i -X POST http://localhost:8080/s/annotation \
    -H "Content-Type: application/json" \
    -d '{"apiKey":"testkey", "item":{"@context": "https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@graph": [{"@id": "urn:temp:1","@type": "rdf:Graph","@graph": {"@id": "http://www.example.org/artifact1","label": "yolo body 1"}},{"@id": "urn:temp:2","@type": "rdf:Graph","@graph": {"@id": "http://www.example.org/artifact2","label": "yolo body 2"}},{"@id": "urn:temp:3","@type": "rdf:Graph","@graph": {"@id": "urn:temp:7","@type": "oa:Annotation","hasBody": ["urn:temp:1","urn:temp:2"],"hasTarget": "http://paolociccarese.info"}}]}}'

#### 7. Annotation of full resource with two embedded bodies (Context as Text)

    curl -i -X POST http://localhost:8080/s/annotation \
    -H "Content-Type: application/json" \
    -d '{"apiKey":"testkey", "validate":"ON", "flavor":"OA", "item":{"@context":"https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json" , "@graph": [{"@id" : "urn:temp:001","@type" : "http://www.w3.org/ns/oa#Annotation","motivatedBy":"oa:commenting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-02-17T09:46:11EST","serializedBy":"urn:application:domeo","serializedAt":"2014-02-17T09:46:51EST", "hasBody" : [{"@type" : ["cnt:ContentAsText", "dctypes:Text"],"cnt:chars": "This is Paolo Ciccarese''s CV","dc:format": "text/plain"},{"@type" : ["cnt:ContentAsText", "dctypes:Text"],"cnt:chars": "Paolo Ciccarese - Homepage","dc:format": "text/plain"}],"hasTarget" : "http://paolociccarese.info"}],"@id" : "urn:temp:003"}}'

#### 7b. Annotation of full resource with two embedded bodies (Context as Text) and two targets (Specific Resources)

    curl -i -X POST http://localhost:8090/s/annotation \
    -H "Content-Type: application/json" \
    -d '{"apiKey":"testkey", "validate":"ON", "flavor":"OA", "outCmd":"frame", "item":{"@context":"https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json" , "@graph": [{"@id" : "urn:temp:001","@type" : "http://www.w3.org/ns/oa#Annotation","motivatedBy":"oa:commenting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-02-17T09:46:11EST","serializedBy":"urn:application:domeo","serializedAt":"2014-02-17T09:46:51EST", "hasBody" : [{"@type" : ["cnt:ContentAsText", "dctypes:Text"],"cnt:chars": "This is Paolo Ciccarese''s CV","dc:format": "text/plain"},{"@type" : ["cnt:ContentAsText", "dctypes:Text"],"cnt:chars": "Paolo Ciccarese - Homepage","dc:format": "text/plain"}],"hasTarget" : [{"@id":"urn:temp:4","@type":"oa:SpecificResource","hasSelector":{"@type":"oa:TextQuoteSelector","exact":"senior scientist and software engineer","prefix":"I am a","suffix":", working in the bio-medical informatics field since the year 2000"},"hasSource":{"@id":"http://paolociccarese.info","@type":"dctypes:Text"}},{"@id":"urn:temp:10","@type":"oa:SpecificResource","hasSelector":{"@type":"oa:TextQuoteSelector","exact":"senior scientist and software engineer","prefix":"You are a","suffix":", working in the bio-medical informatics field since the year 2000"},"hasSource":{"@id":"http://paolociccarese.info","@type":"dctypes:Text"}}]}],"@id" : "urn:temp:003"}}'

#### 8. Annotation of full resource with two embedded bodies (Context as Text) (no graph)

    curl -i -X POST http://localhost:8080/s/annotation \
    -H "Content-Type: application/json" \
    -d '{"apiKey":"testkey", "validate":"ON", "flavor":"OA", "item":{"@context":"https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json" , "@id" : "urn:temp:001","@type" : "http://www.w3.org/ns/oa#Annotation","motivatedBy":"oa:commenting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-02-17T09:46:11EST","serializedBy":"urn:application:domeo","serializedAt":"2014-02-17T09:46:51EST", "hasBody" : [{"@type" : ["cnt:ContentAsText", "dctypes:Text"],"cnt:chars": "This is Paolo Ciccarese''s CV","dc:format": "text/plain"},{"@type" : ["cnt:ContentAsText", "dctypes:Text"],"cnt:chars": "Paolo Ciccarese - Homepage","dc:format": "text/plain"}],"hasTarget" : "http://paolociccarese.info"}}'

#### 9. Annotation of two full resources with an embedded body (Context as Text) (no graph)

    curl -i -X POST http://localhost:8080/s/annotation \
    -H "Content-Type: application/json" \
    -d'{"apiKey":"testkey", "validate":"ON", "flavor":"OA", "item":{"@context":"https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json" ,"@id" : "urn:temp:001","@type" : "http://www.w3.org/ns/oa#Annotation","motivatedBy":"oa:commenting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-02-17T09:46:11EST","serializedBy":"urn:application:domeo","serializedAt":"2014-02-17T09:46:51EST", "hasBody" : {"@type" : ["cnt:ContentAsText", "dctypes:Text"],"cnt:chars": "This is Paolo Ciccarese''s CV","dc:format": "text/plain"},"hasTarget" : ["http://paolociccarese.info","http://www.hcklab.org/paolo-ciccarese-cv.html"]}}'