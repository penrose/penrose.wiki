This page documents features of Penrose Domain schemas and the Substance and Style languages not written up in the SIGGRAPH '20 paper, as well as changes made to these languages since the publication of our paper.

# Domain schemas

Subtype relationships can now be expressed using the following syntax:
```
type T
type S <: T -- declares that S is a subtype of T
```

The constructor syntax has been changed; it now looks like this:
```
constructor MyConstructor( Type1 x1, Type2 x2, ... ) -> ConstructedType
```

# The Style language

## Strings

Strings have type `string` and string literals are delimited by double quotes. Strings can be concatenated using the `+` operator. For instance, to put parentheses around the label associated of `x`, write

```
string fancyLabel = “(“ + x.label + “)”
```

## Ints vs. floats

Style supports ints and floats, but ints will *not* be automatically converted to floats. If an int is passed when a float is expected, you will get a runtime error. So, something like this is not valid:

```
forall Set X {
    shape x.icon = Circle {
        r: 0 —- gives an error because the property `r` is a floating point value
    }
}
```

Instead, write this:

```
forall Set X {
    shape x.icon = Circle {
        r: 0. —- make it a float
    }
}
```

## Local variables

A local variable is not attached to a Substance object, and so cannot be referred to by any other block that brings a Substance object in scope. Variables only live in the scope of the block and can have names reused in following blocks.

Within the scope of a block, local variables are immutable references (like const in JS) and can't be redefined.

Local variables can refer to anything in scope, e.g. things in other namespaces. Example:

```
Colors {
    color red = rgba(1, 0, 0, 1) —- local var in namespace
}

forall Set X {
    scalar pi = 3.14 —- local var in block
    scalar pi = 2 * pi —- yields a compiler error

    color myRed = lighten(Colors.red) // this is fine

    scalar X.x = 2
    scalar X.x = 3 —- this assignment is valid, since fields and properties are mutable references

    shape X.shape = Circle {
        x: X.x
        r: pi * 100
        color: myRed
    }
}

forall Set `A` {
    —- `A`.pi does not exist, so it doesn't make sense to write "override `A`.pi = ..."
    scalar pi = 6.28; —- can define its own
    ...

    override `A`.shape.r = pi * 100 —- Yields a different value
}
```

## Vectors and matrices

Style supports new "graphics types" (vectors and matrices). These currently can only be 2D vectors of type `vec2`, or 2x2 matrices of type `mat2x2`.

## Constructing/initializing a vector

They may only contain floating-point numbers. A vector is constructed as in the following example: 

```
vec2 U.origin = (?, 0.0)
```

The symbol `?` indicates that this component of the vector is unspecified, and will be determined automatically by the layout engine (according to any relevant constraints or penalties).

A matrix is constructed as a list of vectors:

```
mat2x2 A = ((1.,2.),(3.,4)) —- elementwise constructor for matrix
vec2 x = (1., 2.)
mat2x2 B = (x,x) —- vector-to-row constructor for matrix
```

### Functions

Vectors have setters and getters for the relevant coordinates (`v[0]` or `v[1]`).

Matrices also support indexing to get and set elements, e.g. `m[1][1]`.

Note that setting a variable is done in a functional manner, i.e. immutably in the computational graph.
<!-- TODO clarify this -->

The system also provides convenience functions for vectors, such as `dot`, and vector-matrix ops, like `mul`.

<!-- , and convenience constructors for matrices, such as mat2x2 m = translate(1.0, 2.0). -->
The following convenience functions for vectors have syntactic sugar:

* `+`, `-` (vector-vector ops)
* `*`, `/` (scalar-vector ops)

### Properties

2D vectors are also be used natively as the representation for shapes' coordinates (`start`, `end`, and `center`), with the appropriate getters and setters (e.g. `A.shape.end[0]`). Example:

```
forall VectorSpace U {               -- LinearAlgebra.sty
   scalar axisSize = 1.0 -- this is a local var
   vec2 U.origin = (?, ?) -- this is a globally-accessible var
   vec2 o = U.origin
   shape U.xAxis = Arrow { -- draw an arrow along the x-axis 
          start : (o.x - axisSize, o.y)
            end : (o.x + axisSize, o.y)
    }
}
```

## Optional type annotations

Style supports optional type annotations on local variables and paths, e.g.

`scalar v = 1.2` 

or

`shape U.dot = Circle { ... }`.

These type annotations are *not* typechecked, they're for readability only. (We hope to do real typechecking in the future.)

The list of supported Style types is:

* `scalar`
* `int`
* `bool`
* `string`
* `path`
* `color`
* `file`
* `style`
* `shape`
* `vec2`, `vec3`, `vec4`
* `mat2x2`, `mat3x3`, `mat4x4`
* `function`
* `objective`
* `constraint`

