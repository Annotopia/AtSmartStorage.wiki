## /AnnotationSet
### POST 
New AnnotationSet can be sent to Annotopia through a complete POST with all the annotation items that need to be saved. Annotqopia provides stable URIs for set and for the items.

### PUT 
An existing AnnotationSet can be updated through a complete PUT. The stored AnnotationSet is replaced by the update. Previously existing items that are not present in the update are basically deleted.

Example of updating an existing annotation set:
```
curl -i -H "Authorization: annotopia-api-key 164bb0e0-248f-11e4-8c21-0800200c9a66" \ 
        -H "Content-Type: application/json" \
        -X PUT http://localhost:8090/s/annotationset/A1AE5DCC-9971-4E34-953D-A441FD6AC476/annotations \ 
        -d@/path/to/annotation-set.json
```
annotation-set.json
```json
{
   "@context":"https://rawgit.com/Annotopia/AtSmartStorage/master/web-app/data/AnnotopiaContext.json",
   "@id":"http://localhost:8090/s/annotationset/A1AE5DCC-9971-4E34-953D-A441FD6AC476",
   "@type":"at:AnnotationSet",
   "annotations":[
      {
         "@id":"http://localhost:8090/s/annotation/6BEE367A-DAA6-4CF6-A2D4-185976AF0E69",
         "@type":"oa:Annotation",
         "previousVersion":"urn:temp:3",
         "annotatedAt":"2014-07-28T20:56:11-5000",
         "annotatedBy":"http://orcid.org/0000-0002-5156-2703",
         "hasBody":{
            "@id":"http://localhost:8090/s/content/10F763A9-22F8-406F-AE6D-C7973250E34A",
            "@type":[
               "cnt:ContentAsText",
               "dctypes:Text"
            ],
            "format":"text/plain",
            "previousVersion":"blank",
            "chars":"AO is an open ontology in OWL-DL for annotating scientific documents on the web. AO supports both human and algorithmic content annotation. It enables \u001Cstand-off\u001D or independent metadata anchored to specific positions in a web document by any one of several methods. In AO, the document may be annotated but is not required to be under update control of the annotator. AO contains a provenance model to support versioning, and a set model for specifying groups and containers of annotation."
         },
         "hasTarget":{
            "@id":"http://localhost:8090/s/resource/C7A7C11F-02CD-4DA9-AC75-99308E6998FF",
            "@type":"oa:SpecificResource",
            "previousVersion":"urn:temp:4",
            "hasSelector":{
               "@id":"_:b3",
               "@type":"oa:TextQuoteSelector",
               "exact":"Annotation Ontology (AO)",
               "prefix":"with the scientific document, in the form of an ",
               "suffix":", thus closing this gap and enabling application of"
            },
            "hasSource":{
               "@id":"http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3102893/",
               "@type":"dctypes:Text",
               "format":"text/html",
               "http://purl.org/vocab/frbr/core#embodimentOf":[
                  {
                     "@id":"_:b0",
                     "http://prismstandard.org/namespaces/basic/2.0/doi":"10.1186/2041-1480-2-S2-S4",
                     "http://purl.org/spar/fabio#hasPII":"2041-1480-2-S2-S4"
                  },
                  {
                     "@id":"_:b2",
                     "http://prismstandard.org/namespaces/basic/2.0/doi":"10.1186/2041-1480-2-S2-S4",
                     "http://purl.org/spar/fabio#hasPII":"2041-1480-2-S2-S4"
                  }
               ]
            }
         },
         "motivatedBy":"oa:commenting",
         "serializedAt":"2014-07-28T20:57:11-5000",
         "serializedBy":"urn:application:domeo"
      },
      {
         "@id":"http://localhost:8090/s/annotation/4CA96855-6B1E-4B9F-851E-6D513B462929",
         "@type":"oa:Annotation",
         "previousVersion":"urn:temp:3",
         "annotatedAt":"2014-07-28T20:56:11-5000",
         "annotatedBy":{
            "@id":"http://orcid.org/0000-0002-5156-2703",
            "@type":"foaf:Person",
            "name":"Paolo Ciccarese"
         },
         "hasBody":{
            "@id":"http://localhost:8090/s/content/2D9D191F-0EF4-4B4D-AEAB-10BE911B7AD8",
            "@type":[
               "cnt:ContentAsText",
               "dctypes:Text"
            ],
            "format":"text/plain",
            "previousVersion":"blank",
            "chars":"AO is an open ontology in OWL-DL for annotating scientific documents on the web. AO supports both human and algorithmic content annotation. It enables \u001Cstand-off\u001D or independent metadata anchored to specific positions in a web document by any one of several methods. In AO, the document may be annotated but is not required to be under update control of the annotator. AO contains a provenance model to support versioning, and a set model for specifying groups and containers of annotation."
         },
         "hasTarget":{
            "@id":"http://localhost:8090/s/resource/30C53F07-12F4-4185-993E-44F8E2F376BC",
            "@type":"oa:SpecificResource",
            "previousVersion":"urn:temp:4",
            "hasSelector":{
               "@id":"_:b1",
               "@type":"oa:TextQuoteSelector",
               "exact":"Annotation Ontology (AO)",
               "prefix":"with the scientific document, in the form of an ",
               "suffix":", thus closing this gap and enabling application of"
            },
            "hasSource":"http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3102893/"
         },
         "motivatedBy":"oa:commenting",
         "serializedAt":"2014-07-28T20:57:11-5000",
         "serializedBy":"urn:application:domeo"
      }
   ],
   "description":"A test annotation set.",
   "createdAt":"2015-01-15T06:32:13-0500",
   "createdBy":{
      "@id":"urn:person:uuid:8a70347a4096d318014096d369480000",
      "@type":"foaf:Person",
      "label":"Dr. John Doe",
      "name":"Dr. John Doe"
   },
   "createdWith":"urn:domeo:software:id:Domeo-2.0alpha-030",
   "lastUpdateOn":"2015-04-23T11:50:04BST",
   "previousVersion":"urn:domeoclient:uuid:6C8D862F-BA82-4E81-A968-4F8550E19DE3",
   "version":"1",
   "label":"John Doe's Set",
   "serializedBy":"urn:application:domeo"
}
```

