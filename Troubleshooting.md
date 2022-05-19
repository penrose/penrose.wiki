# Builds

> How to refresh the build?

Run `yarn clean`, which deletes `node_modules` and `build` folders in all packages.

> How do we get sourcemaps?

We have two build systems, Estrella and rollup. Estrella is only run when you are doing `yarn start`. 

For all other cases we use rollup, which can be run using `yarn watch-slow` in `core`. 

That will not serve `browser-ui`, so you have to separately start it (go to `browser-ui` and do `yarn start` there).

> What to do if I have a build problem (e.g. the CI fails due to the build)?

Try `yarn clean` then the usual sequence of commands (`yarn; yarn run build; yarn start`).

> What to do if I'm getting errors about `node-pre-gyp` after running `yarn`?

`@penrose/automator` depends on `node-canvas`, which requires Cairo. As suggested [here](https://github.com/Automattic/node-canvas/issues/1733#issuecomment-761703018), run `brew install pkg-config cairo pango libpng jpeg giflib librsvg` to install Cairo and then run `yarn`.

> `@penrose/roger` is not working as expected and I think it might be out of date, how can I re-install it?

Run `yarn unlink` in `packages/roger`, and then run `yarn build`.

# Testing

> Pre-commit hooks are not running. Why?

Run `git config --unset core.hookspath` to reset the path for hooks. Then run `yarn` to install all dependencies again, which should re-install husky correctly this time.

> Where are the results of the automated tests saved?

`yarn test` is already running `overall.test.ts`, which writes the diagrams to `/tmp/diagrams`.

> How to run the tests automatically?

Run `yarn test:watch` in `packages/core`.

# Debugging

> How to run Penrose with sourcemaps and symbols defined for the Chrome debugger?

In `packages/browser-ui`, run `yarn run watch-cra`. (? — currently doesn't work)

# Adding packages

> How to add a new package?

If it's a project dependency, run `yarn add $PACKAGE_NAME` in the relevant directory (e.g. `browser-ui/`). Note we don't use `npm`.

If it's a dev dependency, run `yarn add -d $PACKAGE_NAME` in the relevant directory.

If you use a package that involves the DOM, you probably want the `react` version (e.g. `react-graph-vis` instead of `visjs`).

# Importing

> How to import types/functions out of `core` into other projects like `browser-ui`?

Import into `core/index.ts` and export from there again, then import into your project.

