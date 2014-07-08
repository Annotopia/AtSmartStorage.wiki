One aspect related to annotation interoperability is related to the management of webpages, documents and identifiers. 

For example, let's consider the paper about Annotation Ontology: Ciccarese P, Ocana M, Castro LJG, Das S, Clark, T. _An open annotation ontology for science on web 3.0_. J Biomed Semantics 2011, 2(Suppl 2):S4 (17 May 2011) [doi:10.1186/2041-1480-2-S2-S4] 

Besides this PDF version (there might be others) of the article:
* [PDF at Journal of Biomedical Semantics](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3102893/pdf/2041-1480-2-S2-S4.pdf)

The manuscript can be found in HTML format at least in these two locations (which exhibits different layouts): 
* [PubMed Central](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3102893/)
* [Journal of Biomedical Semantics](http://www.jbiomedsem.com/content/2/S2/S4)

We know that the same content can be identified through identifiers:
* DOI ([Digital Object Identifier](http://www.doi.org)) 10.1186/2041-1480-2-S2-S4
* PMID (PubMed ID) 21624159
* PMCID (PubMed Central ID) PMC3102893
* PII ([Publisher Item Identifier](http://en.wikipedia.org/wiki/Publisher_Item_Identifier)) 2041-1480-2-S2-S4

In order to take into account all the available identifiers, it is possible to include in the annotation target the additional information. So if the client is annotating the PubMed Central version of the document (identified by the URL http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3102893/), the source of the target will be identified by:

    ...
    "hasSource": {
        "@id": "http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3102893/",
        "@type": "dctypes:Text",
        "fabio:isManifestationOf" : 
        { 
            "prism:doi": "10.1186/2041-1480-2-S2-S4",
            "fabio:hasPII":"2041-1480-2-S2-S4",
            "fabio:hasPubMedCentralId":"PMC3102893",
            "fabio:hasPubMedId":"21624159"
        }
    }

Annotopia will map all the IDs to the available URLs so that when performing the GET it will be possible to retrieve annotation via both URLs or IDs.

### Complete example (Open Annotation)

	{
		"@context": "https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json",
		"@id": "urn:temp:001",
		"@type": "http://www.w3.org/ns/oa#Annotation",
		"motivatedBy": "oa:commenting",
		"annotatedBy": {
			"@id": "http://orcid.org/0000-0002-5156-2703",
			"@type": "foaf:Person",
			"foaf:name": "Paolo Ciccarese"
		},
		"annotatedAt": "2014-02-17T09:46:11EST",
		"serializedBy": "urn:application:domeo",
		"serializedAt": "2014-02-17T09:46:51EST",
		"hasBody": {
			"@type": [
				"cnt:ContentAsText",
				"dctypes:Text"
			],
			"cnt:chars": "This paper is about Annotation Ontology (AO)",
			"dc:format": "text/plain"
		},
		"hasTarget": {
			"@id": "http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3102893/",
			"@type": "dctypes:Text",
			"http://purl.org/spar/fabio#isManifestationOf": {
				"http://prismstandard.org/namespaces/basic/2.0/doi": "10.1186/2041-1480-2-S2-S4",
				"http://purl.org/spar/fabio#hasPII": "2041-1480-2-S2-S4",
				"http://purl.org/spar/fabio#hasPubMedCentralId": "PMC3102893",
				"http://purl.org/spar/fabio#hasPubMedId": "21624159"
			}
		}
	}

or, in one single line:
  
    {"@context":"https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"urn:temp:001","@type":"http://www.w3.org/ns/oa#Annotation","motivatedBy":"oa:commenting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-02-17T09:46:11EST","serializedBy":"urn:application:domeo","serializedAt":"2014-02-17T09:46:51EST","hasBody":{"@type":["cnt:ContentAsText","dctypes:Text"],"cnt:chars":"This paper is about Annotation Ontology (AO)","dc:format":"text/plain"},"hasTarget":{"@id":"http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3102893/","@type":"dctypes:Text","http://purl.org/spar/fabio#isManifestationOf":{"http://prismstandard.org/namespaces/basic/2.0/doi":"10.1186/2041-1480-2-S2-S4","http://purl.org/spar/fabio#hasPII":"2041-1480-2-S2-S4","http://purl.org/spar/fabio#hasPubMedCentralId":"PMC3102893","http://purl.org/spar/fabio#hasPubMedId":"21624159"}}}

And this is an example of POST:

    curl -i -X POST http://localhost:8090/s/annotation \
        -H "Content-Type: application/json" \
        -d'{"apiKey":"testkey", "validate":"ON", "flavor":"OA", "item":{"@context":"https://raw2.github.com/Annotopia/AtSmartStorage/master/web-app/data/OAContext.json","@id":"urn:temp:001","@type":"http://www.w3.org/ns/oa#Annotation","motivatedBy":"oa:commenting","annotatedBy":{"@id":"http://orcid.org/0000-0002-5156-2703","@type":"foaf:Person","foaf:name":"Paolo Ciccarese"},"annotatedAt":"2014-02-17T09:46:11EST","serializedBy":"urn:application:domeo","serializedAt":"2014-02-17T09:46:51EST","hasBody":{"@type":["cnt:ContentAsText","dctypes:Text"],"cnt:chars":"This paper is about Annotation Ontology (AO)","dc:format":"text/plain"},"hasTarget":{"@id":"http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3102893/","@type":"dctypes:Text","http://purl.org/spar/fabio#isManifestationOf":{"http://prismstandard.org/namespaces/basic/2.0/doi":"10.1186/2041-1480-2-S2-S4","http://purl.org/spar/fabio#hasPII":"2041-1480-2-S2-S4","http://purl.org/spar/fabio#hasPubMedCentralId":"PMC3102893","http://purl.org/spar/fabio#hasPubMedId":"21624159"}}}}'
