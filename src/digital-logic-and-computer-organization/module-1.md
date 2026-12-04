# Number Systems and Digital Logic

## Number Systems

A number system is a method of representing numbers using a collection of symbols or digits according to certain rules.

### Types of Number Systems

There are 4 commonly used number systems.

| Number System | Base | Symbols  |
| ------------- | ---- | -------- |
| Decimal       | 10   | 0-9      |
| Binary        | 2    | 0, 1     |
| Octal         | 8    | 0-7      |
| Hexadecimal   | 16   | 0-9, A-F |

## Base(Radix)

The base aka radix of a number system is the total number of distinct digits used in that system.

> [!NOTE]
> Every Number System has a base.
> From right to left, the position of each digit increases by a power of the base.
> Smaller the base, more digits are needed to represent the same value. like binary.
> Higher the base, fewer digits are needed to represent the same value. like Hexadecimal.

## Why use Binary Number System

Computers use binary number system because

- Simple to use<small>for computers</small>
- Easy to implement in Electronic Circuits
  - Electronic devices like transistors have two stable states: 
  - 0 = OFF(Low Voltage)
  - 1 = ON(High Voltage)
- High Reliability
  - Binary signals are less affected by electrical noise, resulting in fewer errors during data transmission and processing.

## Number System Conversion

Number system conversion is the process of converting a number from one number system to another without changing its actual value.

## Decimal to Binary Conversion

- Divide the decimal number by 2.
- Write down the remainder.
- Divide the quotient again by 2.
- Repeat until the quotient becomes 0.
- Read the remainders from bottom to top.

Example:

Coverting **25<sub>10</sub>** to binary:

| Division | Quotient | Remainder |
| -------- | -------- | --------- |
| 25 / 2   | 12       | 1         |
| 12 / 2   | 6        | 0         |
| 6 / 2    | 3        | 0         |
| 3 / 2    | 1        | 1         |
| 1 / 2    | 0        | 1         |

Result: **25<sub>10</sub>** = **11001<sub>2</sub>**

## Binary to Decimal Conversion

- Multiply each binary digit by its positional weight.
  - In binary, the positional weights are power of 2.
  - Starting from right 2<sup>0</sup>, 2<sup>1</sup>, 2<sup>2</sup>, ... etc
- Sum the results.

Example:

Coverting **11001<sub>2</sub>** to decimal:

| Binary Digits     | 1             | 1             | 0             | 0             | 1             |
| ----------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Positional Weight | 2<sup>4</sup> | 2<sup>3</sup> | 2<sup>2</sup> | 2<sup>1</sup> | 2<sup>0</sup> |
| Product           | 16            | 8             | 0             | 0             | 1             |

Result: **11001<sub>2</sub>** = **1 + 0 + 0 + 8 + 16** = **25<sub>10</sub>**

## Octal Number System
- Octal[^OCT] uses base 8.
- Each digit can be 0, 1, 2, 3, 4, 5, 6, or 7.
- Used for
  - Unix/Linux file permissions(007)[^FSP] and many more.

## Hexadecimal Number System
- Hexadecimal[^HEX] uses base 16.
- Each digit can be 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, or F.
- Used for
  - Computer memory addresses[^MEM], color[^COLOR] codes, and many more.


[^OCT]: [https://en.wikipedia.org/wiki/Octal](https://en.wikipedia.org/wiki/Octal)
[^FSP]: [https://en.wikipedia.org/wiki/File-system_permissions#Octal_notation](https://en.wikipedia.org/wiki/File-system_permissions#Octal_notation)

[^HEX]: [https://en.wikipedia.org/wiki/Hexadecimal](https://en.wikipedia.org/wiki/Hexadecimal)
[^MEM]: [https://en.wikipedia.org/wiki/Memory_address](https://en.wikipedia.org/wiki/Memory_address)
[^COLOR]: [https://en.wikipedia.org/wiki/Web_colors#Hex_tripletl](https://en.wikipedia.org/wiki/Web_colors#Hex_triplet)


