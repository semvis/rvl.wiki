The following figure gives an overview possible combinations of source and target values when performing automatic value mappings:

![Overview of possible combinations of source and target values when performing automatic value mappings](http://141.76.68.42/docu/rvl/files/source_target_vm_combinations_by_som.png)

## Cases by Example ##
Note that these examples do not cover all cases from the matrix, but are limited to the implemented cases and exclude some unlikely cases, where information is unnecessarily lost.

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

### CO (Quantitative continuous range -> Ordinal list) ###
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

Target values are automatically discretized into n steps (by default n is the number of available source values).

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

### UC (Nominal unordered set -> Continuous range) ###

<pre>
...
rvl:valueMapping [
        a rvl:ValueMapping ;
		rvl:sourceValue rexd:Travel;
		rvl:sourceValue	rexd:Sci-Fi;
		rvl:sourceValue	rexd:Science;
		rvl:targetValueInterval [
        	a rvl:Interval;
        	rvl:upperBoundIncl "100";
        	rvl:lowerBoundIncl "0";
        ];
      ];
...
</pre>

### UU (Nominal unordered set -> Nominal unordered set) ###

<pre>
...
rvl:valueMapping [
        a rvl:ValueMapping ;
		rvl:sourceValue rexd:World;
		rvl:sourceValue "World";
		rvl:sourceValue "World"^^xsd:string;
		rvl:sourceValue "World"@en;
		rvl:sourceValue "World"@en-us;
		
		rvl:targetValue vg:Yellow;
		rvl:targetValue vg:Green;
		rvl:targetValue vg:Orange;
		rvl:targetValue vg:Blue;
		rvl:targetValue vg:DarkRed;
		rvl:targetValue vg:Red;
		rvl:targetValue vg:Purple;
		rvl:targetValue vg:LightYellow;
      ];
...
</pre>
- Both resources and literals can be source values.
- There have to be at least as much source as target values. 

### Further settings for automatic value mappings ###
<pre> rvl:invertOrderOfTargetValues</pre> 
- switches the order of target values, given that they are ordered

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
