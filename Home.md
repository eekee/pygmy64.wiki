Using this space to store documentation to be added upstream, when that becomes practical.

# Math
I'm thinking of adding under Numbers:

The four basic arithmetic operations are under the usual names, + - * / . These work on integer and floating point numbers. PI is a constant, pushing the value of π in floating-point format. Power and square root are implemented as POW and SQRT respectively.
```
PI .        --> 3.141592653589793
2 8 POW .   --> 256
2 SQRT .    --> 1.4142135623730951
```

**TO DO**

( Integer operations )
CODE INT    a = dpop();  dpush(int(a)) END-CODE
CODE FLOOR  a = dpop();  dpush(math.floor(a)) END-CODE
CODE CEIL   a = dpop();  dpush(math.ceil(a)) END-CODE
CODE I/   a,b = dpop(2); dpush(a//b) END-CODE
CODE MOD  a,b = dpop(2); dpush(a%b) END-CODE
CODE /MOD a,b = dpop(2); dpush(a%b) ; dpush(a//b) END-CODE

# Strings
I didn't add any string ops [yet], but wonder if it should be noted that + will also join strings, and * will effectively multiply them:
```
> " hi " " there" + .
hi there  ok
> " @" 5 * .
@@@@@  ok
```
Of course, what "should" be done is a bottomless bit which can never be filled. :) I just wanted to mention them because they're useful. I particularly like * on strings when writing headings in plain text.