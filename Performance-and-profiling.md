## Building, profiling, and running

To build the system: `stack build --profile` 

To run it: `stack exec -- <path-to-penrose-binary> +RTS -p -RTS <command-line flags>`

e.g. `stack exec -- /Users/$USERNAME/.local/bin/penrose +RTS -p -RTS linear-algebra-domain/vectorsAddition-3.sub linear-algebra-domain/linear-algebra.sty linear-algebra-domain/linear-algebra.dsl`

To view the profile: `examples/` will contain a file called `penrose.prof` 

## Performance

Take a look at the Haskell [performance checklist](https://github.com/haskell-perf/checklist) too.

To use GHC flags: `stack build --profile --ghc-options="-Wall -Werror -O3"`

[Haskell performance resource](https://wiki.haskell.org/Performance)

[Haskell performance suffers with overloading](https://wiki.haskell.org/Performance/Overloading)

Strategy from ["High-performance Haskell"](https://www.dropbox.com/s/jnjwledvugna5ed/Screenshot%202019-04-30%2015.39.00.png?dl=0)

## To get better Haskell reports

Try inlining functions, using `seq` to force evaluation, and setting cost centers. Also see the GHC guide on [profiling](https://downloads.haskell.org/~ghc/latest/docs/html/users_guide/profiling.html).

## Profiling the front-end

See this Chrome DevTools [writeup](https://developers.google.com/web/tools/chrome-devtools/rendering-tools/).

## Related GitHub issues

[Profiling optimization](https://github.com/penrose/penrose/issues/13)

[Debugging optimization](https://github.com/penrose/penrose/issues/116)

