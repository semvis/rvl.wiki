Since the RVL-Tooling is in a prototypical state, you need various software to visualize data with RVL. However, everything you need is bundled in this virtual machine :)

At the left side you find icons for the software we need, all programs should already be started.  

1. **Eclipse** - to write RVL mappings and trigger the RVL-Tooling
2. **Firefox** - a browser to watch the generated D3 graphic.
3. **TopBraid Composer** - (optional) an ontology editor for editing RVL-mappings - in case you prefer graphical editing (this will also give you some guidance).

#### Step #1 - Build a simple visualization using the on-board example data on documents and citations:

- Open the file /org.purl.rvl.example/src/test/resources/tutorial/live/your-mappings.ttl in a text editor (it should already be opened in Eclipse).

Visualizing data with [RVL](http://www-st.inf.tu-dresden.de/semvis/blog/?p=190) basically means creating declarative mappings from relations in the source data to graphic relations (e.g "Linking" or attributes like "color" and "shape"), which are defined in the [VISO Ontology](http://www-st.inf.tu-dresden.de/semvis/blog/?p=28). Let's assume we want to map the property "cito:cites" (pointing from one document to another) to  the graphic relation "Linking".

- The file your-mappings.ttl is a template of an rvl mapping file, already containing some useful namespace declarations that you might need. Remember to add a prefix-declaration for all new prefixes that you use. E.g., in this case make sure that the file contains the namespace for the Citation Typing Ontology (CiTO):

`@prefix cito:  <http://purl.org/spar/cito/> .`

- Copy the following code to add a Property-Mapping from "cito:cites" to "viso-graphic:Linking_Directed_Relation":

<pre>
:Cites2Linking
    a rvl:PropertyMapping ;
    rvl:sourceProperty cito:cites ;
    rvl:targetObjToObjRelation vg:Linking_Directed_Relation ;
    .
</pre>

- Save your changes.

- Execute the (Test) class **UseCaseTutorial** ("org.purl.rvl.example/src/test/java/org/purl/rvl/example/UseCaseTutorial.java") to interpret the mapping with the RVL-tooling and generate a concrete graphic via d3.js:

- Open the generated graphic by (re)loading the page [localhost:8080/gen/html](localhost:8080/gen/html) in Firefox.

You should see a set of circles labeled with the name of documents connected via arrows to represent the (directed) citation relation between the documents.

GO TO LEVEL 2!

***

_This tutorial was created for a workshop on RVL and will sometimes refer to the tooling environment provided as a virtual machine for this workshop._