This is an incomplete list of the objectives, constraints, and computations available to call in Style. 

The current list of objectives and constraints can be found in `penrose-web/src/contrib/Constraints.ts` (in the dictionaries `objDict` and `constrDict`, respectively). 

The current list of functions can be found in `penrose-web/src/contrib/Functions.ts`, in the dictionary `compDict`.

Any function added to any of the dictionaries is available to call in Style by its name.

<!-- TODO: Write about the types, etc needed. -->

# Objectives

- `near`
- `center`
- `centerX`
- `centerLabel`
- `centerArrow`
- `repel` (`(*) repelWeight . repel`)
- `nearHead`
- `topRightOf`
- `nearEndVert`
- `nearEndHoriz`
- `topLeftOf`
- `above`
- `equal`
- `distBetween`
- `sameCenter`
- `nearT`
- `boundaryIntersect`
- `containsPoly`
- `disjointPoly`
- `containsPolyPad`
- `disjointPolyPad`
- `padding`
- `containAndTangent`
- `disjointAndTangent`
- `containsPolyOfs`
- `disjointPolyOfs`
- `polyOnCanvas`
- `maximumSize`
- `minimumSize`
- `sameSize`
- `smaller`
- `atPoint`
- `atPoint2`
- `nearPoint`
- `nearPoint2`
- `alignAlong`
- `orderAlong`
- `labelDisjoint`

# Constraints

- `at`
- `contains`
- `sameHeight`
- `nearHead`
- `smallerThan`
- `minSize`
- `maxSize`
- `outsideOf`
- `overlapping`
- `disjoint`
- `inRange` `((*) indivConstrWeight . inRange')`
- `lessThan`
- `lessThanSq`
- `onCanvas`
- `unit`
- `equal`
- `hasNorm`
- `pointOn`
- `hasLorenzNorm`
- `atDist`
- `labelDisjoint`
- `perpendicular`

# Computations

Computation functions can be used inside constraints or objectives.

- `rgba`
- `hsva`
- `cos`
- `sin`
- `len`
- `sampleColor`
