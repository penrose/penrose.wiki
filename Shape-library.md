The system currently supports these kinds of shapes: circles, ellipses, SVG paths, lines (with optional arrowheads), rectangles, squares, images, text, and callouts.

Don't see your desired shape here? [Add a new shape.](https://github.com/penrose/penrose/wiki/Getting-started#adding-a-new-shape)

Note that the system is constantly evolving and this page may be out of date. The canonical reference is `ShapeDef.ts`. 

Some of the shape definitions have been changed to use vector properties, so the images may not be accurate; the text is the most up-to-date version. All `Vector`s are 2D vectors.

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

| Property    | Type    |
| ----------- | ------- |
| `name`      | string  |
| `location`  | vector  |

## Circle

![image](assets/circle.png)

| Property     | Type    |
| ------------ | ------- |
| `name`       | string  |
| `center`     | vector  |
| `r`          | float   |
| `strokeWidth`| float   |
| `strokeStyle`| string  |
| `strokeColor`| color   |
| `color`      | color   | 

## Ellipse

![image](assets/ellipse.png)

| Property      | Type    |
| ------------- | ------- |
| `name`        | string  |
| `center`      | vector  |
| `rx`          | float   |
| `ry`          | float   |
| `rotation`    | float   |
| `strokeWidth` | float   |
| `strokeStyle` | string  |
| `strokeColor` | color   |
| `color`       | color   | 

## Text

![image](assets/text.png)

| Property      | Type    |
| ------------- | ------- |
| `name`        | string  |
| `center`      | vector  |
| `w`           | float   |
| `h`           | float   |
| `fontSize`    | string (`"12pt"`) |
| `color`       | color   | 

## Arrow

| Property      | Type    |
| ------------- | ------- |
| `name`        | string  |
| `style`       | string  |
| `start`       | vector  | 
| `end`         | vector  |
| `rotation`    | float   |
| `thickness`   | float   |
| `color`       | color   | 
| `arrowheadStyle` | string (`"arrowhead-1", "arrowhead-2"`)  | 
| `arrowheadSize`  | float   |

## Curve

| Property      | Type    |
| ------------- | ------- |
| `name`        | string  |
| `style`       | string  |
| `effect`      | string  |
| `arrowheadStyle`| string (`"arrowhead-1", "arrowhead-2"`)  | 
| `start`       | vector  | 
| `end`         | vector  |
| `rotation`    | float   |
| `strokeWidth` | float   |
| `thickness`   | float   |
| `arrowheadSize`| float  |
| `color`       | color   | 
| `fill`        | color   | 
| `path`        | ptlist (computed) |
| `polyline`    | ptlist (computed) |
| `polygon`     | polygon (computed)|
| `pathDate`    | pathdata          |
| `leftArrowhead` | bool | 
| `rightArrowhead`| bool | 

## Line

| Property      | Type    |
| ------------- | ------- |
| `name`        | string  |
| `style`       | string  |
| `stroke`      | string  |
| `arrowheadStyle` | string (`"arrowhead-1", "arrowhead-2"`)  | 
| `start`       | vector  | 
| `end`         | vector  |
| `thickness`   | float   |
| `arrowheadSize`  | float |
| `color`          | color | 
| `leftArrowhead`  | bool  | 
| `rightArrowhead` | bool  | 

## Rectangle

![image](assets/rectangle.png)

| Property      | Type    |
| ------------- | ------- |
| `name`        | string  |
| `style`       | string  |
| `strokeStyle` | string  |
| `center`      | vector  |
| `w`           | float   |
| `h`           | float   |
| `strokeWidth` | float   |
| `rotation`    | float   |
| `color`       | color   | 
| `strokeColor` | color   | 


## Square

![image](assets/square.png)

| Property      | Type    |
| ------------- | ------- |
| `name`        | string  |
| `style`       | string  |
| `strokeStyle` | string  |
| `center`      | vector  |
| `side`        | float   |
| `strokeWidth` | float   |
| `rotation`    | float   |
| `color`       | color   | 
| `strokeColor` | color   | 

## Parallelogram

| Property      | Type    |
| ------------- | ------- |
| `name`        | string  |
| `strokeStyle` | string  |
| `center`      | vector  |
| `lengthX`     | float   |
| `lengthY`     | float   |
| `angle`       | float   |
| `rotation`    | float   |
| `color`       | color   | 
| `strokeColor` | color   | 


## Image

![image](assets/image.png)

| Property      | Type    |
| ---------- | ------- |
| `name`     | string  |
| `style`    | string  |
| `stroke`   | string  |
| `path`     | string  |
| `center`   | vector  |
| `w`        | float   |
| `h`        | float   |
| `opacity`  | float   |
| `rotation` | float   |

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

## Arc

Deprecated?

| Property      | Type    |
| ------------- | ------- |
| `name`        | string  |
| `arrowheadStyle` | string | 
| `rotation`   | float   |
| `arrowheadSize` | float |
| `strokeWidth` | float |
| `x`   | float   |
| `y`   | float   |
| `r`   | float   |
| `size`   | float   |
| `lengthX`   | float   |
| `lengthY`   | float   |
| `color`          | color | 
| `isRight`  | bool  | 
| `leftArrowhead`  | bool  | 
| `rightArrowhead` | bool  | 
| `fillColor` | color |
| `strokeColor` | color |

<!-- # TODO -->

<!-- - Generate docs automatically from Shapes.hs or list of tsx files -->
<!-- - Document how properties are initialized or sampled (per type and per specific shape) -->
<!-- - Document string enum types (e.g. strokeType) -->
<!-- - Document how properties depend on each other (e.g. are computed and should not be set by user) -->
<!-- - Document the shapes that support transforms -->
<!-- - Document any other inline comments (e.g. `(x, y)` refer to the center of a shape and not its corner) -->
<!-- - Document objectives, constraints, computations, and their types -->
<!-- - Add autocomplete for properties and their types, as well as functions and their types, to IDE for composing a Style program -->
