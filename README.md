# Computor V1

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
