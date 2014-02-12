Annotopia supports the notion of _Annotation Set_ as originally proposed in the Annotation Ontology model [1,2]. The actual annotation content is expressed in Open Annotation format [3] as the Annotation Ontology has been superseeded by Open Annotation.
 
> An _**Annotation Set**_  is a container of Annotation items. _Annotation Sets_ are used to organize collection of annotations and refer to them as a whole. Sets are particularly helpful when resources are heavily annotated as they allow to select which items to show/hide. Sets are also used to implement access control as they can be declared public, private or accessible to groups of individuals [1].

## REST API v0.1

## GET /annotationset/
Returns the list of available Annotation Sets.

Parameter | Description | Default | Impl 
----|------|----|----
**apiKey** | **The application assigned apikey. The API calls are available only for registered and authorized applications.** | **REQUIRED** | **YES**
max |  The number of records to display per page  | 10 | yes
offset | The page to be returned  | 0 | yes
tgtUrl | If specified, this will limit the results to the Annotation Set that are targeting the specified URL | none | yes
tgtFgt | If true, this will include in the results the Annotation Set that are targeting a fragment of the specified URL | true | yes
tgtExt | If true the results will include annotations of the same content but different URLs (known IDs and other techniques will be used to determine if the content is the same) | false | no
tgtIds | If specified, this will limit the results to the Annotation Set that are targeting content identified by known IDs. Multiple IDs can be specified as a map. | none | no
flavor | If specified, this will influence the returned format. | OA | no

Where OA is [Open Annotation Model](http://www.openannotation.org/spec/core/).

### Results format

#### Success (200)
   
With Results

    {
        "status": "results",
        "result": {
            "duration": "57ms",   // Total duration of the task
            "total": "0",         // Total items in the repository
            "offset": "0",        // Current result page
            "max": "10",          // Max results per page
            "items": [
                ... items ...     // Page items in JSON-LD format
            ]
        }
    }

No Results

    {
         "status":"nocontent",
         "message":"No results with the chosen criteria" , 
         "result": {
              "total":"0", 
              "pages":"0", 
              "duration": "15ms", 
              "offset": "0", 
              "max": "1", 
              "items":[]
          } 
    }

#### Rejected (401)

Missing API key

    {
         "status":"rejected",
         "message":"Api Key missing or invalid"
    }

Wrong pagination

    {
         "status":"rejected",
         "duration":"31ms",
         "message":"The requested page 2 does not exist, the page index limit is 1"
    }
    
### Examples

1) Returns 10 Annotation Sets targeting the resource http://www.jbiomedsem.com/content/2/S2/S4

GET /annotationset/<br/>
{ "apiKey":"testkey" , "tgtUrl":"http://www.jbiomedsem.com/content/2/S2/S4" }

2) Returns 10 Annotation Sets targeting the resource http://www.jbiomedsem.com/content/2/S2/S4 and the other known manifestations of the same content

GET /annotationset/<br/>
{ "apiKey":"testkey" , "tgtUrl":"http://www.jbiomedsem.com/content/2/S2/S4" , "tgtExt":"true" }

3) Returns 10 Annotation Sets targeting the resource identified by the PubMed Central Id 'PMC3102893' and the other manifestations of the same content

GET /annotationset/<br/>
{ "apiKey":"testkey" , "tgtIds":[{"pmcid":"PMC3102893"}] , "tgtExt":"true" }

## GET /annotationset/{id}
Returns the requested Annotation Set.

Parameter | Description | Default | Impl
----|------|----|----
**apiKey** | **The application assigned apikey. The API calls are available only for registered and authorized applications.** | **REQUIRED** | **YES**
flavor | If specified, this will influence the returned format. | OA | no

Where OA is [Open Annotation Model](http://www.openannotation.org/spec/core/).

### Results format

**Note**: the result below is displaying a very minimum amount of Annotation info for brevity.

#### Success (200)

    {
        "@graph" : [ {
            "@id" : "http://www.example.org/ann1",
            "@type" : "http://www.w3.org/ns/oa#Annotation",
            "http://www.w3.org/ns/oa#hasBody" : {
                "@id" : "http://www.example.org/body1"
            },
            "http://www.w3.org/ns/oa#hasTarget" : {
                "@id" : "http://www.example.org/target1"
            }
        } ],
        "@id" : "http://annotopiaserver.org/annotationset/85"
    }

#### Not found (404)

    {
        "status":"notfound",
        "message":"The requested resource http://localhost:8080/AtSmartStorage/annotationset/86 has not been found",
        "duration":"31ms"
    }

## POST /annotationset/
Creates a new Annotation Set.

Parameter | Description | Default | Impl
----|------|----|----
**apiKey** | **The application assigned apikey. The API calls are available only for registered and authorized applications.** | **REQUIRED** | **YES**
**set** |  **The Annotation Set content**  | **REQUIRED** | **YES**
validate | If 'ON' the software will go through the appropriate validation algorithm before being stored | OFF | no
flavor | If specified, this will influence the returned format. | OA | no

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

**References** <br/>
[1] Ciccarese P, Ocana M, Castro LJG, Das S, Clark, T. An Open Annotation Ontology for Science on Web 3.0.Highly Accessed J Biomed Semantics 2011, 2(Suppl 2):S4 (17 May 2011) [doi:10.1186/2041-1480-2-S2-S4] [(full text)](http://www.jbiomedsem.com/content/2/S2/S4)<br/>
[2] [Annotation Ontology website](http://code.google.com/p/annotation-ontology/)<br/>
[3] Sanderson R, Ciccarese P, Van de Sompel H. [Open Annotation Data Model Community Draft, 08 February 2013](http://www.openannotation.org/spec/core/)