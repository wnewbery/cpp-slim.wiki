The `Hash` object stores an ordered set of key-value pairs. The order is the order in which each unique key was added to the array.

Scripts can create array hash using curly brackets, e.g. `{}` (empty), `{a: 5}`, `{a: 5, 5 => true}`.

Most methods are the same as the Ruby hash methods.

   * `==`, `!=`, `<=>`
   * `[key]`
   * `dup`
   * `empty?`
   * `fetch key`, `fetch key, default`: A block is not supported.
   * `flatten level=0`
   * `has_key? key`, `key? key`
   * `has_value? value`, `value? value`
   * `invert`
   * `key value`
   * `keys`
   * `length`, `size`
   * `merge other`: A block is not supported.
   * `to_a`
   * `to_h`
   * `values`
