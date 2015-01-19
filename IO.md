### IO functions

The *MCL* provides two functions to read and write colors from string or
streams:
[`show<T>` and `read<T>`](http://nicuveo.github.io/MCL/doxygen/a00036.html). For
`read`, the `T` type parameter tells which type should be the output
(`Color` being the most "generic" choice). If it's a different color
space than the one in input, say `read<mcl::HSV>("RGB(1,0,0)")`, the
created color will be converted to the desired output format.

### IO operators

Unless `MCL_NO_IOSTREAM_OPS` is defined, `<<` and `>>` operators are
defined as aliases to `mcl::show` and `mcl::read` for all types.

### Color space format

The [SpaceType](http://nicuveo.github.io/MCL/doxygen/a00062.html) enum
values are also handled by `show` and `read`. They behave just as you
would expect. `read` is not case-sensitive.

``` c++
void test()
{
  assert(mcl::show(mcl::spaces::RGB) == "RGB");
  assert(mcl::read<mcl::SpaceType>("hsv") == mcl::spaces::HSV);
}
```

### Color format

For colors, `read` accepts a very specific format: the space type, and a
list of comma separated values between parentheses. Spaces between
values are allowed. `show` outputs in the same format, but without any
space. Furthermore, `read` also accepts any
[X11 / SVG color name](https://en.wikipedia.org/wiki/X11_color_names),
case insensitive.


``` c++
void test()
{
  using namespace mcl;

  Color c0 = read<Color>("rgbub ( 0 , 255 , 255, 255 )"); // R, G, B, A
  Color c1 = read<Color>("rgbub ( 0 , 255 , 255 )");      // alpha is optional
  Color c2 = read<Color>("cyan");                         // alpha is full by default

  assert(c0 == c1);
  assert(c1 == c2);

  assert(show(c0) == "RGBub(0,255,255)");                 // default alpha is not printed
  assert(show(c1) == "RGBub(0,255,255)");
  assert(show(c2) == "RGBub(0,255,255)");
}
```
