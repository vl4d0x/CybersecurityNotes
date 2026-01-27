Es una herramienta de depuracion de sistemas tipo Unix que se usa para rastrear llamadas a funciones de bilbiotecas (dinamicas) realizadas por el programa.

_Bibliotecas dinamicas_ -> A diferencia de las estaticas, estas no se copian primero al programa principal y luego se ejecutan, si no que se cargan en memoria directamente cuando el programa se ejecuta.
Esto permite dos cosas: Ahorro de espacio de RAM y que varias aplicaciones puedan compartir el mismo codigo.

ltrace intercepta estas llamadas antes de que se ejecuten. a esto se le llama "hooking".


#### mover despues ordenado
resolviendo leviathan 2

#### Symbolic link
In linux, also called symlink or softlink, is a special file which acts as a pointer to another file.

A symlink simply contains the path to the file, not the content.

They can point to files or directories in different machines or different disks.

If the file path is renamed, moved or whatever, the symlink become "broken", so you have to update it.

About permissions: It does not inherit permissions, they have their own permissions.

The used command is: `ln` 

There also exist hard links, first we have to understand a file is just an entry to the real file, is a pointer to the data we want to access, when we create a symlink, we create a link to that link.
In hard links, we create a new entity to access the desired data, so now we have more than one way to access the data.

