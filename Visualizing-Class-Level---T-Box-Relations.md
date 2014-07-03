Visualizing instance data the following mapping is sufficient to visualize the developsFrom relation:

<pre>
:SomeClassLevelMapping
      a rvl:PropertyMapping ;
      rvl:sourceProperty obo-owl:develops_from ;
      rvl:targetObjToObjRelation vg:Linking_Directed_Relation ;
      .
</pre>

However, when you want to use your mapping also to visualize relations between classes, you need to extend it like this using ***rvl:inheritedBy***:

<pre>
:SomeClassLevelMapping
      a rvl:PropertyMapping ;
      rvl:sourceProperty obo-owl:develops_from ;
      rvl:inheritedBy owl:someValuesFrom;
      rvl:targetObjToObjRelation vg:Linking_Directed_Relation ;
      .
</pre>

The following values are currently supported for ***rvl:inheritedBy***:
* owl:someValuesFrom
* owl:allValuesFrom
* rvl:tBoxRelation



