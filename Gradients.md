# Background and motivation


# Design decisions


# Gradients


# Automatic differentiation (autodiff)


# Codegen


# Examples

* Small graph -> energy -> gradient
* Big graph

# Types


# Invariants and gotchas

* NaNs
* Cyclical graphs

# Tests (correctness)


# Benchmarking and performance


# Writing functions/objectives/constraints


# Alternatives


# For the implementer

[Extending the autodiff](https://github.com/penrose/penrose/wiki/Extending-the-autodiff)

# Working examples

(TODO: Some of this should go in the PR)

# Currently unresolved

- [ ] Evaluating the shapes for display is still done via interpretation on VarADs; not compiled
- [ ] Generated energy/gradient functions should be cached for resample, but are not

# Relevant code/issues

- https://github.com/penrose/penrose/pull/343