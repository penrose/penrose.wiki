On `web-runtime` branch:

# Working paths

- `runpenrose set-theory-domain/tree.sub set-theory-domain/venn-opt-test.sty  set-theory-domain/setTheory.dsl`
- `runpenrose set-theory-domain/tree.sub set-theory-domain/tree.sty  set-theory-domain/setTheory.dsl`

# Optimizers

* tf.js Adam optimizer (fixed step size) -- faster 
* Penrose optimizer with gradient descent, exterior point method, and line search (not yet L-BFGS)

# Writing an objective

TODO

# Writing a constraint

* Let's say I want the constraint `f(x) <= c` to be true.
* I translate it to the zero-based inequality `f(x) - c <= 0`.
* I translate the inequality constraint into an energy (penalty) `E(x) = f(x) - c` — it is greater than `0` iff the constraint is violated, and the more the constraint is violated, the higher the energy is (e.g. if `f(x)` is way bigger than `c` then the energy is a lot bigger than `0`). **That is the form of all the constraints in the system (and the form you'll be writing them in).** 
  * You may need to multiply it by some weight d depending on how it compares to the overall magnitude of other constraints/energies in the system. `E(x) = d * (f(x) - c)`
* The Penrose runtime automatically substitutes each individual constraint into the penalty function` p(x) = max(x, 0)^2`. This has the effect of ignoring any energy value for a constraint that is satisfied (e.g. if `f(x) <= c` then `E(x) < 0` then you can ignore it), and of making the penalty quadratic for any constraint that's violated. 
  * The choice of exponent is arbitrary though squaring seems to work well in practice, as detailed in the notes on exterior point method. Just be careful with how the squaring changes the asymptotic behavior of how you defined the energy originally, e.g. squaring a linear energy works well, but squaring a quadratic may not.
* The Penrose runtime increases a separate weight on all the constraints (multiplicatively by a factor of `10`) for each unconstrained optimization (this is also part of the exterior point method, and you don't have to worry about it, though you should know it's happening).

TODO: give a concrete example here

# Writing a computation

TODO

# Working with tensors

TODO