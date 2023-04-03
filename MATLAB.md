# Introduction

MATLAB is a high-level programming language for technical computing which integrates computation, visualization, and programming in an easy-to-use environment where problems and solutions are expressed in familiar mathematical notation. It was developed by MathWorks and the typical usage of MATLAB includes 
* Math and computation:
* Algorithm development
* Modeling, simulation, and prototyping
* Data analysis, exploration, and visualization
* Scientific and engineering graphics
* Application development, including Graphical User Interface building

MATLAB system consists of five parts. They are: 

- [ ] *MATLAB Language* -> A high-level matrix/array language with control flow statements, functions, data structures, input/output, and object-oriented programming features which allows "programming in the small" to rapidly create quick and dirty throw-away programs, and "programming in the large" to create complete large and complex application programs.
- [ ] *MATLAB Working Environment* −> Set of tools and facilities that the user uses and it includes facilities for managing the variables in the user workspace and importing and exporting data. It also includes tools for developing, managing, debugging, and profiling M-files, MATLAB's applications.
- [ ] *Handle Graphics* −> MATLAB graphics system which is high-level commands for two-dimensional and three-dimensional data visualization, image processing, animation, and presentation graphics. It also includes low-level commands that allow the user to fully customize the appearance of graphics as well as to build complete Graphical User Interfaces on the MATLAB applications.
- [ ] *MATLAB Mathematical Function Library* −> A vast collection of computational algorithms ranging from elementary functions like sum, sine, cosine, and complex arithmetic, to more sophisticated functions like matrix inverse, matrix eigenvalues, Bessel functions, and fast Fourier transforms.
- [ ] *MATLAB API* −> A library that allows the user to write C and Fortran programs that interact with MATLAB which include facilities for calling routines from MATLAB (dynamic linking), calling MATLAB as a computational engine, and for reading and writing MAT-files.


**References:**
----------|

