### Testing the system

In the top-level directory (referred to as TOP), run either `stack test` or `sudo cabal test`. 

Issue tracker: [#8](https://github.com/penrose/penrose/issues/8)

### Test structure

We use `tasty` for tests, which supports both property-based testing (QuickCheck and SmallCheck) and unit tests (HUnit). `tasty` also has more extensions that you can try out.

Tests are located in `TOP/test`. `TestSuite` contains the tests for the system. There is one test file for each file in the system, located in the corresponding directory. 

So we can test main-esque functions by importing main-esque modules for the testing libraries (which have their own Main module), the Penrose `Main` module has been split into `Main` and `ShadowMain`. Testable main-esque logic should go in `ShadowMain`.

Directory and dependency structure are tracked in `penrose.cabal`, which `stack` depends on to find the right modules.

Code coverage doesn't yet work with our system (`stack test --coverage`).

See [examples](https://github.com/penrose/penrose/wiki/Examples) for the end-to-end examples and regression tests that should work in our system.