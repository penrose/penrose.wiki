## Compiler phases

The compiler has four phases:
1. Selector static semantics
2. Selector matching semantics
3. Translation semantics
4. Optimization problem and initial state generation

Then optimization

Matching: pairs of two

See the design paper for the precise semantics

## Style program representations

Document the three representations (translation, varying state, shapes) and information flow between them, as well as varyMap

How the opt problem is generated

Varying paths

Uninitialized paths

Optimizer steps

Frontend changing the translation (e.g. labels, user interaction)

Namespaces

## How properties are set by default

Sampling

Floats

Non-float properties

Front-end properties

## Optimization

Computation, evaluating expressions

## Invariants

The ordering of varying state must not change

Use of transInit

## Debugging Style programs and the compiler

Look at the compiler output and the warnings

## Areas of improvement

Evaluating expressions and GPIs once

TODO: link to locations in lines of code