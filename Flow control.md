### if
very easy

```python
if condition:
	code
elif condition:
	code
	if condition:
		code
	
else:
	code
```

The important thing here is:
Python use identation for separating the if statements, so, if we leave a line in blank, it means it is the end of the if statement.

To nest if, we simply have to identate

### for
We don't have a for like in C where we have control of a variable (i) and increment it, we only have basically a _for each_.

Which will iterate each element of the list or string we provide :)

```python
words = ['hola', 'hack', 'world']
for w int words:
	print(w, len(w))
```

a very easy to use for each.

##### modifying over an iteration
Because we will be modifying the ds, when we want to modify a ds while we modify it, we have to create a copy, iterate the copy, and modify the original

```python
users = {'mat' : 'active', 'marcus' : 'inactive'}
# Strategy:  Iterate over a copy
for user, status in users.copy().items():
    if status == 'inactive':
        del users[user]
```

### for in range (conventional for loop)
```python
for i in range(10):
	print(i)
```

conventional for loop, cool

in range function can have different parameters:
`range(limit from 0)`

`range(inferior limit, superior limit)`

`range(inferior limit, superior limit, step size)`

cool.
