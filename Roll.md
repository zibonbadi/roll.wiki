# roll

roll is the command line frontend of libroll. \
It simultaneously serves two purposes:
1. A simple example program for possible integration of libroll by passing input into different components of the library
2. An easy-to-use random number generator tailored to the needs of tabletop gaming enthusiasts ( and mathematicians ).

## Using roll

### The basics
To make a calculation type
> roll "\[Your equation\]"

for example:
> roll "1 d 20 + 2"

rolls 1d20 and adds 2 to the result.\
****Note:**** Any operator, number or bracket has to be separated using either a blank space, a comma, a semicolon
or a newline character.

Type "roll -h" for help.
### Flags

|Flag |Function
|--- |---
|"-h" \| "-?" | List all possible flags
|"-i" | Solve Infix equation (default)
|"-p" | Solve equation in [Reverse polish notation]( https://en.wikipedia.org/wiki/Reverse_Polish_notation/ )
|"-t" | Translate equation infix -> RPN
|"-v" | Verbose output (ineffective on Windows; always on)
To find out what equations to pass into libroll, see the [full list of supported operators.](Operators)
