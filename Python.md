# Preamble
As of now, I am only an average student with some prior encounters with Java & C, so I cannot speak very much in terms of comparison, or what programming language would be better for a certain use case - had I known everything, I would not be a student!

I intend to write this journal such that someone studying CS2613 would find reading it at least more helpful than not.

Side note: I did get into SwE to avoid having to write, but it seems I can run no more now. My apologies if this journal entry is not up to par in terms of formality or quality. Feedback is appreciated!

# Syntax & semantics
Here are some things I have noticed along the way while writing Python code:

### **No boilerplate code!**
You don't have to remember a specific sequence of keywords to start a new file, unlike Java. Your fresh Python file can have a single line of code in it (say `print("Hello, World!")`) and it will work. This might not be a big deal, but in my opinion, this makes Python much easier to approach as a programming language than Java, and many will appreciate this simplicity as I did.

### **Semicolons (;) are optional.**
Unlike Java and C, it is not required of you to denote the end of a line of code with a ';'. This does not mean the semicolon is rendered completely useless and redundant, however. If you have many short lines of code and you feel that having them all on one line would be easier to read, the semicolon can certainly help you.
```
print("Oh")
print("boy")
print("yeah")
```
...can be written as `print("Oh"); print("boy"); print("yeah")` in one line, and the code would still work as intended.

### **Indentation matters.**
In my mind, this is the catch to not needing semicolons, although it would not matter if you indent your code properly no matter the programming language.

### **No need to declare variable type (not really).**
As long as you follow the syntax of a given variable type, like using quotes for strings or `[]` for lists, you should be good to go. Something like `name = "Brendan Fraser"` would be acceptable and Python will understand that this is a string. For custom/programmer-defined data types, an object is usually constructed with the syntax:

`item = Name(<attributes, if any>)`, with `Name` being the custom type.

# Data structures & libraries
## Data types

### Lists
Perhaps my favourite thing about Python. I find this data type really versatile, and I used these quite liberally in the Python coding assignment for this course.

More information about them can be found [here.](https://www.w3schools.com/python/python_lists.asp)

### Dictionaries
I refer to them as **dicts**. You give a real-life dictionary a word and you find its meaning attached to it in the dictionary. These are more or less the same: you give the dictionary a key, and it spits out the corresponding value. This corresponding value is not restricted to lengthy definitions like real-life dictionaries, however - the value can be an int or float, a list, or even another dictionary!

More information about them can be found [here.](https://www.w3schools.com/python/python_dictionaries.asp)

### Tuples
Being non-mutable, I have yet to find a use case suitable for them in my code. In other words, I avoid them like the plague (for now).

More information about them can be found [here.](https://www.w3schools.com/python/python_tuples.asp)

# Supported paradigms
As defined by [this answer on Stack Overflow,](https://stackoverflow.com/questions/6295148/what-is-the-opposite-of-oop) there are 4 main coding paradigms: functional, imperative, logical, and object-oriented. I would say that Python supports all four.

## Functional programming
This is what I think of when someone mentions programming or coding out of the blue. Python supports it well.

## Imperative programming
Instructions to the machine. I would say C does it better.

## Logic/relational programming
Python does support it using additional libraries, according to [here](https://stackoverflow.com/questions/1917607/relational-logic-programming-in-python).

## Object-oriented programming (OOP)
While Java is arguably better known as the language for OOP, Python does support creating custom classes, as well as inheritance.



# Under-the-hood



Data types

File I/O

Useful stuff