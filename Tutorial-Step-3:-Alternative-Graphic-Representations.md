In RVL you do not define the type of graphic representation that you want to build, but you are mapping to graphic relations and graphic attributes. Multiple graphic representations may be capable to render your settings* and the RVL interpreter is expected to pick one.

At this basic state of the prototype two graphics are rendered each time you run the tooling. A second representation is using the d3.js [collapsible tree example](localhost:8080/examples/collapsible_tree) instead of the [force directed graph example](localhost:8080/examples/force-directed-graph).

*RVL could be extended to specify hints to a preferred graphic rpresentation in future.