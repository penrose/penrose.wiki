(updated on 2022-03-23 at commit d1aef47c07d3aef57f7b42ce761bfeb94229422d)

We have a [`packages/examples/src/registry.json`](https://github.com/penrose/penrose/blob/d1aef47c07d3aef57f7b42ce761bfeb94229422d/packages/examples/src/registry.json) file which lists several diagrams from the [`packages/examples/src/`](https://github.com/penrose/penrose/tree/d1aef47c07d3aef57f7b42ce761bfeb94229422d/packages/examples/src) directory. All the `"trios"` listed in this file are automatically run by [`packages/core/src/__tests__/overall.test.ts`](https://github.com/penrose/penrose/blob/d1aef47c07d3aef57f7b42ce761bfeb94229422d/packages/core/src/__tests__/overall.test.ts) to produce the SVG files in [`diagrams/`](https://github.com/penrose/penrose/tree/d1aef47c07d3aef57f7b42ce761bfeb94229422d/diagrams).

If you create a new diagram in `packages/examples/src/` and you'd like to make sure that future changes to Penrose don't inadvertently break your diagram, go ahead add it to the registry! For instance, let's say you create this directory under `packages/examples/src/`:

```
packages/examples/src/foo-domain
├── mydomain.dsl
├── bar.sty
└── baz.sub
```

The first step in adding this to the registry is to add the domain under `"domains"`:

```json
"foo": {
  "name": "My Domain",
  "URI": "foo-domain/mydomain.dsl"
}
```

Next you can add the style under `"styles"` referring to that domain:

```json
"mystyle": {
  "domain": "foo",
  "name": "My Style",
  "URI": "foo-domain/bar.sty"
}
```

And similarly the substance would go under `"substances"`:

```json
"mysubstance": {
  "domain": "foo",
  "name": "My Substance",
  "URI": "foo-domain/baz.sub"
}
```

Then, if you find that these give a nice diagram using variation `CedarEagle308`, you can add the following under `"trios"`:

```json
{
  "substance": "mysubstance",
  "style": "mystyle",
  "domain": "foo",
  "variation": "CedarEagle308"
}
```

And you're almost done! If you were to commit and push this right now, CI would fail because it would see that you added a new diagram to the registry without adding its output SVG file to the `diagrams/` directory. The last thing you need to do is generate that output and check it into Git.

The easiest way to do this is to run the part of the test suite responsible for checking the registry. As mentioned above, this can be found in the `overall` test suite in `@penrose/core`. The name of the specific test corresponding to your new diagram is formed by concatenating the substance ID and style ID with a hyphen in between:

```sh
cd packages/examples/
yarn build
cd ../core/
yarn test overall -t mysubstance-mystyle
```

This should generate a `diagrams/mysubstance-mystyle.svg` file. Now just commit and push, and you're on your way!

_**Note:**_ some features relating to text are currently not deterministic across different operating systems, so diagrams using those features cannot be included in the registry. See these pull requests for examples of those limitations:

- [feat: Make Penrose deterministic](https://github.com/penrose/penrose/pull/864)
- [test: Check word cloud example output in CI](https://github.com/penrose/penrose/pull/876)