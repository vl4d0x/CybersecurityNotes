Regular expression is basically the universal parsing language. It may help for scripting, and parsing whatever we are working with, is not essential, but it helps.

We'll be using the book _Mastering regular expressions_.

#### Basic metacharacters
- _^_ -> Matches each line which starts with the following characters
`egrep ^cat file` 
- _$_ -> Matches each line which ends with the following characters
`egrep cat$ file`

We can see the last two as, if it has a beginning of line and a c and a a and a t. (The same with the other).

##### Character classes
- `[...]` this are called _character classes_ -> It will match certain characters or even a range of characters (if we use a dash).

This is a mini new language, with its own rules.

###### Negated character classes
`[^...]` -> This means it will match any character that is _not_ listed.
Note, it won't match the character if it is a newline character `\n`.

- _._ -> It means any character. 
remember a metacharacter is a special character, which doesn't refer to the character itself, but to something else.

If the dot is inside a `[]` it won't be a metacharacter.

##### Alternation
`|` which means or.
It allows us to combine multiple expressions into a single expression.
Example -> `gray|grey` will match any line containing gray or grey.
We may use parenthesis in some situations -> `(Fir|1)st [Ss]treet`.
We can combine multiple metachatacters, inclusing alternation.


_Note =>_ To be case insensitive, we can use the -i flag :)

##### Word boundaries
It is like the `^` and `$` metahcaracters, but for words.
We'll use < and >, but we need to escape them `\<` and `\>`.
Example -> `egrep '\<cat\> file` to find all the words cat, but is not embedded into some other word.

It will recognize a word just by _alphanumerical_ letters, so characters like `;`, `-` or stuff like that would tell a end of word.
![[Pasted image 20250716115036.png]]

#### in a nutshell
![[Pasted image 20250716115306.png]]
It is important to notice that in this metacharacters we just learned, we search for matches in beginning and end of _words_ and of _lines_.

##### Optional items
Syntax -> `u?` where u is the character.
Basically is an optional character, for example ->
`egrep 'colou?r' file` will match color and colour.
