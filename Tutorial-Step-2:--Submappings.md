- If you move the pointer over the edges, you can observe that also sub-properties of cito:cites have been used in some cases (showing the tooltip may take a second).

- Create a second mapping (in the same file) to distinguish the different properties by color:

<pre>
:PredicateID2Color
      a rvl:PropertyMapping ;
      rvl:sourceProperty rdf:ID ;
      rvl:targetAttribute vg:color_named ;
</pre>

- Don't yet run the interpreter. Since we want to explicitly map each sub-property to a color, we need to add a value mapping. Have a look at the file containing the example-data: **your-data.ttl** (/org.purl.rvl.tutorial/src/test/resources/tutorial/live/your-data.ttl) to find the exact properties that are used.

<pre>
:PredicateID2Color
      a rvl:PropertyMapping ;
      rvl:sourceProperty rdf:ID ;
      rvl:targetAttribute vg:color_named ;
      rvl:valueMapping [
        rvl:sourceValueOrderedSet (
            cito:confirms cito:cites cito:critiques
        );
        rvl:targetValueList (
            vg:Green vg:Yellow vg:Red
        );
      ].
</pre>

- In order to refine the first mapping with our color mapping, add a sub-mapping relation on the connectors created in the first mapping:

<pre>
:Cites2Linking
      a rvl:PropertyMapping ;
      rvl:sourceProperty cito:cites ;
      rvl:targetObjToObjRelation vg:Linking_Directed_Relation ;
      rvl:subMapping [
        rvl:subMapping-onRole vg:linking_connector;
        rvl:subMapping-onTriplePart rdf:predicate;
        rvl:subMapping-mapping :PredicateID2Color;
      ].
</pre>

Finally, you should end up with exactly these two mappings:

<pre>
:Cites2Linking
      a rvl:PropertyMapping ;
      rvl:sourceProperty cito:cites ;
      rvl:targetObjToObjRelation vg:Linking_Directed_Relation ;
      rvl:subMapping [
        rvl:subMapping-onRole vg:linking_connector;
        rvl:subMapping-onTriplePart rdf:predicate;
        rvl:subMapping-mapping :PredicateID2Color;
      ].

:PredicateID2Color
      a rvl:PropertyMapping ;
      rvl:sourceProperty rdf:ID ;
      rvl:targetAttribute vg:color_named ;
      rvl:valueMapping [
        rvl:sourceValueOrderedSet (
            cito:confirms cito:cites cito:critiques
        );
        rvl:targetValueList (
            vg:Green vg:Yellow vg:Red
        );
      ].
</pre>

- Save the file and run **RunInterpreterGraph** again to generate the [localhost:8080/gen/html](http://localhost:8080/gen/html).

- Go to [[Step 3|Tutorial Step 3: Alternative Graphic Representations]] to watch your mappings rendered as a different type of graphic.