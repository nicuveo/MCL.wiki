### Classes

Each color space in the *MML* is a distinct class. The *MML* provides:
  * [CMY](http://nicuveo.github.io/MCL/doxygen/a00001.html)
  * [CMYK](http://nicuveo.github.io/MCL/doxygen/a00002.html)
  * [HSL](http://nicuveo.github.io/MCL/doxygen/a00006.html)
  * [HSV](http://nicuveo.github.io/MCL/doxygen/a00007.html)
  * [LAB](http://nicuveo.github.io/MCL/doxygen/a00008.html)
  * [LCH](http://nicuveo.github.io/MCL/doxygen/a00009.html)
  * [RGB](http://nicuveo.github.io/MCL/doxygen/a00013.html)
  * [RGBf](http://nicuveo.github.io/MCL/doxygen/a00013.html)
  * [RGBub](http://nicuveo.github.io/MCL/doxygen/a00013.html)
  * [XYZ](http://nicuveo.github.io/MCL/doxygen/a00019.html)

Each of those provide named getters / setters, including an `alpha`
property. They are implemented as a `std::array` (public inheritance).

### Size

More importantly, each is *lightweight*. No virtual metod, no additional
data. This means that the size of an instance is always `n *
sizeof(type)`. For instance, an `RGB` instance has size 32 (*type* =
`double`, *n* = 4: R, G, B, A). All classes use `double` as their value
type, except `RGBf` (`float`) and `RGBub` (`unsigned char`).

Being lightweight allows for easy packing. For instance, a vector of
`RGBf` instances can easily be passed to *OpenGL* as a `float*`.

### ID

Each color space type is identified by an enum value from
[SpaceType](http://nicuveo.github.io/MCL/doxygen/a00062.html). Each of
the aforementioned classes has a static method that returns the
corresponding value.

### Operators

Each class has equality operators inherited from `std::array`. They
also override `<<` and `>>` unless `MCL_NO_IOSTREAM_OPS` is defined.

**WARNING**: due to those classes inheriting publicly from `std::array`,
it is a valid but meaningless operation to compare instances from
different color spaces for equality.
