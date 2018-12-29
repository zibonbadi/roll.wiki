# Operators
An operator is a mathematical symbol that defines an arithmetic action involving one or more numbers.
## Roll's operators
With the release of ver. 0.7 "The Troll Update", libroll introduced an Assembly-Like Instruction system including Stack manipulation functions, making rolling dice [Turing complete](https://en.wikipedia.org/wiki/Turing_completeness). 
### Arithmetic & Rolling
|Precedence Rank	|Symbol	|Function	|Type	|Associativity
|---|---|---|---|---|
|4 			|+	|Addition	|Binary	|Left-to-right 
|4 			|-	|Subtraction	|Binary	|Left-to-right 
|3 			|*	|Multiplication	|Binary	|Left-to-right 
|3 			|/	|Division	|Binary	|Left-to-right 
|3 			|%	|Euclidean Modulus	|Binary	|Left-to-right 
|3 			|d	|Roll		|Binary	|Right-to-left 
|3 			|d!	|Explosion roll	|Binary	|Right-to-left 

### Instructions
Although these Operators are implemented into iroll 0.7; \
****They are recommended for the sake of readability to only be used with proll.****

|Precedence Rank	|Symbol	|Function	|Type	|Associativity
|---|---|---|---|---|
|0 			|J	|JMP/GOTO	|Unary	|Right-to-left 
|0 			|P	|Pop	|Nonary	|Right-to-left
|0 			|D	|Duplicate	|Unary	|Right-to-left 
|0 			|S	|Swap	|Binary	|Left-to-right 

### Logic 
These Operators do not change existing values on the number stack, but rather add either 0 for true or 1 for false on top (with the Exception of "!=" of course). 

|Precedence Rank	|Symbol	|Function	|Type	|Associativity
|---|---|---|---|---|
|11 			|?	|IF	|Unary	|Right-to-left 
|11 			|:	|NOP/ENDIF	|Nonary	|Right-to-left 
|7			|=	|CMP	|Binary	|Left-to-right 
|7 			|!=	|n->0/0->1	|Binary	|Left-to-right 
|6 			|>=	|Above or Equal	|Binary	|Left-to-right 
|6 			|<=	|Below or Equal	|Binary	|Left-to-right 
### Bitwise
|Precedence Rank	|Symbol	|Function	|Type	|Associativity
|---|---|---|---|---|
|6 			|&	|Bitwise AND	|Binary	|Left-to-right 
|7 			|\|	|Bitwise OR	|Binary	|Left-to-right 
|8 			|^	|Bitwise XOR	|Binary	|Left-to-right 
|1 			|!	|Bitwise NOT	|Unary	|Right-to-left 
|5 			|<	|Bit shift Left	|Binary	|Left-to-right 
|5 			|>	|Bit shift Right	|Binary	|Left-to-right

### Functions

|Precedence Rank	|Symbol	|Function	|Type	|Associativity
|---|---|---|---|---| 
|1 			|a/abs	|Absolute	|Unary	|Right-to-left 
