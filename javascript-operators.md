# JavaScript Operators

## Arithmetic Operators

Operator	Name	              Example	        Result

+	        Addition	          5 + 2	          7
-	        Subtraction	        5 - 2	          3
*	        Multiplication	    5 * 2	          10
/	        Division	          5 / 2	          2.5
%	        Modulus (Remainder)	5 % 2	          1
**	      Exponentiation	    5 ** 2	        25
++	      Increment	          let x = 5; x++	6
--	      Decrement	          let x = 5; x--	4

## Special Cases (Type Coercion)

"5" + 2      // "52" (string concatenation)
"5" - 2      // 3 (numeric subtraction)
"five" * 2   // NaN (invalid number)
5 + true     // 6 (true → 1)
5 + null     // 5 (null → 0)

## Assignment Operators

Operator	Example	  Equivalent To

=	        x = 5	    x = 5
+=	      x += 3	  x = x + 3
-=	      x -= 3	  x = x - 3
*=	      x *= 3	  x = x * 3
/=	      x /= 3	  x = x / 3
%=	      x %= 3	  x = x % 3
**=	      x **= 3	  x = x ** 3

## Comparison Operators

Operator	  Description	                    Example (x = 5)

==	        Loose equality (type coercion)	5 == '5' → true
===	        Strict equality (no coercion)	  5 === '5' → false
!=	        Loose inequality	              5 != '6' → true
!==	        Strict inequality	              5 !== '5' → true
>	          Greater than	                  5 > 3 → true
<	          Less than	                      5 < 3 → false
>=	        Greater than or equal	          5 >= 5 → true
<=	         Less than or equal	            5 <= 3 → false

## Bitwise & Type Operators

Operator	Description	Example

&	        Bitwise AND	5 & 3 → 1
|	        Bitwise OR	5 | 3 → 7
^	        Bitwise XOR	5 ^ 3 → 6
~	        Bitwise NOT	~5 → -6

## Logical Operators

Operator	Description	Example

&&	        Logical AND	true && false → false
||	        Logical OR	true || false → true


## Ternary Operator

Operator	Description	Example

?	        Conditional (ternary)	condition ? true : false


## Spread Operator

Operator	Description	Example

...	        Spread	arr1 = [1, 2, 3]; arr2 = [4, 5, 6]; arr3 = [...arr1, ...arr2]; → [1, 2, 3, 4, 5, 6]


## Type Operators

Operator	      Description	                                                  Example

typeof	        Returns the type of a variable	                              typeof 5 → 'number'
instanceof	    Checks if an object is an instance of a class	arr instanceof  Array → true



Tricky Questions:

Q1: What is the difference between ++x and x++?

A: ++x (pre-increment) increments before use, x++ (post-increment) increments after use.

Q2:  What does ~5 return?

A: -6 (bitwise NOT inverts bits).

Q3: Q: Why does 0.1 + 0.2 !== 0.3?

A: Due to floating-point precision errors in binary representation.

Q4: Some operators examples:

console.log(0.1 + 0.2); // 0.30000000000000004
console.log("0.1" + "0.2"); // "0.10.2"
console.log("0.1" * "0.2"); // 0.02
console.log(1 / 0); // Infinity
console.log(-1 / 0); // -Infinity
console.log(0 / 0); // NaN
console.log(1 / 0 === -1 / 0); // false
console.log(1 / 0 === 1 / -0); // false
console.log("5" ** 2); // 25
console.log("four" ** 2); // NaN
console.log(5 ** "2"); // 25
console.log(5 ** "two"); // NaN
console.log(5 ** null); // 1
console.log(5 ** undefined); // 1
console.log(5 ** NaN); // NaN
console.log(5 ** Infinity); // 0
