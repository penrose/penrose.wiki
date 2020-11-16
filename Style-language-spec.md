This page documents features of the Style language not written up in the SIGGRAPH '20 paper, as well as changes made to the Style language since the publication of that paper.

For an example of all the new features in action, check out `linear-algebra-domain/linear-algebra-paper-simple.sty`. 

# Ints vs. floats

Style supports ints and floats, but ints will *not* be automatically converted to floats. If an int is passed when a float is expected, you will get a runtime error. So, something like this is not valid:

```
Set X {
    Circle { r = 0 } // An error happens because `r` is a floating-typed property
```

Instead, write this:

```
Set X {
    Circle { r = 0. } // Make it a float
```

# Local variables

A local variable is not attached to a Substance object, and so cannot be referred to by any other block that brings a Substance object in scope. Variables only live in the scope of the block and can have names reused in following blocks.

Within the scope of a block, local variables are immutable references (like const in JS) and can't be redefined.

Local variables can refer to anything in scope, e.g. things in other namespaces. Example:

```
Colors {
    red = rgba(1, 0, 0, 1) // local var in namespace
}

Set X {
    pi = 3.14 // local var in block
    // pi = 2 * pi // this is a compiler error

    myRed = lighten(Colors.red) // this is fine

    X.x = 2
    X.x = 3 // <-- This is fine, as fields and properties are mutable references

    shape X.shape = Circle {
        x : X.x
        r : pi * 100
        color : myRed
    }
}

Set `A` {
    // `A`.pi does not exist, so it doesn't make sense to write "override `A`.pi = ..."
    pi = 6.28; // can define its own
    ...

    override `A`.shape.r = pi * 100 // Yields a different value
}
```

# Vectors and matrices

Vectors can be constructed 

### Local variables

A local variable is not attached to a Substance object, and so cannot be referred to by any other block that brings a Substance object in scope. Variables only live in the scope of the block and can have names reused in following blocks.

Within the scope of a block, local variables are immutable references (like const in JS) and can't be redefined.

Local variables can refer to anything in scope, e.g. things in other namespaces. Example:

```
Colors {
    red = rgba(1, 0, 0, 1) // local var in namespace
}

Set X {
    pi = 3.14 // local var in block
    // pi = 2 * pi // this is a compiler error

    myRed = lighten(Colors.red) // this is fine

    X.x = 2
    X.x = 3 // <-- This is fine, as fields and properties are mutable references

    shape X.shape = Circle {
        x : X.x
        r : pi * 100
        color : myRed
    }
}

Set `A` {
    // `A`.pi does not exist, so it doesn't make sense to write "override `A`.pi = ..."
    pi = 6.28; // can define its own
    ...

    override `A`.shape.r = pi * 100 // Yields a different value
}
```

# Vectors and matrices

Style supports new "graphics types" (vectors and matrices). These currently can only be 2D vectors or 2x2 matrices.

## Constructing/initializing a vector

They may only contain floating-point numbers. A vector is constructed as in the following example: 

```
U.origin = (?, 0.0)
```

Vector coordinates are initialized from however `?` (varying) variables are initialized, currently from the canvas size.

A matrix is constructed as a list of vectors:

```
A = matrix(1.,2.),(3.,4)) // elementwise constructor for matrix
x = (1., 2.)
B = matrix(x,x,) // vector-to-row constructor for matrix
```

## Functions

Vectors have setters and getters for the relevant coordinates (`v[0]` or `v[1]`).

Matrices also support indexing to get and set elements, e.g. `m[1][1]`.

The system also provide convenience functions for vectors, such as `dot`, and vector-matrix ops, like `mul`.

<!-- , and convenience constructors for matrices, such as mat2x2 m = translate(1.0, 2.0). -->
The following convenience functions for vectors have syntactic sugar:

* `+`, `-` (vector-vector ops)
* `*`, `/` (scalar-vector ops)

## Properties

2d vectors are also be used natively as the representation for shapes' coordinates (`start`, `end`, and `center`), with the appropriate getters and setters (e.g. `A.shape.end[0]`). Example:

```
forall VectorSpace U {               -- LinearAlgebra.sty
   axisSize = 1.0 -- This is a local var
   U.origin = (?, ?) -- This is a globally-accessible var
   o = U.origin
   shape U.xAxis = Arrow { -- draw an arrow along the x-axis 
          start : (o.x - axisSize, o.y)
            end : (o.x + axisSize, o.y)
    }
}
```