1. [MATLAB](https://cimss.ssec.wisc.edu/wxwise/class/aos340/spr00/whatismatlab.htm)

# Syntax And Semantics
Variables | Operators | Comments | Data Types 
----------|----------|---------|---------|

## :gem: Variables

In MATLAB environment, every variable is an array or matrix which can be assigned in a simple way. Example usage is given below:
```
x = 5	       % defining x and initializing it with a value
x = sqrt(4) 	% defining x and initializing it with an expression
a = 2; b = 7; c = a * b    % Multiple assignments of variables
```

Once the variable is entered in the code, the user can refer to it later. Variables must have values before they can be used. When an expression returns a result that is not assigned to any variable, the system assigns it to a variable named `ans`, which can be used later. Something different in MATLAB compared to other languages taught in class and is very helpful for the user are the `who` and `whos` command. The `who` command displays all the variables that have been used. Example usage is given below:
```
who
Output:
Your variables are:
a    ans  b    c   
```
The `whos` command also displays all the variables that have been been used but it also displays a little more information about the variables. Example usage is given below:
```
whos
Output:
Attr Name        Size        Bytes      Class
==== ====        ====        ====       ===== 
   a             1x1           8        double
   ans           1x70         757        cell
   b             1x1           8        double
   c             1x1           8        double

Total is 73 elements using 781 bytes     
```

Some other useful commands in MATLAB are `clear`, Long assignments using `...` and the `format` command. 
### :mirror: Clear

This command either deletes all the variables or the specified variables from the memory. Examples are given below: 
```
clear a     % Deletes a, won't display anything
clear       % Delete all variables
```
### :mirror: Long Assignments
Long assignments can be extended to another line by using an ellipses (...). Example usage is given below:
```
s = 1 - 1/2 + 1/3 - 1/4 + 1/5 ...
      - 1/6 + 1/7 - 1/8 + 1/9;
```

### :mirror: Format

By default, MATLAB displays numbers with four decimal place values. This is known as short format. However, for more precision, the `format` commands needs to be used. Example usage is given below:

```
format short
x = 7 + 10/3 + 5 ^ 1.2
Output:
x = 17.232

format bank
daily_wage = 177.45;
weekly_wage = daily_wage * 6
Output:
weekly_wage = 1064.70

format long
x = 7 + 10/3 + 5 ^ 1.2
Output:
x = 17.2319816406394
```
## :gem: Operators

An operator is a symbol that tells the compiler to perform specific mathematical or logical manipulations. MATLAB is designed to operate primarily on whole matrices and arrays. Therefore, operators in MATLAB work both on scalar and non-scalar data. MATLAB allows the following types of elementary operation:

:round_pushpin: Arithmetic Operators

:round_pushpin: Relational Operators

:round_pushpin: Logical Operators

:round_pushpin: Bitwise Operations

:round_pushpin: Set Operations

### :pick: Arithmetic Operators

MATLAB allows for two different types of arithmetic operations. They are: 
* Matrix arithmetic operations
* Array arithmetic operations

The following table shows the operators used in MATLAB: 

Description |    Operator
--------------- | --------------- 
Addition | +
Subtraction | -
Matrix Multiplication | *
Array Multiplication| .* 
Slash | / 
Array Right Division | ./ 
Matrix Left Division | \
Array Left Division | .\
Matrix Power | ^
Array Power | .^
Matrix Transpose | '
Array Transpose | .'

### :pick: Relational Operators
Relational operators can work on both scalar and non-scalar data and can work with arrays as well. The following table shows the relational operators available in MATLAB:

Description |    Operator
--------------- | --------------- 
Equal To | ==
Not Equal | ~=
Greater Than | > 
Less Than| < 
Greater Than Or Equal To | >=
Less Than or Equal To | <=

### :pick: Logical Operators
MATLAB offers two types of logical operators and functions. They are:

:drop_of_blood: Element-wise: These operators operate on corresponding elements of logical arrays.

:drop_of_blood: Short-circuit: These operators operate on scalar and, logical expressions.

### :pick: Bitwise Operators
Bitwise operators work on bits and perform bit-by-bit operation. The following table shows the bitwise operators available in MATLAB:

Description |    Operator
--------------- | --------------- 
bitand(a, b) | Bit-wise AND
bitcmp(a) | Bit-wise Complement
bitget(a,pos) | Get bit at specified position pos
bitor(a, b) | Bit-wise OR
bitset(a, pos) | Set bit at specific location pos of a 
bitshift(a, k) | Bit-wise Shift
bitxor(a, b) | Bit-wise XOR
swapbytes | Swap byte ordering

### :pick: Bitwise Operators
MATLAB provides various functions for set operations, they are:

Description |    Operator
--------------- | --------------- 
intersect(A,B) | Set intersection of two arrays
intersect(A,B,'rows') | Treats each row of A and each row of B as single entities and returns the rows common to both A and B
ismember(A,B) | Returns an array the same size as A
ismember(A,B,'rows') | Treats each row of A and each row of B as single entities and returns a vector
issorted(A) | Returns logical 1 (true) if the elements of A are in sorted order and logical 0 (false) otherwise
issorted(A, 'rows') | Returns logical 1 (true) if the rows of two-dimensional matrix A is in sorted order, and logical 0 (false) otherwise
setdiff(A,B) | Sets difference of two arrays
setdiff(A,B,'rows') | Treats each row of A and each row of B as single entities and returns the rows from A that are not in B
setxor | Sets exclusive OR of two arrays
union | Sets union of two arrays
unique | Unique values in array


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

JavaScript comments are used to explain JavaScript code, and to make it more readable. Often codes can be confusing to the reader and the comments help greatly. JavaScript comments can also be used to prevent execution when testing alternative code. They can be of two types:

* **Single Line**
* **Multiple Lines**

**Single line**
Single-line comments start with `//`. Any text between `//` and the end of the line will be ignored by JavaScript (will not be executed). An example of Single Line Comment usage is given below:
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

In programming, data types are an important concept. To be able to operate on variables, it is important to have information about the type. Some of the data types with examples are given below:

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
> JavaScript numbers are stored in a 64-bit floating-point format. JavaScript BigInt is a new datatype introduced in 2020 that can be used to store integer values that are too big to be represented by a normal JavaScript Number. Example usage is given below:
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

An expression in JavaScript is a combination of values, variables, and operators, which computes a value. The computation is called an evaluation. The expression can contain variable values. They can be of various types like strings, numbers, etc. Example usage is given below: 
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

Identifiers are JavaScript names. They are used to name variables, keywords, and functions. Rules for the names are the same in most programming languages.
A JavaScript name must begin with:
* _A letter (A-Z or a-z)_
* _A dollar sign ($)_
* _Or an underscore (_)_

Subsequent characters may be letters, digits, underscores, or dollar signs. Some examples are `await`, `break`, `finally`, `continue` etc.

**References:**
----------|

1. [Variables](https://www.tutorialspoint.com/matlab/matlab_variables.htm)

2. [Operators](https://www.tutorialspoint.com/matlab/matlab_operators.htm)

3. [Variables](https://www.w3schools.com/js/js_variables.asp)

3. [Comments](https://www.w3schools.com/js/js_comments.asp)

4. [Operators](https://www.w3schools.com/js/js_operators.asp)

5. [Keywords](https://www.programiz.com/javascript/keywords-identifiers)


# Data Structures & Libraries
Functions | Objects | Data Structures | Libraries 
----------|----------|---------|---------

### :bell: Functions

Functions in JavaScript are designed to perform a particular task. It is executed when something calls it. It is defined with the `function` keyword, followed by a `name`, followed by parentheses `()`. Function names can contain letters, digits, underscores, and dollar signs (same rules as variables). The parentheses may include parameter names separated by commas: **(parameter1, parameter2, ...)**. The code to be executed, by the function, is placed inside curly brackets: `{}`. This code is executed when something **invokes** or calls it. The function stops executing when JavaScript reaches a `return` statement. Example usage of the function is given below:

```
function toCelsius(fahrenheit) {
  return (5/9) * (fahrenheit-32);
}

// Calling a function
console.log(toCelsius(95));

```
Users can use JavaScript functions in a lot of ways. Some of them are given below:

:book: **Function Constructor:**

JavaScript built-in function constructor called `Function()` creates a new function object. This is often used to create more than one object with the same values. Example usage is given below: 
```
function Car(name, model) {
this.name = name;
this.model = model;
}

//Car Object called BMW was created.
var car1 = new Car("BMW",'i8');

//Car Object called Honda was created.
var car2 = new Car("Honda",'Civic');

```

:book: **Function Expression:**

The function can also be used and created by a function expression. The function expression does not need a name and can be stored in a variable. This type of function is known as an Anonymous Function since it does not need a name. Example usage is given below:
```
const square = function (number) {
  return number * number;
};
const x = square(4);
```

:book: **Function Hoisting:**

JavaScript interpreter hoists function declaration to the top of the current scope so calling a function before it has been declared will work. It is important to note that hoisting applies only to variable declarations and function declarations but not to function expressions. Example usage is given below:
```
//This will work
console.log(square(5));

function square(n) {
  return n * n;
}

//This will not work
console.log(square);

const square = function (n) {
  return n * n;
};
```

:book: **Self-Invoking Functions:**

A self-invoking expression is invoked automatically, without being called. Function expressions will execute automatically if the expression is followed by `()`. You cannot self-invoke a function declaration and need to add parentheses to indicate it as a function expression. Example usage is given below:
```
(function () {
  let x = "Hello!!";  // This function will invoke itself
})();
```

### :bell: Objects
There are 8 data types in JavaScript and 7 of those are **primitive ** because they can only store one type of value. In contrast, objects are used to store keyed collections of various data and more complex entities. Objects are composed of attributes. If an attribute contains a function, it is considered to be a method of the object, otherwise, the attribute is considered a property.

**Object Property**

Object properties can be any of the three primitive data types, or any of the abstract data types, such as another object. Object properties are usually variables that are used internally in the object's methods, but can also be globally visible variables that are used throughout the page. The syntax for adding a property to an object: 
```
objectName.objectProperty = propertyValue;
```

Example usage is given below:

```
//The following code gets the document title using the "title" property of the document object.
var str = document.title;
```
**Object Method**

Methods are the functions that let the object do something or let something be done to it. There is a small difference between a function and a method – a function is a standalone unit of statements and a method is attached to an object and can be referenced by the `this` keyword. Methods are useful for everything from displaying the contents of the object on the screen to performing complex mathematical operations on a group of local properties and parameters. Example usage is given below:

```
//This is a simple example to show how to use the write() method of the document object to write any content on the document.
document.write("This is test");
```

:microphone: Some Different Types of Objects in JavaScript:

:label: **Arrays Object**

The Array object lets you store multiple values in a single variable. It stores a fixed-size sequential collection of elements of the same type. An array is used to store a collection of data, but it is often more useful to think of an array as a collection of variables of the same type. Syntax to create an array object: 
```
var fruits = new Array( "apple", "orange", "mango" );
```
The Array parameter is a list of strings or integers. When you specify a single numeric parameter with the Array constructor, you specify the initial length of the array. The maximum length allowed for an array is 4,294,967,295. Syntax:
```
var fruits = [ "apple", "orange", "mango" ];
```

The list of the properties of Array Object along with their description is given below:
Property | Description    
--------------- | ---------------
Constructor | Returns a reference to the array function that created the object
Index | The property represents the zero-based index of the match in the string
Input | The property represents the zero-based index of the match in the string
Length | Reflects the number of elements in an array
Prototype | The prototype property allows you to add properties and methods to an object

The Array Object also uses a list of methods. They are given below with their description:

Method| Description    
--------------- | ---------------
concat() | Returns a new array comprised of this array joined with other arrays (s) and/or value(s).
every() | Returns true if every element in this array satisfies the provided testing function.
filter() | Creates a new array with all of the elements of this array for which the provided filtering function returns true.
forEach() | Calls a function for each element in the array.
indexOf() | Returns the first (least) index of an element within the array equal to the specified value, or -1 if none is found.
join() | Joins all elements of an array into a string
lastIndexOf() | Returns the last (greatest) index of an element within the array equal to the specified value, or -1 if none is found
map() | Creates a new array with the results of calling a provided function on every element in this array
pop() | Removes the last element from an array and returns that element.
push() | Adds one or more elements to the end of an array and returns the new length of the array.
reduce() | Apply a function simultaneously against two values of the array (from left-to-right) as to reduce it to a single value.
reduceRight() | Apply a function simultaneously against two values of the array (from right-to-left) as to reduce it to a single value.
reverse() | Reverses the order of the elements of an array -- the first becomes the last, and the last becomes the first.
shift() | Removes the first element from an array and returns that element.
slice() | Extracts a section of an array and returns a new array.
some() | Returns true if at least one element in this array satisfies the provided testing function.
toSource() | Represents the source code of an object
sort() | Sorts the elements of an array
splice() | Adds and/or removes elements from an array
toString() | Returns a string representing the array and its elements.
unshift() | Adds one or more elements to the front of an array and returns the new length of the array.


:label: **Date Object** 

The Date object is a datatype built into the JavaScript language. Date objects are created with the `new Date( )`. Once a Date object is created, a number of methods allow you to operate on it. Most methods simply allow you to get and set the year, month, day, hour, minute, second, and millisecond fields of the object, using either local time or UTC (universal, or GMT) time. The ECMAScript standard requires the Date object to be able to represent any date and time, to millisecond precision, within 100 million days before or after 1/1/1970. This is a range of plus or minus 273,785 years, so JavaScript can represent the date and time till the year 275755. The following syntax can be used to create a **Date** object with `Date()` constructor.
```
new Date( )
new Date(milliseconds)
new Date(datestring)
new Date(year,month,date[,hour,minute,second,millisecond ])
```

The list of the properties of Date Object along with their description is given below:
Property | Description
--------------- | ---------------
Constructor | Specifies the function that creates an object's prototype.
Prototype | The prototype property allows you to add properties and methods to an object.

There are a total of 47 methods that can be used with **Date** object. Some of the methods are given below:

Method| Description    
--------------- | ---------------
Date() | Returns today's date and time
getDate() |  Returns the day of the month for the specified date according to local time.
getDay() |  Returns the day of the week for the specified date according to local time.
getHours() | Returns the hour on the specified date according to local time.
getMonth() | Returns the month on the specified date according to local time.
valueOf() | Returns the primitive value of a Date object.
Date.parse() | **Static Method** -> Parses a string representation of a date and time and returns the internal millisecond representation of that date.
Date.UTC() | **Static Method** -> Returns the millisecond representation of the specified UTC date and time.
toString() | Returns a string representing the specified Date object.


:label: **StringObject**

The String object lets you work with a series of characters; it wraps JavaScript's string primitive data type with a number of helper methods. As JavaScript automatically converts between string primitives and String objects, you can call any of the helper methods of the String object on a string primitive. The syntax for creating a `String` object:
```
var val = new String(string);
```

The list of the properties of String Object along with their description is given below:
Property | Description
--------------- | ---------------
Constructor | Returns a reference to the String function that created the object.
Length | Returns the length of the string.
Prototype | The prototype property allows you to add properties and methods to an object.

The **String** Object also uses a list of methods. They are given below with their description:

Method| Description    
--------------- | ---------------
charAt() | Returns the character at the specified index.
charCodeAt() | Returns a number indicating the Unicode value of the character at the given index.
concat() | Combines the text of two strings and returns a new string.
indexOf() | Returns the index within the calling String object of the first occurrence of the specified value, or -1 if not found.
lastIndexOf() | Returns the index within the calling String object of the last occurrence of the specified value, or -1 if not found.
localeCompare() | Returns a number indicating whether a reference string comes before or after or is the same as the given string in sort order.
match() | Used to match a regular expression against a string.
replace() | Used to find a match between a regular expression and a string, and to replace the matched substring with a new substring.
search() | Executes the search for a match between a regular expression and a specified string.
slice() | Extracts a section of a string and returns a new string.
split() | Splits a String object into an array of strings by separating the string into substrings.
substr() | Returns the characters in a string beginning at the specified location through the specified number of characters.
substring() | Returns the characters in a string between two indexes into the string.
toLocaleLowerCase() | The characters within a string are converted to lowercase while respecting the current locale.
toLocaleUpperCase() | The characters within a string are converted to the upper case while respecting the current locale.
toLowerCase() | Returns the calling string value converted to lowercase.
toString() | Returns a string representing the specified object.
toUpperCase() | Returns the calling string value converted to uppercase.
valueOf() | Returns the primitive value of the specified object

### :bell: Data Structures

Data Structures are formats in JavaScript that help access the data in more efficient ways and make modifications when required. There is a whole range of data structures in JavaScript and some of them are discussed below:

:gear: **Linked List:**

A linked list is a linear data structure similar to an array. However, unlike arrays, elements are not stored in a particular memory location or index. Rather each element is a separate object that contains a pointer or a link to the next object in that list. Each element (commonly called a node) contains two items: the data stored and a link to the next node. Example usage is given below:
```
class ListNode {
    constructor(data) {
        this.data = data
        this.next = null                
    }
}

let node1 = new ListNode(2)
let node2 = new ListNode(5)
node1.next = node2

let list = new LinkedList(node1)
```

:gear: **Binary Search Tree:**

A binary search tree, as shown in its name, is an ordered tree data structure. Every parent node has at most two children, every node to the left of a parent node is always less than the parent and every node to the right of the parent node is always greater than the parent. Example usage is given below:
```
class Node {
  constructor(value){
      this.value = value
      this.left = null
      this.right = null
  }
}

class BinarySeachTree {
      constructor(){
        this.root = null
      }
}
```

### :bell: Libraries 

Libraries in programming languages are collections of prewritten code that users can use to optimize tasks. JavaScript libraries and frameworks make a website and application development easier with wide-ranging features and functionalities. There are a lot of libraries in JavaScript. Some of the libraries are given below:

:whale: **jQuery**

jQuery is a classic JavaScript library that’s fast, light-weight, and feature-rich. It was built in 2006 by John Resig at BarCamp NYC. jQuery is free and open-source software with a license from MIT. It makes things simpler for HTML document manipulation and traversal, animation, event handling, and Ajax.

:whale: **React.js**

React.js, also known as ReactJS or React, is an open-source, front-end JavaScript library. It was created in 2013 by Jordan Walke, who works at Facebook as a software engineer.

:whale: **Anime.js**

One of the best animation libraries that makes staggering follow-through animations so simple, Anime.js is light-weight and comes with a clean yet powerful API. With Anime, timing plays an important role, and you can set various properties of CSS at different timings on the same element, and the element moves smoothly as per the transforms. Anime works with SVG, CSS, HTML, DOM, and JS objects.


**References:**
----------|

1. [Functions](https://www.w3schools.com/js/js_function_definition.asp#:~:text=Self%2DInvoking%20Functions&text=A%20self%2Dinvoking%20expression%20is,self%2Dinvoke%20a%20function%20declaration.)

2. [Objects](https://www.tutorialspoint.com/javascript/javascript_objects.htm)

3. [Array Object](https://www.tutorialspoint.com/javascript/javascript_arrays_object.htm#:~:text=The%20Array%20object%20lets%20you,variables%20of%20the%20same%20type.)

4. [Date Object](https://www.tutorialspoint.com/javascript/javascript_date_object.htm)

5. [String Object](https://www.tutorialspoint.com/javascript/javascript_strings_object.htm)

6. [Linked List](https://www.freecodecamp.org/news/implementing-a-linked-list-in-javascript/)

7. [Binary Search Tree](https://medium.com/swlh/binary-search-tree-in-javascript-31cb74d8263b)

8. [JavaScript Libraries](https://kinsta.com/blog/javascript-libraries/)

9. [Anime.js](https://hackr.io/blog/top-javascript-libraries)

10. [Library Introduction](https://www.idtech.com/blog/what-are-libraries-in-coding)


# Supported Paradigms
Functional Programming | Procedural Programming | Object-Oriented Programming
----------|----------|---------

### :duck: Functional Programming 

Functional programming is a paradigm of building computer programs using expressions and functions without mutating state and data. By respecting these restrictions, functional programming aims to write code that is clearer to understand and more bug resistant. This is achieved by avoiding using flow-control statements (for, while, break, continue, goto) which make the code harder to follow. Also, functional programming requires us to write pure, deterministic functions which are less likely to be buggy. Some key things to note:

:four_leaf_clover: **First Class Functions**: A Programming language is considered to have First-Class functions support when it has no restrictions/limits on how functions can be created or used. In general, programming languages impose restrictions on the ways in which computational elements can be manipulated. Elements with the fewest restrictions are said to have first-class status. Some of the “rights and privileges’’ of first-class elements:

:flipper: Can be assigned to regular variables

:flipper: Passed as arguments to functions

:flipper: Returned as results of functions

:flipper: Included in any data structures


:four_leaf_clover: **Higher Order Functions**: Functions are considered higher-order functions when they take functions as arguments, (like most Array utilities, .map, .filter, .reduce, .every ) and/or return a function as a result (Exactly like make counter).

:four_leaf_clover: **Closure**: A closure is a function returned by a “parent” function and has access to the parent function’s internal state. Like our previous example of making a counter. Example usage is given below:
```
const add = (x) => (y) => x + y

const add5  = add(5)  // add5  = (y) => 5 + y
const add10 = add(10) // add10 = (y) => 10 + y

add5(1) // 6
add10(1) // 11
```

### :duck: Procedural Programming

Procedural programming is all about writing "procedures". You could kind of translate this with: "Write down the steps your program should execute in order". Example usage is given below:
```
const button = document.querySelector('button');

const doSomething = () => {
  // do something...
}

button.addEventListener('click', doSomething);
```
In this snippet, we have four steps:

1. Get access to the first <button> element and store it in a constant (button)

2. Define a function doSomething

3. Add an event listener to the button and run doSomething upon a click event

4. Execute any code inside of something

### :duck: Object Oriented Programming

An Object is a unique entity that contains properties and methods. For example “a car” is a real-life Object, which has some characteristics like color, type, model, and horsepower and performs certain actions like driving. The characteristics of an Object are called Properties in Object-Oriented Programming and the actions are called methods. An Object is an instance of a class. Objects are everywhere in JavaScript, almost every element is an Object whether it is a function, array, or string. Example usage is given below:
```
let names = {
    fname: "Dillion",
    lname: "Megida"
}
console.log(names.fname);
console.log(names.hasOwnProperty("mname"));
// Expected Output
// Dillion
// false
```

**References:**
----------|

1. [Functional Programming](https://www.toptal.com/javascript/functional-programming-javascript#:~:text=JavaScript-,Functional%20programming%20is%20a%20paradigm%20of%20building%20computer%20programs%20using,understand%20and%20more%20bug%20resistant.)

2. [First Class & Higher Order Functions](https://blog.bitsrc.io/functional-programming-part-1-first-class-functions-791103984dfb)

3. [Procedural Programming](https://academind.com/tutorials/functional-vs-oop-vs-procedural)

4. [Object Oriented Programming](https://www.geeksforgeeks.org/introduction-object-oriented-programming-javascript/)


# Under The Hood
Pros & Cons | Memory Management | Scripting Language
----------|----------|---------

### :butterfly: Pros & Cons

There are a lot of pros and cons of using JavaScript. Some of them are given below:

:dragon: **Pros**

* Speed
* Simplicity
* Popularity
* Interoperability
* Server Load
* Rich Interface
* Extended Functionality
* Versatility
* Less Overhead

:dragon: **Cons**

* Client-side Security
* Browser Support
* Lack of Debugging Facility
* Single Inheritance
* Sluggish Bitwise Function
* Rendering Stopped

### :butterfly: Memory Management

Low-level languages like C, have manual memory management primitives such as `malloc()` and `free()`. In contrast, JavaScript automatically allocates memory when objects are created and frees it when they are not used anymore (garbage collection). This automaticity is a potential source of confusion: it can give developers the false impression that they don't need to worry about memory management. Some key notes to consider: 

:shrimp: **Memory Life Cycle**

Regardless of the programming language, the memory life cycle is pretty much always the same:

* Allocate the memory you need
* Use the allocated memory (read, write)
* Release the allocated memory when it is not needed anymore
* The second part is explicit in all languages. The first and last parts are explicit in low-level languages but are mostly implicit in high-level languages like JavaScript.

:baby_bottle: **Value Initialization**: In order to not bother the programmer with allocations, JavaScript will automatically allocate memory when values are initially declared.

:baby_bottle: **Function Calls**: Some function calls result in object allocation.

:baby_bottle: **Function Calls**: Using values basically means reading and writing in allocated memory. This can be done by reading or writing the value of a variable or an object property or even passing an argument to a function.


:shrimp: **Release Memory**

The majority of memory management issues occur at this phase. The most difficult aspect of this stage is determining when the allocated memory is no longer needed. Low-level languages require the developer to manually determine at which point in the program the allocated memory is no longer needed and to release it. Some high-level languages, such as JavaScript, utilize a form of automatic memory management known as garbage collection (GC). The purpose of a garbage collector is to monitor memory allocation and determine when a block of allocated memory is no longer needed and reclaim it. This automatic process is an approximation since the general problem of determining whether or not a specific piece of memory is still needed is undecidable.

:shrimp: **Garbage Collection**

As stated above, the general problem of automatically finding whether some memory "is not needed anymore" is undecidable. As a consequence, garbage collectors implement a restriction of a solution to the general problem. This section will explain the concepts that are necessary for understanding the main garbage collection algorithms and their respective limitations.

### :butterfly: Scripting Language

A scripting language is a programming language that is interpreted. It is translated into machine code when the code is run, rather than beforehand. Scripting languages are often used for short scripts over full computer programs. JavaScript, Python, and Ruby are all examples of scripting languages. All scripting languages are programming languages, but not all programming languages are scripting languages. Scripting languages, in essence, are a series of commands that are able to be executed without the need for compiling. Scripting languages employ a sophisticated technique to bring codes to a runtime environment. They use a program known as an interpreter to translate commands and are directly interpreted from source code, not requiring a compilation step. Other programming languages might need a compiler for the purpose of translating commands into machine code before they are able to execute those commands. In key ways, scripting languages are created for specific runtime environments and they are able to automate some level of code implementation. Scripting languages are pretty much modernizations of a system that previously made use of compilers to interpret inputs. There are two types of scripting languages. Server-side scripting language and client-side scripting language.

**References:**
----------|

1. [Pros & Cons](https://data-flair.training/blogs/advantages-disadvantages-javascript/)
2. [Memory Management](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management)
3. [Scripting Language](https://www.engati.com/glossary/scripting-language#:~:text=A%20scripting%20language%20is%20a,all%20examples%20of%20scripting%20languages.)


# Conclusion

JavaScript is a high-level, dynamically typed, interpreted programming language that is widely used in web development to create interactive and dynamic web pages. It is an essential tool for front-end web development and is supported by all major browsers. JavaScript can also be used on the server side using technologies such as Node.js, making it a versatile language that can be used for both client-side and server-side programming. Additionally, JavaScript has a large and active community of developers who create and maintain a plethora of libraries and frameworks that simplify and streamline the development process. Overall, JavaScript is an important language that every web developer should learn
