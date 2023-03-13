# Introduction
Racket is a versatile programming language that incorporates aspects of the Scheme dialect of `Lisp`. Its primary purpose is to serve as a platform for designing and implementing programming languages. The Racket platform includes an implementation of the Racket language and the `DrRacket` integrated development environment (_IDE_) written in Racket. One of the key features of Racket is its powerful macro system, which allows for the creation of embedded and domain-specific languages, custom language constructs such as classes or modules, and distinct dialects of Racket with varying semantics. In addition, Racket includes both **bytecode** and **JIT** compilers. The bytecode compiler generates an internal bytecode format that is executed by the Racket virtual machine, while the JIT compiler converts bytecode to machine code during runtime. Racket differs significantly from other object-oriented languages like **JAVA**, **Python**, and **JavaScript** in terms of syntax and semantics.

**References:**
----------|

1. [Introduction](https://en.wikipedia.org/wiki/Racket_(programming_language))

# Syntax And Semantics

Variables | Operators | Data Types | Comments 
----------|----------|---------|---------

## :bellhop_bell:Variables
To declare a variable we don't have to mention a data type. We just have to use the keyword `define`. And to assign a value to the variable we just have to follow this format:-  `(define variable_Name <value>)`.

```Racket
(define name "Nazmus")

(define age 22)
```

## :bellhop_bell:Operators

Racket also have operators like Arithmetic operators, Boolean operators, Numbers etc.

*Below some explanations are given about different operators:-*
 
* **Numbers**

type    |    Example    
--------------- | ---------------
Integer | 23
Binary | #b1111
Octal | #o345
Hexadecimal | #xF023
Real | 4.67
Rational | 7/8
Complex | 1+2i

* **Arithmetic**

Operator    |    Explanation    
--------------- | ---------------
(+ 4 5) | Addition
(- 4 5) | Subtraction
(expt 4 5) | Exponential
(quotient 15 3) | Quotient
(remainder 26 3) | Remainder


* **Boolean**

Operator    |    Explanation    
--------------- | ---------------
True | #t
False | #f

*Some code:*
```Racket
(+ 4 5) ; result 9

(not #f) ; => Its true

```
 
## :bellhop_bell:Data Types

In racket there are couple of Built-In Data types. From those we are going to describe some of the most used and important data types.
* **Strings:**

> A string is a fixed-length array of characters. It prints using double quotes, where double quote and backslash characters within the string are escaped with backslashes. Other common string escapes are supported, including \n for a linefeed, \r for a carriage return, octal escapes using \ followed by up to three octal digits, and hexadecimal escapes with \u (up to four digits). Unprintable characters in a string are normally shown with \u when the string is printed. We can also connect two strings using **append**.

```Racket
"Apple" ; Output= Apple

(display " \"Hello\" world")  ; Output= "Hello" world

(string-append "Hello " "world!") ; => "Hello world!"
```
* **Pairs & Lists:**

> A pair joins two arbitrary values. The cons procedure constructs pairs, and the car and cdr procedures extract the first and second elements of the pair, respectively. The pair? predicate recognizes pairs. Some pairs print by wrapping parentheses around the printed forms of the two pair elements, putting a **<'>** at the beginning and a . between the elements.

```Racket
(cons 1 2)
'(1 . 2)

> (car (cons 4 5))
4

> (cdr (cons 4 5))
5

> (pair? (cons 3 4))
#t

```

* **Boolean:**

> *Racket* has two distinguished constants to represent ***boolean*** values: #t for true and #f for false. Uppercase #T and #F are parsed as the same values, but the lowercase forms are preferred. The `boolean?` procedure recognizes the two ***boolean*** constants. In the result of a test expression for ***if***, ***cond***, ***and***, ***or*** etc. However, any value other than `#f` counts as *true*.

```Racket
> (= 2 (+ 1 1))
#t               ; true

> (boolean? #t)
#t               ; true

> (boolean? #f)
#f               ; false
```

### More on Built-in Data Types

* `String:` A string is an array of characters with a fixed length.
* `Byte:` A byte is an integer between 0 and 255, inclusive.
* `Symbol:` A symbol is an indivisible value that looks like an identifier with a single quote (') before it when printed.
* `Keyword:` A keyword is similar to a symbol, but is printed with a hash (#) before it.
* `Pair:` A pair is a combination of two values of any type.
* `Vector:` A vector is an array of fixed length that can contain any type of value.
* `Hash Table:` A hash table is a data structure that maps keys to values.
* `Box:` A box is similar to a vector with a single element.
* `Void:` The void datatype represents a function that takes any argument and returns nothing (#<void>).
* `Undefined:` Undefined is sometimes used to indicate the result of a reference whose value is not yet available.

## :bellhop_bell:Comments

In general, you want to make your code as legible as possible. Because people have to understand your code, you should add comments in clear English to your code. In Racket you can do this using semicolons. Any text that appears after a semicolon on a line will be a comment and Racket will not evaluate that text. We use semi-colon `;` for single line comment and for block of comments we use hash `#|` `#|` . The comments can also be nested using hash.
1. Single line comment using `;`.
2. Block of comments using `#| ...Comments... #|`   

*Single line and block comments:*
```Racket
(define x "value")  ; x=value (This is a comment)
#|  This is comment
  example (This is a block of comments)
     #|
        Nested Comment
     |#
|#

```

***


**References:**
----------|

1. [Syntax](https://www.w3schools.com/js/js_syntax.asp)
2. [Data Types](https://docs.racket-lang.org/reference/data.html)
3. [Built-in Data Types](https://docs.racket-lang.org/guide/datatypes.html)
4. [Operators](https://download.racket-lang.org/docs/5.0/html/htdp-langs/beginner-abbr-prim-ops.html)
5. [Comments](https://docs.racket-lang.org/framework/Comment_Box.html)


# Data Structures & Libraries
Hash Tables | Queues | Libraries | Vector 
----------|----------|---------|---------

### :bell: Hash Tables 
* A hash table is a data structure that maps keys to values, where the values can be of any data type.
> This means that a hash table allows you to associate a set of keys with a corresponding set of values, which can be used to represent complex relationships between data.

* A hash table can be mutable or immutable.
> A mutable hash table allows values to be added, deleted, or updated after it is created, while an immutable hash table is fixed and cannot be modified.
* An immutable hash table is created with the hash function.
> The hash function is used to create an immutable hash table that cannot be modified after it is created.
* A mutable hash table is created with the make-hash function, and can then be modified using the hash-set function.
> The make-hash function is used to create a mutable hash table, which can be modified by adding, deleting, or updating key-value pairs using the hash-set function.
* To retrieve a value from a hash table, you can use the hash-ref function.
> The hash-ref function is used to retrieve the value associated with a specific key in a hash table.
* The hash function creates an immutable hash table that cannot be modified after it is created.
> Once an immutable hash table is created using the hash function, its contents cannot be changed.
* The make-hash function creates a mutable hash table that can be modified using the hash-set function.
> A mutable hash table created using make-hash can be modified by adding, deleting, or updating key-value pairs using the hash-set function.
* The hash-set function is used to add, delete, or update key-value pairs in a hash table.
> The hash-set function allows you to modify the contents of a mutable hash table by adding new key-value pairs, deleting existing ones, or updating the values associated with specific keys.

```Racket
(define mht (make-hash))
(hash-set! mht 'foo "bar")
(hash-ref mht 'foo)          ; "bar"
(hash-set! mht 'foo 50)
(hash-ref mht 'foo)          ; 50

```

### :bell: Queues
A `queue` is nothing but a **FIFO data structure**.
A sample of the queue format 
`(queue elements_to_add)`

```Racket
Another example of Queue:
(queue 1 2 3 4 5) ;this queue has a head of 1 and tail of 5
```

```Racket
;Adding items to a queue
(enqueue 6 (queue 1 2 3 4 5)) ;this adds 6 at the end, and updates the tail to 6
```

There are different types of Queues:- 
* Banker's Queue
> In computer science, a queue follows the principle of first-in-first-out (FIFO) data structure. The Banker's Queue is a specific type of queue that is created using the Banker's method. This particular queue is optimized to provide an amortized running time of O(1) for head, tail, and enqueue operations. To achieve this level of efficiency, the data structure implements techniques such as lazy evaluation and memoization. Moreover, the Banker's Queue uses Streams for its internal lazy evaluation mechanism.

* Implicit Queue
> In computer science, a type of queue that implements the Implicit Recursive Slowdown technique is optimized to provide an amortized running time of O(1) for the head, tail, and enqueue operations. This technique combines the principles of laziness and the Recursive Slow-Down technique that was developed by Kaplan and Tarjan in their paper titled "Persistent Lists with Catenation via Recursive Slow-Down".

* Physicist's Queue
> The Physicist's Queue is a specific type of amortized queue that is obtained using the Physicist's method. This queue is optimized to provide an amortized running time of O(1) for head, tail, and enqueue operations. To achieve this level of efficiency, the Physicist's Queue uses techniques such as lazy evaluation and memoization.


### :bell: Libraries
In Racket, a library is a module declaration that can be used by multiple programs. These libraries are organized into collections, which are added through packages using the package manager (which operates outside of the Racket core). The package manager configures the Racket run-time system through collection links files.

* **#lang racket:**
Libraries within collections are accessed using lib paths or symbolic shorthands, as demonstrated in the following example. The code imports the "getinfo.rkt" library module from the "setup" collection, and the "cards.rkt" library module from the "cards" subcollection of the "games" collection. The syntax for importing these modules may vary depending on the specific program and its configuration:

```Racket
#lang racket

(require (lib "getinfo.rkt" "setup"))
(require (lib "cards.rkt" "games" "cards"))

```


* **#lang slideshow:**
Racket's slideshow library is a built-in library that provides a simple and flexible way to create slideshows for presentations. The library provides various tools for creating slides, such as adding text, images, and code snippets.

Here's an example of how to create a simple slideshow using Racket's slideshow library:

```Racket
#lang slideshow

(define slide-title
  (h1 "My First Slideshow"))

(define slide1
  (h1 "Slide 1")
  (p "This is the content of slide 1."))

(define slide2
  (h1 "Slide 2")
  (p "This is the content of slide 2."))

(define slide3
  (h1 "Slide 3")
  (p "This is the content of slide 3."))

(slide
 #:title slide-title
 #:content (list slide1 slide2 slide3))

```

### :bell: Vector 
A `vector` is an ordered collection of values that can be accessed using an **index**, and is designed to optimize random access. Vectors come in both **immutable** and **mutable** forms, but their size is always fixed. You can create a basic mutable vector using the vector function. To retrieve a value from a vector, you can use the vector-ref function, and to change a value in a vector, you can use vector-set. Additionally, vectors and lists can be converted to each other using the `vector->list` and `list->vector` functions.

```Racket
(define vec (vector 'sym "str" 42))
vec                         ; '#(sym "str" 42)
(vector-ref vec 0)          ; 'sym
(vector-ref vec 1)          ; "str"
(vector-ref vec 2)          ; 42
(vector-set! vec 0 'foo)
(vector-set! vec 1 "bar")
vec                         ; '#(foo "bar" 42)
(vector-set! vec 1 25)
vec                         ; '#(foo 25 42)

```

**References:**
----------|

1. [Hash Table](https://docs.racket-lang.org/reference/hashtables.html)
2. [Queues](https://docs.racket-lang.org/functional-data-structures/Queues.html#%28part._phy-que%29)
3. [Libraries](https://docs.racket-lang.org/reference/collects.html)
4. [Vector](https://docs.racket-lang.org/reference/vectors.html)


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


