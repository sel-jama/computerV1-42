# Computor V1

[Parser and solver architecture](#parser-and-solver-architecture) · [Build and additional inputs](#build-and-additional-inputs) · [Numerical behavior](#numerical-behavior)

~~~console
$ ./computor '1 * X^2 - 5 * X^1 + 6 * X^0 = 0'
Reduced form: 6 * X^0 - 5 * X^1 + 1 * X^2 = 0
Polynomial degree: 2
Discriminant is strictly positive, the two solutions are:
2
3
~~~

Both roots satisfy the original equation. The program first moves all terms to the left, groups coefficients by exponent, and chooses a solver based on the reduced degree.

**Build** with `make` and a C++11-capable `g++`. Supply one quoted equation, or launch `./computor` and enter it on standard input.

**Source guide** · [Parsing and combining terms](parse.cpp) · [Degree, discriminant, and solutions](math.cpp) · [Entry point](main.cpp)

Constant, linear, and quadratic equations are handled with floating-point coefficients. Higher degrees produce a diagnostic.

## Parser and solver architecture

The parser removes spaces, normalizes variable case, separates the equation around `=`, and splits each side into signed terms. Right-side signs are inverted before coefficients are accumulated by exponent in `std::map<int, double>`. The calculator receives both display terms and the nonzero terms used to determine degree.

| Reduced degree | Calculation |
| --- | --- |
| 0 | Decide whether all real numbers or no values satisfy the equation |
| 1 | Solve `ax + b = 0` with `-b/a` |
| 2 | Evaluate `b² - 4ac` and choose the two-root, repeated-root, or complex-root branch |
| Greater than 2 | Print the unsupported-degree diagnostic |

[header.hpp](header.hpp) declares the parser, calculator, and term representation. [utils.cpp](utils.cpp) supplies numeric helpers, including the square-root calculation. [main.cpp](main.cpp) accepts an equation from argv or stdin and reports exceptions as errors.

## Build and additional inputs

Use Make and `g++` with C++11 support.

~~~sh
make
./computor '2 * X^1 - 4 * X^0 = 0'
./computor '1 * X^2 + 1 * X^0 = 0'
./computor '1 * X^3 = 1 * X^0'
~~~

The first equation has root `2`, the second exercises the complex-root branch, and the third exercises the degree limit. Surround the equation with shell quotes so multiplication characters and spaces are passed as one argument.

## Numerical behavior

Coefficient accumulation can cancel higher-degree terms before solving. That reduction is why solver selection occurs after normalization. The code uses `double` and floating-point comparisons, and near-zero quadratic results are rounded to zero for display. Fractional coefficients and irrational roots therefore retain floating-point precision rather than exact symbolic values. This behavior is important when comparing output for very small coefficients or nearly repeated roots.
