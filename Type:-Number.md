The `Number` class represents numeric values using a `double`. This is used for all numeric literals, and fulfills the role of the various numeric types (`Numeric`, `Integer`, `Bignum`, `Fixnum`, `Float`).

Most methods are the same as the Ruby methods.

   * `to_f`, `to_d`: Returns the same number.
   * `to_i`: Returns a number truncated by `std::trunc(double)`.
   * `number * number`, `number / number`, `number + number`, `number - number`: double precision arithmetic.
   * `number % number`: Returns `std::fmod(double, double)`.
   * `number ** number`: Returns `std::pow(double, double)`.
   * `-number`
   * `number << number`, `number >> number`, `number & number`, `number | number`, `number ^ number`, `~number`: Bit operators which cast both numbers to `int`.
   * `abs`
   * `ceil`
   * `floor`
   * `next_float`
   * `prev_float`
