## Adding a new shape
Let's say the datatype name is `Shape` (e.g. `Circ`). Here's how you add a new shape to the system.

* In Shapes
  * add `data Shape = …` along with its typeclass instances (e.g. `Named`, `JSON`)
  * add a case to `data Obj = … | S Shape`
  * add cases for that shape `S` in all of the derived Obj typeclass instances (`Located`, etc. if possible; some instances might not be possible)
  * add a polymorphic version of that shape `data Shape' a = …` along with its typeclass instances (e.g. `Named`, `JSON`)
  * add a case to `data Obj a = … | S’ (Shape’ a)`
  * add typeclass instances for `Shape’`
  * add typeclass instances for `Obj’`
  * add property getters in `get` function
  * add property setters in `set` function
* In Runtime
  * add a case in `unpackObj`
  * add a case and function in `pack’`, making sure the parameter order and number matches that in `unpackObj`
  * add a case and function `initShape` in `getShape` to initialize it using `defaultShape`
  * add a default shape definition `defShape`
  * add a wrapper function `defaultShape`
  * add a way to randomly sample the shape in `sampleCoord` (optional)
  * add case for `addGrad` (adding gradients, converting to polymorphic floats)
  * add case for `zeroGrad` (removing gradients, converting to `Float` type)
* In Style
  * add a case to `StyType` (avoiding name clashes)
  * add the name of the type as a reserved word in the `styObj` parser
* In Functions
  * add cases to objective functions and constraints, e.g. `centerMap`
* In Computation
  * update or add any computations that use the new shape
* In `client.js`
  * add case for object rendering in `switch(record.tag)` (don’t forget the final `break` statement!)
  * we currently only support snap as a renderer. Other renderers coming soon.

## Writing new objective functions and constraints

* In Functions, write your function as a Haskell function of type `ObjFn`.
* Register it in either `objFuncDict` (if an objective) or `constrFuncDict` (if a constraint).

## Writing new computations

* In Computation, write a wrapper function as a Haskell function of type `CompFn a`. Inside the wrapper function, annotate your real function with its expected input argument number, types, and order, and its expected output type. (There is a limited number of allowable types.)
* Call your real computation from the wrapper function.
* Register your wrapper function in `computationDict`.

## Adding new object properties

* Add a getter and setter in `Shapes`, or look up the result in the object's configuration in `init{SHAPETYPE}` in Runtime.
* More standard interface coming soon.

## Extending Substance and Style

Coming soon.

## Writing a custom style

Coming soon.

## Adding a new renderer

Coming soon.