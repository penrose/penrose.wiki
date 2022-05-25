## Installation
1. Clone [this repository](https://github.com/penrose/penrose).
    * If you are unfamiliar with GitHub. See these [instructions for cloning GitHub repositories](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository).
2. Prerequisites: [Node](https://nodejs.org/en/) v12+ and [Yarn](https://classic.yarnpkg.com/en/docs/install)
    - On Mac, run `brew install node` to install Node and `npm install --global yarn` to install yarn.
    - For M1 MacBooks, `node-canvas` (one of `@penrose/automator`'s dependencies) requires some native packages to be installed first. Run `brew install pkg-config cairo pango libpng jpeg giflib librsvg` before running `yarn`.
3. In the project root directory, run `yarn` to install all dependencies.
4. In `/packages/roger`, run `yarn install-global` (which will put `roger` on your global path)

## Running
1. Run `yarn start` in the root of the repository in your local file system. 
2. Open `http://localhost:3000/` in your browser. You should see something like this:

![Yarn start](https://github.com/penrose/penrose/blob/docs-edit/assets/building-and-running/yarn_start.png)

 
3. Open another terminal window and navigate to the project root directory. 
4. Navigate to the `packages/examples/src/set-theory-domain/` subdirectory of the repository root.
5. Run `npx roger watch`.
6. Click the reconnect button, and voilà!✨ See the results in your browser.

![Building and running interface](https://github.com/penrose/penrose/blob/docs-edit/assets/building-and-running/running.png)
You should see something like this in your browser window.

6. Click the `autostep` button to optimize your diagram. 

## Production build

In the project root directory, run `yarn build` to build all Penrose packages. If you need typechecking, run `yarn typecheck` to typecheck all packages.