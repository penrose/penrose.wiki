## Installation
1. Clone [this repository](https://github.com/penrose/penrose).
    * If you are unfamiliar with GitHub. See these [instructions for cloning GitHub repositories](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository).
2. Prerequisites: [Node](https://nodejs.org/en/) v14+ and [Yarn](https://classic.yarnpkg.com/en/docs/install)
    ### OSX
    - On Mac, run `brew install node` to install Node and `npm install --global yarn` to install yarn.
    - For M1 MacBooks, `node-canvas` (one of `@penrose/automator`'s dependencies) requires some native packages to be installed first. Run `brew install pkg-config cairo pango libpng jpeg giflib librsvg` before running `yarn`.
    ### Windows WSL
    You will have to install nvm and Node.js before you can install yarn.
    - Guide for installing nvm and Node.js: https://simplernerd.com/install-node-npm-wsl2/
    - Guide for installing yarn: https://dev.to/bonstine/installing-yarn-on-wsl-38p2
3. In the project root directory, run `yarn` to install all dependencies.
4. In `/packages/roger`, run `yarn install-global` (which will put `roger` on your global path)

## Running
1. Run `yarn start` in the root of the repository in your local file system. 
2. Open `http://localhost:3000` in your browser. The first page load may take a little bit and you should see something like this after it loads:

![Yarn start](assets/ide-startup.png)

4. Navigate to the `/packages/examples/src/` subdirectory of the repository root.
5. Run `roger watch` and refresh in the browser. You should see that the `roger` tab now has three drop-down tabs:

![Roger watch start](assets/roger-startup.png)

6. Type in the drop down to search for any Penrose trio in `/packages/examples/src/`, for example:

* Substance: `set-theory-domain/tree.sub`
* Style: `set-theory-domain/venn.sty`
* Domain: `set-theory-domain/setTheory.dsl`

...and voilà!✨ See the results in your browser.

![Building and running interface](assets/roger-loaded.png)
You should see something like this in your browser window.

## Production build

In the project root directory, run `yarn build` to build all Penrose packages. If you need typechecking, run `yarn typecheck` to typecheck all packages.