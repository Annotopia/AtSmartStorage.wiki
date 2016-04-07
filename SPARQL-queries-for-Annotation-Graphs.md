#### Retrieve all triples of a given graph
```
PREFIX rdfs: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
PREFIX oa: <http://www.w3.org/ns/oa#> 

SELECT ?s ?p ?o {
  GRAPH <http://localhost:8090/s/graph/0EE589F5-E0AC-4532-8AC6-E19B6B9D87E5>
 {  
     ?s ?p ?o . 
 }
}
```

#### Get graph that contains a specific annotation
```
PREFIX rdfs: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
PREFIX ao: <http://www.w3.org/ns/oa#> 

SELECT DISTINCT ?g {
  GRAPH ?g
  {  
     <http://localhost:8090/s/annotation/6A10C842-4E50-4381-A667-CE48C307017B> rdfs:type ao:Annotation .  
  }
}

```

#### Get all triples of a graph that contains a specific annotation
```
PREFIX rdfs: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
PREFIX ao: <http://www.w3.org/ns/oa#> 

SELECT * {
  GRAPH ?g
  {  
    ?s ?p ?o . 
    <http://localhost:8090/s/annotation/6A10C842-4E50-4381-A667-CE48C307017B> rdfs:type ao:Annotation . 
  }
}
```

#### Get graph that contains annotation for an article
```
PREFIX rdfs: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
PREFIX oa: <http://www.w3.org/ns/oa#> 

SELECT DISTINCT ?g {
  GRAPH ?g
  {  
     ?a rdfs:type oa:Annotation . 
     ?a oa:hasTarget ?target .
     ?target oa:hasSource ?source .
     ?source <http://purl.org/vocab/frbr/core#embodimentOf> ?e .
     ?e <http://purl.org/spar/fabio#hasPubMedId> '10679938'.
  }
}
```