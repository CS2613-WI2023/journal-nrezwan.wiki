# Introduction

JavaScript is a high-level, interpreted programming language that is commonly used for web development. It can interact with CSS and HTML to add dynamic behavior to web pages. There are also more advanced server side versions of JavaScript such as Node.js, which allow you to add more functionality to a website. JavaScript and Java are similar in some ways like the syntax but fundamentally different in some others like concept and design. JavaScript was invented by Brendan Eich in 1995, and became an ECMA standard in 1997. ECMA-262 is the official name of the standard. ECMAScript is the official name of the language.

**References:**
----------|

1. [Introduction](https://www.w3schools.com/js/js_intro.asp)

2. [Java Vs. JavaScript](https://blog.hubspot.com/website/java-vs.-javascript#:~:text=Both%20languages%20use%20a%20C,uses%20Java%2Dlike%20naming%20conventions.)

# Syntax And Semantics
Values | Operators | Comments | Data Types | Expressions | Keywords | Identifiers
----------|----------|---------|---------|---------|---------|---------

## Values

The JavaScript syntax defines two types of values:

* Fixed values 
* Variable values

Fixed values are called **Literals**.

Variable values are called **Variables**.

### Literals

Literals can either be numbers with or without decimals or strings which can be single or double quotes. Examples are given below:

```
Number Literals:
10 
10.5

String Literals:
'Nazmus Rezwan'
"Nazmus Rezwan"
```

### Variables

Variables are used to store values. JavaScript uses the keywords `var`, `let`, `const` to declare variables. In order to assign values, we simply use `=` sign. It is important to note that JavaScript identifiers are **case sensitive**. So `firstname` & `firstName` are two different vairables. Examples of declaring and assigning variables are given below:

```
var x, y;
x = 5;
y = 6;
```
*The example below shows declaring strings and the variables are **Case Sensitive**.*
```
let firstname, firstName;
firstName = "Nazmus";
firstname = "Rezwan";
```

## Operators

JavaScript uses operators to assign values to variables using `=` sign which is also called assignment operators. JavaScript also uses Arithmetic operators to compute values. These are:
Description |    Operator
--------------- | --------------- 
Addition | +
Subtraction | -
Multiplication | *
Exponentiation | ** 
Division | / 
Modulus | % 
Increment | ++
Decrement | --

They can be used with Assignment Operator to compute values as well. Example: 
```
let x = 10;
x += 5;
```

Assignment Operators can also be use to add strings which is their concatenation. Numbers can also be added to a string.
*These example uses '+' add in two ways. In case of integers it adds two numbers. And in case of Strings to concatenate two multiple strings.*
```
let y = "6" + 1;
let z = "Hello" + 7;
let s = "How" + " " + "are you?"

Output_1: 61
Output_2: Hello7
Output_3: How are you?
```

JavaScript also uses Comparison Operators for comparison. These are:
Description |    Operator
--------------- | --------------- 
Equal To | ==
Equal Value & Equal Type | ===
Not Equal | !=
Not Equal Value Or Not Equal Type | !== 
Greater Than | > 
Less Than| < 
Greater Than Or Equal To | >=
Less Than or Equal To | <=
Ternary Operator | ?

JavaScript also uses Logical operators for comparisons. These are:
Description | Operator
--------------- | --------------- 
Logical And | &&
Logical Not | !

JavaScript also uses another logical operator called Logical Or which is `||`.


Java Script have **type operators** and **Bitwise Operators**. The **type operators** are given below:

- **Type Operators**

Operator    |    Explanation    
--------------- | ---------------
typeof | Returns the type of a variable
instanceof|  Returns true if an object is an instance of an object type


*Example of `Type Operators`:*

```
var shape = 'circle';
var size = 3;

typeof shape;       // returns "string"
typeof size;        // returns "number"
```

- **Bitwise Operators**

Operator    |    Explanation    
--------------- | ---------------
*&* | AND
*-* |  NOT 
*^* | XOR  
 *<<* | Left shift 
 *>>* | Right shift 
 *>>>* | Unsigned Right shift 

JavaScript also uses another bitwise operator called Or `|`.

*Example of `Bitwise operator`:*
```
// Bitwise AND operator example:
let x = 12; 
let y = 25; 

console.log(x & y);

Output:- 8
```

## Comments 

JavaScript comments are used to explain JavaScript code, and to make it more readable. Often codes cam be confusing to the reader and the comments help greatly. JavaScript comments can also be used to prevent execution, when testing alternative code. They can be of two types:

* **Single Line**
* **Multiple Lines**

**Single line**
Single line comments start with `//`. Any text between `//` and the end of the line will be ignored by JavaScript (will not be executed). An example of Single Line Comment usage is given below:
```
let x = 5;      // Declare x, give it the value of 5
```

**Multiple lines**
Multi-line comments start with `/*` and end with `*/`. Any text between `/*` and `*/` will be ignored by JavaScript. An example of Multiple Lines Comment usage is given below:
```
/*
The code below will change
the heading with id = "myH"
and the paragraph with id = "myP"
in my web page:
*/
document.getElementById("myH").innerHTML = "My First Page";
document.getElementById("myP").innerHTML = "My first paragraph.";
```

## Data Types

JavaScript has 8 Datatypes. These are:
1. String
2. Number
3. Bigint
4. Boolean
5. Undefined
6. Null
7. Symbol
8. Object

The Object Datatype has three types: 
1. An object
2. An array
3. A date

In programming, data types is an important concept. To be able to operate on variables, it is important to have information about the type. Some of the data types with examples are given below:

:o: **String**
> A string is a series of characters like "Nazmus Rezwan". Strings are written with quotes which can either be single or double quotes. You can use quotes inside a string, as long as they don't match the quotes surrounding the string. Example usage is given below:
```
// Single quotes inside double quotes:
let answer2 = "He is called 'Johnny'";

// Double quotes inside single quotes:
let answer3 = 'He is called "Johnny"';
```

:o: **Numbers**
> JavaScript numbers are stored as decimal numbers which can be written with, or without decimals. Example usage is given below: 
```
// With decimals:
let x1 = 34.00;

// Without decimals:
let x2 = 34;
```

:o: **BigInt**
> JavaScript numbers are stored in a a 64-bit floating-point format. JavaScript BigInt is a new datatype introduced in 2020 that can be used to store integer values that are too big to be represented by a normal JavaScript Number. Example usage is given below:
```
let x = BigInt("123456789012345678901234567890");
```

:o: **Exponential Notation**
> Extra large or extra small numbers can be written with scientific notation. Example usage is given below:
```
let y = 123e5;    // 12300000
let z = 123e-5;   // 0.00123
```

:o: **Booleans**
> Booleans can only have two values: true or false. It is similar to java. It is used in conditional methods. Example usage is given below:
```
let a = 5;
let b = 5;
let c = 6;
(a == b)       // Returns true
(b == c)       // Returns false
```

:o: **Arrays**
> JavaScript arrays are written with square brackets which are separated by commas. Example usage is given below:
```
const cars = ["Saab", "Volvo", "BMW"];
```
:gem: **Something Cool & Different in JavaScript**

:white_check_mark: **Dynamics Data Types**
> JavaScript has dynamic types. So, the same variable can be used to hold different data types. Example usage is given below
```
let x;       // Now x is undefined
x = 5;       // Now x is a Number
x = "John";  // Now x is a String
```

## Expressions 

An expression in JavaScript is a combination of values, variables, and operators, which computes to a value. The computation is called an evaluation. Expression can contain variable values. They can be of various types like strings, numbers etc. Example usage is given below: 
```
5*10
x*5
"Nazmus" + " " + "Rezwan"
```

## Keywords

JavaScript uses keywords for various actions. For example, the `let` and `var` keyword tells the browser to create variables. Example usage is given below: 
```
//Creating variables with let
let x, y;
x = 5 + 6;
y = x * 10;

//Creating variables with var
var x, y;
x = 5 + 6;
y = x * 10;
```

## Identifiers

Identifiers are JavaScript names. They are used to name variables, keywords, and functions. Rules for the names are same in most programming languages.
A JavaScript name must begin with:
* _A letter (A-Z or a-z)_
* _A dollar sign ($)_
* _Or an underscore (_)_

Subsequent characters may be letters, digits, underscores, or dollar signs. Some examples are `await`, `break`, `finally`, `continue` etc.

**References:**
----------|

1. [Syntax](https://www.w3schools.com/js/js_syntax.asp)

2. [Datatypes](https://www.w3schools.com/js/js_datatypes.asp)

3. [Variables](https://www.w3schools.com/js/js_variables.asp)

3. [Comments](https://www.w3schools.com/js/js_comments.asp)

4. [Operators](https://www.w3schools.com/js/js_operators.asp)

5. [Keywords](https://www.programiz.com/javascript/keywords-identifiers)
