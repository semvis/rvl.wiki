In order to learn about what features of RVL have been implemented in the current prototype, look at the mapping files in the example project, especially in the folder "***.../tutorial/templates***".

The following presents an incomplete overview on these features (WIP):
- Mapping an rdf:Property to a graphic (Object-to-Object) relation such as "vg:Linking_Directed_Relation"
 - Limitations: Property must only be used between resources (like owl:ObjectProperty)
<pre>
:SomeExampleMapping
      a rvl:PropertyMapping ;
      rvl:sourceProperty <SOME_PROPERTY_URI> ;
      rvl:targetObjToObjRelation vg:Linking_Directed_Relation ; 
      .
</pre>

- Mapping any rdf:Property to a graphic (Object-to-Object) relation such as "vg:Linking_Directed_Relation". 
 - Limitations: does not yet work without value mappings
 - Supported graphic attributes: vg:color_named, vg:shape_named, vg:color_hsl_lightness, vg:width
<pre>
:SomeExampleMapping
      a rvl:PropertyMapping ;
      rvl:sourceProperty <SOME_PROPERTY_URI> ;
      rvl:targetAttribute vg:color_named ; 
      .
</pre>

### Defaults ###
- A text label is automatically added to all graphic object that represent rdfs:Resources unless they already have some text label



 