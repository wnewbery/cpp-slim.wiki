The `Symbol` type represents process-wide unique strings, allowing for fast comparison via identity, but somewhat slower creation. The script parser creates instances at compile time to avoid the expense on every execution.

C++ code can get instances using `slim::symbol(string)`, which is thread safe.

## Methods

   * `==`, `!=`
   * `<=>`: Uses the internal String object for comparison.
   * `to_s`: Returns the internal String object.

