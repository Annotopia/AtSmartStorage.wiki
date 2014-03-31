[< Reference Model](Model-Reference)

> Annotation Set(s) are collections of Annotation(s)

## Basics

_Annotation Set_(s) have been used in [Annotation Ontology](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3102893/) and [Domeo](http://www.annotationframework.org/) since 2009. Annotopia supports _Annotation Set_(s) defined as follows:

    {
        "@id": "urn:temp:1",
        "@type": "at:AnnotationSet",
        "label": "Annotation Set label",                   // Required
        "description": "The annotation set description.",  // Optional
        .... Provenance and Versioning ...
        "annotations": [...]
    }

**Required Properties description**

_Annotation Set_(s) MUST implement the following fields:

| JSON  | Term context          | Full term with namespace                          | Required | Range    |
|-------|-----------------------|---------------------------------------------------|----------|----------|
| @id   | ID                    |                                                   | Yes      | URI      |
| @type | rdf:type              | http://www.w3.org/1999/02/22-rdf-syntax-ns#type   | Yes      | at:AnnotationSet |
| label | rdfs:label            | http://www.w3.org/2000/01/rdf-schema#label        | Yes      | Text     |
| annotations | at:annotations  |                                                   | Yes      | Text     |

**Optional Properties**

_Annotation Set_(s) CAN implement the fields here below. If present, they will be considered by Annotopia for indexing and for presentation purposes.  

| JSON  | Term context          | Full term with namespace                          | Required | Range    |
|-------|-----------------------|---------------------------------------------------|----------|----------|
| title | dc:title              | http://purl.org/dc/terms/title                    | No       | Text     |
| description | dc:description  | http://purl.org/dc/terms/description              | No       | Text     |

Notes:
* If present, dc:title is preferred to rdfs:label for presentation and indexing purposes.

**Custom Properties**

Annotopia can accommodate custom properties. In fact, all the content is stored in standard RDF format. So you can add your application specific fields as desired. Extensions mechanisms will be provide to instruct Annotopia in regards to indexing and presentation layer.

## Provenance, Authoring and Versioning

_Annotation Set_ provenance is normally defined through [PAV (Provenance, Authoring and Versioning) ontology](http://code.google.com/p/pav-ontology/). You can use other provenance vocabularies if you wish but, in that case, Annotopia will need to be instructed accordingly through the extension points.

### Annotation Set Provenance

| JSON  | Term context          | Full term with namespace           | Required | Range    |
|-------|-----------------------|------------------------------------|----------|----------|
| createdAt | pav:createdAt     | http://purl.org/pav/createdAt      | No       | [DateTime](Model-Time) |
| createdBy | pav:createdBy     | http://purl.org/pav/createdBy      | No       | [Agent](Model-Agents)  |
| createdWith | pav:createdWith | http://purl.org/pav/createdWith    | No       | [Software](Model-Agents)  |
| lastSavedOn | pav:lastSavedOn | http://purl.org/pav/lastSavedOn    | No       | [DateTime](Model-Time) |
| lastSavedBy | pav:lastSavedBy | http://purl.org/pav/lastSavedBy    | No       | [Agent](Model-Agents)  |

Note. If the provenance data for the _Annotation Set_ are not available, it is possible to refer directly to the provenance of the annotation items. However, in certain contexts, use cases require to keep a richer and more detailed provenance record for the _Annotation Set_ itself.

#### Created At / Created By

    "createdAt": "2014-02-17T09:46:11-5000",
    "createdBy":{
         "@id":"http://orcid.org/0000-0002-5156-2703",
         "@type": "foaf:Person",
         "foaf:name":"Paolo Ciccarese"
    }

#### Created With

    "createdWith": {
         "@id":"urn:domeo:software:id:Domeo",
         "@type":"prov:SoftwareAgent",
         "foaf:name":"Domeo"
    }


#### Last Saved On/ Last Saved By  

    "lastSavedOn": "2014-02-17T09:46:11-5000",
    "lastSavedBy":{
         "@id":"http://orcid.org/0000-0002-5156-2703",
         "@type": "foaf:Person",
         "foaf:name":"Paolo Ciccarese"
    }

### Annotation Set Versioning

| JSON  | Term context          | Full term with namespace           | Required | Range    |
|-------|-----------------------|------------------------------------|----------|----------|
| previousVersion | pav:previousVersion     | http://purl.org/pav/previousVersion      | No       | URI |
| version | pav:version     | http://purl.org/pav/version      | No       | Text  |

    "previousVersion" : "...",
    "version" : "..."