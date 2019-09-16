I'm thinking of adding under Numbers:

The four basic arithmetic operations are under the usual names, + - * / . These work on integer and floating point numbers, automatically typecasting as needed. / always produces a floating-point result.

PI is a constant, pushing the value of π in floating-point format. Power and square root words are POW and SQRT respectively.
```
PI .        --> 3.141592653589793
2 8 POW .   --> 256
2 SQRT .    --> 1.4142135623730951
```
Python will operate on integers of any length, so there is no need for double-precision integer words.

Integer division words are provided:
```
17 3 I/ .       --> 5
17 3 MOD .      --> 2
17 3 /MOD . .   --> 5 2
```
INT FLOOR and CEIL convert float to int. INT rounds toward zero, FLOOR rounds down, and CEIL rounds up.
```
 4.5 INT .     -->  4
-4.5 INT .     --> -4
 4.5 FLOOR .   -->  4
-4.5 FLOOR .   --> -5
 4.5 CEIL .    -->  5
-4.5 CEIL .    --> -4
```
