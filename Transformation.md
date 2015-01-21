### Endomorphisms

The *MCL* provides endomorphic (`T -> T`) color transformations. By also
defining *monoidal* operations on them, it provides operations such as
composition and folding.

Some of those
[transforms](http://nicuveo.github.io/MCL/doxygen/a00066.html) operate
on any type `T`, meaning either on specific color spaces such as *RGB*
or on the generic `Color` class. Some do operate only on the `Color`
class.

### Overview

The *MCL* currently includes the following transforms:
  * greyed / grayed: converts color to grayscale
  * to_opaque: sets alpha to maximum value
  * to_transparent: sets alpha to minimum value
  * with_alpha: overrides alpha with given value
  * with_lightness: sets the *LAB* lightness of the color
  * rounded: rounds the color components to the given precision (default is 0.001)
  * clamped: clamps the components to the acceptable values of the color space
  * to (`Color` only): changes the internal representation of the color

Those functions exist in two variants: direct and indirect. Direct
versions are the endomorphisms themselves, while indirect versions
create endomorphic bindings for later use.

### Monoid and examples

``` c++
using namespace mcl;

typedef Endomorphism<Color> ColorTransform; // Color -> Color

ColorTransform t1 = opaque<Color>();        // sets alpha to maximum
ColorTransform t2 = grey<Color>();          // converts to grayscale
ColorTransform t3 = to<RGBub>();            // converts to unsigned byte RGB
ColorTransform tr = (t3 , t2 , t1);         // (,) composes endomorphisms

Color c1 = RGB(1, 0, 1);
Color c2 = c1 | t1                          // equivalent to t1(c1)
Color c3 = tr(c1)                           // equivalent to t3(t2(t1(c)))
```

The operators `|` and `,` are simple aliases to function application and
to a call to `compose`, respectively. You can prevent them from being
overloaded by defining `MCL_NO_ENDOMORPHISM_OPS` at compilation time.
