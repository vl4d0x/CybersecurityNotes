We'll be covering the UNIX commands, that's because Linux is UNIX flavored, and some other systems like BSD or SOLARIS are UNIX flavored too, so it's easier to adapt to them.

#### The bourne shell
A _shell_ is a program that runs commands, like the ones the user enters. 

Many important tasks in the system are actually _shell scripts_.

There are many kinds of shells, but all of them derive from _Bourne Shell (/bin/sh)_.
A standard shell designed in Bell Laboratories for early versions of UNIX.
Every UNIX system needs the Bourne shell to work correctly.

Linux uses an enhanced version of the Bourne shell called _bash (bourned again shell)_.
And in linux, /bin/sh is normally a link to bash.

##### Streams and Standard Input and Output
Lots of commands will need an input to work, and an output to send the worked data.

If you do not provide an input, the command will use the _standard input_, which is provided by the linux kernel.

-> Example
`$ cat`

If we type this command, where we do not provide an input file, it will use the standard input, and now the input will be the command line, we'll have some kind of interactive cat.

When we're done, we can finish the standard output using `ctrl-D`.

The same with standard output, in this case, cat sends the output to the _standard output_, which is the terminal.

Standard input -> _stdin_
Standard Output -> _stdout_

Not all commands send the data to stdout, some of them by default send them to other place, but a lot of them use the stdout (terminal).


#### Basic commands stuff
Pretty basic, we're not doing notes of that stuff xd.
##### Shell globbing (Wild cards)
The glob character is the (`*`),  using this globbing will match and refer to all the files and directories containing (`*`) and something else.

-> For example
- `*`at expands to all files ending with at.
- at`*` expands to all files starting with at.

Another globbing character is ?, we can use it to refer that there is an arbitrary letter between characters.

->For example
b?at

It will match a file that is named boat or beat.

### Intermediate commands
#### grep
The grep command prints the lines from a file or input stream that match an expression.
##### Important flags for grep
- `-i` for case insensitive.
- `-v` search for files that do NOT match.

#### find
Find a file, directory, link (Or some other stuff).

##### Important flags for find (Filters)
- `-name`
- `iname` -> case insensitive 
- `type` -> l for symbolic links, f for regular file, d for directory...
- `perm` -> explained below

#### sort
Sort the content of files in alphabetical order.

#### tee
This command duplicates data from stdin to any number of files or commands specified.
Example => `echo soygay | tee file1 file2`
The soygay string will be stored in file1 and file2

This way, you can debug stuff printing the data between pipes into a file


##### Variables
We will have two kinds of variables: 

- _Environment variables_:  It passes the variable to the commands you run in the shell.
- _Shell variables_: You need to call the String variable manually in a script.

To make a shell variable an environment variable:
`$export STUFF`

##### Environment variable $PATH
It is the path the shell takes when it looks for a command. (Such as ls or sort, whatever).
It lists all the system directories when the shell tries to locate the command.

#### Shell input and Output
We can redirect (or "send") the standard output of a command to a file, instead of the terminal.

##### Redirect standard output > & <
We have to use '>', this way, we will create a file and store the output there.
If there's another file called like the one we mentioned in the command, it will overwrite it (erasing all content).

`command > file`

To _append_, instead of creating or overwrite a file, we need to use `>>`

`command >> file`

##### Redirect standard output to a command (Piping |)
`command | command`

##### Standard error redirection
If some command cannot execute well and gives us an error, we can send it  to a file, it is useful for debugging.


##### Standard input redirection
Isn't too common, because most of the commands needs files as parameters, but don't forget that they exist!
`command < file`


#### Some other things...
##### Background processes
When you run a large process, you get the shell back until the process is finished.
You can send the process to the background, so you can do some other stuff until the process is done.

`command -flags &`
you simply have to add the ampersand

_The command will be executed when you log out the shell_.

The dark side is, if the command tries to access the stdout or stdin, it will throw a stderror and won't complete the task.


##### Process substitution
This feature allows the output of a command to be treated as a file.

And, to receive input as if it were writing to a file.

This enables programs which expect file arguments to work without temp files or complex pipes.


There are two types of process substitution:
- _Input substitution_ => `Syntax: <(list)` This form executes list, and directs its stdout to a named pipe or a special file descriptor (/dev/fd/somenumber).
It just turns the stdout to a kinda temp file. That's it.

- _Output substitution_ => `Syntax: >(list)` This form executes list and directs its stdin to a named pupe or special file descriptor.
When we use this form, anything we write into the named pipe will be the stdin
_Key concept for output sub_ -> It basically works when we want to pass a piped argument to another command (using tee), if we simply use tee, it will overwrite inside the file of the binary, instead, we want to make what we write the stdin of the executed command!

We execute the command, then we turn its stdin or stdout into a named pipe (a file). So we can use it later

So we can treat a command as if it is a file, basically, is like a translator, from command to file treatment.

_This shit is useful because tee only redirects the piped output to files_.

