# Preamble
If you do not have a good grasp of recursion, get ready.

# Syntax and semantics
Here are some things I have noticed along the way while learning to use Racket:

### **Functions, functions, functions.**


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
can be very useful for debugging recursion-based functions in Racket.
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
