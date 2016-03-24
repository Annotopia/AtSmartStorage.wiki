#### Get graphs that contains an annotation with a Micropublication
```
PREFIX rdfs: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
PREFIX ao: <http://www.w3.org/ns/oa#> 
PREFIX mp: <http://purl.org/mp/> 

SELECT DISTINCT ?g {
  GRAPH ?g
  {  
     ?s ?p ?o . 
     ?a rdfs:type ao:Annotation . 
     ?a ao:hasBody ?body .
     ?body rdfs:type mp:Micropublication  .
  }
}
```
#### Query by article PubMedId 
```
PREFIX rdfs: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
PREFIX oa: <http://www.w3.org/ns/oa#> 
PREFIX mp: <http://purl.org/mp/> 

SELECT DISTINCT ?g {
  GRAPH ?g
  {  
     ?s ?p ?o . 
     ?a rdfs:type oa:Annotation . 
     ?a oa:hasTarget ?target .
     ?target oa:hasSource ?source .
     ?source <http://purl.org/vocab/frbr/core#embodimentOf> ?e .
     ?e <http://purl.org/spar/fabio#hasPubMedId> '10679938'.
     ?a oa:hasBody ?body .
     ?body rdfs:type mp:Micropublication  .
  }
}
```
#### Query by article DOI 
```
PREFIX rdfs: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
PREFIX oa: <http://www.w3.org/ns/oa#> 
PREFIX mp: <http://purl.org/mp/> 

SELECT DISTINCT ?g {
  GRAPH ?g
  {  
     ?s ?p ?o . 
     ?a rdfs:type oa:Annotation . 
     ?a oa:hasTarget ?target .
     ?target oa:hasSource ?source .
     ?source <http://purl.org/vocab/frbr/core#embodimentOf> ?e .
     ?e <http://prismstandard.org/namespaces/basic/2.0/doi> '10.1002/(SICI)1098-1004(200003)15:3<228::AID-HUMU3>3.0.CO;2-9'.
     ?a oa:hasBody ?body .
     ?body rdfs:type mp:Micropublication  .
  }
}
```