It's an error if you name a variable/path something that conflicts with a type name (e.g. `U.shape` is no longer allowed).

## Specifying a custom initialization value for varying variables

If you want to declare a variable as varying and initialize it at a constant float value, you can do it with `VARYING_INIT(i)` (where `i` is the float value you want). Example use:

```
forall Vertex V {
       scalar V.val = VARYING_INIT(100.) —- Will be initialized at 100., then optimized

       shape V.icon = Rectangle {
         center: (V.val, VARYING_INIT(-200.)) —- Second coordinate will be initialized at -200., then optimized
       }
```

This can only be used by itself in either fields or vectors, not in expressions (e.g. `VARYING_INIT(i) + VARYING_INIT(j)` is not allowed).

## Configurable Canvas Dimensions

In SIGGRAPH '20 the dimensions of the output SVG canvas were hardcoded to 800x700 pixels. The canvas width and height are now configurable by specifying numeric literal `width` and `height` values in the `canvas` namespace like so:
```
canvas {
  width = 800
  height = 700
}
```

## Label selectors

It is now possible to check whether a Substance object has been assigned a label in a Style selector.  This kind of selector can be useful for, e.g., conditionally drawing label text.  For instance, you can write a Style rule of the form
```
forall Point p
where p has label {
   shape p.labelText = Text {
      string: p.label
      center: (?,?)
   }
   shape p.labelBox = Rectangle {
      center: p.labelText.center
   }
}
```
This rule will display the label and draw a rectangle around it, but only if `p` was assigned a label in the `.sub` program.

### Math and text labels

Label selectors can be refined by checking whether a math or text label was specified in the Substance program.  Such selectors can be useful for conditionally typesetting labels using either an `Equation` shape, which typesets TeX formulas via, [MathJax](https://www.mathjax.org/), or a `Text` shape, which typesets text via an [SVG text element](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/text).  A math label is a TeX string delimited by dollar signs, e.g.,
```
Label p $p_0$
```
whereas a text label is a plain-text string delimited by double quotes, e.g.,
```
Label p "a point"
```
In Style, these two different label types can be matched using the selectors
```
where p has math label
```
and
```
where p has text label
```
respectively.


**Canvas dimensions *must* be defined in Style or else the Penrose compiler will throw an error.**

Other than these fields' effects on the output canvas's dimensions and their restriction to numeric literals, the `canvas` namespace acts like any other namespace: you can define the namespace anywhere in the program; you can override the fields; and you can add other fields to the namespace without any special restrictions.

More concretely, the following Style programs are *valid*:

```
...my cool Style code...

canvas {
  width = 200
  height = 30
}

...more of my awesome Style code...
```

```
canvas {
  width = 800
  height = 700
}

canvas {
  override height = 800
}
```

```
canvas {
  width = 800
  height = 700
  foo = ?
  bar = (1., 1.)
}
```

The following Style programs are *not valid*:

***

```
...my cool style program but canvas dimensions are not defined!...
```
**Error:** Canvas properties are not defined.
Try adding:
```
canvas {
  width = <my desired width>
  height = <my desired height>
}
```

***

```
canvas { 
  width = 100
}
```
**Error:** Canvas height is not defined.
Try adding: `canvas { height = <my desired height> }`

***

```
canvas {
  width = Circle {}
  height = 100
}
```
**Error:** Canvas width must be a numeric literal, but it is a shape.

***

```
canvas {
  width = ?
  height = 100
}
```
**Error:** Canvas width must be a numeric literal, but it is an expression or uninitialized.

***

```
canvas {
  width = (1.0, 1.0)
  height = 100
}
```
**Error:** Canvas width must be a numeric literal, but it has type Vector.

## `maxSize` Now Requires an Explicit Maximum Size

In SIGGRAPH '20, `maxSize` implicitly used the minimum of the canvas's width and height to compute the maximum size of objects constrained by `maxSize`. Since the `canvas` update described above, the interface is now `maxSize(variable, bound)`. The old functionality can be achieved by writing `maxSize(variable, min(canvas.width, canvas.height))`.

## delete keyword

Elements of a Style block (including shapes, constraints, and penalties) can be deleted in a later, cascading block.  This feature can be helpful for, e.g., removing visual elements for a subtype.  For instance,

```
-- by default, draw a circle for all instances of type T
forall T x {
   x.widget = Circle { ... }
}

-- but don't draw this circle for instances of a subtype S <: T
forall S x {
   delete x.widget
}
```

Note that one must be careful not to reference deleted attributes in a later generic block.  For instance, the following block will produce an error if invoked for an instance of S:
```
forall T x {
   shape x.newWidget = Circle {
      center : x.widget.center -- not defined for instances of S
   }
}
```