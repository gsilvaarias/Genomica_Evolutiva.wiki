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
`tail -n +<Num> <fileName>` | Imprime las últimas líneas del archivo.  <br>Sin argumento imprime las últimas 10 líneas. <br>Añada **-n** para especificar el número de líneas. <br>Añade **-n +** para imprimir todo desde esa línea hasta el final. |
| `cut -f <num>`
`cut -d ';' -f <num1>-<num2>`
`cut -f <num>- <files>` | Imprima la(s) columna(s) indicada(s). <br>Por defecto, las columnas están delimitadas por TABs. <br>Añada **-d** para especificar otro delimitador. <br>Añada **-** para especificar un intervalo de columnas o imprimir todas las columnas desde num hasta el final.|
| `grep <pattern> <file>` | Extrae las líneas del archivo que coinciden con el patrón. |
| `wc <files>` 
`wc <files></code>` | Recuento de palabras en los archivos. <br>Añade **-l** para contar el número de líneas. |
| `mkdir <dirName>` | Crear carpeta. Crea una nueva carpeta dentro del directorio actual. |
| `cp <source> <dest>` | Copia el archivo del origen al destino. |
| `scp <src> <user>@10.100.100.01:~/<destDirectory>` | Copia segura de archivos o directorios hacia o desde un directorio remoto (cluster / servidor). |
| `mv <src> <dest>` | Mueve el archivo del origen al destino. Si `dest` es un directorio, moverá el archivo `src` al directorio `dest`. En caso contrario, cambiará el nombre del archivo `src` por el de `dest`. |
| `rm <fileName>`
`rm *.txt` 
`rm -r <dirName>` | Borrar (**R**e**M**ove) fileName. <br>Eliminar (permanentemente) cualquier archivo que termine en ".txt". <br>Añada **-r** para eliminar recursivamente una carpeta (es decir, elimina la carpeta y todos los archivos que contiene). |
| `which` | Indica la carpeta donde se encuentra guardado un programa (el archivo ejecutable). |
| `chmod +x <file>` | Hace ejecutable un archivo. |
| `find .` 
`find -type f .` | Busca todos los archivos del directorio actual de forma recursiva. <br>Añade -type f para limitar sólo a archivos. <br>Añada -name "patrón" para restringir los archivos encontrados a los que coincidan con el patrón. |
| `history` | Mostrar el historial de la línea de comandos. |
| `gzip <files>`
`tar czvf <newArchiveName> <dirToBArchived>` | Comprime archivos. <br>**C**omprimir y archivar. |
| `gunzip <files.gz>` 
`tar xzvf <archive>.tgz` | Descomprimir archivos. <br>e**X**traer desde un archivo tar y gzip a su sistema de archivos. |
| ` tar tzvf mydirectory.tgz` | Listar el contenido de un archivo sin extraer nada. |


| Atajo | Ubicación |
|---------|-------------|
| **.** |El directorio actual, "aquí".|
| **..** |El directorio padre relativo a aquí ("el directorio de arriba").|
| **~** |Tu directorio personal. Igual que /homes/orionsan/<nombredeusuario>.|
| * |Comodín. Utilícelo solo para designar todo lo que se encuentra en el directorio actual.|
| **[TAB]** |Autocompletar o proponer posibles soluciones.|

| Otros símbolos | Significado |
|---------|-------------|
|` command1 \| command2`| "Pipe" (conducto). Toma la salida (resultado) del comando1 como datos de entrada al comando2.|
|` command > fileName` | Escribe la salida del comando en el archivo. <br>Si el archivo no existe, se creará; de lo contrario, el archivo existente se **sobrescribirá**. |
|` command >> fileName` | Añade la salida del comando al archivo (después de la última linea). <br>Si el archivo no existe, se creará; de lo contrario, la salida **se añadirá** al final del archivo existente. |

## Ejemplos, tutoriales y ejercicios

[Hoja de ayuda de secuencias de comandos Bash](https://devhints.io/bash)

### Navegación
Vuelve a tu directorio de inicio utilizando 4 comandos diferentes:
```bash
cd #1) la forma más fácil de volver a su directorio de inicio 
cd ~ #2) bastante fácil también
cd $HOME #3) sencillo y explícito
cd /homes/orionsan/username  #4)un poco más complicado, pero absoluto
```
### Más sobre archivos
Emita un comando que listará el contenido de su directorio personal, incluidos los archivos y directorios ocultos:
```bash
ls -a
ls -la #para obtener más información
```

### Páginas del manual

[ls](http://man7.org/linux/man-pages/man1/ls.1.html)

* las páginas "man" son tus amigas
* Esta wiki es tu amiga
* Internet es tu amigo 24/7


### Manipulación de archivos

Crear un directorio, archivos en ese directorio, mover renombrar...
```bash
cd ~                                        # asegúrese de que se encuentra en su carpeta de personal
mkdir sandBox                               # crear una carpeta para jugar
mkdir sandBox/docs sandBox/pics             # crear carpetas dentro de esa nueva carpeta
touch sandBox/mi_archivo.txt                # crear archivos dentro de esa carpeta
cd sandBox                                  # ir a la nueva carpeta para estar más cómodo (escribir comandos mas cortos) ...
ls                                          # compruebe de vez en cuando que está haciendo las cosas correctamente
```

Vuelve a tu directorio personal y desde allí copia un archivo de uno de tus subdirectorios en el directorio inicial que creaste...
```bash
cd                                                         # vuelva a su directorio de inicio
cp sandBox/mi_archivo.txt sandBox/docs                     # copiar archivos dela nueva carpeta a uno de las subcarpetas
mv sandBox/docs/mi_archivo.txt sandBox/docs/lista1.txt     # cambiar el nombre del archivo
mv sandBox/mi_archivo.txt sandBox/docs/lista2.txt          # mover y renombrar un archivo en un solo paso
```


## Buenos tutoriales en línea para hacer ejercicios

 
  * [Tutorial de Unix para principiantes](http://www.ee.surrey.ac.uk/Teaching/Unix/)
  * [Tutorial explicativo - By William Shotts](http://linuxcommand.org/lc3_learning_the_shell.php)
  * [Tutorial con terminal en línea (inscripción GRATUITA obligatoria)](https://www.codecademy.com/learn/learn-the-command-line)


Para estudiantes más avanzados - con scripting básico (pipes, loops, regex, etc...):
  * [Tutorial explicativo - By Ryan Chadwick](http://ryanstutorials.net/linuxtutorial/navigation.php)
  * [Tutorial explicado sobre carpintería informática](http://swcarpentry.github.io/shell-novice/index.html)
  * [Tutorial sobre expresiones regulares básicas](https://www.digitalocean.com/community/tutorials/using-grep-regular-expressions-to-search-for-text-patterns-in-linux). Utiliza el archivo [GNU.txt](https://github.com/gsilvaarias/GenEvo_2024-1/blob/main/files/GNU.txt) para este tutorial.`
