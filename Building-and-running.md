## To install the Penrose development environment locally

This has been tested on recent Macs with the latest GHC.

_(We refer to the project root directory as `TOP` in this document)_

* Install [stack](https://docs.haskellstack.org/en/stable/README/) ("cross-platform program for developing Haskell projects"), if you do not have it already. 
* Clone the Penrose repository's master branch
* Navigate to `TOP/examples`
* Run `stack install alex happy` to install Alex and Happy, which are external dependencies required by our system.
* Compile the system by running `stack build` in `TOP`: <br />
The stack output will tell you the location `X` of the Penrose binary in the following format: 
"...Installing executable(s) in `X`".
The binary name is `penrose` and it is located in path `X`. You can alias the command `runpenrose` to the location `X/penrose` of the binary. 
* Within `examples/`, start the Penrose runtime, providing a pair of Substance/Style programs: `runpenrose linear-algebra-domain/twoVectors.sub linear-algebra-domain/linear-algebra.sty linear-algebra-domain/linear-algebra.dsl`
* To install and use the front-end, please refer to [the front-end documentation](https://github.com/penrose/penrose/wiki/React-Rendering-Frontend) for instructions. Essentially, you can navigate to `react-renderer`. Then run `npm install -g typescript` and `npm install` to install TypeScript and the renderer, respectively.
* View the visualization with interactive optimization: run `npm start` to start the front-end. A tab will be automatically opened to load the UI. If not, the terminal output also contains the URL to the front-end.
* You should get a diagram that looks similar to the first one [here](https://github.com/penrose/penrose/wiki/The-LA-Domain-Full-Spec).
* In the UI, try stepping, autostepping, and resampling the state. You can also drag objects to set a new initial state for the optimization. Output will appear in the Terminal.
* Terminate the servers with `Ctrl-C` when finished.
* Note: __Chrome is recommended as the front-end browser__

If you install libraries or change the project structure, you may need to update `penrose.cabal` and `stack.yaml`.

If you use emacs, syntax highlighting is available for DSL, Substance, and Style files [here](https://github.com/penrose/penrose/tree/master/src/penrose-modes).

NOTE: For faster builds, try `stack build --fast`.

NOTE: `stack` will sometimes unregister packages without warning you, resulting in having to rebuild the whole project, which takes 10-20 minutes. To check what `stack` will do beforehand, run `stack build --dry-run` or `stack build --dry-run --profile` (depending on which flags you used for the original build).

## If you've already got everything set up

Navigate to `penrose/examples` and run the following to install:

```
stack install [--profile] [--fast]
```

To run the Haskell backend:

```
[path to your Penrose executable] [sub] [sty] [domain]
```

## Alloy support

* See README in `TOP/examples/alloy`

## To use the Penrose development environment in Docker

See instructions [here](https://github.com/penrose/penrose/blob/9fdeb5b540703318eafd4fa103272621fc997bd8/docker/README.md).