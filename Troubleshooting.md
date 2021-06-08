# Testing

> Pre-commit hooks are not running. Why?

Run `git config --unset core.hookspath` to reset the path for hooks. Then run `yarn` to install all dependencies again, which should re-install husky correctly this time.

> Where are the results of the automated tests saved?

`yarn test` is already running `overall.test.ts`, which writes the diagrams to `/tmp/diagrams`.

> How to run the tests automatically?

Run `yarn test:watch`.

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

# Dealing with build problems

> What to do if I have a build problem (e.g. my pre-commit hook fails due to the build)?

Try `yarn clean` then the usual sequence of commands (`yarn; yarn run build; yarn start`).