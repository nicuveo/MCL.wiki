### Common class

Although each color space class can be used separately, it is usually
helpful to be able to express algorithms or behavior over any color, be
it in the *RGB* or the *LAB* color space.

In order to keep the spaces classes lightweight, the *MCL* uses
`boost::variant` to provide an "algebraic" `Color` type. A `Color`
instance can be implicitly constructed from any color space instance.

### Access

Being a `boost::variant`, the inner color space instance can be accessed
via `boost::apply_visitor`. There are also two access template methods:
`get` and `to`.

* `get<T>` returns a `T` instance. Const versions return a copy, while
  non-const convert the internal object and return a const reference to
  it.
* `to<T>` only changes the internal representation, and still returns a
  `Color` instance. Non-const versions return a reference, while
  non-const versions return a copy.

### Operators

Just as each color space class, `Color` implements equality operators
(two `Color` instances are equal if and only if their internal objects
share the same type and are bitwise equal). It also overrides `<<` and
`>>` unless `MCL_NO_IOSTREAM_OPS` is defined.
