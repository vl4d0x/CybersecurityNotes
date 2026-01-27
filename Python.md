We'll use the official python documentation, apparently it says is for programmers and not for beginners ;p

##### Invoking the interpreter
Just use python3 or any version you need.
When we just call the interpreter and write code line by line, is called _interactive mode_.
###### Flags
- -c command-> Executes the python command before the execution of the script or interactive mode.
- -m module-name -> It executes the module and then it adds it to the module path.
##### Argument parsing
We need to `import sys`, this way, we are provided with an array called `sys.argv[index]`.

##### Interactive mode
`>>>` waiting for the next command. Called primary prompt
`...` for continuation lines, like when we are inside of an if condition block statement. This is called secondary prompt.

##### `_` character
This is a variable, which stores the last printed value.
I think it only works for numeric values.

### [[Text]]
### [[Lists]]

#### [[Flow control]]
### [[Looping techniques]]

### [[Dictionaries]]



##### del
we can delete a  variable
```python
del x
```

and the useful case of del is deleting an element from a mutable ds
```python
del x[2:5]
```

it will delete elements drom the list x, using slicing, in this case.