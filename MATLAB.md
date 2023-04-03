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

Operator |    Function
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

Operator |    Function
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

## :gem: Comments

To add comments to MATLAB code, we can use the percent `%` symbol. Comment lines can appear anywhere in a code file, and we can append comments to the end of a line of code. Example usage is given below:

```
% This is an example of using a comment.
x = sum(y)
```
## :gem: Data Types
MATLAB does not require any type declaration or dimension statements. Whenever MATLAB encounters a new variable name, it creates the variable and allocates appropriate memory space. If the variable already exists, then MATLAB replaces the original content with new content and allocates new storage space, where necessary. Example usage is given below:
```
a = 2
```
### :plunger: Common Data Types
MATLAB has 15 fundamental Data types. Some of the commonly used Data Types are given below:

Data Type |    Explanation
--------------- | --------------- 
Integer | A whole number which can be of type int8, uint8, int16, unit16, int32, uint32, int64, uint64
Single | Single precision numerical data
Double | Double precision numerical data
Logical | Logical values of 1 or 0, represent true and false respectively 
Char | Character data
Cell Array | Array of indexed cells
Structure | C-like structures, each structure having named fields capable of storing an array of a different dimension and data type
Function Handle | Pointer to a function
User Classes | Objects constructed from a user-defined class
Java Classes | Objects constructed from a Java class

### :plunger: Data Type Conversion
MATLAB provides various functions for converting, a value from one data type to another. Some of the data type conversion functions are given below:

Function |    Purpose
--------------- | --------------- 
char | Convert to character array
int2str | Convert integer data to string
mat2str | Convert matrix to string
num2str | Convert number to string
str2double | Convert string to double-precision value
str2num | Convert string to number
native2unicode | Convert numeric bytes to Unicode characters
unicode2native | Convert Unicode characters to numeric bytes

**References:**
----------|

