Parameters can be specified for the runtime in a JSON file as such:

```
runpenrose --config=opt-config/test.json sub/twosets.sub sty/transform-rect.sty dsll/setTheory.dsl
```

A configuration looks like this:

```
{"useSecondOrder": false}
```

Available parameters can be found in the `OptConfig` type defined in `GenOptProblem`. 

All functions involved in the optimization are passed a `config` parameter containing the configuration values passed in at runtime.

TODO
- optimization policies
- output
- weights
- debugging