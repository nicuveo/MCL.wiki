Alright, so, you want to use the *MCL*. This page will cover some common
use cases, in order to walk you through the features it provides. But
first of all, let's configure our small test project.

### Setup

In order to use the *MCL*, there is only one header you need to include;
it's `<nauths/mcl/mcl.hh>`. To compile, you need to use `-std=c++11` and
`-lmcl`. Here's a minimalistic example.

``` c++
// test.cc
#include <nauths/mcl/mcl.hh>

int main(int argc, char const* const* argv)
{
}
```

``` Makefile
# Makefile
test: test.cc
        g++ -std=c++11 test.cc -lmcl -o test
```

### Converting colors

Let's say your program's users enter colors by giving *HSV*
values. However, internally, you need to manipulate *RGB* values. The
*MCL* provides:
  * a `RGB` class,
  * a `HSV` class,
  * a `to<To, From>` template function.

Let's create a `convert` function for our program.

``` c++
mcl::RGB convert(double user_h, double user_s, double user_v)
{
  mcl::HSV input(user_h, user_s, user_v);
  return mcl::to<mcl::RGB>(input);
}
```

### Common color type

However, your requirements change: your user might input either *HSV*,
*HSL* or *RGB* colors, and your program needs to handle all three. While
it is common in such cases to derive all color classes from a common
interface, the *MCL* chooses instead to use an
[algebraic data type](http://en.wikipedia.org/wiki/Algebraic_data_type),
here the `Color` class.

``` c++
std::vector<mcl::Color> data;

void add_rgb(double r, double g, double b)
{
  data.push_back(mcl::RGB(r, g, b));
}

void add_hsv(double h, double s, double v)
{
  data.push_back(mcl::HSV(h, s, v));
}

void add_hsl(double h, double s, double l)
{
  data.push_back(mcl::HSL(h, s, l));
}
```

### Input and output

If you ever need to read or print colors, the *MCL* provides a default
way to represent colors and color spaces. This allows you to easily read
/ write colors to a string or a stream. The `read` function also accepts
all [X11 / SVG color names](https://en.wikipedia.org/wiki/X11_color_names).

``` c++
void test()
{
  assert(mcl::show(mcl::read<mcl::Color>("red")) == "RGBub(255,0,0)");
}
```
