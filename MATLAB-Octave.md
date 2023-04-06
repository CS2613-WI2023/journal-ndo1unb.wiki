# Data structures & libraries
## Data structures
MATLAB has [quite a variety of data types.](https://www.mathworks.com/help/matlab/data-types.html) At times, [the documentation refers to them as classes. ](https://www.mathworks.com/help/matlab/matlab_prog/fundamental-matlab-classes.html) This page will only go into more detail for data types relevant to completing assignments in CS2613.
### Numeric types
```matlab
s = 1.41421356237   % default
a = uint8(8)
b = int8(-5)
```
Numeric values can be stored as signed integers, unsigned integers, single-precision floating-point numbers, and double-precision floating-point numbers. If a type is not specified upon variable creation, MATLAB creates a [double](https://www.mathworks.com/help/matlab/ref/double.html) by default. The other numeric types may be used if one wishes to save memory, according to [the documentation. ](https://www.mathworks.com/help/matlab/matlab_prog/strategies-for-efficient-use-of-memory.html#brh72ex-37)

### Characters and strings
According to [the documentation, ](https://www.mathworks.com/help/matlab/characters-and-strings.html) MATLAB can store text values in either character arrays or strings. Character arrays are created by using single quotes (`'`), while strings are created with double quotes (`"`). One difference between the two is that access for individual characters only works for character arrays and not strings ([source](https://www.mathworks.com/matlabcentral/answers/361783-what-are-the-internal-differences-between-matlab-strings-and-character-arrays#answer_287187)). I did the CS2613 assignments using double quotes just fine before being aware of this difference, so this should be the least of our worries (so far). 