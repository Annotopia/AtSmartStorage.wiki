### /annotation/

Manages annotation content in Open Annotation format.

* [Annotation API](Annotation-API)

Method | Docs | Tests 
------|-------|-------------
GET /annotation/ |  [Docs GET /annotation/](GET--annotation) | [Tests GET /annotation/](TESTS-GET-annotation) 
GET /annotation/{id} |  [Docs GET /annotation/{id}](GET--annotation-{id}) | [Tests GET /annotation/{id}](TESTS-GET-annotation-id)
POST /annotation/ |  [Docs POST /annotation/](POST-annotation) | [Tests POST /annotation/](TESTS-POST-annotation)
PUT /annotation/ |  [Docs PUT /annotation/](PUT-annotation) | [Tests PUT /annotation/](TESTS-PUT-annotation)

### /annotationset/

* [Annotation Set API](Annotation-Sets-API)

Method | Docs | Tests 
------|-------|-------------
GET /annotationset/ |  [Docs GET /annotationset/](GET--annotationset) | [Tests GET /annotationset/](TESTS-GET-annotationset) 
POST /annotationset/ | | [Tests POST /annotationset/](POST-annotationset) | 
PUT /annotationset/ | | [Tests PUT /annotationset/](PUT-annotationset) | 

### /reporting/

Method | Description 
------|-------
countAnnotations |  Returns the total of the Annotations
countAnnotationSets | Returns the total of Annotation Sets
countAnnotatedResources | Returns the total of annotated Resources
countAnnotatedInFullResources | Returns the total of annotated Resources annotated as a whole
countAnnotatedInPartResources | Returns the total of annotated Resources annotated in their parts
countAnnotationsForEachResource | Returns the total of Annotations for each annotated Resource
countAnnotationForEachUser | Return the total of annotations produced by each User


### /oa/validate/

Provides validation for Open Annotation content.

Parameter | Description | Default | Impl
----|------|----|----
**apiKey** | **The application assigned apikey. The API calls are available only for registered and authorized applications.** | **REQUIRED** | **YES**
**item** |  **The Annotation content**  | **REQUIRED** | **YES**

     curl -i -X POST http://localhost:8080/oa/validate \
     -H "Content-Type: application/json" \
     -d '{"apiKey":"testkey",item:{....}}'
