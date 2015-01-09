### Creation of a comment
```
curl -i -X POST http://localhost:8090/s/annotation \
  -H "Content-Type: application/json" -H 'Authorization: Bearer caeb2990-248f-11e4-8c21-0800200c9a66' \
  -d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame" ,"validate":"ON","flavor":"OA","item":{"@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"urn:temp:001","@type":"http://www.w3.org/ns/oa#Annotation","motivatedBy":"oa:commenting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-02-17T09:46:11EST","serializedBy":"urn:application:domeo","serializedAt":"2014-02-17T09:46:51EST","hasBody":{"@type":["cnt:ContentAsText","dctypes:Text"],"cnt:chars":"This is Paolo Ciccarese''s CV","dc:format":"text/plain"},"hasTarget":"http://paolociccarese.info","permissions":{"read":["user:http://orcid.org/0000-0002-5156-2703"],"admin":["user:http://orcid.org/0000-0002-5156-2703"],"update":["user:http://orcid.org/0000-0002-5156-2703"],"delete":["user:http://orcid.org/0000-0002-5156-2703"],"comment":["user:http://orcid.org/0000-0002-5156-2703"]}}}'
```
Which returns:
```
{
  ...
  "@graph" : [ {
    "@id" : "http://localhost:8090/s/annotation/34669D89-B612-4807-91B8-C97D5CB52B22",
    "@type" : "oa:Annotation",
    "permissions" : {
      "@id" : "_:b0",
      "admin" : "user:http://orcid.org/0000-0002-5156-2703",
      "comment" : "user:http://orcid.org/0000-0002-5156-2703",
      "delete" : "user:http://orcid.org/0000-0002-5156-2703",
      "read" : "user:http://orcid.org/0000-0002-5156-2703",
      "update" : "user:http://orcid.org/0000-0002-5156-2703"
    },
    "http://purl.org/pav/previousVersion" : "urn:temp:001",
    "annotatedAt" : "2014-02-17T09:46:11EST",
    "annotatedBy" : {
      "@id" : "http://orcid.org/0000-0002-5156-2703",
      "@type" : "foaf:Person",
      "name" : "Paolo Ciccarese"
    },
    "hasBody" : {
      "@id" : "http://localhost:8090/s/content/62580D14-FD8B-4432-B1F9-3DE6442EE47F",
      "@type" : [ "cnt:ContentAsText", "dctypes:Text" ],
      "format" : "text/plain",
      "http://purl.org/pav/previousVersion" : "blank",
      "chars" : "This is Paolo Ciccareses CV"
    },
    "hasTarget" : "http://paolociccarese.info",
    "motivatedBy" : "oa:commenting",
    "serializedAt" : "2014-02-17T09:46:51EST",
    "serializedBy" : "urn:application:domeo"
  } ]
}]}}
```

### Editing the comment
```
curl -i -X PUT http://localhost:8090/s/annotation \
  -H "Content-Type: application/json" -H 'Authorization: Bearer caeb2990-248f-11e4-8c21-0800200c9a66' \
  -d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame" ,"validate":"ON","flavor":"OA","item":{"@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"http://localhost:8090/s/annotation/34669D89-B612-4807-91B8-C97D5CB52B22","@type":"http://www.w3.org/ns/oa#Annotation","motivatedBy":"oa:commenting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-02-17T09:46:11EST","serializedBy":"urn:application:domeo","serializedAt":"2014-02-17T09:46:51EST","hasBody":{"@type":["cnt:ContentAsText","dctypes:Text"],"cnt:chars":"This is Paolo Ciccarese''s CV","dc:format":"text/plain"},"hasTarget":"http://paolociccarese.info","permissions":{"read":["user:http://orcid.org/0000-0002-5156-2703"],"admin":["user:http://orcid.org/0000-0002-5156-2703"],"update":["user:http://orcid.org/0000-0002-5156-2703"],"delete":["user:http://orcid.org/0000-0002-5156-2703"],"comment":["user:http://orcid.org/0000-0002-5156-2703"]}}}'
```
Which returns:
```
{
  ...
  "@graph" : [ {
    "@id" : "http://localhost:8090/s/annotation/34669D89-B612-4807-91B8-C97D5CB52B22",
    "@type" : "oa:Annotation",
    "permissions" : {
      "@id" : "_:b1",
      "admin" : "user:http://orcid.org/0000-0002-5156-2703",
      "comment" : "user:http://orcid.org/0000-0002-5156-2703",
      "delete" : "user:http://orcid.org/0000-0002-5156-2703",
      "read" : "user:http://orcid.org/0000-0002-5156-2703",
      "update" : "user:http://orcid.org/0000-0002-5156-2703"
    },
    "annotatedAt" : "2014-02-17T09:46:11EST",
    "annotatedBy" : {
      "@id" : "http://orcid.org/0000-0002-5156-2703",
      "@type" : "foaf:Person",
      "name" : "Paolo Ciccarese"
    },
    "hasBody" : {
      "@id" : "_:b0",
      "@type" : [ "dctypes:Text", "cnt:ContentAsText" ],
      "format" : "text/plain",
      "chars" : "This is Paolo Ciccareses Resume"
    },
    "hasTarget" : "http://paolociccarese.info",
    "motivatedBy" : "oa:commenting",
    "serializedAt" : "2014-02-17T09:46:51EST",
    "serializedBy" : "urn:application:domeo"
  } ]
}]}
```

###Deleting the comment

For deleting the comment it is necessary to call a DELETE passing the URI of the annotation do be deleted as an argument.
```
curl -i -X DELETE http://localhost:8090/s/annotation \
    -H "Content-Type: application/json" -H 'Authorization: Bearer caeb2990-248f-11e4-8c21-0800200c9a66' \
    -d'{"apiKey":"testkey","uri":"http://localhost:8090/s/annotation/34669D89-B612-4807-91B8-C97D5CB52B22"}'
```
