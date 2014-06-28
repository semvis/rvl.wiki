In order to learn about what features of RVL have been implemented in the current prototype, look at the mapping files in the example project, especially in the folder "***.../tutorial/templates***".

The following presents an incomplete overview on these features (WIP):
- Mapping an rdf:Property to a graphic (Object-to-Object) relation such as "vg:Linking_Directed_Relation"
 - Limitations: Property must only be used between resources (like owl:ObjectProperty)
<pre>
:SomeExampleMapping
      a rvl:PropertyMapping ;
      rvl:sourceProperty foaf:knows ;
      rvl:targetObjToObjRelation vg:Linking_Directed_Relation ; 
      .
</pre>

- Mapping any rdf:Property to a graphic attribute such as "vg:color_named". 
 - Limitations: does not yet work without value mapping
 - Supported graphic attributes: vg:color_named, vg:shape_named, vg:color_hsl_lightness, vg:width
<pre>
:SomeExampleMapping
      a rvl:PropertyMapping ;
      rvl:sourceProperty factbook:internetusers ;
      rvl:targetAttribute vg:color_named ; 
      .
</pre>

- Manual value mappings (1-1-mapping from source-to-target-value) can be defined as follows:
<pre>
[ a rvl:valueMapping;
  rvl:sourceValue ro:Requirement;
  rvl:targetValue vg:Containment_Relation;
].
</pre>

### Defaults ###
- A text label is automatically added to all graphic object that represent rdfs:Resources unless they already have some text label



 