# Conceptos básicos de la línea de comandos

## Algunos conceptos importantes

  - **Sensibilidad a los mayúsculas y minúsculas**: (excepto si se especifica) los nombres de comandos, opciones y nombres de archivos y carpetas distinguen entre mayúsculas y minúsculas.
  - **Nombres de archivos**: Aunque se pueden utilizar espacios y algunos caracteres especiales en los nombres de archivo, *siempre* deben evitarse. Puede utilizar letrtas mayúsculas o los guiones bajos para sustituir los espacios. 
  - **Ruta relativa o absoluta**: puede especificar la ruta (dirección) de un archivo relativa a su posición actual o desde un punto absoluto (ya sea la raíz del árbol de directorios ''/'' o su directorio personal ''~''). Consulte la tabla de accesos directos en la hoja de referencia.
  - **Permisos**: A cada fichero o directorio se le atribuyen unas reglas que regulan qué operador/usuario puede __r__leer, __w__escribir o __x__ejecutar un fichero. Existen 3 tipos de operadores: el propietario, los miembros del grupo o los demás. Cada tipo puede tener sus propias reglas. (Escriba ''ls -l'' para acceder a esta información).
  - **PATH**: es una variable que indica al shell en qué directorios debe buscar el archivo ejecutable correspondiente a un comando. Para ejecutar un ejecutable que no está en su PATH, asegúrese de que el permiso está establecido en ejecutable ("x") y escriba ".\nombreDelArchivoEjecutable".
  - **¡ATENCIÓN!**: La mayoría de las medidas de seguridad a las que puedes estar acostumbrado no están presentes en la línea de comandos. Por ejemplo, ''rm'' no pedirá confirmación antes de borrar un archivo y no lo enviará a la papelera, sino que lo eliminará __definitivamente__ de tu ordenador. Del mismo modo, ''mv'', ''cp'' o ''>'' pueden sobrescribir archivos importantes sin preguntarte ni avisarte. 
    - No utilices un comando que no entiendas. 
    - Comprueba los archivos o directorios que vas a borrar (o sobrescribir) usando ''ls'' antes de eliminarlos. 
    - Un gran poder conlleva una gran responsabilidad". ;-)

## Hoja de referencia de comandos del shell 

| Comando | Explicación y uso |
|---------|-------------|
| `man <comando>`   | Manual de un comando/programa. <br>Espacio=adelante, b=atrás, q=salir, /=buscar. |
| `cd <dirName>` | Cambiar directorios. <br>Cuando se ejecuta sin argumentos, va a su directorio personal. |
| `ls <dirName>` 
`ls *.txt`
`ls -l <dirName>` | Listar el contenido de un directorio. <br>Cuando se ejecuta sin argumentos, lista el directorio actual. <br>Utilice ''*.txt'' para listar todos los archivos y directorios que terminan en .txt <br>Añada ''-l'': para obtener información más detallada. |
| `pwd ` | Print working directory. <br>Muestra su posición actual en el árbol de carpetas. |
| `cat <files>` | Imprimir contenido de archivos en la pantalla (conCATenate). |
| `less <files>` | Abrir el archivo para visualizarlo. <br>Espacio=adelante, b=atrás, q=salir, /=buscar. |
| `nano <file>` | Un editor de texto básico. Usando ctr+tecla. |
| `vim <file>` | Un editor de texto básico. Uso de la línea de comandos. <br>(Consulta **vimtutor** para ver un tutorial.) |
| `head <fileName>`
`head -n <Num> <fileName>`
`head -n -<Num> <fileName>` | Imprime las primeras líneas del archivo. <br>Sin argumento imprime las 10 primeras líneas. <br>Añade **-n** para especificar el número de líneas <br>Añade **-n -** para imprimir todo lo que está por encima de este número de líneas. |
| `tail <fileName>`
`tail -n <Num> <fileName>`
`tail -n +<Num> <fileName>` | Prints the last few lines of the file.  <br>Without argument it prints the last 10 lines. <br>Add **-n** to specify the number of lines. <br>Add **-n +** to print everything from that line till the end |
| `cut -f <num>`
`cut -d ';' -f <num1>-<num2>`
`cut -f <num>- <files>` | Print the indicated column(s). <br>By default columns are delimited by TABs. <br>Add **-d** to specify another delimiter. <br>Add **-** to specify an interval of columns or print all columns from num  to the end.|
| `grep <pattern> <file>` | Pulls out lines from the file matching the pattern. |
| `wc <files>` 
`wc -l <files></code>` | Word count on files. <br>Add **-l** to count the number of lines. |
| `mkdir <dirName>` | Make directory. Creates a new directory inside the current directory. |
| `cp <src> <dest>` | Copies file from source to destination. |
| `scp <src> <user>@10.100.100.01:~/<destDirectory>` | Secure copy of files or directory to or from a remote directory. |
| `mv <src> <dest>` | Moves the file from source to destination. If dest is a directory, this will move the src file into the dest directory. Otherwise, this will rename the file called src to a file called dest. |
| `rm <fileName>`
`rm *.txt` 
`rm -r <dirName>` | Delete (**R**e**M**ove) fileName. <br>Delete (permanently) any file ending with ".txt". <br>Add **-r** to delete recursively a directory (i.e removes the directory and all the files it contains). |
| `which` | Tells you where a program resides. |
| `chmod +x <file>` | Makes a file executable. |
| `find .` 
`find -type f .` | Finds all files in the current directory recursively. <br>Add -type f to limit to files only. <br>Add -name "pattern" to restrict files found to matching the pattern. |
| `history` | Display command line history. |
| `gzip <files>`
`tar czvf <newArchiveName> <dirToBArchived>` | Compress files. <br>**C**ompress and Archive. |
| `gunzip <files.gz>` 
`tar xzvf <archive>.tgz` | Decompress files. <br>e**X**tract from a tar'd and gzip'd archive to your filesystem.|
| ` tar tzvf mydirectory.tgz` | List the content of an archive without extracting anything.|


