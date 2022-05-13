These are all the currently working program triples for our new system. (These are mostly taken from the first sample, though some may not look exactly like the image since they are from old versions of the system.)

A registry of all examples can be found in our repository at `packages/examples/src/registry.json`.

NOTE: If you're wondering why there are so few examples, it's because we recently did a big port of the system from Haskell to Typescript, deprecating all the examples shown in the SIGGRAPH '20 paper. The paths to reproduce those diagrams are archived [here](Paths-for-testing-(paper-submission)). Be warned that they no longer are guaranteed to work on the most recent version of the `master` branch, though most of them should be quite easy to port to Typescript!

* Orthogonal vector example from paper: `penrose linear-algebra-domain/twoVectorsPerp-unsugared.sub linear-algebra-domain/linear-algebra-paper-simple.sty linear-algebra-domain/linear-algebra.dsl`

![image](https://user-images.githubusercontent.com/2762356/99040363-028b5400-2557-11eb-9740-a983e689cc3f.png)

* Two sets with labels: `penrose set-theory-domain/twosets-simple.sub set-theory-domain/venn-small.sty  set-theory-domain/setTheory.dsl`

![image](https://user-images.githubusercontent.com/2762356/99040395-11720680-2557-11eb-8668-85269064f9e3.png)

* Nested: [currently broken due to NaNs] `roger watch nested.sub venn.sty setTheory.dsl`

https://www.dropbox.com/s/mjasajy55b6kozx/Screen%20Shot%202021-02-25%20at%208.12.26%20PM.png?dl=0

* Big set example with circles: `penrose set-theory-domain/tree.sub set-theory-domain/venn.sty set-theory-domain/setTheory.dsl` 

![image](https://user-images.githubusercontent.com/2762356/99040410-16cf5100-2557-11eb-8fe5-f2635e7813e1.png)

* Big set example with tree:`penrose set-theory-domain/tree.sub set-theory-domain/tree.sty set-theory-domain/setTheory.dsl` 

![image](https://user-images.githubusercontent.com/2762356/99040426-1c2c9b80-2557-11eb-90aa-59c6b49738d6.png)

* 3D set example: `penrose set-theory-domain/tree.sub set-theory-domain/venn-3d.sty set-theory-domain/setTheory.dsl`

![image](https://user-images.githubusercontent.com/11740102/100832610-d82e0780-342d-11eb-852f-9452c2d4cda9.png)

* Continuous map: `penrose set-theory-domain/continuousmap.sub set-theory-domain/continuousmap.sty set-theory-domain/setTheory.dsl`

![image](https://user-images.githubusercontent.com/2762356/99040448-251d6d00-2557-11eb-8a39-d11d5e29950d.png)

* Hyperbolic: `penrose hyperbolic-domain/hyperbolic-example-unsugared.sub hyperbolic-domain/PoincareDisk.sty hyperbolic-domain/hyperbolic.dsl`

![image](https://user-images.githubusercontent.com/2762356/93973751-b71cac80-fd42-11ea-9aea-7d65c3277e21.png)

* Geometry (partial): `penrose geometry-domain/pythagorean-theorem-unsugared.sub geometry-domain/euclidean.sty geometry-domain/geometry.dsl`

![image](https://user-images.githubusercontent.com/2762356/99040478-36667980-2557-11eb-8a76-a1c6edf9511a.png)

* Sets (optimizing thru computation): `penrose set-theory-domain/multisets.sub set-theory-domain/venn-comp-test.sty  set-theory-domain/setTheory.dsl`

![image](https://user-images.githubusercontent.com/2762356/94067019-45cd1000-fdbb-11ea-91f4-58772e1df917.png)

* Cross-domain mesh-set example: `penrose mesh-set-domain/DomainInterop-unsugared.sub mesh-set-domain/DomainInterop.sty mesh-set-domain/DomainInterop.dsl`

![image](https://user-images.githubusercontent.com/2762356/99040469-323a5c00-2557-11eb-80ea-ca3226c4b8d1.png)

* Graphs: `roger watch graph-domain/graph1.sub graph-domain/graph-theory.sty graph-domain/graph-theory.dsl`

![image](https://user-images.githubusercontent.com/2762356/109240978-84218d80-77a6-11eb-9c97-c2dbc6f2c74a.png)

## Molecules

Run: `npx roger watch molecules/glutamine.sub molecules/molecules-basic.sty molecules/molecules.dsl`

<img src="https://user-images.githubusercontent.com/77366866/123566172-50d82500-d7bf-11eb-9914-1567ca8b460a.png" height="150">

For more complicated example try `molecules/caffeine.sub`.

<img src="https://user-images.githubusercontent.com/77366866/123566187-5a618d00-d7bf-11eb-9d80-9d2639719402.png" height="150">

Alternative styles:
`molecules/molecules.sty`
`molecules/molecules-elegant.sty`

<img src="https://user-images.githubusercontent.com/77366866/123566214-6ea58a00-d7bf-11eb-839b-ebff16f6611d.png" height="150">

## Logic gates

Run: `npx roger watch logic-circuit-domain/half-adder.sub logic-circuit-domain/distinctive-shape.sty logic-circuit-domain/logic-gates.dsl`

<img src="https://user-images.githubusercontent.com/77366866/123566354-c6dc8c00-d7bf-11eb-8851-dc0b4a62c667.png" height="80">

For more complicated example try `logic-circuit-domain/full-adder.sub`.

<img src="https://user-images.githubusercontent.com/77366866/123566361-ce039a00-d7bf-11eb-9b9d-0bdd78936b55.png" height="170">

## Disjoint tests

* Disjoint rectangles, contained: `roger watch graph-domain/small-graph.sub graph-domain/disjoint-rects.sty graph-domain/graph-theory.dsl`

![image](https://user-images.githubusercontent.com/2762356/114458723-8fd9df80-9bad-11eb-8982-e9356aac4e8a.png)

* Disjoint rectangles, contained within a large canvas (1600x1200): `roger watch graph-domain/small-graph.sub graph-domain/disjoint-rects-large-canvas.sty graph-domain/graph-theory.dsl`

![large canvas](https://user-images.githubusercontent.com/21694516/122610554-d9cbbf80-d04d-11eb-816b-d89443c9aa2c.png)

* Disjoint rectangles, contained within a small canvas (400x300): `roger watch graph-domain/small-graph.sub graph-domain/disjoint-rects-small-canvas.sty graph-domain/graph-theory.dsl`

![small canvas](https://user-images.githubusercontent.com/21694516/122610571-df290a00-d04d-11eb-9790-1c4101943673.png)

* Disjoint rectangles and horizontal lines, contained: `roger watch graph-domain/small-graph.sub graph-domain/disjoint-rect-line-horiz.sty graph-domain/graph-theory.dsl`

![image](https://user-images.githubusercontent.com/2762356/114458715-8c465880-9bad-11eb-94c8-243bcd831916.png)

* Very basic monoidal categories: `roger watch monoidal-category-domain/test.sub monoidal-category-domain/monoidal-test.sty monoidal-category-domain/monoidal-test.dsl`

![image](https://user-images.githubusercontent.com/2762356/114468974-5065c000-9bba-11eb-822c-7567afc2f65f.png)