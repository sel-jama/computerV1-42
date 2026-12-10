# Computor V1

> C++11 · CLI · Polynomial equations

A command-line solver for equations in one variable. It moves terms to one side, combines like powers, and solves constant, linear, and quadratic cases.

![Quadratic roots. For x² − 5x + 6 = 0, the curve crosses the axis at 2 and 3.](docs/project-diagram.svg)

## Build and run

Use Make and `g++` with C++11 support.

~~~bash
make
./computor '1 * X^2 - 5 * X^1 + 6 * X^0 = 0'
~~~

This example has roots `2` and `3`. The executable also accepts one equation from standard input when launched without an argument.

## How it works

1. [`parse.cpp`](parse.cpp) normalizes the text and extracts coefficients and exponents.
2. Like terms are combined by exponent after moving everything to the left side.
3. [`math.cpp`](math.cpp) prints the reduced form and chooses the solver by degree. Quadratic cases use the discriminant.

The solver uses floating-point coefficients. It reports when the polynomial degree is higher than two.
