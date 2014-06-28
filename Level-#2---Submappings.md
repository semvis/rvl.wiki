- If you move the pointer over the edges, you can observe that also sub-properties of cito:cites have been used in some cases.

- Create a second mapping (in the same file) to distinguish the different properties by color:

<pre>
:PredicateID2Color
      a rvl:PropertyMapping ;
      rvl:sourceProperty rdf:ID ;
      rvl:targetAttribute vg:color_named ;
</pre>

- Have a look at the file containing the example-data: **your-data.ttl** (/org.purl.rvl.example/src/test/resources/tutorial/live/your-data.ttl) to find all properties that are used .

- Since we want explicitly define, what sub-property is mapped by what color (and also because the automatic mapping is not yet implemented ;) ), we need to add a value mapping: 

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

Finally you should have these two mappings:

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

- Save the file and run **UseCaseTutorial** again to generate the [localhost:8080/gen/html](localhost:8080/gen/html).

- GO TO LEVEL 3