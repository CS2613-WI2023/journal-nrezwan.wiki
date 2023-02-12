# Introduction

JavaScript is a high-level, interpreted programming language that is commonly used for web development. It can interact with CSS and HTML to add dynamic behavior to web pages. There are also more advanced server side versions of JavaScript such as Node.js, which allow you to add more functionality to a website. JavaScript and Java are similar in some ways like the syntax but fundamentally different in some others like concept and design. JavaScript was invented by Brendan Eich in 1995, and became an ECMA standard in 1997. ECMA-262 is the official name of the standard. ECMAScript is the official name of the language. 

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
Operator| Description
--------------- | --------------- 
&& | &&
Logical Or | "||"
Logical Not | !

Java Script also have **type operators** and **Bitwise Operators**. A table is given below showing the list of two types of operators:-

- **Type Operators**

Operator    |    Explanation    
--------------- | ---------------
typeof | Returns the type of a variable
instanceof|  Returns true if an object is an instance of an object type


*Below is an example of `Type Operators`:*

```
var myFun = new Function('5 + 2');
var shape = 'round';
var size = 1;

typeof myFun;       // returns "function"
typeof shape;       // returns "string"
typeof size;        // returns "number"
```

- **Bitwise Operators**

Operator    |    Explanation    
--------------- | ---------------
*&* | AND
*-* |  NOT 
 | |  OR
*^* | XOR  
 *<<* | Zero fill left shift 
 *>>* | Signed right shift 
 *>>>* | Zero fill right shift 

*Below is an example of `Bitwise operator`:*
```
// bitwise AND operator example
let a = 12; 
let  b = 25; 

result = a & b; 
console.log(result);

Output:- 8
///////////////////////

// bitwise OR operator example
let a = 12; 
let  b = 25; 

result = a | b; 
console.log(result);

output:- 29
```