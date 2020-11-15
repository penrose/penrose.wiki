The system currently supports 12 kinds of shapes: anchor points, circles, ellipses, arrows, curves, lines, rectangles, squares, parallelograms, images, text, and arcs.

You can find all the shapes' definitions in Haskell in `ShapeDef.hs`.

Note that some of the shape definitions have been changed to use vector properties, so the images may not be accurate; the text is the most up-to-date version.

All `Vector`s are 2D vectors.

<!-- Some things to document for each shape: -->
<!-- * concrete example of making the particular shape in Style, and what it looks like when rendered -->
<!-- * the meaning of each property -->
<!-- * important settings for each shape (e.g. setting an arc to a right angle) and which ones might override other ones -->
<!-- * its base properties or multiple sets of base properties -->
<!-- * its derived properties, and the relationship between its base/derived properties -->
<!-- * how to optimize float parameters of a shape -->
<!-- * how to sample its properties -->
<!-- * any degenerate/edge cases not handled by the shape renderer -->

## Anchor point

- location : vector
- name : string

## Circle

![image](assets/circle.png)

- center : vector
- r : float
- strokeWidth : float
- strokeStyle : string
- strokeColor : color
- color : color
- name : string

## Ellipse

![image](assets/ellipse.png)

- center : vector
- rx : float
- ry : float
- rotation : float
- strokeWidth : float
- strokeStyle : string
- strokeColor : color
- color : color
- name : string

## Text

![image](assets/text.png)

- center : vector
- center : vector
- w : float
- h : float
- fontSize : string ("12pt")
- color : color
- name : string

## Arrow

- start : vector
- end : vector
- thickness : float
- style : string 
- color : color
- name : string
- rotation : float
- arrowheadStyle : string ("arrowhead-1", "arrowhead-2")
- arrowheadSize : float

## Curve

- path : ptlist (computed)
- polyline : ptlist (computed)
- polygon : polygon (computed)
- pathData : pathdata
- strokeWidth : float
- style : string
- effect : string
- fill : color
- color : color
- leftArrowhead : bool
- rightArrowhead : bool
- arrowheadStyle : string
- arrowheadSize : float
- name : string

## Line

- start : vector
- end : vector
- thickness : float
- leftArrowhead : bool
- rightArrowhead : bool
- arrowheadStyle : string
- arrowheadSize : float
- color : color
- style : string
- stroke : string
- name : string

## Rectangle

![image](assets/rectangle.png)

- center : vector
- w : float
- h : float
- rotation : float
- color : color
- strokeWidth : float
- style : string
- strokeColor : color
- strokeStyle : string
- name : string

## Square

![image](assets/square.png)

- center : vector
- side : float
- rotation : float
- color : color
- strokeWidth : float
- style : string
- strokeColor : color
- strokeStyle : string
- name : string

## Parallelogram

- center : vector
- lengthX : float
- lengthY : float
- angle : float
- rotation : float
- color : color
- stroke-style : string
- stroke-color : color
- name : string

## Image

![image](assets/image.png)

- center : vector
- w : float
- h : float
- rotation : float
- opacity : float
- style : string
- stroke : string
- path : string
- name : string

## Arc

- x : float
- y : float
- r : float
- size : float
- lengthX : float
- lengthY : float
- angle :float
- rotation : float
- isRight : bool
- strokeWidth : float
- strokeColor : color
- fillColor : color
- leftArrowhead : bool
- rightArrowhead : bool
- arrowheadStyle : string
- arrowheadSize : float
- name : string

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

# TODO

- Generate docs automatically from Shapes.hs or list of tsx files
- Document how properties are initialized or sampled (per type and per specific shape)
- Document string enum types (e.g. strokeType)
- Document how properties depend on each other (e.g. are computed and should not be set by user)
- Document the shapes that support transforms
- Document any other inline comments (e.g. `(x, y)` refer to the center of a shape and not its corner)
- Document objectives, constraints, computations, and their types
- Add autocomplete for properties and their types, as well as functions and their types, to IDE for composing a Style program
