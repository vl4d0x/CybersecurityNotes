In the last problem of pwncollege redirection.
We struggled a little bit with redirection, we have to understand that _pipe_ redirects stdout of the command to stdin to the next command.
`>` redirection redirects whatever we put before to the file, it overwrites or appends stuff.

So the command
/challenge/hack 2> >(/challenge/the) | /challenge/planet
First we redirect the stderr to the first command (the) but it would overwrite it!!! So we use the process substitution, and there is no need to do this shit in the second command, it doesn't append or overwrites.