## General process

* If you save the file, it should hot reload in the browser.
* Make sure to annotate things with types.
* Sometimes Katherine (or Max or Nimo) will push something to `web-runtime`—probably don't pull it to your branch until checking with them.

## Working paths:

* Two sets with labels: `runpenrose set-theory-domain/twosets-simple.sub set-theory-domain/venn-small.sty  set-theory-domain/setTheory.dsl`
* ??: `runpenrose set-theory-domain/tree.sub set-theory-domain/venn-small.sty  set-theory-domain/setTheory.dsl`
* ??: `runpenrose set-theory-domain/tree-small2.sub set-theory-domain/venn-opt-test.sty set-theory-domain/setTheory.dsl` 
* Big set example with circles: `runpenrose set-theory-domain/tree.sub set-theory-domain/venn-opt-test.sty set-theory-domain/setTheory.dsl` 
* Big set example with tree:`runpenrose set-theory-domain/tree.sub set-theory-domain/tree.sty set-theory-domain/setTheory.dsl` (looks just like previous tree diagrams, except sometimes yields this other local minimum:)

![image](https://user-images.githubusercontent.com/2762356/92317670-9679f600-efd1-11ea-9624-8755b36e2fe5.png)

* Continuous map: `runpenrose set-theory-domain/continuousmap.sub set-theory-domain/continuousmap.sty set-theory-domain/setTheory.dsl`

![image](https://user-images.githubusercontent.com/2762356/93973742-b3892580-fd42-11ea-84ed-2aec963912b1.png)

* Hyperbolic: `runpenrose hyperbolic-domain/hyperbolic-example.sub hyperbolic-domain/PoincareDisk.sty hyperbolic-domain/hyperbolic.dsl`

![image](https://user-images.githubusercontent.com/2762356/93973751-b71cac80-fd42-11ea-9aea-7d65c3277e21.png)

* Geometry (partial): `runpenrose geometry-domain/pythagorean-theorem-sugared.sub geometry-domain/euclidean-simple.sty geometry-domain/geometry.dsl`

![image](https://user-images.githubusercontent.com/2762356/94750464-1f2b4e00-0354-11eb-87ea-6d41fdd11dab.png)

* Sets (optimizing thru computation): `runpenrose set-theory-domain/multisets.sub set-theory-domain/venn-comp-test.sty  set-theory-domain/setTheory.dsl`

![image](https://user-images.githubusercontent.com/2762356/94067019-45cd1000-fdbb-11ea-91f4-58772e1df917.png)

* Cross-domain mesh-set example: `runpenrose mesh-set-domain/DomainInterop.sub mesh-set-domain/DomainInterop.sty mesh-set-domain/DomainInterop.dsl`

## Working paths

- `runpenrose set-theory-domain/tree.sub set-theory-domain/venn-opt-test.sty  set-theory-domain/setTheory.dsl` (works with both optimizers) — pic from tf optimizer

![image](assets/sets-venn-web.png)

- `runpenrose set-theory-domain/tree.sub set-theory-domain/tree.sty  set-theory-domain/setTheory.dsl` (works with both optimizers) — pic from tf optimizer

![image](assets/sets-tree-web.png)

- `runpenrose set-theory-domain/continuousmap.sub set-theory-domain/continuousmap.sty set-theory-domain/setTheory.dsl`

![image](assets/sets-map-web.png)

## Paths in progress

Feel free to add more paths (and pics) here as they start working! (To do this on the wiki, clone `git@github.com:penrose/penrose.wiki.git` and add/link images from the `assets/` directory)

## Optimizers

The optimizer in the system is in flux. Right now I recommend you use the tf.js (tensorflow.js) built-in Adam optimizer. In a few days, we'll be able to test out the Penrose optimizer. If anything weird happens (which it might), just let me know!

* tf.js Adam optimizer (fixed step size, LR=30) — faster 
* Penrose optimizer with gradient descent, exterior point method, and line search (L-BFGS port in progress) — slower but gives more correct results. Also may lock up your browser tab

To switch between them: Change the parameter `minimize` in `Optimizer.ts` to `minimizePenrose` or `minimizeTF`.

Speed: Note that the optimizer may take multiple optimization steps per display step. 

* A "display step" is what happens when you click "step" in the frontend and you see the diagram update. It lets you see more of the process, at the cost of speed. 
* An "optimization step" is one iterative update to the state of the diagram via a descent method. 
* The number of optimization steps per display step is currently set in the `numSteps` parameter in `App.tsx`, and you should feel free to make it larger if you want it to go faster.

## Writing objectives/constraints/computations in general

* You will have to use a differentiable number type and differentiable operations in all objectives/constraints/computations. 
* On `web-runtime`, it's Tensors and Variables (from tensorflow.js). See the API here: https://js.tensorflow.org/api/latest/ 
  * You'll likely mostly be using these ops: https://js.tensorflow.org/api/latest/#Operations
  * And these slicing/joining operations: https://js.tensorflow.org/api/latest/#Tensors-Slicing%20and%20Joining
* Tensors are async and immutable. To print a tensor, you need to do `await X.data()` (async, returns answer), or `X.dataSync()` (synchronous, returns answer) or [`X.print()`](https://js.tensorflow.org/api/latest/#print) (does I/O)
  * Be careful with the types of tensors, as tf.js will do something called "broadcasting" so a function will do things to tensors that are more general than usual (e.g. multiplying works on both Scalar/Tensor and Tensor/Tensor pairs).
  * To write fast code, use batch tensor operations (e.g. never take stuff out of a tensor).
* The parameters to these functions are any kind of expression (`Expr` in `types/types.d.ts`) or, as you see in the existing examples in the file, a shape. If you see something like `[t1, s1]: [string, any]`, that's a shape input, where `t1` is the name of the shape (`"Text"`, etc.) and `s1` is the shape information. You can access the parameter of the shape by doing `shapeName.property.contents`, which will return a Scalar (rank-0 Tensor) containing a single number.
  * For example, if you had a circle `c` as input, and you want its radius, doing `c.r.contents` will give you something like `Scalar 5.0`.
* Read these tips on [debugging optimization](https://github.com/penrose/penrose/wiki/Debugging#debugging-optimization) (some may not apply in the new system, but most are helpful)

## Writing an objective

* Add another one to `objDict` in `Constraints.ts`.
* It should output the "badness" of the inputs (as a number or Tensor), and have local minima where you want the solution to be.

## Writing a constraint

* Add another one to `constrDict` in `Constraints.ts`.
* Let's say I want the constraint `f(x) <= c` to be true.
* I translate it to the zero-based inequality `f(x) - c <= 0`.
* I translate the inequality constraint into an energy (penalty) `E(x) = f(x) - c` — it is greater than `0` iff the constraint is violated, and the more the constraint is violated, the higher the energy is (e.g. if `f(x)` is way bigger than `c` then the energy is a lot bigger than `0`). **That is the form of all the constraints in the system (and the form you'll be writing them in).** It should return a number or Tensor.
  * You may need to multiply it by some weight d depending on how it compares to the overall magnitude of other constraints/energies in the system. `E(x) = d * (f(x) - c)`
* The Penrose runtime automatically substitutes each individual constraint into the penalty function` p(x) = max(x, 0)^2`. This has the effect of ignoring any energy value for a constraint that is satisfied (e.g. if `f(x) <= c` then `E(x) < 0` then you can ignore it), and of making the penalty quadratic for any constraint that's violated. 
  * The choice of exponent is arbitrary though squaring seems to work well in practice, as detailed in the notes on exterior point method. Just be careful with how the squaring changes the asymptotic behavior of how you defined the energy originally, e.g. squaring a linear energy works well, but squaring a quadratic may not.
* The Penrose runtime increases a separate weight on all the constraints (multiplicatively by a factor of `10`) for each unconstrained optimization (this is also part of the exterior point method, and you don't have to worry about it, though you should know it's happening).

TODO: give a concrete example here

## Writing a computation

* If you just want to call it from inside the system (e.g. a helper function for an objective or computation), add it somewhere in `Constraints.ts`
* If you want to be able to call it from Style, add it somewhere in the `compDict` in `Evaluator.ts`
* The only types a computation can take and return are defined in `types/types.d.ts`, the type `Expr` (and its branches).
* You'll have to tag the result of computation with the right type.

## Debugging

* Read these tips on [debugging optimization](https://github.com/penrose/penrose/wiki/Debugging#debugging-optimization) (some may not apply in the new system, but most are helpful)
* Use the web inspector, as described in the [README](https://github.com/penrose/penrose/tree/web-runtime/react-renderer/src/inspector)