### DELETE 
Deletes the AnnotationSet from the storage (not sure about this, especially for the public sets that could be wiped out by a single user...unless all the Annotations have been created by the user that is deleting).

## /AnnotationInSet

This will actually be shaped as
```
/annotationset/{set}/annotation/{ann}
```

### POST 
It allows to add a new Annotation to an existing set.

curl example, assuming an annotation set exists with ID `A1AE5DCC-9971-4E34-953D-A441FD6AC476`, and a valid API key exists `164bb0e0-248f-11e4-8c21-0800200c9a66`:

```
curl -i -H "Authorization: annotopia-api-key 164bb0e0-248f-11e4-8c21-0800200c9a66" \ 
        -H "Content-Type: application/json" \
        -X POST http://localhost:8090/s/annotationset/A1AE5DCC-9971-4E34-953D-A441FD6AC476/annotations/ \ 
        -d@/path/to/annotation-body.json
```

Where annotation-body.json looks something like this:
```
{
   "@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json",
   "@id":"urn:temp:3",
   "@type":"oa:Annotation",
   "hasBody":[
      {
         "@type":[
            "cnt:ContentAsText",
            "dctypes:Text"
         ],
         "cnt:chars":"AO is an open ontology in OWL-DL for annotating scientific documents on the web. AO supports both human and algorithmic content annotation. It enables “stand-off” or independent metadata anchored to specific positions in a web document by any one of several methods. In AO, the document may be annotated but is not required to be under update control of the annotator. AO contains a provenance model to support versioning, and a set model for specifying groups and containers of annotation.",
         "dc:format":"text/plain"
      }
   ],
   "motivatedBy":"oa:commenting",
   "annotatedBy":{
      "@id":"http://orcid.org/0000-0002-5156-2703",
      "@type":"foaf:Person",
      "foaf:name":"Paolo Ciccarese"
   },
   "annotatedAt":"2014-07-28T20:56:11-5000",
   "serializedBy":"urn:application:domeo",
   "serializedAt":"2014-07-28T20:57:11-5000",
   "hasTarget":[
      {
         "@id":"urn:temp:4",
         "@type":"oa:SpecificResource",
         "hasSelector":{
            "@type":"oa:TextQuoteSelector",
            "exact":"Annotation Ontology (AO)",
            "prefix":"with the scientific document, in the form of an ",
            "suffix":", thus closing this gap and enabling application of"
         },
         "hasSource":{
            "@id":"http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3102893/",
            "@type":"dctypes:Text",
            "format":"text/html",
            "http://purl.org/vocab/frbr/core#embodimentOf":{
               "http://prismstandard.org/namespaces/basic/2.0/doi":"10.1186/2041-1480-2-S2-S4",
               "http://purl.org/spar/fabio#hasPII":"2041-1480-2-S2-S4"
            }
         }
      }
   ]
}
```

### PUT  
This PUT aims at updating a set just by uploading only the Annotation that have been changed (maybe wrapped up by the set details so that we can also update the set details?). This would be the mechanism used by Domeo to update the sets to avoid sending back and forth all the unchanged annotations within a set.

Or should the update of the details of the Set handled by a different call.

### DELETE 
Removes an existing Annotation from an existing AnnotationSet