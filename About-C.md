# **What is C?**
* C is a high-level (problem-oriented) programing language developed in 1972 by AT & T’s Bell Laboratories of USA by Dennis Ritchie.
* C is modular, portable, reusable.
* C is used to build operating systems, games, embedded programs for microprocessors, etc.
* C is case-sensitive.
* All keywords are written in lowarcase.
* Keywords cannot be used as variables.
* Every C statement ends with (;) as it acts as a statement terminator.
* File extension should be (.c).
* Program need to be compiled before execution.

# **Features of C**
* Structured language (can divide and hide all information and instructions)
* General purpose language 
* Portability
* Code Re-usability & Ability to customize and extend
* Limited Number of Key Word (there are only 32 keywords in 'C', 27 keywords are given by ritchie, 5 is added by ANSI)

# **C Program Structure**
* ` #include<headder_files>`
* ` int main()`
* ` {`
* `    Declaration statements;`
* `    Decision control statements;`
* `    Loops;`
* `    Call to other functions;`
* `    Special keywords;`
* `    return integer_value;`
* ` }`

# **Keywords:** (words whose meaning has already been explained to the C compiler, also called ‘Reserved words’)

* auto        
* double      
* int         
* struct 
* break       
* else        
* long        
* switch 
* case        
* enum        
* register    
* typedef 
* char        
* extern      
* return      
* union
* const       
* float       
* short       
* unsigned 
* continue    
* for         
* signed      
* void
* default     
* goto        
* sizeof      
* volatile 
* do          
* if          
* static      
* while

# **C Character Set:** (denotes any alphabet, digit or special symbol used to represent information)
* Alphabets: A, B, ….., Y, Z a, b, ……, y, z
* Digits: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
* Special symbols: ~ ‘ ! @ # % ^ & * ( ) _ - + = | \ { } [] : ; " ' < > , . ? /

# **Common data types are**
* int - integer
* char - character
* long - long integer
* float - float number
* double - long float

# **Placeholders**
## Placeholders - Format
* %c - Character
* %d - Signed decimal integer
* %i - Signed decimal integer
* %e - Scientific notation[e]
* %E - Scientific notation[E]
* %f - Decimal floating point
* %o - unsigned octal
* %s - String of character
* %u - unsigned decimal integer
* %x - unsigned Hexadecimal (lower)
* %X - unsigned Hexadecimal (upper)
* %p - display a pointer
* %% - print a %

# **Control characters**
* \a - Bell
* \n - New line
* \r - Carriage return
* \b - Backspace
* \f - Formfeed
* \t - Horizontal tab
* \" - Quotation mark
* \v - Vertical tab
* \' - Apostrophe
* \\ - Backslash
* \? - Question mark
* \0 - Null

# **Expression & Operators Precedence**

| DESCRIPTION 	                | OPERATORS 	                | ASSOCIATIVITY | 
| ---      | ---       | ---      |
| Function Expression	             | ()                     	| Left to Right | 
| Array Expression	               | []	                      | Left to Right | 
| Structure Operator	             | ->	                      | Left to Right | 
| Structure Operator	             | .	                      | Left to Right | 
| Unary minus	                     | -	                      | Right to Left | 
| Increment/Decrement	          | ++, --	                    | Right to Left | 
| One’s compliment	               | ~	                      | Right to Left | 
| Negation	                       | !	                      | Right to Left | 
| Address of	                     | &	                      | Right to Left | 
| Value of address	              | `*`	                      | Right to Left | 
| Type cast	                    | (type)                     	| Right to Left | 
| Size in bytes	                | sizeof	                    | Right to Left | 
| Multiplication	                | `*`                     	| Left to Right | 
| Division	                       | /                     	  | Left to Right | 
| Modulus	                         | %                       	| Left to Right | 
| Addition	                       | +                      	| Left to Right | 
| Subtraction	                     | -                      	| Left to Right | 
| Left shift	                    | <<                      	| Left to Right | 
| Right shift                    	| >>	                      | Left to Right | 
| Less than	                      | <                     	  | Left to Right | 
| Less than or equal to	          | <=                      	| Left to Right | 
| Greater than	                  | >                       	| Left to Right | 
| Greater than or equal to	      | >=                      	| Left to Right | 
| Equal to	                      | ==                      	| Left to Right | 
| Not equal to	                  | !=                      	| Left to Right | 
| Bitwise AND	                    | &                       	| Left to Right | 
| Bitwise exclusive OR	          | ^                        	| Left to Right | 
| Bitwise inclusive OR	          | \|                       	| Left to Right | 
| Logical AND	                   | &&                       	| Left to Right | 
| Logical OR	                   | \|\|                       	| Left to Right | 
| Conditional	                   | ?:	                        | Right to Left | 
| Assignment | =, *=, /=, %=, +=, -=, &=, ^=, =, <<=, >>= | Right to Left | 
| Comma	                          | ,                        	| Right to Left |
 
_Unary & +, -, and * have higher precedence than the binary forms._




