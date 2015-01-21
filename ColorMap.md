### Generic class

The [ColorMap class](http://nicuveo.github.io/MCL/doxygen/a00004.html)
is a simple wrapper above `std::map<double, mcl::Color>`. It provides an
easy way to generate dynamic color ranges. The constructor expects any
[interpolation function](Interpolation) and two `DomainFunction`,
specifying the behavior the map should have when requested an
out-of-bounds value.

Using a `ColorMap` is easy: initialize the map with some colors, and
simply query the rest. For instance, a simple rainbow color map can be
generated very easily.

``` c++
using namespace mcl;

auto rainbow = ColorMap::strict(interpolation<HSL>());

rainbow[0.00] = RED;
rainbow[0.33] = LIME;
rainbow[0.67] = BLUE;
rainbow[1.00] = RED;

rainbow.compute(0.50); // precomputes rainbow[0.50] (cyan)
rainbow.get(0.00);     // returns red
rainbow.get(0.10):     // computes (but doesn't store) the color
rainbow.get(-1.0):     // underflow
rainbow.get( 1.1):     // overflow
```

### Static constructors

The three static constructors provide three default behaviors for
handling underflow and overflow.
* `clamp` creates a map that simply clamps the given key value to the
  range of values in the map. In the above example, -1 would be clamped
  to 0, and `get(-1)` would return a red color value.
* `strict` creates a map that throws an `std::domain_error` on out of
  range input.
* `fallback` creates a map that substitutes any invalid color with the
  color given as parameter.
