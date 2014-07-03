### Overview possible combinations of source and target values when performing automatic value mappings ###

![Overview possible combinations of source and target values when performing automatic value mappings](http://141.76.68.42/docu/rvl/files/source_target_vm_combinations_by_som.png)

## Cases by Example ##


### CC (Continuous Range -> Continuous Range) ###

TODO (Should be implemneted and work similar to the mapping below.)

### OC (Ordered Set -> Continuous Range) ###
<pre>
...
rvl:valueMapping [
  a rvl:ValueMapping ;
  rvl:sourceValueOrderedSet (
    ro:LowPriority
    ro:MediumPriority
    ro:HighPriority
    );
  rvl:targetValueInterval [
    a rvl:Interval;
    rvl:lowerBoundIncl "0";
    rvl:upperBoundIncl "100";
    ];
  ]
...
</pre>

Adding <pre> rvl:discretize "true"^^xsd:boolean ; </pre> to the Value mapping will discretize the target values into steps (by default the number of these steps is the number of available source values). 

### OO (Ordered Set -> Ordered Set or List) ###

<pre>
...
rvl:valueMapping [
   a rvl:ValueMapping ;
   rvl:sourceValueOrderedSet (
        cito:confirms
        cito:cites 
        cito:critiques
        );
   rvl:targetValueList (
        vg:Green
        vg:Yellow
        vg:Red
        );
  ]
...
</pre>

### Reusing Value mappings ###
Value mapping can be defined as blank nodes (as above) or given their own identity for reuse:

<pre>
:SomeMapping
      ....
      rvl:valueMapping :Polar_to_CircleP ;
      .         

:Polar_to_CircleP
      a rvl:ValueMapping ;
      rvl:sourceValue amino-acid:Polar ;
      rvl:targetValue common-shapes:CircleP; 
      .
</pre>
