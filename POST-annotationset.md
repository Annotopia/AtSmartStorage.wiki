## POST /annotationset/
Creates a new Annotation Set.

Parameter | Description | Default | Impl
----|------|----|----
**apiKey** | **The application assigned apikey. The API calls are available only for registered and authorized applications.** | **REQUIRED** | **YES**
**set** |  **The Annotation Set content**  | **REQUIRED** | **YES**
validate | If 'ON' the software will go through the appropriate validation algorithm before being stored | OFF | no
flavor | If specified, this will influence the validation process. | OA | no

Where OA is [Open Annotation Model](http://www.openannotation.org/spec/core/).

### Results format

#### Success (200)

Saved

    {
        "status": "success",
        "result": {
            "duration": "57ms",   // Total duration of the task
            "total": "0",         // Total saved items
            "items": [
                ... items ...     // Saved items with updated IDs
            ]
        }
    }

No content

    {
        "status":"nocontent",
        "duration":"1ms",
        "message":"The request does not carry the payload or payload cannot be read"
    }