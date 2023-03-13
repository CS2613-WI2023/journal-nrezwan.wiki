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

## :bell: Hash Tables 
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

## :bell: Queues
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


## :bell: Libraries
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

## :bell: Vector 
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
Functional Programming | Object-Oriented Programming | Pass by Value & Pass by Reference
----------|----------|---------

## :duck: Functional Programming 
Functional programming is a programming paradigm that focuses on writing programs using pure functions, which are functions that produce output based only on their input and have no side effects. 

* Functional programming in Racket is the use of higher-order functions, which are functions that can take other functions as arguments or return functions as results. For example, the `map` function is a **higher-order function** that takes a function and a list as arguments and returns a new list obtained by applying the function to each element of the original list.

* Another important feature of functional programming in Racket is the use of immutable data structures, which are data structures that cannot be modified after they are created. In Racket, immutable data structures such as lists and vectors are used extensively, and they are often manipulated using higher-order functions such as `filter`, `foldl`, and `foldr`.

```Racket
#lang racket

;; Define a function to calculate the factorial of a number
(define (factorial n)
  (if (= n 0)
      1
      (* n (factorial (- n 1)))))

;; Use the `map` function to calculate the factorials of a list of numbers
(define numbers '(1 2 3 4 5))
(define factorials (map factorial numbers))

;; Print out the list of factorials
(for-each displayln factorials)
```


## :duck: Object Oriented Programming
Object-oriented programming (OOP) is also supported in Racket, although it is not the primary paradigm of the language. In Racket, OOP is implemented using the class keyword, which defines a new `class` and its methods.
```Racket
#lang racket

;; Define a class for representing rectangles
(define rect%
  (class object%
    (init width height)
    (define/public (get-width) width)
    (define/public (get-height) height)
    (define/public (area) (* width height))))

;; Create a new rectangle object and call its methods
(define my-rect (new rect% [width 5] [height 10]))
(displayln (format "Width: ~a" (send my-rect get-width)))
(displayln (format "Height: ~a" (send my-rect get-height)))
(displayln (format "Area: ~a" (send my-rect area)))
```
> We define a `rect%` class that represents rectangles. The `init` method is used to initialize the width and height of the rectangle, and the `get-width`, `get-height`, and `area` methods are defined to retrieve the rectangle's width and height, and to calculate its area, respectively.

## :duck: Pass by Value & Pass by Reference
Every time a function is invoked, its arguments are either passed by value or by reference within the function.

Terminology

* `Callee` : A function can be invoked or executed by another function, which is known as the caller function.
* `Caller` : A function that invokes or executes another function is commonly referred to as the callee function.
* `Actual Parameters` : The arguments provided when calling a function.
* `Formal Parameters` : The values that a function takes in as its parameters or arguments.

* **Pass by value**
> Passing by value means creating a copy of the values of the actual parameter and passing it to the function call. The two values are independent, and any changes made to the callee's parameter will not affect the values in the caller.

* **Pass by reference**
> Passing by reference means passing a reference to the same argument from the callee to the caller. Since they reference the same address in memory, any modifications made in the callee will affect the values in the caller.

**References:**
----------|

