# Testing

> Pre-commit hooks are not running. Why?

Run `git config --unset core.hookspath` to reset the path for hooks. Then run `yarn` to install all dependencies again, which should re-install husky correctly this time.

> Where are the results of the automated tests saved?

`yarn test` is already running `overall.test.ts`, which writes the diagrams to `/tmp/diagrams`.

> How to run the tests automatically?

Run `yarn test:watch`.

# Debugging

> How to run Penrose with sourcemaps and symbols defined for the Chrome debugger?

In `packages/core`, run `yarn run watch-slow`. (? — currently doesn't work)