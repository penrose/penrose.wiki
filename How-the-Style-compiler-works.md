## Compiler phases

The compiler has four phases:
1. Selector static semantics (checking selector well-formedness and generating environments of the variables in each selector)
2. Selector matching semantics (finding the Substance variables that match each selector)
3. Translation semantics (applying each selector in turn to a matched Substance variable, accumulating its shapes and other information)
4. Analyzing the translation to generate the initial state and the objective function for the optimization problem

Phases 1, 2, and 3 (as well as the Style program parsing) are performed in `Style`. Phase 4 is performed in `GenOptProblem`. After phase 4, the initial state and the objective function are given to our optimizer, which interacts with the server and frontend to display the results.

See the design paper for the precise semantics of phases 1, 2, and 3.

## Representations of the translation

A pair of a Substance and Style program is turned into a translation with the following type:

```
data Translation a = Trans { trMap     :: M.Map Name (FieldDict a), 
                              warnings :: [Warning] }
```

Again, see the design paper for a more full description of the translation.

Here are the rest of the relevant types:

```
type Field = String
data FieldDict a = M.Map Field (FieldExpr a)

type ShapeTypeStr = String
data FieldExpr a = FExpr (TagExpr a)
                 | FGPI ShapeTypeStr (PropertyDict a)

type Property = String
type PropertyDict a = M.Map Property (TagExpr a)

-- For use in later translation evaluation at runtime
data TagExpr a = OptEval Expr      -- Thunk evaluated at each step of optimization-time
               | Done (Value a)    -- A value in the host language, fully evaluated

data Expr = ... -- Defined in Style: expressions in Style programs

data Value a = ... -- Defined in Shapes: a fully-evaluated Style expression, which is a value
```

To generate the initial state, the following steps are taken in `GenOptProblem`:

1. Find the varying paths in the translation (all uninitialized floats)
2. Find the uninitialized paths in the translation (all uninitialized non-floats **and** label dimensions (?))
3. Find all the paths corresponding to all properties of all GPIs
4. Modify the translation so that all the varying fields (floats) are sampled, and no longer marked as `OPTIMIZED` (fields can't be categorical and sampled)
5. Modify the translation so that all the GPIs' properties are sampled or instantiated with default values (including those that are not set by the user in the Style program). Sample varying properties (floats) and categorical/product properties (style, tuples, etc.) The resulting instantiated translation, after steps 4 and 5, is called `transInit`.
6. To generate the initial GPIs that are drawn on the screen, we evaluate the translation, meaning that we evaluate every GPI in `transInit`. (For example, we might evaluate `[X.shape, Y.shape]`.)
7. To get the initial state (a list of floats for the optimization), we look up all the varying paths in the **evaluated** translation. This is the initial value of `varyingState`, which is updated after each step by the optimization.

To generate the objective function, the following steps are taken in `GenOptProblem`:

1. Find all the objective and constraint functions in the translation
2. Create all the default objective and constraint functions
3. Generate the objective function. It is a function partially applied with `transInit`, the optimization functions, and the varying paths. When fully applied with the penalty weight and the varying values (a list of floats), it creates a `varyMap` that maps from the varying path to its current value. Then it evaluates all arguments of all optimization functions, in order. [1] Then each optimization function is applied to its evaluated arguments (which are now values of the `Value a` type), and each of the resulting energies is weighted (with an extra weight if it's a constraint) and summed to yield the overall energy. [2]

[1] For example, if one of the functions was `center(x.shape, y.shape.y, 1 + 2)`, it will evaluate `x.shape`, then `y.shape.y`, then `1 + 2`, recursively caching the result of each evaluation in the translation for this optimization step.
[2] The gradient is taken of this overall objective function with respect to `varyingState`. Because all floats are polymorphic, autodiff is automatically taken with respect to the intermediate expressions/computations. See internal documents on the computational graph for more about how this works.

## Representations of the translation

Document the three representations (translation, varying state, shapes) and information flow between them, as well as varyMap 

Interaction between transInit, varyingState, varyMap, transEvaled. When one is updated, how are changes propagated? 

## Invariants

The ordering of varying state must not change

Use of transInit

## How expressions are evaluated

Evaluating a GPI

Evaluating a field

Evaluating a property

Evaluating expressions

Caching

Only as needed: GPIs only, or args only.

evalExpr, computational graph, cycles

## How properties are set by default

Sampling

Floats

Non-float properties

Front-end properties

## How the shapes are rendered

Evaluating shapes for rendering

Frontend changing the state: labels, user interaction, resampling

## Debugging Style programs and the compiler

Look at the compiler output and the warnings

## Areas of improvement

Evaluating expressions and GPIs once

Matching: pairs of two

Namespaces
