In the future, this page will contain info on reproducing example diagrams in the graph domain and on how to use graph-based layout for domains in general. 

# Info

Branch: https://github.com/penrose/penrose/pull/new/graph-layout

Issue: https://github.com/penrose/penrose/issues/319

Progress: [Element/Sub/Sty files](https://github.com/penrose/penrose/tree/paper-example/src/comp-graph-domain)

## Graph layout using a plugin

The plugin is [Dagre](https://github.com/dagrejs/dagre/wiki#using-dagre).

Command: `runpenrose comp-graph-domain/paper-example-graph.sub comp-graph-domain/comp-graph-plugin.sty comp-graph-domain/comp-graph.dsl`

Substance programs
* `paper-example-graph.sub`
* `dagre-simple.sub`
* `dagre-example-graph.sub`

## Pure Penrose graph layout

Command: `runpenrose comp-graph-domain/paper-example-graph.sub comp-graph-domain/comp-graph.sty comp-graph-domain/comp-graph.dsl`

(Note: this is NOT `graph-theory-domain`, which is tracking something else that I don't remember)

Currently goes offscreen

![](https://user-images.githubusercontent.com/2762356/60191863-d5b39100-97e9-11e9-906c-c0b87936b9a5.png)