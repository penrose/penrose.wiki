## Installing
1. Install [Node.js](https://nodejs.org/en/) (On Mac with Homebrew: `brew install node`).
2. Run `npm i -g lerna` to install [Lerna](https://www.npmjs.com/package/lerna). 
3. Navigate to the root of the repository on your local machine (`git pull` the latest version if you don't have it already).
4. Run `npm run bootstrap` to install dependencies.
5. Run `cd packages/penrose-core` to change directories to the penrose core engine.
6. Run `npm run install-cli` to install the `roger` command line interface for Penrose.

## Running
1. Run `npm start` in `packages/penrose-core` to start the Penrose engine.
2. Open another terminal window.
3. Navigate to the examples/set-theory-domain subdirectory of the repository root.
4. Run `roger watch nested.sub venn.sty setTheory.dsl`
5. See the results in your browser.
6. Click the autostep button to optimize your diagram.