- Download some RDF data of your choice!
- A great place to get RDF data from is DBPedia. You can use their SPARQL interface: 
 - http://dbpedia.org/isparql/
- For further links to data sources and query interfaces see below.

- In our next examples, we will use "Doctor Who"-data that we loaded from DBpedia with the following CONSTRUCT query:

<pre>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX foaf:  <http://xmlns.com/foaf/0.1/>
PREFIX dbpprop:  <http://dbpedia.org/property/>
PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>

CONSTRUCT { 
?serie dbpprop:serialName ?titel .
?serie dbpedia-owl:publicationDate ?date . 
?serie dbpedia-owl:subsequentWork ?nextSerial . 
}
WHERE {
   ?serie dbpprop:serialName ?titel .
   ?serie dbpedia-owl:publicationDate ?date .
   FILTER ( ?date < "1972-01-01"^^xsd:date && ?date > "1971-01-01"^^xsd:date)
   ?serie dbpedia-owl:subsequentWork ?nextSerial .
} ORDER by ?year
</pre>