Using this space to store documentation to be added upstream, when that becomes practical.

# Math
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
4.5 INT .      --> 4
4.5 FLOOR .    --> ###
4.5 CEIL .     --> ###
-4.5 INT .     --> -4
-4.5 FLOOR .   --> ###
-4.5 CEIL .    --> ###
```

# Strings
fixme ### write up
I didn't add any string ops [yet], but wonder if it should be noted that + will also join strings, and * will effectively multiply them:
```
> " hi " " there" + .
hi there  ok
> " @" 5 * .
@@@@@  ok
```
Of course, what "should" be done is a bottomless bit which can never be filled. :) I just wanted to mention them because they're useful. I particularly like * on strings when writing headings in plain text.