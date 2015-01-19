### Three functions

There are currently three distance computation functions, corresponding
to three standard ways to compute color distances:
* [cie_1976](https://en.wikipedia.org/wiki/Color_difference#CIE76)
* [cie_1994](https://en.wikipedia.org/wiki/Color_difference#CIE94)
* [cie_2000](https://en.wikipedia.org/wiki/Color_difference#CIEDE2000)

Each takes two colors and compute their distance. Each variant also
takes an [Environment](Environment) variable that is used to specify how
values should be converted to the needed *LAB* color space.