1. [Functional Programming](https://bootstrapworld.org/blog/software/FunctionalLanguages.shtml)
2. [Object-Oriented Programing](https://docs.racket-lang.org/guide/classes.html)
3. [Pass by Value & Pass by Reference](https://lists.racket-lang.org/users/archive/2014-July/063516.html)


# Under The Hood
Memory Allocation | Memory Management | Pros & Cons
----------|----------|---------

## :butterfly: Memory Allocation
* Racket allocates memory dynamically, which means that memory is allocated and released as needed during program execution
* Memory is allocated in units called cells, which are typically `8 bytes` in size.
* Racket uses a `heap-based memory allocation` system, where objects are allocated on the heap.
* Racket provides several memory allocation functions, including `make-vector`, which allocates memory for a `vector object`, and `make-string`, which allocates memory for a string object.
* Racket provides several functions that can be used to manage memory allocation, including `malloc`, which allocates memory using the underlying C memory allocation functions, and `free`, which releases memory that was allocated using `malloc`.

## :butterfly: Memory Management
* Racket uses garbage collection to manage memory. _**Garbage collection**_ is a form of automatic memory management that frees up memory that is no longer needed by the program.
* Racket uses a generational garbage collector that divides the heap into different generations based on the age of the objects.
* Racket provides several functions that allow the programmer to control the garbage collector, including `gc`, which manually triggers _**garbage collection**_, and _**collect-garbage**_, which can be used to tune the garbage collector's behavior.
* Racket provides several different garbage collector options that can be tuned based on the needs of the program. These options include _**generational collection**_, _**incremental collection**_, and _**parallel collection**_.
* Racket's garbage collector uses a `stop-the-world algorithm`, which means that the program is paused while garbage collection takes place.

## :butterfly: Pros & Cons

### Pros:

1. **Expressive:** Racket is a powerful language that allows for expressive and concise code, making it well-suited for rapid prototyping and experimentation.

2. **Versatile:** Racket supports a wide range of programming paradigms, including functional, object-oriented, and logic programming, making it a versatile language that can be used for a variety of tasks.

3. **Great community and ecosystem:** Racket has an active and supportive community, and a large library of third-party packages and tools.

4. **Interactive development environment:** Racket provides an integrated development environment (IDE) that includes an interactive interpreter, a debugger, and a code editor, making it easy to develop and test code.

5. **Good documentation:** Racket has excellent documentation, with a detailed reference manual and a large collection of tutorials and examples.

### Cons:

1. **Limited adoption:** Racket is not as widely used as some other programming languages, which means that finding developers with Racket experience can be challenging.

2. **Learning curve:** Racket's powerful features and versatility can make it a challenging language to learn, especially for beginners.

3. **Performance:** While Racket is a highly expressive language, its performance may not be as good as some other languages, especially for computationally intensive tasks.

4. **Syntax can be complex:** Racket's syntax can be complex and difficult to read, especially for those unfamiliar with Lisp-style languages.

5. **Limited corporate support:** Racket is primarily maintained by the academic community, which means that it may not have the same level of corporate support as some other programming languages.


**References:**
----------|

1. [Memory Allocation](https://docs.racket-lang.org/inside/im_memoryalloc.html)
2. [Memory Management](https://docs.racket-lang.org/reference/memory.html)
3. [Pros & Cons](https://www.reddit.com/r/learnprogramming/comments/4acjzt/pros_and_cons_of_racket/)
4. [Pros & Cons](https://www.quora.com/What-are-the-pros-and-cons-of-learning-Racket-as-a-first-programming-language)



# Conclusion

Racket is a versatile language that can be used for a variety of applications, but it is particularly well-suited for the following use cases:

Education: 
> Racket is widely used in academic settings for teaching computer science concepts, particularly those related to functional programming and programming language design.

Research: 
> Racket is used by researchers to develop and prototype new programming languages and language features.

Web development: 
> Racket has web development frameworks such as Racket Web Server and Unfiltered that can be used to build web applications.

Numerical computing: 
> Racket has built-in support for numerical computing, and it also supports third-party libraries like math and plot for scientific computing.

Game development: 
> Racket has game development libraries like 2htdp and pict3d that can be used to create games.

Overall, while Racket may not be as widely used as some other programming languages, it offers a unique set of features and tools that make it well-suited for certain applications, particularly in academic and research settings.

**References:**
----------|

1. [Who uses Racket](https://www.reddit.com/r/Racket/comments/747xv4/who_uses_racket_for_real_work_and_what_kind_of/)
2. [Use of Racket](https://www.quora.com/What-is-the-language-Racket-used-for)
