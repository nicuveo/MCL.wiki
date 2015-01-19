### Interpolation functions

[Interpolation functions](file:///home/nicuveo/Work/projs/nauths/mcl/doc/doxygen/html/a00034.html)
expect two colors and a ratio value in the [0..1] range. They do a
linear interpolation of each value.

A template version exists, expecting two color of the same type, which
output is of the same type T. However, the version expecting two
[`Color`](Color) instances still expects a template parameter, giving
over which color space components it should interpolate.

Such interpolation functions can be pre-bounded with the `interpolation`
functions. Each function also has a variant that takes an
[Environment](Environment) variable, is used to specify how values
should be converted to the desired interpolation color space.
