- Download some RDF data of your choice!
- A great place to get RDF data from is DBPedia. You can use their SPARQL interface: 
 - http://dbpedia.org/isparql/
- For further links to data sources and query interfaces see below.

- In our next examples, we will use "Doctor Who"-data that we loaded from DBpedia with the following **CONSTRUCT** query:

<pre>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX foaf:  <http://xmlns.com/foaf/0.1/>
PREFIX dbpprop:  <http://dbpedia.org/property/>
PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>

CONSTRUCT { 
   ?episode dbpprop:serialName ?title .
   ?episode dbpedia-owl:publicationDate ?date . 
   ?episode dbpedia-owl:subsequentWork ?next . 
   ?episode dbpprop:doctor ?doctor . 
   ?episode dbpprop:year ?year .
}
WHERE {
   ?episode dbpprop:serialName ?title .
   ?episode dbpedia-owl:publicationDate ?date .
   ?episode dbpedia-owl:subsequentWork ?next .
   OPTIONAL {?episode dbpprop:doctor ?doctor . } 
   OPTIONAL {?episode dbpprop:year ?year . }
} ORDER by ?year LIMIT 300
</pre>

- Download the results as turtle (tiny link at the bottom of the page) and simply replace the example data file ".../tutorial/live/***your-data.ttl***" with it.