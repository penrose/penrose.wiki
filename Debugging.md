Debugging tips (starting with the most useful tips)

Don't forget that Haskell is lazily evaluated, so the stepping and tracing output might not be what you expect.

* Prevent bugs in the first place by writing property-based tests and unit tests before you start your code!
* Check if all tests are passing
* In `Utils`, turn on the debug flags to see additional output
* Optimization slow? Try turning off all the debug flags.
* Try removing different lines from Substance and Style programs to find a minimal example, minimal objective function, or minimal combination of functions that fails
* Print intermediate values with `Debug.Trace` (`tr`, `traceShow`, etc.)
* Use `error` to stop the code when an assertion is violated (e.g. a NaN appears as an argument to an objective function)
* [Step through code in the ghci debugger](https://github.com/penrose/penrose/commit/c368dcd94c83de80da85265d809e8e846a85e93b#comments)
* [Test autodiff in ghci by taking gradients of small functions](https://gist.github.com/hypotext/1a442ca736556a2fc989edeb7458166c)
* Look at the graph of the analytic gradient in Wolfram Alpha. Check that it has local minima where you want them.
* Check if there are NaNs because a gradient has variables in the denominator, possibly resulting in a divide-by-zero
* Check which fields are set to NaNs, and take a closer look at objective functions that vary as a function of those fields
* Check if objects have disappeared (sizes are set to <= 0) or gone offscreen (coordinates are not on canvas)
* Check if the line search is converging (or at least terminating)
* Check if the optimization is converging (or at least terminating), e.g. check that the norm of the gradient is decreasing
* Make sure the Substance and Style programs were parsed correctly
* Look at the frames and objects in the HTML and the Chrome inspector. Check that the objects are present in the SVG and that the server has received the frames
* Check that objects are being packed and unpacked correctly, and that their order in the state has not changed
* In the browser, use `console.log` (making sure the console displays all debug output)
* Try `git bisect` or `git blame` to see how far back the bug goes or when it was introduced