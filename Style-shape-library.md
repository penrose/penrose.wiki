Style currently supports a variety of shapes, listed below. Note that the system is constantly evolving and this page may be out of date.  Updated attributes for individual shapes can be found in the individual `Shapes.ts` files in the [`/shapes` subdirectory](https://github.com/penrose/penrose/tree/main/packages/core/src/shapes).  Note that in the attribute lists below, the `vec2` type describes a 2D vector `u`, whose scalar components can be accessed via `u[0]` and `u[1]`.

**Note:** stay tuned for automatically generated shape documentation, coming soon.

### Using shapes in Style

In Style, a shape instance is declared inside a rule using a statement of the form
```
x.myShape = Shape {
   attribute1: value1
   attribute2: value2
   ...
}
```
For instance, to associate all Substance objects `x` of type `Point` with a red circle of radius 5, you would write
```
forall Point x {
   x.myCircle = Circle {
      radius: 5
      fillColor: rgba(1,0,0,1)
   }
}   
```
Notice that this definition, the `center:` attribute of the circle is not set.  Undefined parameters like these will be automatically optimized by Penrose.

<!-- Some things to document for each shape: -->
<!-- * concrete example of making the particular shape in Style, and what it looks like when rendered -->
<!-- * the meaning of each property -->
<!-- * important settings for each shape (e.g. setting an arc to a right angle) and which ones might override other ones -->
<!-- * its base properties or multiple sets of base properties -->
<!-- * its derived properties, and the relationship between its base/derived properties -->
<!-- * how to optimize scalar parameters of a shape -->
<!-- * how to sample its properties -->
<!-- * any degenerate/edge cases not handled by the shape renderer -->

## Circle

<!--![image](assets/circle.png)-->

| Property     | Type    |
| ------------ | ------- |
| `center`     | vec2    |
| `r`          | scalar  |
| `strokeWidth`| scalar  |
| `strokeStyle`| string  |
| `strokeColor`| color   |
| `color`      | color   | 

## Ellipse

<!--![image](assets/ellipse.png)-->

| Property      | Type    |
| ------------- | ------- |
| `center`      | vec2    |
| `rx`          | scalar  |
| `ry`          | scalar  |
| `strokeWidth` | scalar  |
| `strokeStyle` | string  |
| `strokeColor` | color   |
| `color`       | color   | 

## Text

A `Text` shape is used to display plain text; see `Equation` for mathematical expressions.  The `Text` shape supports many of the same attributes as SVG text.  Note that by default, all text is centered vertically and horizontally, via the `alignmentBaseline` and `textAnchor` fields (which can be changed to left, bottom, etc.).

*NOTE:* `Text` is currently not optimized properly, because no bounding box is computed.

<!--![image](assets/text.png)-->

| Property      | Type    |
| ------------- | ------- |
| `center`      | vec2    |
| `string`      | string (e.g. `X.label` or "text")  |
| `color`       | color   | 
| `strokeWidth` | scalar  |
| `strokeStyle` | string  |
| `strokeColor` | color   |
| `fontFamily`  | string (e.g., "Palatino") |
| `fontSize`    | string (e.g., `"12pt"`) |
| `fontStyle`   | string (any CSS style string) |
| `fontVariant` | string (e.g., "italic") |
| `fontWeight`  | string (e.g., "bold") |
| `textAnchor`  | string (e.g., "middle") |
| `textAligmentBaseline`  | string (e.g., "middle") |

## Equation

An `Equation` is used to typeset mathematical expressions.  It assumes that the `string` field corresponds to a math mode TeX expression, and uses MathJax to render this string.  Note that ordinary (non-math) text can be drawn via the `Text` shape.

<!--![image](assets/text.png)-->

| Property      | Type    |
| ------------- | ------- |
| `center`      | vec2    |
| `w`           | scalar  |
| `h`           | scalar  |
| `string`      | string (e.g. `X.label` or "text")  |
| `fontSize`    | string (`"12pt"`) |
| `color`       | color   | 

## Arrow

| Property      | Type    |
| ------------- | ------- |
| `style`       | string  |
| `start`       | vec2    | 
| `end`         | vec2    |
| `rotation`    | scalar  |
| `thickness`   | scalar  |
| `color`       | color   | 
| `arrowheadStyle` | string (`"arrowhead-1", "arrowhead-2"`)  | 
| `arrowheadSize`  | scalar  |

## Polygon

| Property          | Type   |
| ------------------|--------|
| `points`          | string (e.g., `((1.,2.), (3.,4.), (5.,6))` ​|
| `color`           | color  | 
| `strokeColor`     | color  |
| `strokeAlpha`     | scalar |
| `strokeWidth`     | scalar |
| `strokeDashArray` | string |
| `strokeStyle`     | string |
| `strokeLineCap`   | string |

## Path

| Property      | Type    |
| ------------- | ------- |
| `style`       | string  |
| `effect`      | string  |
| `arrowheadStyle`| string (`"arrowhead-1", "arrowhead-2"`)  | 
| `start`       | vec2    | 
| `end`         | vec2    |
| `strokeWidth` | scalar  |
| `thickness`   | scalar  |
| `arrowheadSize`| scalar  |
| `color`       | color   | 
| `fill`        | color   | 
| `pathData`    | pathdata          |
| `leftArrowhead` | bool | 
| `rightArrowhead`| bool | 

#### Defining an SVG path using `pathdata`
The `pathdata` attribute should receive information about the particular points you want to draw your path on. Currently, `Path` can handle SVG commands for lines and arcs. For detailed information about the information that each SVG command expects, check out [this](https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/d) resource.
In your style program, to render each of the following types of SVG commands, pass `pathData` the return value of the following functions:
* **Line or series of connected line segments**: `pathFromPoints(complete, [[x1, y1], [x2, y2],...,[xn, yn]])` where: 
    * `complete`: `"open"` to keep the SVG path open, `"closed"` to draw a line from the last point to the first
    * `[[x1, y1], [x2, y2],...,[xn, yn]]` is the list of ordered points to make up the SVG path
* **Arc**: `arc(complete, start, end, radius, rotation, largeArc, arcSweep)` (well-illustrated documentation on the purpose of each of the arc attributes in SVG can be found [here](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#arcs)):
    * `complete`: `"open"` to keep the SVG path open, `"closed"` to draw a line from the last point to the first
    * `start`: Coordinate `[x,y]` representing the beginning of the arc
    * `end`: Coordinate `[x,y]` representing the endpoint of the arc
    * `radius`: List of length 2 `[rx, ry]`, where `rx` is the radius of the ellipse to draw the arc along in the `x` direction (i.e. the width), and `ry` is the radius of the ellipse in the `y` direction.
    * `rotation` Number representing the degree of rotation of the ellipse
    * `largeArc`: `0` to draw shorter of 2 arcs, `1` to draw the longer
    * `arcSweep`: `0` to draw in the counter-clockwise direction from `start` to `end`, `1` to draw in the clockwise direction

## Line

| Property      | Type    |
| ------------- | ------- |
| `style`       | string  |
| `stroke`      | string  |
| `arrowheadStyle` | string (`"arrowhead-1", "arrowhead-2"`)  | 
| `start`       | vec2    | 
| `end`         | vec2    |
| `thickness`   | scalar  |
| `arrowheadSize`  | scalar |
| `color`          | color | 
| `leftArrowhead`  | bool  | 
| `rightArrowhead` | bool  | 

## Rectangle

<!--![image](assets/rectangle.png)-->

| Property      | Type    |
| ------------- | ------- |
| `style`       | string  |
| `strokeStyle` | string  |
| `center`      | vec2    |
| `w`           | scalar  |
| `h`           | scalar  |
| `strokeWidth` | scalar  |
| `color`       | color   | 
| `strokeColor` | color   | 


## Square

<!--![image](assets/square.png)-->

| Property      | Type    |
| ------------- | ------- |
| `style`       | string  |
| `strokeStyle` | string  |
| `center`      | vec2    |
| `side`        | scalar  |
| `strokeWidth` | scalar  |
| `color`       | color   | 
| `strokeColor` | color   | 

## Image

<!--![image](assets/image.png)-->

| Property      | Type    |
| ---------- | ------- |
| `style`    | string  |
| `stroke`   | string  |
| `path`     | string  |
| `center`   | vec2    |
| `w`        | scalar  |
| `h`        | scalar  |
| `opacity`  | scalar  |
| `rotation` | scalar  |

## Callout

A callout supports the following parameters:

![image](https://user-images.githubusercontent.com/2762356/119081532-23cb7200-b9ca-11eb-870e-8094711eb520.png)

| Property      | Type    |
| ------------- | ------- |
| `anchor` | `vec2` (the black dot) |
| `center` | `vec2` (center of the contents) |
| `w` | `scalar` (width of the contents) |
| `h` | `scalar` (height of the contents) |
| `color` | `color` (fill color) |
| `padding` | `scalar` (padding around the contents, in pixels) |
| `strokeWidth` | `scalar` |
| `strokeColor` | `color` |

For best results, make sure that the anchor distance is less than ~`300` from the center. You can use a constraint to do so:

```
dist = norm(n.callout.center - n.anchor.center)
ensure lessThan(dist, 300.)
```
<!-- # TODO -->

<!-- - Generate docs automatically from Shapes or list of tsx files -->
<!-- - Document how properties are initialized or sampled (per type and per specific shape) -->
<!-- - Document string enum types (e.g. strokeType) -->
<!-- - Document how properties depend on each other (e.g. are computed and should not be set by user) -->
<!-- - Document the shapes that support transforms -->
<!-- - Document any other inline comments (e.g. `(x, y)` refer to the center of a shape and not its corner) -->
<!-- - Document objectives, constraints, computations, and their types -->
<!-- - Add autocomplete for properties and their types, as well as functions and their types, to IDE for composing a Style program -->