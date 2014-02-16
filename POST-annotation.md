## POST /annotation/
Creates a new Annotation.

Parameter | Description | Default | Impl
----|------|----|----
**apiKey** | **The application assigned apikey. The API calls are available only for registered and authorized applications.** | **REQUIRED** | **YES**
**item** |  **The Annotation content**  | **REQUIRED** | **YES**
validate | If 'ON' the software will go through the appropriate validation algorithm before being stored | OFF | no
flavor | If specified, this will influence the validation process. | OA | no

Where OA is [Open Annotation Model](http://www.openannotation.org/spec/core/).

### Results format

#### Success (200)

Example

    curl -i -X POST http://localhost:8080/s/annotation --header "Content-Type: application/json" \
         --data '{"apiKey":"testkey", "item":{ \
              "@context": "https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json", \
              "@graph": [ \
                   {
                        "@id": "urn:temp:3", \
                        "@type": "rdf:Graph", \
                        "@graph": { \
                             "@id": "urn:temp:4", \
                             "@type": "oa:Annotation", \
                             "hasBody": "urn:temp:5", \
                             "hasTarget": "http://www.example.org/target1" \
                         }
                   }, \
                   {
                         "@id": "urn:temp:5", \
                         "@type": "rdf:Graph", \
                         "@graph": { \
                              "@id": "http://www.example.org/artifact1", \
                              "label": "yolo body" \
                         }
                   } \
              ] \
         }}'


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

No content

    {
        "status":"nocontent",
        "duration":"1ms",
        "message":"The request does not carry the payload or payload cannot be read"
    }