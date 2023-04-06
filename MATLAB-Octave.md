# Data structures & libraries
## Data structures
MATLAB has [quite a variety of data types.](https://www.mathworks.com/help/matlab/data-types.html) At times, [the documentation refers to them as classes. ](https://www.mathworks.com/help/matlab/matlab_prog/fundamental-matlab-classes.html) This page will only go into more detail for data types relevant to completing assignments in CS2613.
### Numeric types
```matlab
c = 1.41421356237   % default
a = uint8(8)
b = int8(-5)
```
Numeric values can be stored as signed integers, unsigned integers, single-precision floating-point numbers, and double-precision floating-point numbers. If a type is not specified upon variable creation, MATLAB creates a [double](https://www.mathworks.com/help/matlab/ref/double.html) by default. The other numeric types may be used if one wishes to save memory, according to [the documentation. ](https://www.mathworks.com/help/matlab/matlab_prog/strategies-for-efficient-use-of-memory.html#brh72ex-37)

For more information, see [here.](https://www.mathworks.com/help/matlab/numeric-types.html)

### Characters and strings
```matlab
chr = 'This is a character array'
str = "This is a string"
```
According to [the documentation, ](https://www.mathworks.com/help/matlab/characters-and-strings.html) MATLAB can store text values in either character arrays or strings. Character arrays are created by using single quotes (`'`), while strings are created with double quotes (`"`). One difference between the two is that access for individual characters only works for character arrays and not strings ([source](https://www.mathworks.com/matlabcentral/answers/361783-what-are-the-internal-differences-between-matlab-strings-and-character-arrays#answer_287187)). I did the CS2613 assignments using double quotes just fine before being aware of this difference, so we need not worry about this for now.

For more information about these data types, see [here.](https://www.mathworks.com/help/matlab/characters-and-strings.html)

### Tables
```matlab
c1 = [1 2 3 4]
c2 = [5 6 7 8]
T = table(c1, c2)
```
This ubiquitous data type allows one to work closely with data. Different data types can be stored in a table, but the number of rows in columns (variables) must be the same. Data from an external file (say, a `.csv` file) can be loaded into a table using [`readtable`](https://www.mathworks.com/help/matlab/ref/readtable.html).

To access a row or column, use `:`. One thing to note is that *indexing in MATLAB starts from 1.* Example:
```matlab
c1 = [1 2 3 4]
c2 = [5 6 7 8]
T = table(c1, c2)

col = T(:,1) % first column  1 2 3 4
row = T(1,:) % first row     1 5
```
## Libraries
![image of MATLAB interface where you can search and download add-ons](https://i.imgur.com/0VubEEv.png)

Additional functionality can be added to MATLAB by using [add-ons.](https://www.mathworks.com/help/matlab/matlab_env/get-add-ons.html) 

For instance, the Curve Fitting Toolbox (found [here](https://www.mathworks.com/products/curvefitting.html)) allows one to fit a best-fit line to a set of data points (which you will do for question 2 of the assignment).

# Supported paradigms
According to [this page,](https://www.cdslab.org/matlab/notes/preliminary-foundations/matlab-for-beginners/index.html) MATLAB supports multiple programming paradigms.

### Functional programming
With support of anonymous functions, functional programming is possible in MATLAB. [This page](https://blogs.mathworks.com/loren/2013/01/10/introduction-to-functional-programming-with-anonymous-functions-part-1/) is a nice starting point.

### Procedural programming
In MATLAB, one can write programs as a bunch of steps, with each step invoking a written function that carries out the desired process. [The documentation](https://www.mathworks.com/help/matlab/matlab_oop/why-use-object-oriented-design.html) also confirms its support for procedural programming.

### Object-oriented programming (OOP)
MATLAB supports creating more classes, and its documentation has [several pages dedicated to object-oriented programming.](https://www.mathworks.com/help/matlab/object-oriented-programming.html)

# Under-the-hood


# Useful resources