1. [Variables](https://www.tutorialspoint.com/matlab/matlab_variables.htm)

2. [Operators](https://www.tutorialspoint.com/matlab/matlab_operators.htm)

3. [Data Types](https://www.tutorialspoint.com/matlab/matlab_data_types.htm)

4. [Comments](https://www.mathworks.com/help/matlab/matlab_prog/comments.html)


# Data Structures & Libraries
Functions | Structures | Arrays | Libraries | Matrix
----------|----------|---------|---------|---------

## :balance_scale: Functions

A function is a group of statements that together perform a task. In MATLAB, functions are defined in separate files. The name of the file and of the function should be the same. Functions operate on variables within their own workspace, which is also called the local workspace, separate from the workspace you access at the MATLAB command prompt which is called the base workspace. Functions can take multiple inputs and return multiple outputs. Example usage of the function is given below:

```
function max = mymax(n1, n2, n3, n4, n5)

%This function calculates the maximum of the
% five numbers given as input
max =  n1;
if(n2 > max)
   max = n2;
end
if(n3 > max)
   max = n3;
end
if(n4 > max)
   max = n4;
end
if(n5 > max)
   max = n5;
end
```
Functions can be of the following types:
* Anonymous Functions
* Nested Functions
* Primary and Sub-Functions
* Private Functions

### :minidisc: Anonymous Functions
An anonymous function is like an inline function in traditional programming languages, defined within a single MATLAB statement. It consists of a single MATLAB expression and any number of input and output arguments. Example usage is given below:
```
power = @(x, n) x.^n;
result1 = power(7, 3)
result2 = power(49, 0.5)
result3 = power(10, -10)
result4 = power (4.5, 1.5)
```

### :minidisc: Nested Functions
A function can be defined inside the body of another function and these are called nested functions. A nested function contains any or all of the components of any other function. Nested functions are defined within the scope of another function and they share access to the containing function's workspace. Example usage is given below:
```
function [x1,x2] = quadratic2(a,b,c)
function disc  % nested function
d = sqrt(b^2 - 4*a*c);
end   % end of function disc

disc;
x1 = (-b + d) / (2*a);
x2 = (-b - d) / (2*a);
end   % end of function quadratic2
```

### :minidisc: Primary and Sub-Functions
Any function other than an anonymous function must be defined within a file. Each function file contains a required primary function that appears first and any number of optional sub-functions that comes after the primary function and used by it. Primary functions can be called from outside of the file that defines them, either from command line or from other functions, but sub-functions cannot be called from command line or other functions, outside the function file. Example usage is given below:
```
function [x1,x2] = quadratic(a,b,c)

%this function returns the roots of 
% a quadratic equation.
% It takes 3 input arguments
% which are the co-efficients of x2, x and the 
%constant term
% It returns the roots
d = disc(a,b,c); 
x1 = (-b + d) / (2*a);
x2 = (-b - d) / (2*a);
end   % end of quadratic

function dis = disc(a,b,c) 
%function calculates the discriminant
dis = sqrt(b^2 - 4*a*c);
end   % end of sub-function
```

### :minidisc: Private Functions
A private function is a primary function that is visible only to a limited group of other functions. This is normally used to hide the implementation of function or functions it being used. Example usage is given below:
```
function dis = disc(a,b,c) 
%function calculates the discriminant
dis = sqrt(b^2 - 4*a*c);
end      % end of sub-function
```

### :balance_scale: Structures 
A structure array is a data type that groups related data using data containers called fields. Each field can contain any type of data. Access data in a structure using dot notation of the form structName.fieldName. Dot notation is used to create, assign, and access data in structure fields. If the value stored in a field is an array, then we can use array indexing to access elements of the array. When we store multiple structures as a structure array, we can use array indexing and dot notation to access individual structures and their fields. Example usage is given below: 
```
patient = struct
patient.name = 'John Doe';
patient.billing = 127;
patient.test = [79 75 73; 180 178 177.5; 220 210 205]
```

## :balance_scale: Arrays
All variables of all data types in MATLAB are multidimensional arrays. A vector is a one-dimensional array and a matrix is a two-dimensional array. MATLAB also have some special type of Arrays. They are:
* :dagger: Zeros -> `zeros()` function creates an array of all zeros
* :dagger: Ones -> `ones()` function creates an array of all ones
* :dagger: Eye -> `eye()` function creates an identity matrix
* :dagger: Rand -> `rand()` function creates an array of uniformly distributed random numbers on (0,1) 
* :dagger: Magic Square -> A magic square is a square that produces the same sum, when its elements are added row-wise, column-wise or diagonally. The `magic()` function creates a magic square array.
* :dagger: Multidimensional Arrays -> An array having more than two dimensions is called a multidimensional array in MATLAB. Multidimensional arrays in MATLAB are an extension of the normal two-dimensional matrix.

Using arrays also enables the user to use the Array Functions available in MATLAB. Some of the Array Functions in MATLAB are given below:

Function |    Purpose
--------------- | --------------- 
length | Length of vector or largest array dimension
ndims | Number of array dimensions
numel | Number of array elements
size | Array dimensions
iscolumn | Determines whether input is column vector
isempty | Determines whether array is empty
ismatrix | Determines whether input is matrix
isrow | Determines whether input is row vector
isscalar | Determines whether input is scalar
isvector | Determines whether input is vector


## :balance_scale: Libraries
A block library is a collection of blocks that wecan use in a Simulink® model. Wecan create instances of blocks from built-in Simulink libraries, and we can make custom libraries for instances of blocks that you create. We can access the built-in libraries from the Simulink Library Browser. However, you cannot modify these libraries. Example usage is given below:
```
function blkStruct = slblocks
% This function specifies that the library 'mylib'
% should appear in the Library Browser with the 
% name 'My Library'

    Browser.Library = 'mylib';
    % 'mylib' is the name of the library

    Browser.Name = 'My Library';
    % 'My Library' is the library name that appears
    % in the Library Browser

    blkStruct.Browser = Browser;
```

## :balance_scale: Matrix
A matrix is a two-dimensional array of numbers. In MATLAB, we create a matrix by entering elements in each row as comma or space delimited numbers and using semicolons to mark the end of each row. Example usage is given below:
```
a = [ 1 2 3 4 5; 2 3 4 5 6; 3 4 5 6 7; 4 5 6 7 8]
```
Some of the commonly used Matrix Operations available in MATLAB are:
* :gear: Addition and Subtraction of Matrices
* :gear: Division of Matrices
* :gear: Scalar Operations of Matrices
* :gear: Transpose of a Matrix
* :gear: Concatenating Matrices
* :gear: Matrix Multiplication
* :gear: Determinant of a Matrix
* :gear: Inverse of a Matrix

**References:**
----------|

1. [Functions](https://www.tutorialspoint.com/matlab/matlab_functions.htm)

2. [Structures](https://www.mathworks.com/help/matlab/matlab_prog/create-a-structure-array.html)

3. [Arrays](https://www.tutorialspoint.com/matlab/matlab_arrays.htm)

4. [Libraries](https://www.mathworks.com/help/simulink/libraries.html)

5. [Adding Libraries](https://www.mathworks.com/help/simulink/ug/adding-libraries-to-the-library-browser.html)

6. [Matrix](https://www.tutorialspoint.com/matlab/matlab_matrics.htm)


# Supported Paradigms
Functional Programming | Procedural Programming | Object-Oriented Programming | Imperative Programming
----------|----------|---------

### :duck: Functional Programming 

Functional programming is a programming paradigm where programs are constructed by applying and composing functions. It is a declarative programming paradigm in which function definitions are trees of expressions that each return a value, rather than a sequence of imperative statements which change the state of the program. In functional programming, functions are treated as first-class citizens, meaning that they can be bound to names (including local identifiers), passed as arguments, and returned from other functions, just as any other data type can. This allows programs to be written in a declarative and composable style, where small functions are combined in a modular manner. Example Usage is given below:
```
min_and_max = @(x) [min(x), max(x)];
min_and_max([3 4 1 6 2])
```


### :duck: Procedural Programming

Creating software applications typically involves designing the application data and implementing operations performed on that data. Procedural programs pass data to functions, which perform the necessary operations on the data. Object-oriented software encapsulates data and operations in objects that interact with each other via the object's interface. The MATLAB® language enables the user to create programs using both procedural and object-oriented techniques and to use objects and ordinary functions together in your programs. Example usage is given below:
```
Step 1

function checkInputs()
   % actual implementation
end
Step 2

function results = computeOnFirstArg()
   % specify syntax only
end
Step 3

function transformResults()
   % actual implementation
end
Step 4

function out = checkOutputs()
   % 
```

### :duck: Object Oriented Programming

Object-oriented programming is a design approach that enables the user to programmatically define structures called objects that combine data (properties) together with functions that operate on that data (methods). In MATLAB®, we can create objects that model the behavior of devices and systems in the real world. Those objects can then be used as building blocks in applications used to simulate and analyze complex systems. Example usage is given below: 
```
   classdef mydate
   % write a description of the class here.
       properties
       % define the properties of the class here, (like fields of a struct)
           minute = 0;
           hour;
           day;
           month;
           year;
       end
       methods
       % methods, including the constructor are defined in this block
           function obj = mydate(minute,hour,day,month,year)
           % class constructor
               if(nargin > 0)
                 obj.minute = minute;
                 obj.hour   = hour;
                 obj.day    = day;
                 obj.month  = month;
                 obj.year   = year;
               end
           end
           function obj = rollDay(obj,numdays)
               obj.day = obj.day + numdays;
           end
       end
   end
```

### :duck: Imperative Programming
Imperative programming is a paradigm of computer programming where the program describes steps that change the state of the computer. Unlike declarative programming, which describes "what" a program should accomplish, imperative programming explicitly tells the computer "how" to accomplish it. MATLAB is a multi-paradigm programming language it allows the programmer to also use Imperative Programming. Example usage is given below:
```
% This section is part of my Q3 of Assignment
for i = 1:height(testData)
    testSample = table2array(testData(i, 1:end-1));
    predictedClass = getKnnClasses(trainData, testSample, k);
    
    disp(['Row #: ' num2str(testIdx(i))]);
    disp(['Predicted: ' char(predictedClass)]);
    disp(['Actual: ' char(testData{i, end})]);
    
    if strcmp(char(predictedClass), char(testData{i, end}))
        disp('Prediction is correct.');
        accureatePrediction=accureatePrediction+1;
    else
        disp('Prediction is incorrect.');
    end
    disp('---------------------------');
end
```

**References:**
----------|

1. [Functional Programming](https://docs.scala-lang.org/scala3/book/fp-what-is-fp.html)

2. [Examples of Functional Programming](https://www.mathworks.com/matlabcentral/fileexchange/39735-functional-programming-constructs?s_tid=FX_rc2_behav)

3. [Procedural Programming](https://www.mathworks.com/help/matlab/matlab_oop/why-use-object-oriented-design.html)

4. [Object Oriented Programming](https://www.mathworks.com/products/matlab/object-oriented-programming.html)

5. [Object Oriented Programming Example Usage](https://www.cs.ubc.ca/~murphyk/Software/matlabTutorial/html/objectOriented.html)

6. [Imperative Programming](https://www.computerhope.com/jargon/i/imp-programming.htm)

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
