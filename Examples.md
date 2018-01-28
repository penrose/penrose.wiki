Here are the main example program pairs that should work together: (written in this format so they can be copied as arguments)

* Subset relationships in Venn diagram style: `sub/tree.sub sty/venn.sty`

<center> <img src="assets/Examples-098cd.png" width=300px> </center>

* Subset relationships in tree diagram style: `sub/tree.sub sty/tree.sty`

<center> <img src="assets/Examples-ef85b.png" width=300px> </center>

* One subset relationship: `sub/twosets.sub sty/venn_comp.sty`

<center> <img src="assets/Examples-1b4a5.png" width=300px> </center>

* Bijection in set theory style: `sub/bijection.sub sty/bijection.sty`

<center> <img src="assets/Examples-1d778.png" width=300px> </center>

* Continuous map in set theory style: `sub/continuousmap.sub sty/continuousmap.sty`


<center> <img src="assets/Examples-266ff.png" width=600px> </center>

* Two points, one with computed location: `sub/twopoints.sub sty/twopoints.sty`

<center> <img src="assets/Examples-a5e32.png" width=200px> </center>

* Function composition in set theory style: `sub/composition.sub sty/composition.sty` (slow to optimize)

<center> <img src="assets/Examples-88e38.png" width=500px> </center>

* Surjection in set theory style: `sub/surjection.sub sty/surjection.sty`

<center> <img src="assets/Examples-7d0a3.png" width=300px> </center>

* Surjection in abstract style: `sub/surjection.sub sty/surjection-abstract.sty`
    - NOTE: Due to optimization parameters, this example might converge prematurely. Drag the geometries around with `Autostep` on to break out of local minima and get better results.

<center> <img src="assets/Examples-f2376.png" width=300px> </center>

* Surjection in Cartesian style: `sub/cart-test.sub sty/cart-test-pt.sty`

<center> <img src="assets/Examples-8b931.png" width=300px> </center>

* Surjection in Cartesian style with special point: `sub/cart-test-pt.sub sty/cart-test-pt.sty`

<center> <img src="assets/Examples-2f4bf.png" width=250px> </center>

* Point in set relationship: `sub/venn_comp_pt.sub sty/venn_comp_simple.sty`

<center> <img src="assets/Examples-2c469.png" width=250px> </center>

* Injection in set theory style: `sub/injection.sub sty/injection.sty`

<center> <img src="assets/Examples-a3a2e.png" width=300px> </center>

### Libraries

In general, we want to build up Style libraries that work for domains and are not tied to particular Substance programs. So far we have two examples for set theory.

* Any set theory programs should work with `venn.sty` or `tree.sty`.

### Currently not working

- Due to optimization parameters
