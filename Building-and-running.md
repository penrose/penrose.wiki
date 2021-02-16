## Building
1. Clone [this repository](https://github.com/penrose/penrose).
    * If you are unfamiliar with GitHub. See these [instructions for cloning GitHub repositories](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository).
2. Prerequisites: [Node](https://nodejs.org/en/) v12+ and [Yarn](https://classic.yarnpkg.com/en/docs/install)
    - On Mac, run `brew install node` to install Node and `npm install --global yarn` to install yarn.
3. In the project root directory, run `yarn` to install all dependencies.
4. In the same directory, run `yarn build` to build all Penrose packages.

## Running
1. Run `yarn start` in the project root directory. A browser window should automatically pop out, and it takes a few seconds to load.

![Yarn start](https://github.com/penrose/penrose/blob/docs-edit/assets/building-and-running/yarn_start.png)
You should see something like this. 
 
2. Open another terminal window and navigate to the the project root directory. 
3. Navigate to the `examples/set-theory-domain` subdirectory of the repository root.
4. Run `npx roger watch nested.sub venn.sty setTheory.dsl`.
5. Click the reconnect button, and voilà!✨ See the results in your browser.

![Building and running interface](https://github.com/penrose/penrose/blob/docs-edit/assets/building-and-running/running.png)
You should see something like this in your browser window.

6. Click the autostep button to optimize your diagram. 