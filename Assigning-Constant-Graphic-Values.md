As opposed to creating dynamic, value-dependent mappings with RVL mappings, CSS styles can be used to add constant values. Using CSS with RVL is supported as follows:

Each role that a graphic object plays in the AVM is published as a class attribute to the models (D3-Json) that are generated from the AVM:

`<use xlink:href="svg/symbols.svg#circle" class="svgSymbol linkingDirected_startNode linking_node"></use>`

So, the above SVG entity could be styled with the following CSS to highlight all start nodes (i.e., nodes where a directed link starts to some other node:

`.linkingDirected_startNode { fill: yellow }`

Each graphic also receives a class on the element with the ID `#canvas` to allow for using different styles in different graphics:

`#canvas.myBigNodesGraphic .linking_node { transform:scale(1.5) }`
