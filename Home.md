# Welcome to the Fend Manual!

This page describes the syntax and features of `fend`.

If you haven't already, install `fend` by running `cargo install fend` in your terminal. Then launch the interactive REPL by typing `fend`:

```
$ cargo install fend
...
$ fend
> 1 + 1
2
>
```

## Numbers

You can write numbers as integers or with a decimal point. Feel free to use `_` as a digit separator:

```
> 1234
1234
> 2.54
2.54
> 1_000_000
1000000
```

To write numbers in binary, octal or hexadecimal, add a `0b`, `0o` or `0x` prefix:

```
> 0x9 + 0x2
0xb
> 0b1000_0001
0b10000001
```

You can write in any other base (between 2 and 36) by writing `<base>#<number>`. Here is an example of [senary](https://en.wikipedia.org/wiki/Senary) (base 6):

```
> 0 + 6#100
36
```

You can also use `e` to for exponential notation, like so:

```
> 1e10
10000000000
> 3e8
300000000
```

`i` can be used for complex numbers:

```
> i * i
-1
> (2 + 3i) * i
-3 + 2i
```

## Arithmetic

Fend supports the standard operators `+`, `-`, `*`, `/`, `^` and `!`, with the usual order of operations:

```
> 1 + 3 * 4
13
> 3^2
9
> (1 + 3) * 7
28
> 2pi
approx. 6.2831853071
> 5!
120
```

These are all the supported operators:

| Operators | Precedence | Associativity |
| --- | --- | --- |
| Literals, Identifiers, Parentheses | highest | N/A |
| `!` | | left |
| `^`, `**` | | right |
| `*`, `/`, function application (e.g. `sin 2`) | | left |
| compound fractions (e.g. `1 2/3`), implicit sums (e.g. `5 feet 10 inches`) | | N/A |
| `+`, `-` | | left |
| `to`, `->` | lowest | left |


## Units

Fend supports a number of units, such as `kg`, `lb`, `N`, `light year`, etc. You can interchangeably use `to` and `->` to convert between units.

```
> 5'10" to cm
177.8 cm
> 1 mile to km
1.609344 km
> 1 GiB -> bytes
1073741824 byte
> 1m -> kg
Error: Units are incompatible
```

## Functions and constants

Fend has a number of predefined functions:

* Roots: `sqrt`, `cbrt` for square roots and cube roots
* Standard trigonometric functions: `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `sinh`, `cosh`, `tanh`, `asinh`, `acosh`, `atanh`
* Absolute value: `abs`
* Logarithms: `ln`, `log10`, `log2`
* Exponential function (i.e. `e^x`): `exp`

Here are some examples of these functions:

```
> sin (pi/2)
approx. 1
> asin 1
approx. 1.5707963266
> exp 2
approx. 7.3890560987
> abs (1 + i)
approx. 1.4142135619
```

The following constants are available:
* `pi`: approx. 3.1415926535
* `e`: approx. 2.7182818284
* `c`: 299792458 m/s (speed of light)

## Scripting

You can use `fend` programmatically using pipes or command-line arguments:

```bash
$ echo "sin (pi/4)" | fend
approx. 0.7071067811
$ fend "sqrt 2"
approx. 1.4142135619
```

The return code is 0 on success, or 1 if an error occurs during evaluation.
