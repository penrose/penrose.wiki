Debugging tips

* In `Utils`, turn on the debug flags to see additional output
* [Step through code in the ghci debugger](https://github.com/penrose/penrose/commit/c368dcd94c83de80da85265d809e8e846a85e93b#comments)
* [Test autodiff in ghci by taking gradients of small functions](https://gist.github.com/hypotext/1a442ca736556a2fc989edeb7458166c)
* Print intermediate values with `Debug.Trace` (`tr`, `traceShow`, etc.)
* Look at the graph of the analytic gradient in Wolfram Alpha. Check that it has local minima where you want them.
* Check if there are NaNs because a gradient has variables in the denominator, possibly resulting in a divide-by-zero
* Check if objects have disappeared (sizes are set to <= 0) or gone offscreen (coordinates are not on canvas)
* Check if the line search is converging
* Check that the norm of the gradient is decreasing
* Look at the frames and objects in the HTML and the Chrome inspector
* In the browser, use `console.log` (making sure the console displays all debug output)
* Check if all tests are passing
* Try `git bisect` or `git blame` to see how far back the bug goes or when it was introduced