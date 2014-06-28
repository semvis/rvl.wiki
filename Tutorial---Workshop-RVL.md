_This tutorial was created for a workshop on RVL and will sometimes refer to the tooling environment provided as a virtual machine for this workshop._

***

Since the RVL-Tooling is in a prototypical state, you need various software to visualize data with RVL. However, everything you need is bundled in this virtual machine :)

At the left side you find icons for the software we need, all programs should already be started.  

1. **Eclipse** - to write RVL mappings and trigger the RVL-Tooling
2. **Firefox** - a browser to watch the generated D3 graphic.
3. **TopBraid Composer** - (optional) an ontology editor for editing RVL-mappings - in case you prefer graphical editing (this will also give you some guidance).

#### Build a simple visualization using the on-board example data on documents and citations:

1. Open the file /org.purl.rvl.example/src/test/resources/tutorial/live/your-mappings.ttl in a text editor (if not already open in Eclipse).

Visualizing data with RVL basically means creating declarative mappings from relations in the source data to graphic relations (e.g "Linking" or attributes like "color" and "shape"). Let's assume we want to map the property "cito:cites" (pointing from one document to another) to  the graphic relation "Linking".

2. The file your-mappings.ttl is a template of an rvl mapping file, already containing some useful namespace declarations that you might need. Remember to add a prefix-declaration for all new prefixes that you use. E.g., in this case make sure that the file contains the namespace for the Citation Typing Ontology (CiTO):

<pre>@prefix factbook: <http://wifo5-04.informatik.uni-mannheim.de/factbook/ns#> .</pre>

2. Copy the follwoing code to add a Property-Mapping for mapping the property "cito:cites" to "viso-graphic:Linking_Directed_Relation":

<pre>
:Cites2Linking
    a rvl:PropertyMapping ;
    rvl:sourceProperty cito:cites ;
    rvl:targetObjToObjRelation vg:Linking_Directed_Relation ;
    .
</pre>






which should already be defined in the template we are using. Now copy the following Code to the mapping file to create a Property-Mapping from "factbook:landboundary" to the graphic relation "vg:Linking_Directed_Relation", which is defined in the VISO-Graphic ontology.

:SomeExampleMapping
      a rvl:PropertyMapping ;
      rvl:sourceProperty factbook:landboundary ;
      rvl:targetObjToObjRelation vg:Linking_Directed_Relation ; 
      .

After saving your changes run the RVL-Tooling to interpret the mapping and generate a concrete graphic via d3.js: Execute the (Test) class "UseCaseTutorial" ("org.purl.rvl.example/src/test/java/org/purl/rvl/example/UseCaseTutorial.java").

- Open the generated graphic by (re)loading the page localhost:8080/gen/html in Firefox.


