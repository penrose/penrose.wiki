## Building
1. Clone [this repository](https://github.com/penrose/penrose).
    * If you are unfamiliar with GitHub. See these [instructions for cloning Github repositories](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository).
2. Prerequisites: [Node](https://nodejs.org/en/) v12+ and [Yarn](https://classic.yarnpkg.com/en/docs/install)
    - On Mac, run `brew install node` to install Node and `npm install --global yarn` to install yarn.
3. In the project root directory, run `yarn` to install all dependencies.

## Running
1. Run `yarn start` in the project root directory. A browser window should automatically pop out, and it takes a few seconds to load. 
2. Open another terminal window and navigate to the the project root directory. 
3. Navigate to the `examples/set-theory-domain` subdirectory of the repository root.
4. Run `roger watch nested.sub venn.sty setTheory.dsl`.
5. Click the reconnect button, and voilà!✨ See the results in your browser.
6. Click the autostep button to optimize your diagram. 

<!--
![Yarn start](https://github.com/penrose/penrose/blob/docs-edit/assets/building-and-running/yarn_start.png)
You should see something like this. 
 -->

<!--
![Building and running interface](https://github.com/penrose/penrose/blob/docs-edit/assets/building-and-running/running.png)
You should see something like this in your browser window.
-->