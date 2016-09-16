The Object class is the base class for all script types. It is mostly of interest for creating new types (see API docs for C++ methods), but also includes some basic script methods.

Many of the basic operators (`[]`, `+`, etc.) are implemented as virtual C++ methods on Object, however the default implementations throw `NoSuchMethod`, so it is as if they do not exist to script code.

The `false` and `nil` object instances evaluate to `false` in a Boolean context, all other instances are `true`, include zero and empty strings.

## Methods
### `to_s`
Returns the value of the C++ `Object::to_string` virtual method. The default implementation calls `inspect`.

### `inspect`
Returns the value of the C++ `Object::inspect` virtual method. The default implementation returns the type name and heap memory address as a string.

### `==`, `!=`
Implemented by `Object::eq`. The default implementation compares object identity.

### `<`, `<=`, `>`, `>=`, `<=>`
Implemented by `Object::cmp`. The default implementation throws `UnorderableTypeError`.
