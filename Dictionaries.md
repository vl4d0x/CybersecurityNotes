Awsome ds built-in in python.

Basically a _map_

Instead of being indexed by a sequential number, is indexed by a _key_, which can be any immutable type... mainly strings and numbers.

##### syntax
`{}` empty set creates an empty dictionary

inside the dictionary, we have to provide `key:value` elements

```python
dick = {'mathew' : 'active', 'me' : 'active', 'john' : 'inactive'}
```

to access mathew's value:

```python
dick['mathew']
```

##### .get()
if the key doesn't exist on the dictionary it will cause an error.
So, you can use get, which returns none if there is no key:value

.get() is a safe way to get an element from the dictionary.


##### in
it works for keys only

#### iterating a dictionary
we need to use the  `.items()` method of dictionary.

```python
for k, v in dic.items():
	print(k, v)
```


