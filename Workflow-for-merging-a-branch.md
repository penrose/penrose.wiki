# Overview

This page describes the steps that a Penrose implementer should take after working on a branch (e.g. extending the system, editing domains, etc.) in order to safely merge it into `master`. ✨ Safety✨ first! Better to find a regression now, than months later, and have no idea what caused it! :-)

> In short, please make sure to **squash your work** into as few atomic commits as possible. 

Each commit should not break the frontend or backend build, nor should it break previously-working diagram examples in the system. Additionally, pull requests READMEs should document how to reproduce the new functionality of your code.

# Steps

* Rebuild the system and frontend
* Review the overall diff for the branch
* Clean up any code on the branch (e.g. `TODOs`)
  * Clean up any commits (e.g. squashing temp commits. This should happen before pulling from master)
* Document the main changes on the branch in the PR README
  * system changes, working paths, related issues
* 🟦 **Document any new working paths (diagram triples)**
* 🟦 **Check for any system changes that might cause unexpected results in other diagrams that depend on those parts of the system**
  * especially objectives/constraints (changes to arguments, constants, types, etc.), compiler, optimizer, or frontend, or changes to other style programs that are unrelated to the main style programs of the branch
  * you can filter the files in the diff by `.hs`, `.tsx`, and other plugin filetypes like `.java`, `.json`, `.js`. The point is that changes to diagram-specific code are likely safe to ignore
* Make sure all the paths for the branch (only) work
* 🟦 **Pull master onto the branch** 
  * this is to check for `master` -> `branch` regressions, and `branch` -> `master` regressions, in an isolated environment
  * fix any merge conflicts, make any changes needed to diagrams WRT merge conflicts
* Rebuild the system and frontend
* 🟦 **Check that all the paths on the path list work on the branch**
  * (to a reasonable extent; e.g. if the branch clearly only changed one style program, then it should not have affected other style programs)
  * if not, fix it and 🔁 repeat steps from beginning
* 🖊️ Request review from the relevant people on the Penrose team
  * Iterate with us to make changes, making sure to pass regression tests and remain on top of the latest code on `master`
* Merge branch into `master`! 
