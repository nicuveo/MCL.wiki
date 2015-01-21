### Profiles

As mentioned on the [Convert](Convert) page, there are three groups of
color spaces: print, screen, and device independent. By default, all
conversions from one group to another assume the
[*sRGB* color space](https://en.wikipedia.org/wiki/SRGB). However, all
functions or methods that might have to perform such a conversion have a
variant that takes an
[Environment](http://nicuveo.github.io/MCL/doxygen/a00005.html)
instance.

An environment specifies three things:
  * what is the [white point](https://en.wikipedia.org/wiki/White_point) of the chosen color space,
  * a *CMYK* <-> *XYZ* `Profile`,
  * a *RGB* <-> *XYZ* `Profile`.

A
[Profile](http://nicuveo.github.io/MCL/doxygen/a00012.html)
is just a pair of functions to convert to and from *XYZ*.


### Customization

By default, all functions use the default *Environment*. It corresponds
to the *sRGB* color space with a
[D65](https://en.wikipedia.org/wiki/CIE_Standard_Illuminant_D65) white
point. The *DEFAULT* static member that holds it is **mutable**, which
means you can override it to specify a system-wide default value.

Specifying a custom environment allows one to use other libraries such
as [*littleCMS*](https://en.wikipedia.org/wiki/Little_CMS) to perform
more complex operations, such as using an *ICC* profile for *CMYK*
conversion. When constructing a `Profile` instance, one can also specify
a callback that will be called upon destruction of the instance.
