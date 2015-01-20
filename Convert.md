### Overview

The *MCL* provides tools to easily convert from one color space to
another. There is a simple `to<To, From>` function dedicated to that
purpose. It inputs and outputs any [color space](Spaces) instance or any
[`Color`](Color) instance.

``` c++
void print(const mcl::RGB& color)
{
  std::cout << mcl::to<HSV>(color) << std::endl;
  std::cout << mcl::to<LCH>(color) << std::endl;
  std::cout << mcl::to<XYZ>(color) << std::endl;
}
```

### Details

In order to implement the *n* squared possible conversions, or rather in
order not to do so, the *MCL* uses indirect conversions. Each color
space has a reference in its space group, through which each conversion
goes.

<img src="img/convert.png" />

Color spaces are separated in three groups:
* screen: ***RGB***, *HSL*, *HSV*;
* print: ***CMYK***, *CMY*;
* device independent: ***XYZ***, *LAB*, *LCH*.

Each edge in the graph above represents a hard-coded
transformation. Conversion from one color space to another just follows
edges of the graph. For instance, conversion from *HSV* to *LAB* goes
through *RGB* then *XYZ*.

By default, the *MCL* uses the
[*SRGB* color space](https://en.wikipedia.org/wiki/SRGB) back and forth
between *XYZ* and *RGB*, and between *XYZ* and *CMYK*. However, this
behavior [can be customized](Environment) in order to use any wanted
custom color space or *ICC* profile...
