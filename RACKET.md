# Introduction
Racket is a versatile programming language that incorporates aspects of the Scheme dialect of `Lisp`. Its primary purpose is to serve as a platform for designing and implementing programming languages. The Racket platform includes an implementation of the Racket language and the `DrRacket` integrated development environment (_IDE_) written in Racket. One of the key features of Racket is its powerful macro system, which allows for the creation of embedded and domain-specific languages, custom language constructs such as classes or modules, and distinct dialects of Racket with varying semantics. In addition, Racket includes both **bytecode** and **JIT** compilers. The bytecode compiler generates an internal bytecode format that is executed by the Racket virtual machine, while the JIT compiler converts bytecode to machine code during runtime. Racket differs significantly from other object-oriented languages like **JAVA**, **Python**, and **JavaScript** in terms of syntax and semantics.

**References:**
----------|

1. [Introduction](https://en.wikipedia.org/wiki/Racket_(programming_language))

# Syntax And Semantics

Variables | Operators | Data Types | Comments 
----------|----------|---------|---------

## :bulb:Variables:bulb:
To declare a variable we don't have to mention a data type. We just have to use the keyword `define`. And to assign a value to the variable we just have to follow this format:-  `(define variable_Name <value>)`.
*An appropriate example is given below:-*

```Racket
(define name "unknown")

(define result 50)
```

## :bulb:Operators:bulb:

Racket also have operators like Arithmetic operators, Boolean operators, Numbers etc.

*Below some explanations are given about different operators:-*
 
* **Numbers**

type    |    Example    
--------------- | ---------------
Integer | 420
Binary | #b1101
Octal | #o234
Hexadecimal | #xFF02
Real | 3.25
Rational | 1/2
Complex | 1+2i

* **Arithmetic**

Operator    |    Explanation    
--------------- | ---------------
(+ 1 2) | Addition
(- 4 2) | Subtraction
(expt 2 3) | Exponential
(quotient 10 5) | Quotient
(remainder 7 3) | Remainder


* **Boolean**

Operator    |    Explanation    
--------------- | ---------------
True | #t
False | #f

*An example code of operators is given below :-*
```Racket
(+ 1 3) ; result 1+3=4

(not #t) ; =>#f means false

```
 
## :bulb:Data Types:bulb:

In racket there are couple of Built-In Data types. From those we are going to describe some of the most used and important data types.
* **Strings:**

> A string is a fixed-length array of characters. It prints using double quotes, where double quote and backslash characters within the string are escaped with backslashes. Other common string escapes are supported, including \n for a linefeed, \r for a carriage return, octal escapes using \ followed by up to three octal digits, and hexadecimal escapes with \u (up to four digits). Unprintable characters in a string are normally shown with \u when the string is printed. We can also connect two strings using **append**.

*An example code is given below :-*
```Racket
"Apple" ; Output= Apple

(display " \"Hello\" world")  ; Output= "Hello" world

(string-append "Hello " "world!") ; => "Hello world!"
```
* **Pairs & Lists:**

> A pair joins two arbitrary values. The cons procedure constructs pairs, and the car and cdr procedures extract the first and second elements of the pair, respectively. The pair? predicate recognizes pairs. Some pairs print by wrapping parentheses around the printed forms of the two pair elements, putting a **<'>** at the beginning and a . between the elements.
*An example code is given below :-*
```Racket
(cons 1 2)
'(1 . 2)

> (car (cons 1 2))
1

> (cdr (cons 1 2))
2

> (pair? (cons 1 2))
#t

```

* **Boolean:**

> *Racket* has two distinguished constants to represent ***boolean*** values: #t for true and #f for false. Uppercase #T and #F are parsed as the same values, but the lowercase forms are preferred. The `boolean?` procedure recognizes the two ***boolean*** constants. In the result of a test expression for ***if***, ***cond***, ***and***, ***or*** etc. However, any value other than `#f` counts as *true*.

*An example code is given below :-*
```Racket
> (= 2 (+ 1 1))
#t               ; true

> (boolean? #t)
#t               ; true

> (boolean? #f)
#f               ; false
```

## :bulb:Comments:bulb:

In general, you want to make your code as legible as possible. Because people have to understand your code, you should add comments in clear English to your code. In Racket you can do this using semicolons. Any text that appears after a semicolon on a line will be a comment and Racket will not evaluate that text. We use semi-colon `;` for single line comment and for block of comments we use hash `#|` `#|` . The comments can also be nested using hash.
1. Single line comment using `;`.
2. Block of comments using `#| ...Comments... #|`   

*An example code is given below :-*
```Racket
(define name "Jahid")  ; name = jahid (This is a comment)
#| the name variable 
  has the string "jahid" (This is a block of comments)
     #|
        This way comment can be nested.
     |#
|#

```

***


**References:**
----------|

1. [Syntax](https://www.w3schools.com/js/js_syntax.asp)


# Data Structures & Libraries
Functions | Objects | Data Structures | Libraries 
----------|----------|---------|---------

### :bell: Functions



### :bell: Objects



### :bell: Data Structures


### :bell: Libraries 


**References:**
----------|

1. [Functions](https://www.w3schools.com/js/js_function_definition.asp#:~:text=Self%2DInvoking%20Functions&text=A%20self%2Dinvoking%20expression%20is,self%2Dinvoke%20a%20function%20declaration.)


# Supported Paradigms
Functional Programming | Procedural Programming | Object-Oriented Programming
----------|----------|---------

### :duck: Functional Programming 


### :duck: Procedural Programming



### :duck: Object Oriented Programming



**References:**
----------|

1. [Functional Programming](https://www.toptal.com/javascript/functional-programming-javascript#:~:text=JavaScript-,Functional%20programming%20is%20a%20paradigm%20of%20building%20computer%20programs%20using,understand%20and%20more%20bug%20resistant.)



# Under The Hood
Pros & Cons | Memory Management | Scripting Language
----------|----------|---------

### :butterfly: Pros & Cons


### :butterfly: Memory Management


### :butterfly: Scripting Language



**References:**
----------|

1. [Pros & Cons](https://data-flair.training/blogs/advantages-disadvantages-javascript/)



# Conclusion


