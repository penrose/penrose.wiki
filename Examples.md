Here are the main example program pairs that should work together: (written in this format so they can be copied as arguments)

## Simpler examples

* One subset relationship: `runpenrose snap sub/twosets.sub sty/venn_comp.sty`

<p align="center"> <img src="assets/Examples-1b4a5.png" width=300px> </p>

* Two points, one with computed location: `runpenrose snap sub/twopoints.sub sty/twopoints.sty`

<p align="center"> <img src="https://i.imgur.com/QVyBbUm.png" width=200px> </p>

* Point in set relationship: `runpenrose snap sub/venn_comp_pt.sub sty/venn_comp_simple.sty`

<p align="center"> <img src="assets/Examples-2c469.png" width=250px> </p>

* Surjection in abstract style: `runpenrose snap sub/surjection.sub sty/surjection-abstract.sty`
    - NOTE: Due to optimization parameters, this example might converge prematurely. Drag the geometries around with `Autostep` on to break out of local minima and get better results.

<p align="center"> <img src="assets/Examples-f2376.png" width=300px> </p>

## More complex examples

* Subset relationships in Venn diagram style: `runpenrose snap sub/tree.sub sty/venn.sty`

<p align="center"> <img src="assets/Examples-098cd.png" width=300px> </p>

* Subset relationships in tree diagram style: `runpenrose snap sub/tree.sub sty/tree.sty`

<p align="center"> <img src="assets/Examples-ef85b.png" width=300px> </p>

* Continuous map in set theory style: `runpenrose snap sub/continuousmap.sub sty/continuousmap.sty`

<p align="center"> <img src="assets/Examples-266ff.png" width=600px> </p>

* Surjection in Cartesian style: `runpenrose snap sub/cart-test.sub sty/cart-test-pt.sty`

<p align="center"> <img src="assets/Examples-8b931.png" width=300px> </p>

* Surjection in Cartesian style with special point: `runpenrose snap sub/cart-test-pt.sub sty/cart-test-pt.sty`

<p align="center"> <img src="https://i.imgur.com/X9CvAod.png" width=250px> </p>

* Computed surjection: `runpenrose snap sub/surjection_computed.sub sty/surjection_computed.sty`

<p align="center"> <img src="assets/surjection.png" width=300px> </p>

* Computed bijection: `runpenrose snap sub/bijection_computed.sub sty/bijection_computed.sty`

<p align="center"> <img width="300px" alt="image" src="https://user-images.githubusercontent.com/19957447/39818332-a27401b4-536e-11e8-935a-2fe419bcc33a.png"> </p>

* Computed injection: `runpenrose snap sub/injection_computed.sub sty/injection_computed.sty`

<p align="center"> <img width="300px" alt="image" src="https://user-images.githubusercontent.com/19957447/39818434-e6666736-536e-11e8-982b-01d85835efef.png">
</p>

~NOTE: This example only works when all the Arrow parameter annotations are set to `Fix`, due to not yet having a [computational graph](https://github.com/penrose/penrose/issues/65). Specifically, the axes' positions need to be fixed during the optimization so the other parameters can be optimized with respect to the right thing, and the final computed parameters can be computed with respect to the right thing.~

### Libraries

In general, we want to build up Style libraries that work for domains and are not tied to particular Substance programs. So far we have two examples for set theory.

* Any set theory programs should work with `venn.sty` or `tree.sty`.

### In progress

* Upcoming linear algebra diagrams

### Currently not working

* None!

### Deprecated

Pending a port using Alloy:

* Bijection in set theory style: `runpenrose snap sub/bijection.sub sty/bijection.sty`

<p align="center"> <img src="assets/Examples-1d778.png" width=300px> </p>

* Function composition in set theory style: `runpenrose snap sub/composition.sub sty/composition.sty` (slow to optimize)

<p align="center"> <img src="assets/Examples-88e38.png" width=500px> </p>

* Surjection in set theory style: `runpenrose snap sub/surjection.sub sty/surjection.sty`

<p align="center"> <img src="assets/Examples-7d0a3.png" width=300px> </p>

* Injection in set theory style: `runpenrose snap sub/injection.sub sty/injection.sty`

<p align="center"> <img src="assets/Examples-a3a2e.png" width=300px> </p>