| Shortcut | Location |
|---------|-------------|
| **.** |The current directory, "here".|
| **..** |The parent directory relative to here ("the directory above").|
| **~** |Your home directory. Same as /home/<username>.|
| * |Wildcard. Use alone for designating everything in the current directory.|
| **[TAB]** |Auto-complete or propose possible solutions.|

| Other symbols | Meaning |
|---------|-------------|
|` command1 \| command2`|Pipe. Gives the output of command1 as an input to command2.|
|` command > fileName` |Writes the output of the command in the file. <br>If the file does not exist, it will be created otherwise the existing file is **overwritten**. |
|` command >> fileName` |Appends the output of the command to the file. <br>If the file does not exist, it will be created otherwise the output **will be appended** at the end of the existing file. |

## Examples, tutorials and exercises

[Bash scripting cheat sheet](https://devhints.io/bash)

### Navigation
Get back to your home directory using 4 different commands:
```bash
cd /etc #move away from your home directory
cd #1) the easiest way to move back to your home directory 
cd /etc #move away 
cd ~ #2)quite easy too
cd /usr/bin #move away
cd /home/students/prk01  #3)a bit more complicated but absolute and independent of login
pwd #just checking!
cd Documents #move away
cd .. #4)nice but relative
```
### More about files
Issue a command that will list the contents of your home directory including hidden files and directories:
```bahs
ls -a
ls -la #to get some more information
ls -a * #Did you notice the difference?
```

### Manual Pages

[ls](http://man7.org/linux/man-pages/man1/ls.1.html)

* man pages are your friend
* This wiki is your friend
* Internet is your friend
> ... ok

### File Manipulation

Create a directory, files in that directory, move rename...
```bash
cd ~      #make sure that you are in your home directory!
mkdir sandBox      #create a directory to play with
mkdir sandBox/Documents sandBox/Downloads      #create directories inside that new directory
touch sandBox/camelCase      #create files inside that directory
cd sandBox      #go to the new directory to be more comfortable....
ls      #check from time to time that you are doing things correctly.
touch under_score_case Documents/favouriteDoc
```

Go back to your home directory and from there copy a file from one of your subdirectories into the initial directory you created...
```bash
cd      #go back to your home directory
cp sandBox/camelCase sandBox/Documents     #copy files from the new directory to one of the subdirectories
mv sandBox/Documents/camelCase sandBox/Documents/CamelCase     #rename the file
mv sandBox/under_score_case sandBox/Documents/underscore       #move and rename a file in one go
```




## Good online tutorials for exercise

 
  * [Unix tutorial for beginners](http://www.ee.surrey.ac.uk/Teaching/Unix/)
  * [Explained tutorial - By William Shotts](http://linuxcommand.org/lc3_learning_the_shell.php)
  * [Tutorial with online terminal (obligatory FREE registration)](https://www.codecademy.com/learn/learn-the-command-line)


For more advanced students - with basic scripting (pipes, loops, regex etc):
  * [Explained tutorial - By Ryan Chadwick](http://ryanstutorials.net/linuxtutorial/navigation.php)
  * [Explained tutorial on software carpentry](http://swcarpentry.github.io/shell-novice/index.html)
  * [Tutorial on basic regular expressions](https://www.digitalocean.com/community/tutorials/using-grep-regular-expressions-to-search-for-text-patterns-in-linux)<br>/data/proj/teaching/NGS_course/Data/NGSold/RegEx_turorial/GNU.txt <br>You can use this is the file for this tutorial`


## Vi Editor 
For a great tutorial to vi, type the command ''vimtutor'' on the cluster and follow the instructions carefully!