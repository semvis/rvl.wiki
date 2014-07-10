<pre>
@prefix :            &lt;http://purl.org/viso/example/amino-acids/> .
@prefix amino-acid:  &lt;http://www.co-ode.org/ontologies/amino-acid/2006/05/18/amino-acid.owl#> .
@prefix bio:         &lt;http://purl.org/viso/addon/shapes/bio/> .
@prefix rvl:         &lt;http://purl.org/rvl/> .
@prefix vg:          &lt;http://purl.org/viso/graphic/> .
...

:SideChainStructure2Shape
      a rvl:PropertyMapping ;
      rvl:sourceProperty amino-acid:hasSideChainStructure ;
      rvl:inheritedBy owl:allValuesFrom ;
      rvl:targetAttribute
              vg:shape_named ;
      rvl:valueMapping :Aromatic_to_Shape2 , :Aliphatic_to_Shape1 .

:Aliphatic_to_Shape1
      a rvl:ValueMapping ;
      rvl:sourceValue amino-acid:Aliphatic ;
      rvl:targetValue bio:Aliphatic_Shape .

:Aromatic_to_Shape2
      a rvl:ValueMapping ;
      rvl:sourceValue amino-acid:Aromatic ;
      rvl:targetValue bio:Aromatic_Shape .
</pre>