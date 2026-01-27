One of the most versatile data structures, very easy to use.

##### Syntax
`list=[3, 2, 34, 2]`
we just have to tell the elements in a comma-separated way.

It could have different types of variables, but it would be difficult to handle I think.

##### Indexing
To access to the elements, we can do it with the index or even with slicing (it will return another list with the containing in the slicing)
`list[0]`
`list[:2]`
would return `[3, 2]`

##### Concatenation
We can concatanate two list, appending the elements of the second list infront of the first one.
`list + [3, 3, 4, 5]`
nice.


##### Mutable (assigments)
unlike strings, lists are _mutable_, so we can change its content, of course.
`list[3] = 4`

slicing doesn't work for assignments hehe

##### in
in reserved word tells us if an element is inside the list with a boolean value

##### list()
this method returns a list 

###### references and objects
We have to be aware of objects and references, when we assign a list to a variable, the list itself may be accessible through other variables too, because multiple variables can point to the object itself.

###### shallow copy
If we want a _shallow copy_, a new object identical to the one we want to copy (not just the reference), we can use the slice
`list2 = list1[:]`
this way, the list2 has a new list identical to 1, not the reference to the list of list1

###### slicing assigment
If we want to assign throgh slicing, we have to provide another list:
`list[2:5] = [1, 2, 3]`
we cannot do something like
`list[2:5] = 4`

We can provide an empty list to delete the elements
`list[2:5] = []`
nice
we can do this but with a specific value to replace all the elements with a certain value
`list[:] = [-1]`
it changes all the values of the list to -1

###### nest list
we just have to assign a list inside another list an that's all
`list = [a, b]`
where a and b are lists.

#### loop over two or more lists
```python
for x, y in lista.zip():
	print(x, y)
```
