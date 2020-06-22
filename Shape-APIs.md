# General overview

See `ShapeDef` for all the shapes' definitions.

Some things to document for each shape:
* concrete example of making the particular shape in Style, and what it looks like when rendered
* the meaning of each property
* important settings for each shape (e.g. setting an arc to a right angle) and which ones might override other ones
* its base properties or multiple sets of base properties
* its derived properties, and the relationship between its base/derived properties
* how to optimize float parameters of a shape
* how to sample its properties
* any degenerate/edge cases not handled by the shape renderer

# Shapes

The system currently supports 13 kinds of shapes: anchor points, circles, ellipses, arrows, braces, curves, lines, rectangles, squares, parallelograms, images, text, and arcs.

It also supports shapes with transforms (TODO: document these).

## Anchor point

- location : point
- name : string

## Circle

- x : float
- y : float
- r : float
- strokeWidth : float
- style : string
- strokeStyle : string
- strokeColor : color
- color : color
- name : string

## Ellipse

- x : float
- y : float
- rx : float
- ry : float
- rotation : float
- strokeWidth : float
- style : string
- strokeStyle : string
- strokeColor : color
- color : color
- name : string

## Text

- x : float
- y : float
- w : float
- h : float
- fontSize : string ("12pt")
- polygon : polygon (computed)
- style : string
- stroke : string
- color : color
- name : string

## Arrow

- startX : float
- startY : float
- endX : float
- endY : float
- thickness : float
- style : string
- color : color
- name : string
- rotation : float
- arrowheadStyle : string
- arrowheadSize : float

## Brace

- startX : float
- startY : float
- endX : float
- endY : float
- color : color
- thickness : float
- name : string

## Curve

TODO

## Line

TODO

## Rectangle

TODO

## Square

TODO

## Parallelogram

TODO

## Arc

TODO

## Image

TODO

## Text

TODO
