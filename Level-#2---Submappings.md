- If you move the pointer over the edges, you can observe that also sub-properties of cito:cites have been used in some cases.

- Let’s add another mapping to distinguish the different properties by color. We realize this with a sub-mapping attached to the first mapping:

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