# TODO

Euclidean
- [ ] Calculate angle bisector
- [ ] Clean up code with 2-tuples
- [ ] Draw bisector angle mark
- [ ] Labels

# Motivation

* 3 different styles that give insight into the math
* Broadly accessible and useful domain
* Deeply linked to the history and origins of math (Euclid's axioms and parallel postulate) as well as the meaning of math (Hilbert on abstraction)
* Lots of comparison libraries for evaluation
* Can deploy the domain, e.g. to create the illustrated Euclid's elements
* Makes for a great teaser figure

# Design

![image](https://user-images.githubusercontent.com/2762356/57315494-b0e04e80-70c1-11e9-9508-0ca72a75345b.png)
![image](https://user-images.githubusercontent.com/2762356/57315508-b9d12000-70c1-11e9-8273-2e9d76e193a4.png)

# Examples

Domain files: https://github.com/penrose/penrose/tree/geometry/src/geometry-domain

## Euclidean style

`runpenrose geometry-domain/teaser.sub geometry-domain/euclidean.sty geometry-domain/geometry.dsl`

![image](https://user-images.githubusercontent.com/2762356/57315322-5646f280-70c1-11e9-8494-7ac326f97857.png)
![image](https://user-images.githubusercontent.com/2762356/57315333-5fd05a80-70c1-11e9-97a6-344694751f4f.png)

## Spherical style

`runpenrose geometry-domain/teaser.sub geometry-domain/spherical.sty geometry-domain/geometry.dsl`

[see here](https://docs.google.com/presentation/d/1qcnKilkibXjoAf2nnjXkpMCPwx5eJ_YCfmoWjhQUCiA/edit#slide=id.g5a0581b6a5_0_102)

## Hyperbolic style

TODO

# Implementation

![image](https://user-images.githubusercontent.com/2762356/58449995-d5788680-80c1-11e9-8375-f19ad2e83fc5.png)

# Notes

http://www.cs.cmu.edu/~kmcrane/Projects/Other/ConformalGeometryOfSimplicialSurfaces.pdf (Figure 15)
ftp://ftp.math.tu-berlin.de/pub/Lehre/GeometryI/WS07/geometry1_ws07.pdf
https://pen-rose.slack.com/archives/C2EV1PHUH/p1530381342000010
https://pen-rose.slack.com/archives/C2EV1PHUH/p1530625935000426

# Related work

https://en.wikipedia.org/wiki/Absolute_geometry
http://poincare.matf.bg.ac.rs/~janicic/papers/2010-jar-gclc.pdf
http://poincare.matf.bg.ac.rs/~janicic//gclc/
http://www.eukleides.org/circle.html
https://www.c82.net/euclid/book1/
http://euclid.js.org/parse.html
https://rabbitear.org/docs/math.php
http://www.anandthakker.net/