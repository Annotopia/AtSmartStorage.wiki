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

    curl -i http://localhost:8080/s/annotation 
        -X POST
        -H "Content-Type: application/json" 
        -d '{"apiKey":"testkey", "validate":"ON", "flavor":"OA", "item":{"@context":"https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json" ,"@graph" : [ {"@id" : "http://www.example.org/ann1","@type" : "http://www.w3.org/ns/oa#Annotation","http://www.w3.org/ns/oa#hasBody" : {"@type" : ["cnt:ContentAsText", "dctypes:Text"],"cnt:chars": "content","dc:format": "text/plain"},"http://www.w3.org/ns/oa#hasTarget" : "http://www.example.org/target3"} ],"@id" : "http://annotopiaserver.org/annotationset/92"}}'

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