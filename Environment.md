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
  * what is the [white point](fixme) of the chosen color space,
  * a *CMYK* <-> *XYZ* `Profile`,
  * a *RGB* <-> *XYZ* `Profile`.

A
[Profile]([Environment](http://nicuveo.github.io/MCL/doxygen/a00005.html))
is just a pair of functions to convert to and from *XYZ*.


### Customization

By default, all functions use the default *Environment*. It corresponds
to the *sRGB* color space with a [D65](fixme) white point. The *DEFAULT*
static member that holds it is **mutable**, which means you can override
it to specify a system-wide default value.

Specifying a custom environment allows one to use other libraries such
as [*littleCMS*](fixme) to perform more complex operations, such as
using an *ICC* profile for *CMYK* conversion. When constructing a
`Profile` instance, one can also specify a callback that will be called
upon destruction of the instance.
