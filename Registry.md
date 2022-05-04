(updated on 2022-05-04 at commit [`dc507855ac6d18fc7033c1df7f75efcc181e20c4`](https://github.com/penrose/penrose/tree/dc507855ac6d18fc7033c1df7f75efcc181e20c4))

We have a [`packages/examples/src/registry.json`](https://github.com/penrose/penrose/blob/dc507855ac6d18fc7033c1df7f75efcc181e20c4/packages/examples/src/registry.json) file which lists several diagrams from the [`packages/examples/src/`](https://github.com/penrose/penrose/tree/dc507855ac6d18fc7033c1df7f75efcc181e20c4/packages/examples/src) directory. All the `"trios"` listed in this file are automatically run [in GitHub Actions](https://github.com/penrose/penrose/blob/dc507855ac6d18fc7033c1df7f75efcc181e20c4/.github/workflows/build.yml#L22-L23) to produce the SVG files in [`diagrams/`](https://github.com/penrose/penrose/tree/dc507855ac6d18fc7033c1df7f75efcc181e20c4/diagrams).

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

The easiest way to do this is to run `@penrose/automator` locally on the registry:

```sh
yarn
cd packages/examples/
yarn build
cd ../core/
yarn build
cd ../automator/
yarn start batch registry.json ../../diagrams/ --src-prefix=../examples/src/
```

This should regenerate everything in `diagrams/`. Now just commit and push, and you're on your way!

_**Note:**_ some features relating to text are currently not deterministic across different operating systems, so diagrams using those features cannot be included in the registry. See these pull requests for examples of those limitations:

- [feat: Make Penrose deterministic](https://github.com/penrose/penrose/pull/864)
- [test: Check word cloud example output in CI](https://github.com/penrose/penrose/pull/876)