## Download

```bash
wget --no-check-certificate http://github.com/nicuveo/MCL/archive/master.zip -O mcl.zip
unzip mcl.zip
cd MCL-master
```

## Build and install

The *MCL* is almost pure *C++11*, except for *Boost*. It requires:
  * g++ 4.8 or newer
  * boost 1.54 or newer

```bash
make
make install # PREFIX=/usr/local
```

## Building Doxygen documentation

Although the *html* version can be browsed online, if you want to toy with doxygen documentation or generate alternative versions (such as *LaTeX*), you can do so locally. It is generated in `docs/doxygen`.

```bash
make doc
```

## Run tests

Running the whole test suite requires having both *cppcheck* and *gcov* /
*lcov*.

```bash
make check
```

This is equivalent to:

```bash
cd check
make run      # runs all tests
make analysis # runs cppcheck on all code
make coverage # generates coverage report in doc/coverage
```

## Miscellaneous

```bash
make flower # prints a beautiful flower!
```