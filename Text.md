Strings or _str_ can be treated with simple or double quotation.

We can even print the value just by calling the variable! But we will see the quotes.
We can use print() instead.

###### Index
To access to a certain index of the text, we simply have to call the variable and treat it like a char array: `string[3]`.
That's crazy and confortable.

Indices may be negative to start from the right, crazy too.

#### Substrings
We can refer tu substrings in the next way
`string[4:8]`
this means a substring from 4 (included) to 8 (excluded)

To make a substring to the end we can use 
`strig[4:]`

This "Substrings" are called slices.
To understand them this chart is quite useful
+---+---+---+---+---+---+
 |  P  |   y  |   t   |  h  |   o   |   n   |
 +---+---+---+---+---+---+
 0      1      2      3      4     5     6
-6    -5   -4    -3    -2     -1

_important note ->_  strings cannot change, they are _immutable_, so we cannot reassign the index, like  `string[9] = 'r'`

##### Built-in functions
- `len(string)` returns the length of the string.

##### String methods
-> `str.center(<width>, <character>)` creates a padding with certain distance and a certain character. cool

-> `str.endswith(<match>, <beginning index>, <last index>`
	`str.endswith(<match>)`
returns true if the string ends with this match

-> `str.find(<match>)`
returns the index of the first match of a substring
This may be used only for finding the index, if we want a boolean value, we can use the built-in:

`str in "searchingValue"`

and it returns a boolean value, crazy.

-> `str.isalnum()`
returns true if it is alfanumeric
-> `str.isalfa()`
->  `islower()`  
-> `isdecimal()`
and a lot more of is, is absolutely crazy

-> `str.join([<multiple strings> , <multiple strings> , ...]`
or
`str.join(<string>)`

str is basically the string between the multiple strings or characters (in case it is only one string)

-> `str.ljust(<width>, <character>)`
it fills the remaining width with the character, justifying it, crazy.

-> `str.lstrip(<optional character replace>)`
it strips all the left part

-> `str.split(<delimeter>)`
it returns a list with each element, depending on the delimeter

-> `str.splitlines()`
the same as above, with a newline as a delimeter

-> `str.strip()`
removes all spaces and tabs

