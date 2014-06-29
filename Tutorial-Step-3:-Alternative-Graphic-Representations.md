In RVL you do not define the type of graphic representation that you want to build, but you are mapping to graphic relations and graphic attributes. Multiple graphic representations may be capable to render your settings* and the RVL interpreter is expected to pick one.

At this basic state of the prototype two graphics are rendered each time you run the tooling. A second representation is using the d3.js [collapsible tree example](http://localhost:8080/examples/collapsible_tree) instead of the [force directed graph example](http://localhost:8080/examples/force-directed-graph).

If you're still not scared away by the buggy implementation, but want to learn more about the idea of RVL and experiment with your own data, go to [[Step 4|Tutorial Step 4: Mapping your own Data and some more RVL Features]]

*RVL could be extended to specify hints to a preferred graphic rpresentation in future.