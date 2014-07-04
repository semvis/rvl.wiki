### Overview possible combinations of source and target values when performing automatic value mappings ###

![Overview possible combinations of source and target values when performing automatic value mappings](http://141.76.68.42/docu/rvl/files/source_target_vm_combinations_by_som.png)

## Cases by Example ##


### CC (Quantitative continuous range -> Quantitative continuous range) ###
- Note: There seems to be a bug when setting lowerBoundIncl
<pre>
...
rvl:valueMapping [
        a rvl:ValueMapping ;
		rvl:sourceValueInterval [
			a rvl:Interval;
			rvl:upperBoundIncl "1000";
			rvl:lowerBoundIncl "0";
		];
        rvl:targetValueInterval [
        	a rvl:Interval;
        	rvl:upperBoundIncl "130";
        	rvl:lowerBoundIncl "30";
        ];
      ];
...
</pre>

### CO (Quantitative continuous range -> Ordinal List) ###
<pre>
...
rvl:valueMapping [
        a rvl:ValueMapping ;
		rvl:sourceValueInterval [
			a rvl:Interval;
			rvl:upperBoundIncl "1000";
			rvl:lowerBoundIncl "0";
		];
		rvl:targetValueList (
			vg:Red vg:Orange vg:Yellow
		);
      ];
...
</pre>

- Add `rvl:invertOrderOfTargetValues "true"^^xsd:boolean;` to the value mapping in order to flip the target value list. 
- You may also use literals as target values: `rvl:targetValueList ( "0"^^xsd:float "50"^^xsd:float "100"^^xsd:float );`





### OC (Ordinal ordered set -> Quantitative continuous range) ###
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
  ];
...
</pre>

Adding <pre> rvl:discretize "true"^^xsd:boolean ; </pre> to the Value mapping will discretize the target values into steps (by default the number of these steps is the number of available source values). 

### OO (Ordinal ordered set -> Ordinal ordered set or list) ###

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
