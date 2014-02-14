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

More: [GET /annotationset/](GET--annotationset)

## GET /annotationset/{id}
Returns the requested Annotation Set.

Parameter | Description | Default | Impl
----|------|----|----
**apiKey** | **The application assigned apikey. The API calls are available only for registered and authorized applications.** | **REQUIRED** | **YES**
flavor | If specified, this will influence the returned format. | OA | no

More: [GET /annotationset/{id}](GET--annotationset-{id})

## PUT /annotationset/{id}
Updates an existing Annotation Set.

Parameter | Description | Default | Impl
----|------|----|----
**apiKey** | **The application assigned apikey. The API calls are available only for registered and authorized applications.** | **REQUIRED** | **YES**
**set** |  **The Annotation Set content**  | **REQUIRED** | **YES**
validate | If 'ON' the software will go through the appropriate validation algorithm before being stored | OFF | no
flavor | If specified, this will influence the validation process. | OA | no

More: [POST /annotationset/](PUT-annotationset)

## POST /annotationset/
Creates a new Annotation Set.

Parameter | Description | Default | Impl
----|------|----|----
**apiKey** | **The application assigned apikey. The API calls are available only for registered and authorized applications.** | **REQUIRED** | **YES**
**set** |  **The Annotation Set content**  | **REQUIRED** | **YES**
validate | If 'ON' the software will go through the appropriate validation algorithm before being stored | OFF | no
flavor | If specified, this will influence the validation process. | OA | no

More: [POST /annotationset/](POST-annotationset)

**References** <br/>
[1] Ciccarese P, Ocana M, Castro LJG, Das S, Clark, T. An Open Annotation Ontology for Science on Web 3.0.Highly Accessed J Biomed Semantics 2011, 2(Suppl 2):S4 (17 May 2011) [doi:10.1186/2041-1480-2-S2-S4] [(full text)](http://www.jbiomedsem.com/content/2/S2/S4)<br/>
[2] [Annotation Ontology website](http://code.google.com/p/annotation-ontology/)<br/>
[3] Sanderson R, Ciccarese P, Van de Sompel H. [Open Annotation Data Model Community Draft, 08 February 2013](http://www.openannotation.org/spec/core/)