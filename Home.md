Welcome to the Penrose wiki!

Here are the main example program pairs that should work together: (written in this format so they can be copied as arguments)

* Subset relationships in Venn diagram style: `sub/tree.sub sty/venn.sty`
* Subset relationships in tree diagram style: `sub/tree.sub sty/tree.sty`
* One subset relationship: `sub/twosets.sub sty/venn_comp.sty`
* Bijection in set theory style: `sub/bijection.sub sty/bijection.sty`
* Surjection in set theory style: `sub/surjection.sub sty/surjection.sty`
* Two points, one with computed location: `sub/twopoints.sub sty/twopoints.sty`
* Function composition in set theory style: `sub/composition.sub sty/composition.sty` (slow to optimize)
* Surjection in Cartesian style: `sub/cart-test.sub sty/cart-test-pt.sty`
* Surjection in Cartesian style with special point: `sub/cart-test-pt.sub sty/cart-test-pt.sty`

In general, we want to build up Style libraries that work for domains and are not tied to particular Substance programs. So far we have two examples for set theory.

* Any set theory programs should work with `venn.sty` or `tree.sty`.

Currently not working:

* Surjection in abstract style: `sub/surjection.sub sty/surjection-abstract.sty` (optimization, no shapes)
* Continuous map in set theory style: `sub/continuousmap.sub sty/continuousmap.sty` (optimization NaN)
* Point in set relationship: `sub/venn_comp_pt.sub sty/venn_comp_simple.sty` (Style parser)
* Injection in set theory style: `sub/injection.sub sty/injection.sty` (Substance parser)

TODO: add pictures?