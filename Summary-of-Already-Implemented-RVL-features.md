In order to learn about what [features of RVL](http://purl.org/rvl/) have been implemented in the current prototype, look at the mapping examples in the [***rvl-example***](https://github.com/semvis/rvl/tree/builds/unstable/rvl-example/src/test/java/org/purl/rvl/example) module and the test cases in the [***rvl-process***](https://github.com/semvis/rvl/tree/builds/unstable/rvl-process/src/test/java/org/purl/rvl/interpreter/test) project or browse the examples in our [demonstrator](http://purl.org/rvl/demo).
<!--look at the mapping files in the tutorial project especially in the folder "***.../tutorial/templates***". -->

The following presents a (possibly not complete) overview on the implemented features:

### PropertyMapping to Graphic Object-to-Object Relations  ###
- Mapping an rdf:Property to a graphic (Object-to-Object) relation such as "vg:Linking_Directed_Relation"
- Limitations: Property must only be used between resources (like owl:ObjectProperty)

<pre>
:SomeExampleMapping
      a rvl:PropertyMapping ;
      rvl:sourceProperty foaf:knows ;
      rvl:targetObjToObjRelation vg:Linking_Directed_Relation ; 
      .
</pre>

#### Supported Relations ####
- vg: Linking_Directed_Relation
- vg: Linking_Undirected_Relation
- vg: Labeling_Relation
- see for a [complete list](http://141.76.68.42/docu/graphic/index.html#http://purl.org/viso/graphic/Object-to-Object_Relation) of other not yet implemented relations

### PropertyMapping to Graphic Attributes ###
- Mapping any rdf:Property to a graphic attribute such as "vg:color_named". 
 - Limitations: does not yet work without value mapping

#### Supported graphic attributes ####
- vg:color_hsl_lightness
  - Integers from 0-100. Example: "50"^^xsd:int
- vg:color_named
  - Values should become all defined by CSS. For now only vg:Red, vg:Green, ... are supported. Search the [currently used version of VISO/graphic for RVL](https://github.com/janpolowinski/viso-ontology/blob/master/modules/graphic-for-rvl-codegen-old/viso-graphic.ttl) for others
- vg:shape_named
  - E.g. common-shapes:Square, common-shapes:Rhomb, common-shapes:Cross, common-shapes:Star18 ...
  - All named shapes mapped in [ShapeX.java](https://github.com/janpolowinski/rvl/blob/master/org.purl.rvl.tooling.rvl-interpreter/src/main/java/org/purl/rvl/java/viso/graphic/ShapeX.java) to SVG objects from [org.purl.rvl.tooling.d3vis/svg/symbols.svg](https://github.com/janpolowinski/rvl/blob/master/org.purl.rvl.tooling.d3vis/svg/symbols.svg).
  - It is planned to dereferenciate arbitrary SVG files and use them as shapes
  - Limitation: The area of the SVG-shapes cannot be calculated at the moment. This leads to inacurate sizing (square pixels)
- vg:width
  - Pixels as integer 0-100. Example: "75"^^xsd:int

<pre>
:SomeExampleMapping
      a rvl:PropertyMapping ;
      rvl:sourceProperty factbook:internetusers ;
      rvl:targetAttribute vg:color_named ; 
      .
</pre>

### Manual ValueMapping ###

- Manual value mappings are n-to-1-mappings from 1 or more source values to exactly 1 target value:
<pre>
[ a rvl:valueMapping;
   rvl:sourceValue dbpedia:Tom_Baker;
   # rvl:sourceValue "Tom Baker"@en; # optionally more values ...
   rvl:targetValue vg:Green;
].
</pre>

### Automatic ValueMapping ###

- Various automatic value mappings are [[available|List of Automatic Value Mappings]].

### IdentityMapping ###
- IdentityMappings can pass through source data values to the graphic, which is needed to pass through text values (but rarely in other cases):
- Limitations:
  - currently all values are passed to vg:text_value
  - generated text objects will also be labeled, which is probably not desired
- Supported source values: all rdf:Literals (all interpreted as strings)
 - Special source values (beyond current spec):
  - ***_WILL ONLY WORK IN SUBMAPPINGS BY NOW_***
  - ***rvl:label*** - look for other common label properties and use the resource's local name otherwise
  - ***rvl:IDandTypes*** - HACK to display the ID and a list of the resource's types, mainly introduced for debugging purposes
<pre>
:LabelTextIdentityMapping
   a rvl:IdentityMapping ;
   rvl:sourceProperty rdfs:label ;
   rvl:targetAttribute vg:text_value ;
.
</pre>

### Filtering ###
Filtering the data of interest is considered to be a preceeding step and out of the scope of RVL. The following means of filtering are only intended to restrict the application of mappings. Currently statements to be visualized by PropertyMapings can be filtered by their subject as follows using rvl:subjectFilter with a string typed with a ...

- ***rvl:classSelector***
<pre> 
rvl:subjectFilter "owl:Thing"^^rvl:classSelector; 
  - This will filter subjects to instances of owl:Thing.
</pre>

- ***rvl:fslSelector***
<pre> 
rvl:subjectFilter http://www.w3.org/2000/01/rdf-schema#subClassOf::http://purl.org/obo/owl/PO#PO_0025059"^^rvl:fslSelector;
</pre>
 - This will filter subjects to sub-classes of "PO_0025059"
 - Only very simple [FSL](http://www.w3.org/2005/04/fresnel-info/fsl/) like statements as short as the one above allowed so far.
 - Prefixes not yet supported in the expression and as a separator "::" must be used

- ***rvl:sparqlSelector***
 - For more complex filtering demands a SPARQL query can used as a filter.
<pre> 
rvl:subjectFilter " ?s rdfs:subClassOf ?restriction . 
?restriction owl:onProperty amino-acid:hasPolarity . 
?restriction owl:allValuesFrom  amino-acid:Polar . "^^rvl:sparqlSelector; 
</pre>
 -  This will filter subjects to those classes being restricted to "Polar" for all values of "hasPolarity".
 - _Sure, this is a hack ;) and will be changed to work with a statement set._
- General limitations:
 - Not applicable to sub-mappings


### Handling of Class-Level Relations ###
Using rvl:inheritedBy (rvl:passBy not yet implemented) mappings can be extended to cover class-level relations such as rvl:domainRange, owl:someValuesFrom or owl:allValuesFrom.
To allow for a consistent handling of these implicit relations (just like normal properties), currently, an URI is derived from the orginal property following this schema:

* original URI --> \<original URI\>____(\<name of the class restriction\>)

e.g.:

* http://example.com/someProperty --> http://example.com/someProperty____(domain-range)

other values are "class-restriction", "some-values-from", "all-values-from".

As a workaround - as long as we don't provide labels for the generated "properties" - we "decode" the URI to yield a more readable string by replacing "____" by " " (i.e., "4 underscores" by "space").


### Defaults ###
- A text label is automatically added to all graphic object that represent rdfs:Resources unless they already have some text label
- (Graphic) nodes representing identical resources are co-highlighted on hovering the mouse over one of the nodes
- Neighboured nodes (and connectors) are highlighted in the force-directed representation
- Neighboured nodes (and connectors) and the whole path to the root are highlighted in the collapsible-tree representation