The following is used to test the update when an editing of an annotation body (Comment) is performed in Domeo.

### Creation of first comment
```
curl -i -X POST http://localhost:8090/s/annotationset -H "Content-Type: application/json" \
-d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame","set":{"@type":"http://purl.org/annotopia#AnnotationSet","@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/AnnotopiaContext.json","@id":"urn:domeoclient:uuid:1B0A198A-C3AB-45C7-8488-1FE9379ED7FB","domeo_temp_localId":"1","serializedBy":"urn:application:domeo","createdBy":{"@id":"urn:person:uuid:8a70347a4096d318014096d369480000","@type":"foaf:Person","label":"Dr. John Doe","name":"Dr. John Doe","email":"admin@commonsemantics.org","firstname":"John","lastname":"Doe","picture":"http://www.hcklab.org/images/me/paolo%20ciccarese-boston.jpg"},"createdAt":"2015-01-08T15:20:41-0500","createdWith":{"@id":"urn:domeo:software:id:Domeo-2.0alpha-030","@type":"prov:Software","label":"Domeo Annotation Toolkit","name":"Domeo Annotation Toolkit","version":"2.0alpha"},"label":"Default Set","description":"The default set is created automatically by Domeo when no other set is existing.","lineageUri":"","version":"","previousVersion":"","deleted":"false","annotations":[{"@type":"oa:Annotation","serializedBy":"urn:application:domeo","motivatedBy":"oa:commenting","@id":"urn:domeoclient:uuid:EFB771C6-1C44-4A3F-A1DF-E245AF26FE37","domeo_temp_localId":"3","annotatedBy":{"@id":"urn:person:uuid:8a70347a4096d318014096d369480000","@type":"foaf:Person","label":"Dr. John Doe","name":"Dr. John Doe","email":"admin@commonsemantics.org","firstname":"John","lastname":"Doe","picture":"http://www.hcklab.org/images/me/paolo%20ciccarese-boston.jpg"},"annotatedAt":"2015-01-08T15:20:47-0500","createdWith":{"@id":"urn:domeo:software:id:Domeo-2.0alpha-030","@type":"prov:Software","label":"Domeo Annotation Toolkit","name":"Domeo Annotation Toolkit","version":"2.0alpha"},"hasChanged":"true","lastUpdateOn":"","label":"Post it","lineageUri":"","versionNumber":"","previousVersion":"","domeo_temp_hasChanged":"true","domeo_temp_saveAsNewVersion":"true","hasBody":[{"@id":"urn:body:3D71F200-E184-4ADA-ACC4-77179DE834CC","@type":["cnt:ContentAsText","dctypes:Text"],"format":"text/plain","chars":"Version Zero"}],"hasTarget":[{"@id":"urn:domeoclient:uuid:55C691C1-BCA0-4227-967D-A365CCDB9A30","@type":"oa:SpecificResource","hasSource":{"@id":"http://www.ncbi.nlm.nih.gov/gene/6606","@type":"dctypes:Text","format":"text/html"},"hasSelector":{"@type":"oa:TextQuoteSelector","exact":"Metazoa","prefix":"Eukaryota; ","suffix":"; Chordata; Craniata; \nVertebrata; Euteleostomi; Mammalia; Eutheria; Euarchontoglires; \nPrimates; Haplorrhini; Catarrhini; Hominidae; Homo"}}]}]}}'
```
The server will mint URIs for the entities involved and will return a message similar to this:
```
{
...
  "@graph" : [ {
    "@id" : "http://localhost:8090/s/annotationset/E0A098E7-0940-425A-AAAF-4867DE68B693",
    "@type" : "at:AnnotationSet",
    "annotations" : {
      "@id" : "http://localhost:8090/s/annotation/801B464B-BEBD-4ED2-AF4E-F143A80FD3A5",
      "@type" : "oa:Annotation",
      "createdWith" : {
        "@id" : "urn:domeo:software:id:Domeo-2.0alpha-030",
        "@type" : "prov:Software",
        "version" : "2.0alpha",
        "label" : "Domeo Annotation Toolkit",
        "name" : "Domeo Annotation Toolkit"
      },
      "lastUpdateOn" : "2015-01-09T10:17:48-0500",
      "previousVersion" : "urn:domeoclient:uuid:EFB771C6-1C44-4A3F-A1DF-E245AF26FE37",
      "label" : "Post it",
      "annotatedAt" : "2015-01-08T15:20:47-0500",
      "annotatedBy" : "urn:person:uuid:8a70347a4096d318014096d369480000",
      "hasBody" : {
        "@id" : "http://localhost:8090/s/content/ECE1A34B-FA98-4DE3-AE21-3B1D214D83F1",
        "@type" : [ "cnt:ContentAsText", "dctypes:Text" ],
        "format" : "text/plain",
        "previousVersion" : "urn:body:3D71F200-E184-4ADA-ACC4-77179DE834CC",
        "chars" : "Version Zero"
      },
      "hasTarget" : {
        "@id" : "http://localhost:8090/s/resource/2012813E-EB07-4DA0-95F8-DBE205E27206",
        "@type" : "oa:SpecificResource",
        "previousVersion" : "urn:domeoclient:uuid:55C691C1-BCA0-4227-967D-A365CCDB9A30",
        "hasSelector" : {
          "@id" : "_:b0",
          "@type" : "oa:TextQuoteSelector",
          "exact" : "Metazoa",
          "prefix" : "Eukaryota; ",
          "suffix" : "; Chordata; Craniata; \nVertebrata; Euteleostomi; Mammalia; Eutheria; Euarchontoglires; \nPrimates; Haplorrhini; Catarrhini; Hominidae; Homo"
        },
        "hasSource" : {
          "@id" : "http://www.ncbi.nlm.nih.gov/gene/6606",
          "@type" : "dctypes:Text",
          "format" : "text/html"
        }
      },
      "motivatedBy" : "oa:commenting",
      "serializedBy" : "urn:application:domeo"
    },
    "description" : "The default set is created automatically by Domeo when no other set is existing.",
    "createdAt" : "2015-01-08T15:20:41-0500",
    "createdBy" : {
      "@id" : "urn:person:uuid:8a70347a4096d318014096d369480000",
      "@type" : "foaf:Person",
      "label" : "Dr. John Doe",
      "name" : "Dr. John Doe"
    },
    "createdWith" : "urn:domeo:software:id:Domeo-2.0alpha-030",
    "lastUpdateOn" : "2015-01-09T10:17:48-0500",
    "previousVersion" : "urn:domeoclient:uuid:1B0A198A-C3AB-45C7-8488-1FE9379ED7FB",
    "version" : "1",
    "label" : "Default Set",
    "serializedBy" : "urn:application:domeo"
  } ]
}]}}
```
From such message we pick the @graph.@id which correspond to the URI minted for the Annotation Set and @graph.annotations[0].@id:
```
http://localhost:8090/s/annotationset/E0A098E7-0940-425A-AAAF-4867DE68B693
http://localhost:8090/s/annotation/801B464B-BEBD-4ED2-AF4E-F143A80FD3A5
```
And we use it to compose the following message that consists in a PUT for updating the set.

