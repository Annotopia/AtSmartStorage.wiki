Annotopia manages Agents in a way that is very close to what the Open Annotation Model specifies in the [Agents section](http://www.openannotation.org/spec/core/core.html#ProvAgents).

### Person

For an agent of type Person here are the required fields:

    {
         "@id":"...",
         "@type": "foaf:Person",
         "foaf:name":"John Doe"
    }

Where the @id needs to be a URI or URN. Additional fields are allowed as well, they will be stored in the Annotopia server as RDF and exposed as maps in the Annotopia views.

### Software

For an agent of type Software here are the required fields:

    {
         "@id":"...",
         "@type":"prov:SoftwareAgent",
         "foaf:name":"Software name"
    }

Where the @id needs to be a URI or URN. Additional fields are allowed as well, they will be stored in the Annotopia server as RDF and exposed as maps in the Annotopia views.