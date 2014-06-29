In a first step, we will build a simple visualization using the on-board example data on documents and citations:

- Open the file /src/test/resources/tutorial/live/your-mappings.ttl from the tutorial project in a text editor (it should already be opened in Eclipse).

Visualizing data with [RVL](http://www-st.inf.tu-dresden.de/semvis/blog/?p=190) basically means creating declarative mappings from relations in the source data to graphic relations (e.g "Linking" or attributes like "color" and "shape"), which are defined in the graphic module of the [VISO Ontology](http://www-st.inf.tu-dresden.de/semvis/blog/?p=28) (prefix: "vg:"). Let's assume we want to map the property "cito:cites" (pointing from one document to another) to the graphic relation "Linking".

- The file ***your-mappings.ttl*** is a template of an rvl mapping file, already containing some useful namespace declarations that you might need. Remember to add a declaration for all new prefixes that you use. E.g., in this case make sure that the file contains the namespace for the Citation Typing Ontology (CiTO):

`@prefix cito:  <http://purl.org/spar/cito/> .`

- Copy the following code to add a Property-Mapping from "cito:cites" to "vg:Linking_Directed_Relation":

<pre>
:Cites2Linking
    a rvl:PropertyMapping ;
    rvl:sourceProperty cito:cites ;
    rvl:targetObjToObjRelation vg:Linking_Directed_Relation ;
    .
</pre>

- Save your changes.

- Execute the (Test) class **RunInterpreterGraph** ("src/test/java/org/purl/rvl/example/RunInterpreterGraph.java") to interpret the mapping and generate a concrete graphic:

- Open the generated graphic by (re)loading the page [localhost:8080/gen/html](http://localhost:8080/gen/html) in Firefox.

You should see a set of circles labeled with the name of documents connected via arrows to represent the (directed) citation relation between the documents.

Go to [[LEVEL 2|Tutorial Step 2:  Submappings]] to learn how to add more details using sub-mappings!