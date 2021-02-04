## New Installation and Run Instructions
1. Install [Node.js](https://nodejs.org/en/) (On Mac with Homebrew: `brew install node`).
2. Run `npm i -g lerna` to install [Lerna](https://www.npmjs.com/package/lerna). 
3. Navigate to the root of the repository on your local machine (`git pull` the latest version if you don't have it already).
4. Run `npm run bootstrap` to install dependencies.
5. Run `cd packages/penrose-core` to change directories to the penrose core engine.
6. Run `npm run install-cli` to install the `roger` command line interface for Penrose.
7. Run `npm start` to start the Penrose engine.
8. Open another terminal window.
9. Navigate to the the examples/set-theory-domain subdirectory of the repository root.
10. Run `roger watch nested.sub venn.sty setTheory.dsl`
11. See the results in your browser.
12. Click the autostep button to optimize your diagram.

## To install (deprecated)

There are two parts: 

- Haskell backend
- a web runtime and frontend (`penrose-web`)

First install the backend. (Note that we use `runpenrose` as an alias for the Haskell Penrose executable. Yours may be called `penrose`, or aliased to whatever you want.)

1. Clone Penrose repo's `master` branch, henceforth referred to as `penrose/` (`git clone` the HTTPS or SSH version)
1. For the Haskell backend, first install Haskell stack via Homebrew: run `brew install haskell-stack` anywhere
1. Navigate to `penrose/examples`
1. Run `stack install alex happy` to install Alex and Happy, which are external dependencies required by our system.
1. When that finishes, in `penrose`, install Penrose itself: run `stack clean; stack install`
1. It will tell you where the Penrose Haskell executable installed, something like `~/.local/bin/penrose`. (Remember this; it's the path to your executable, and you should probably alias it to `runpenrose` in your shell.)
1. Start the Haskell backend: run Penrose with .dsl/.sub/.sty triple, e.g. `runpenrose set-theory-domain/tree.sub set-theory-domain/tree.sty set-theory-domain/setTheory.dsl`. It won't display anything yet because you need to install a frontend (renderer) that the backend can talk to.
1. If you are trying to run one of the examples that uses a plugin (as in its Style program), you will need to install any dependencies listed in that domain's README (e.g. `examples/mesh-domain/README.md`).

Next, install the web dependencies. (Note: __We currently only support Chrome as the front-end browser__)

1. Install `node` + `npm`. On Mac: run `brew install node` anywhere

Next, install `penrose-web`:

   1. cd into `penrose/penrose-web`
   1. run `npm install` there
   1. run `npm run build-lib` there
   1. run `npm link` there

To run this renderer: 

   1. run `npm start` in `penrose/penrose-web`
   1. this will auto-pop-up a tab in your browser running the renderer

Now everything should be working.

   1. The backend (which you should have already started) should communicate with the frontend and produce a diagram in the browser at `localhost:3000`
   1. In the UI, try stepping, autostepping, and resampling the state. You can also drag objects to set a new initial state for the optimization. Output for the backend will appear in the Terminal; output for the frontend will appear in the console.
   1. Terminate both servers (frontend and backend) with `Ctrl-C` when finished.

## Running

* If you made changes in `penrose-web` and the frontend is already started, it should hot reload in the browser.
* To get auto-reload when a Substance, Style, or Domain file is saved, use the Penrose command-line interface (CLI): https://github.com/penrose/penrose/wiki/Using-penrose-cli
* If you check out a branch, you'll likely need to reinstall libraries for both frontend and backend, then rebuild and rerun both of them.
* If you pull changes from a branch, you'll also likely need to reinstall + rebuild the relevant parts of the system.
* If you run into problems, please open an issue and we'll take a look.

## Editing programs

* If you edit Substance/Style/Domain code, you'll need to restart the Haskell backend.
* If you edit Haskell code in the system, you'll need to recompile and restart the Haskell backend.
* If you edit Typescript code, as long as you save the file, the server should hot-reload and restart the frontend in your browser tab. So there is no need to recompile or restart the frontend for most minor code changes. (Some, like changes to type definitions, or ones that cause crashes, will need a restart.)

## Installing the Penrose IDE (for organization members only)

(These instructions are currently deprecated due to changes in `penrose-web`.)

NOTE: **The Penrose IDE is currently only accessible to members of the Penrose GitHub organization.** We hope to make it public soon.

To install:

   1. From the same directory containing `penrose`, run `git clone` on the HTTPS or SSH URL for `https://github.com/penrose/penrose-ide` (so now `penrose/` and `penrose-ide/` are at the same level)
   1. `cd penrose-ide/ide-frontend`
   1. run `npm install`
   1. run `npm link penrose-web` 
   1. cd into `penrose-ide/substance-languageservice`
   1. `npm install`

To run:

   1. cd into `penrose-ide/ide-frontend`
   1. run `npm start`
   1. run `sh scripts/domain-server.sh` to serve the content live
   1. for the main server, run `penrose editor`
   1. (Note: The domain examples that show up are determined by `penrose/penrose/tree/master/examples/*Library.json`)

## Debugging

- Generally, if you encounter problems when running one of the npm processes in `penrose-web`, try `rm package-lock.json` and reinstall. If that fails, try `rm -rf node_modules; rm package-lock.json` and reinstall.
- If you are encountering errors with `node-gyp` on `npm install` and/or `npm link`, you may still be able to run `npm start` without problems and these errors can be ignored. If not (if, for example, you get errors about missing modules when attempting to run `npm start`), check if your `package.json` has changed since working on the current branch. If it has, replace `YOURBRANCH/package.json` and `YOURBRANCH/package-lock.json` with `origin/web-runtime/package.json` and `origin/web-runtime/package-lock.json`. Doing this with `git checkout` is suggested. Then run `npm ci` INSTEAD of `npm install`. Then continue with `npm run build-lib, npm link` and `npm start` as normal.
 - To profile/debug the Haskell backend, you can compile with `stack install --profile` or `stack install --trace` (which gives stack traces)
- For build failures, you may need to clean, rebuild, or find a new build plan:
  - `rm -rf ~/.stack; rm -rf .stack_work`
  - `stack solver --update-config`
  - unregister a package: (may force a clean rebuild) `stack exec -- ghc-pkg unregister pretty-terminal`

## [DEPRECATED] To install the Penrose development environment locally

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
* To install and use the front-end, please refer to [the front-end documentation](https://github.com/penrose/penrose/wiki/React-Rendering-Frontend) for instructions. Essentially, you can navigate to `penrose-web`. Then run `npm install -g typescript` and `npm install` to install TypeScript and the renderer, respectively.
* View the visualization with interactive optimization: run `npm start` to start the front-end. A tab will be automatically opened to load the UI. If not, the terminal output also contains the URL to the front-end.
* You should get a diagram that looks similar to the first one [here](https://github.com/penrose/penrose/wiki/The-LA-Domain-Full-Spec).
* In the UI, try stepping, autostepping, and resampling the state. You can also drag objects to set a new initial state for the optimization. Output will appear in the Terminal.
* Terminate the servers with `Ctrl-C` when finished.
* Note: __Chrome is recommended as the front-end browser__

If you install libraries or change the project structure, you may need to update `penrose.cabal` and `stack.yaml`.

If you use emacs, syntax highlighting is available for DSL, Substance, and Style files [here](https://github.com/penrose/penrose/tree/master/src/penrose-modes).

NOTE: For faster builds, try `stack build --fast`.

NOTE: `stack` will sometimes unregister packages without warning you, resulting in having to rebuild the whole project, which takes 10-20 minutes. To check what `stack` will do beforehand, run `stack build --dry-run` or `stack build --dry-run --profile` (depending on which flags you used for the original build).

## [DEPRECATED] If you've already got everything set up

Navigate to `penrose/examples` and run the following to recompile the system (only if you need to):

```
stack install [--profile] [--fast]
```

To run the Haskell backend:

```
[path to your Penrose executable] [sub] [sty] [domain]
```

## [DEPRECATED] Alloy support

* See README in `TOP/examples/alloy`

## [DEPRECATED] To use the Penrose development environment in Docker

See instructions [here](https://github.com/penrose/penrose/blob/9fdeb5b540703318eafd4fa103272621fc997bd8/docker/README.md).
