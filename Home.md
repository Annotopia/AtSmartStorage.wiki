## APIs

### /annotation/

Manages annotation content in Open Annotation format.

* [API Summary](Annotation-API)

Method | Docs | Tests 
------|-------|-------------
GET /annotation/ |  [Docs GET /annotation/](GET--annotation) | [Tests GET /annotation/](TESTS-GET-annotation) 
GET /annotation/{id} |  [Docs GET /annotation/{id}](GET--annotation-{id}) | [Tests GET /annotation/{id}](TESTS-GET-annotation-id)
POST /annotation/ |  [Docs POST /annotation/](POST-annotation) | [Tests POST /annotation/](TESTS-POST-annotation)
PUT /annotation/ |  [Docs PUT /annotation/](PUT-annotation) | [Tests PUT /annotation/](TESTS-PUT-annotation)

### /oa/validate/


Provides validation for Open Annotation content.

Parameter | Description | Default | Impl
----|------|----|----
**apiKey** | **The application assigned apikey. The API calls are available only for registered and authorized applications.** | **REQUIRED** | **YES**
**item** |  **The Annotation content**  | **REQUIRED** | **YES**

     curl -i -X POST http://localhost:8080/oa/validate \
     -H "Content-Type: application/json" \
     -d '{"apiKey":"testkey",item:{....}}'

### /annotationset/

* [Annotation Set](Annotation-Sets-API)

Method | Docs | Tests 
------|-------|-------------
GET /annotationset/ |  [Docs GET /annotationset/](GET--annotationset) | [Tests GET /annotationset/](TESTS-GET-annotationset) 
POST /annotationset/ | [POST /annotationset/](POST-annotationset) | 

* [Document](Document-API)

## Test Annotopia with a JavaScript client

A few jQuery/Ajax [examples](Testing-Annotopia-with-a-JavaScript-cilent).