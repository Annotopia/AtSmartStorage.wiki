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

#### Get graphs that contains an annotation with a Micropublication for an article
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