### Update of the comment
```
curl -i -X PUT http://localhost:8090/s/annotationset -H "Content-Type: application/json" \
-d'{"apiKey":"164bb0e0-248f-11e4-8c21-0800200c9a66","outCmd":"frame","set":{"@type":"http://purl.org/annotopia#AnnotationSet","@context":"https://raw.githubusercontent.com/Annotopia/AtSmartStorage/master/web-app/data/AnnotopiaContext.json","@id":"http://localhost:8090/s/annotationset/E0A098E7-0940-425A-AAAF-4867DE68B693","domeo_temp_localId":"1","serializedBy":"urn:application:domeo","createdBy":{"@id":"urn:person:uuid:8a70347a4096d318014096d369480000","@type":"foaf:Person","label":"Dr. John Doe","name":"Dr. John Doe"},"createdAt":"2015-01-08T15:20:41-0500","createdWith":{"@id":"urn:domeo:software:id:Domeo-2.0alpha-030","@type":"prov:Software","label":"Domeo Annotation Toolkit","name":"Domeo Annotation Toolkit","version":""},"lastUpdateOn":"2015-01-08T15:20:49-0500","label":"Default Set","description":"The default set is created automatically by Domeo when no other set is existing.","lineageUri":"http://localhost:8090/s/annotationset/2B3B7752-958E-4CBF-90AA-800A02431634","version":"1","previousVersion":"urn:domeoclient:uuid:1B0A198A-C3AB-45C7-8488-1FE9379ED7FB","deleted":"false","annotations":[{"@type":"oa:Annotation","serializedBy":"urn:application:domeo","motivatedBy":"oa:commenting","@id":"http://localhost:8090/s/annotation/801B464B-BEBD-4ED2-AF4E-F143A80FD3A5","domeo_temp_localId":"3","annotatedBy":{"@id":"urn:person:uuid:8a70347a4096d318014096d369480000","@type":"foaf:Person","label":"Dr. John Doe","name":"Dr. John Doe"},"annotatedAt":"2015-01-08T15:20:47-0500","createdWith":{"@id":"urn:domeo:software:id:Domeo-2.0alpha-030","@type":"prov:Software","label":"Domeo Annotation Toolkit","name":"Domeo Annotation Toolkit","version":""},"hasChanged":"true","lastUpdateOn":"2015-01-08T15:20:49-0500","label":"Post it","lineageUri":"","versionNumber":"","previousVersion":"urn:domeoclient:uuid:EFB771C6-1C44-4A3F-A1DF-E245AF26FE37","domeo_temp_hasChanged":"true","domeo_temp_saveAsNewVersion":"false","hasBody":[{"@id":"urn:body:D6C10165-13DD-4DBE-AB27-A087D00A5586","@type":["cnt:ContentAsText","dctypes:Text"],"format":"text/plain","chars":"Version One"}],"hasTarget":[{"@id":"http://localhost:8090/s/resource/9CE08CFF-2D3C-432E-B9BA-F1577B940336","@type":"oa:SpecificResource","hasSource":{"@id":"http://www.ncbi.nlm.nih.gov/gene/6606","@type":"dctypes:Text","format":"text/html"},"hasSelector":{"@type":"oa:TextQuoteSelector","exact":"Metazoa","prefix":"Eukaryota; ","suffix":"; Chordata; Craniata; \\nVertebrata; Euteleostomi; Mammalia; Eutheria; Euarchontoglires; \\nPrimates; Haplorrhini; Catarrhini; Hominidae; Homo"}}]}]}}'
```
Which will returns something like
```
{
...
"@graph" : [ {
    "@id" : "http://localhost:8090/s/annotationset/E0A098E7-0940-425A-AAAF-4867DE68B693",
    "@type" : "at:AnnotationSet",
    "annotations" : {
      "@id" : "http://localhost:8090/s/annotation/801B464B-BEBD-4ED2-AF4E-F143A80FD3A5",
      "@type" : "oa:Annotation",
      "createdWith" : {
        "@id" : "urn:domeo:software:id:Domeo-2.0alpha-030",
        "@type" : "prov:Software",
        "version" : "",
        "label" : "Domeo Annotation Toolkit",
        "name" : "Domeo Annotation Toolkit"
      },
      "lastUpdateOn" : "2015-01-09T10:21:32-0500",
      "previousVersion" : "urn:domeoclient:uuid:EFB771C6-1C44-4A3F-A1DF-E245AF26FE37",
      "label" : "Post it",
      "annotatedAt" : "2015-01-08T15:20:47-0500",
      "annotatedBy" : "urn:person:uuid:8a70347a4096d318014096d369480000",
      "hasBody" : {
        "@id" : "urn:body:D6C10165-13DD-4DBE-AB27-A087D00A5586",
        "@type" : [ "cnt:ContentAsText", "dctypes:Text" ],
        "format" : "text/plain",
        "chars" : "Version One"
      },
      "hasTarget" : {
        "@id" : "http://localhost:8090/s/resource/9CE08CFF-2D3C-432E-B9BA-F1577B940336",
        "@type" : "oa:SpecificResource",
        "hasSelector" : {
          "@id" : "_:b0",
          "@type" : "oa:TextQuoteSelector",
          "exact" : "Metazoa",
          "prefix" : "Eukaryota; ",
          "suffix" : "; Chordata; Craniata; \\nVertebrata; Euteleostomi; Mammalia; Eutheria; Euarchontoglires; \\nPrimates; Haplorrhini; Catarrhini; Hominidae; Homo"
        },
        "hasSource" : {
          "@id" : "http://www.ncbi.nlm.nih.gov/gene/6606",
          "@type" : "dctypes:Text",
          "format" : "text/html"
        }
      },
      "motivatedBy" : "oa:commenting",
      "serializedBy" : "urn:application:domeo"
    },
    "description" : "The default set is created automatically by Domeo when no other set is existing.",
    "createdAt" : "2015-01-08T15:20:41-0500",
    "createdBy" : {
      "@id" : "urn:person:uuid:8a70347a4096d318014096d369480000",
      "@type" : "foaf:Person",
      "label" : "Dr. John Doe",
      "name" : "Dr. John Doe"
    },
    "createdWith" : "urn:domeo:software:id:Domeo-2.0alpha-030",
    "lastUpdateOn" : "2015-01-09T10:21:32-0500",
    "previousVersion" : "urn:domeoclient:uuid:1B0A198A-C3AB-45C7-8488-1FE9379ED7FB",
    "version" : "1",
    "label" : "Default Set",
    "serializedBy" : "urn:application:domeo"
  } ]
}]}}
```
The second call should result in an updated of the first Annotation comment.