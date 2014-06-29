- Download some RDF data of your choice!
- A great place to get RDF data from is DBPedia. You can use their SPARQL interface: 
 - http://dbpedia.org/isparql/
- For further links to data sources and query interfaces see below.

- In our next examples, we will use "Doctor Who"-data that we loaded from DBpedia with the following **CONSTRUCT** query:

<pre>
PREFIX xsd: &lt;http://www.w3.org/2001/XMLSchema#>
PREFIX foaf:  &lt;http://xmlns.com/foaf/0.1/>
PREFIX dbpprop:  &lt;http://dbpedia.org/property/>
PREFIX dbpedia-owl: &lt;http://dbpedia.org/ontology/>

CONSTRUCT { 
   ?episode dbpprop:serialName ?title .
   ?episode dbpedia-owl:publicationDate ?date . 
   ?episode dbpedia-owl:subsequentWork ?next . 
   ?episode dbpprop:doctor ?doctor . 
   ?episode dbpprop:year ?year .
}
WHERE {
   ?episode dbpprop:serialName ?title .
   OPTIONAL {?episode dbpedia-owl:publicationDate ?date . }
   FILTER ( ?date &lt; "1976-01-01"^^xsd:date && ?date &gt; "1970-01-01"^^xsd:date)
   OPTIONAL {?episode dbpedia-owl:subsequentWork ?next . }
   OPTIONAL {?episode dbpprop:doctor ?doctor . } 
   OPTIONAL {?episode dbpprop:year ?year . }
} ORDER by ?year LIMIT 500
</pre>

- Download the results as turtle (tiny link at the bottom of the page) and simply replace the example data file ".../tutorial/live/***your-data.ttl***" with it.

<pre>
:SomeExampleMapping
      rvl:disabled "false"^^xsd:boolean ;
      a rvl:PropertyMapping ;
      rvl:sourceProperty dbpedia-owl:subsequentWork ;
      rvl:targetObjToObjRelation vg:Linking_Directed_Relation ; 
      .
      
:ExampleColorMapping
      a rvl:PropertyMapping ;
      rvl:disabled "false"^^xsd:boolean ;
 	  rvl:sourceProperty dbpprop:doctor ;
 	  rvl:targetAttribute vg:color_named ;
 	  rvl:valueMapping [
		rvl:sourceValue dbpedia:Tom_Baker;
		rvl:sourceValue "Tom Baker"@en;
        rvl:targetValue vg:Green;
      ],[
		rvl:sourceValue dbpedia:Jon_Pertwee;
		rvl:sourceValue "Jon Pertwee"@en;
		rvl:sourceValue "Jon Pertwee";
		rvl:targetValue vg:Purple;
	  ]
      . 
</pre>

***

## Links to further RVL documentation
- [[Summary of already implemented RVL features|Summary of Already Implemented RVL features]] with examples
- The [RVL documentation](http://141.76.68.42/docu/rvl/index.html) (before starting the prototype), mostly the status described in the first [paper](https://www.researchgate.net/publication/239266279_Towards_RVL_a_declarative_language_for_visualizing_RDFSOWL_data/file/9c96051c3622131654.pdf). 

***

## Other places to look for data:
- Some more downloaded example data from the sources below can be found in the examples project (.../tutorial/example-data/...).

### Geography 
- [World fact book (CIA)](http://wifo5-03.informatik.uni-mannheim.de/factbook/snorql/?query=CONSTRUCT+{+%3Fresource+%3Chttp%3A%2F%2Fwifo5-04.informatik.uni-mannheim.de%2Ffactbook%2Fns%23birthrate%3E+%3Fvalue+.+}%0D%0AWHERE+{+%3Fresource+%3Chttp%3A%2F%2Fwifo5-04.informatik.uni-mannheim.de%2Ffactbook%2Fns%23birthrate%3E+%3Fvalue+}%0D%0AORDER+BY+%3Fresource+%3Fvalue)
<pre>
CONSTRUCT { 
?resource factbook:landboundary ?value .
?resource rdfs:label ?label . 
?resource factbook:internetusers ?internetusers . 
}
WHERE { 
?resource factbook:landboundary ?value .
?resource rdfs:label ?label . 
?resource factbook:internetusers ?internetusers . 
}
</pre>

### Music
- http://dbtune.org/musicbrainz/snorql/?properties

### Bibliographic Data
- http://www.lobid.org/api
- Works of J.R.R. Tolkien : 
<pre>curl -L --header "Accept: text/rdf+n3" http://api.lobid.org/resource?id=HT002189125</pre>

### More SPARQL-Endpoints (some alive):
- http://www.w3.org/wiki/SparqlEndpoints
