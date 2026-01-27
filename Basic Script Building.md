
The key to shell scripts is the ability to enter multiple commands and process the results of each command, even passing the results to another command.

To use more than one command, we can use `;` . 
This way, basically we create a shell script.

The maximum length of a command can be 255 characters.

### Creating a Script file
In order to create a script file full of shell commands, so we can run it later.
We simply need to create a file with this header:

`#! /bin/bash`

In a normal shell script, the sign `#` is used as a comment line. 
But the first line of the script is the exception  to the rule.

##### Executing more than one command
We do not need to use `;` to separate our commands, we can simply use a newline (\n).

##### PATH
In order to execute our command, we need to specify where is it in the $PATH environment variable.

#### Using environment variables
We can access to _environment variables_ too.
Just use them with `$NAME_OF_VARIABLE`
some times this syntax is common too (Does exactly the same): `${NAME_OF_VARIABLE}`.

#### Using user variable
In order to create a variable from the shell, we simply have to use this syntax:
`nameOfVariable=34`
or
`nameOfVAriable='fdsfd'`

The system will automatically know that kind of variable is it.

#### Command substitution
One important feature of bash scripting is the ability to extract the output of a command and save it into a variable.
There are two ways of doing this:
- The backtick character (\`)
- The $() format.
Examples ->
- variable=\`date\`
- variable=$(date)

_Caution (subshell) =>_ When we execute a command, it is executed in a subshell, a child shell from the principal shell, so this command cannot access to the original shell variables (unless they are environment variables).

##### << inline input redirection
With this method we can write the desire input in the prompt for a specified command
`command << delimeter`
delimeter -> This means, the string (or character) to say when you will stop sending data
for example ->
`command << EOF`
Means, it will stop when you write EOF (Not ctrl-D).

#### Performing math
It is a little awkward 

-> _expr_ command
`expr 5 + 1`
You can use logical operators too.
When using special characters, such as `*` which is used for globbing, you need to specify the backshlash `\*`, otherwise, it won't work.

`expr 8 \* 8`
You need to use spaces!

-> _brackets `[]`_ 
The best way to perform math is to simply use brackets.
`var1=[$var2/$var3]`

##### return-like statement (exit)
Our return statement syntax is exit.
`exit $var`
We can use it to give useful exit numeric numbers

#### If-then statements
The syntax is:
```bash
if command
then
commands
fi
```

The if statement does not expects a TRUE or FALSE value.
The bash shell will execute the command defined in the if line. If the exit status of the command is 0 (The command completed successfully) then it executes the then block.

For using else:
```bash
if command
then
commands
else
commands
fi
```

The else if:
```bash
if command
then
commands
elif
commands
else
commands
fi
```

#### test command and square brackets
We have two ways of making comparations:
=> _test_ command
=> using ` [ condition ]` _NOTE ->_ The spaces between the beginning and end of condition are necessary, otherwise it will give an error.

Both of this ways can compare 3 kind of conditions:
1. Numeric comparisons
2. String comparisons
3. File comparisons

##### Numeric comparisons
![[Pasted image 20250715163657.png]]
Just use the initial letter of each number

##### string comparisons
![[Pasted image 20250715164104.png]]
_NOTE ->_ You need to escape <,> characters using `\>` and `\<`, otherwise, it will be interpreted as redirection, and cause tricky problems.

`< and >` checks if the first letter of the string is lexicographical greater or less than the other string, Easy.

Using greater than and less than can have wrong results when dealing with uppercases.

The last two comparison flags are very handy to see if the contents of a variable is empty or have any value.

#### File comparisons
This category is probably the more used and powerful!
This category allows us to test the status of files and directories on the linux filesystem.
![[Pasted image 20250715165359.png]]
![[Pasted image 20250715165412.png]]

#### Compound Testing
```bash
[ condition ] && [ condition2 ]
[ condition1 ] || [ condition2 ]
```

# 324
