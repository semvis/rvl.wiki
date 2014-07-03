### Overview possible combinations of source and target values when performing automatic value mappings ###

![Overview possible combinations of source and target values when performing automatic value mappings](http://141.76.68.42/docu/rvl/files/source_target_vm_combinations_by_som.png)

## Cases by Example ##

### CC (Continuous -> Continuous) ###

### OO (Ordered Set -> Ordered Set or List) ###
<pre>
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
</pre>

### Reusing Valiue mappings ###
Value mapping can be defined as blank nodes (as above) or given their own identity for reuse:

</pre>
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
