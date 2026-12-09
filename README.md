# week02-class-project: Ohm's Law Calculator

EECE 2140 (Computing Fundamentals for Engineers), Fall 2026, Mini Project #01, Part A.

## Purpose

A small C++ terminal program that reads a voltage V (volts) and a resistance R
(ohms), then prints the current I = V / R. Invalid numeric input or a
non-positive resistance prints `Invalid input`.

## Input format

One line with two numbers: `V R`

| Input | Expected output |
|-------|-----------------|
| `12 4` | `Current: 3 A` |
| `12 0` | `Invalid input` |

## Build and run

```bash
mkdir -p build
g++ -std=c++17 -Wall -Wextra -pedantic src/main.cpp -o build/app
echo "12 4" | ./build/app
```

## Test

```bash
bash test.sh
```

## Limitations

- Only Ohm's law current (I = V / R); no power or series/parallel circuits.
- Resistance must be strictly positive; zero and negative values are rejected.
- No unit conversion; inputs are assumed to already be in volts and ohms.

## Debugging reflection

The acceptance case `12 0` fails because division by zero is avoided by the
`ohms <= 0` check in the same `if` that validates both numbers were read.
