# Preamble
If you do not have a good grasp of recursion, get ready. 

# Syntax and semantics
Here are some things I have noticed along the way while learning to use Racket:

### **Functions, functions, functions.**
When basic arithmetic looks like this...
```racket
(+ 1 2) ; 1 + 2 = 3
```
...you know there is something to be said about functions in Racket. Sometimes, you might even find a function in the documentation that does exactly what you need. If not, you would create that function yourself.

### **bRACKETs! Get it!?**
![comic depicting many parentheses in lisp/racket](https://res.cloudinary.com/aas-sh/image/upload/v1617292932/blog/2019/07/languages_meme_lisp_smdrnm.png)

Jokes aside, writing functions in my experience often involves a lot of nesting functions. You can expect to see clumps of closing parentheses, or "staircases" of them if you are like me and would like to see each function nested nicely by using newlines.

### Anonymous functions do help you
Anonymous functions ([lambda expressions](https://docs.racket-lang.org/guide/lambda.html)) are no-name functions (who would have thought?) that you use normally in the same line of code. When named functions alone can overwhelm you with parentheses, you would rather not name functions that you expect to use only once.

# Data structures & libraries


# Supported paradigms
According to [this page,](https://codedocs.org/what-is/racket-programming-language) Racket is a multi-paradigm programming language and supports the following paradigms:
### Functional programming
By this point, this should be pretty obvious. Racket makes extensive use of functions in its syntax.
### Modular programming
The [`require`](https://docs.racket-lang.org/reference/require.html#%28form._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._require%29%29) keyword can be used to instantiate other useful modules. They allow you to do more with Racket. For example, the [`trace`](https://docs.racket-lang.org/reference/debugging.html#%28form._%28%28lib._racket%2Ftrace..rkt%29._trace%29%29) module instantiated with...
```racket
(require trace)
```
...can be very useful for debugging recursion-based functions in Racket.
### Logic programming
While functions are what makes Racket Racket, one can instantiate modules to make it do more. In this instance, Racket can support this paradigm by using [`racklog`](https://docs.racket-lang.org/racklog/), done by adding the following line of code:
```racket
(require racklog)
```
### Object-oriented programming
The [`racket/class`](https://docs.racket-lang.org/reference/mzlib_class.html) module allows the user to do object-oriented programming within Racket. Instantiate it with the following line of code:
```racket
(require racket/class)
```
### Other paradigms
More information about other supported paradigms can be found [here.](https://codedocs.org/what-is/racket-programming-language)

# Under-the-hood
Racket is a dialect of Lisp, or **List p**rocessing. Racket uses `malloc` and allocation functions provided by a garbage collector, according to [the documentation.](https://docs.racket-lang.org/inside/im_memoryalloc.html) An older implementation of Racket called BC is known to have their compiler and runtime written in C ([source](https://docs.racket-lang.org/guide/performance.html#%28tech._c%29)). It also features a just-in-time compiler and garbage collector.

# (Very) useful resources
The [documentation](https://docs.racket-lang.org) itself.

[Here](https://learnxinyminutes.com/docs/racket/) is an immensely helpful resource that a beginner learning the ropes should always keep open.

[Beautiful Racket](https://beautifulracket.com) has many explainers that you should check out if you get stuck at something. For example, this [explainer on recursion.](https://beautifulracket.com/explainer/recursion.html)

The factorial function is a great refresher for when you are writing a recursive function and your mind suddenly freezes.
```racket
(define (factorial n)
  (if (< n 2)
    1
    (* n (factorial (- n 1)))
  )
)
```
