# Preamble
If you are reading this, then you probably have written a few programs in Python. Now we will look into JavaScript. While I do have experience working with Java (which seems to help regarding code syntax), the way with which things work seems at certain times to be completely foreign to me (since I have little to no experience with web development). Let us begin.
# Syntax & semantics
Here are some things I have noticed along the way while writing JS code:

### **No boilerplate code!**
This is still such a big deal for me as someone whose first experience with coding was with Java.

### **Syntax quite similar to Java.**
Perhaps most notable when you are doing object-oriented programming. 

### **Generally forgiving when it comes to setting up variables.**
You would still need consideration for the scope of your variables. As a rule of thumb, use `const` if it is something not to be changed later on, and use `let` otherwise. Not using a keyword often works too, if you do not have `"use strict";` at the start of your file.

# Data structures & libraries
## Data types
The 8 "primary" data types are: string, number, bigint, boolean, undefined, null, symbol, and object.

There is also the object data type, which can contain objects, arrays, and dates. You can read more about JS data types [here.](https://www.w3schools.com/js/js_datatypes.asp)

One notable JS object is the Promise.
### Promises
These are analogous to real-world promises. If someone asks you for something and you don't have it, you can instead give them a promise and fulfill it later (or not).

```javascript
myPromise.then(
  function(value) { /* code if successful */ },
  function(error) { /* code if some error */ }
);
```

The same concept applies here: the result of a Promise is undefined until other code finishes executing and allows the Promise object to return a result value. The Promise is said to be "fulfilled" at this point.
However, if something unexpected occurs, the Promise is said to be "rejected" and it will yield an error object instead.

More information on Promises can be found [here.](https://www.w3schools.com/Js/js_promise.asp)

## Libraries
Importing libraries are always helpful as they allow you to do many other things with your code. For example, reading data from a file. 

### fs and File I/O
File I/O is done using the `fs` library, which we can use by adding the following line of code:

```javascript
import * as fs from 'fs';
```
The following code allows you to read in data from a file.
```javascript
try {
  const data = fs.readFileSync('data.txt');
  //code for processing data
} catch (err) {
  console.error(err);
}
```
# Supported paradigms
## Asynchronous programming
Much of the functionalities of a web page consist of making requests and waiting for those requests to be fulfilled. As a language associated with web development, JS does support asynchronous programming, especially with the existence of `Promise` objects and the keywords `async` and `await`.

## Functional programming
This is what I think of when someone mentions programming or coding out of the blue. JS does a good job at this.

## Imperative programming
Instructions to the machine. I would say C does it better.

## Object-oriented programming (OOP)
As a language with "Java" in its name, JS supports object-oriented programming with classes and inheritance.



# Under-the-hood
JavaScript is an interpreted language (like Java). As the name implies, the language is used for scripts. Also like Java, it uses garbage collection for memory management. As the many facets of web development require the use of multiple programming languages, JavaScript seems to handle non-JS stuff well, given that it is still an actively used programming language.
