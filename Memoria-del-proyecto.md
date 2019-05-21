Hola Buenas
El objetivo principal de este proyecto era crear una agenda electrónica que ayudase a profesores a organizar los datos de sus alumnos. Para ello, hemos programado con estructuras, funciones, ficheros y punteros. La razón por la que hemos usado punteros es que hemos usado tantas funciones, funciones que llaman a funciones, y funciones a las que se las llama varias veces, que realizar el proyecto con punteros nos ha parecido apropiado.

A continuación se procede a explicar el funcionamiento del programa: 
Para empezar pensamos en qué funciones queríamos que hiciera nuestra agenda electrónica. Decidimos que queríamos gestionar contactos, para ellos hicimos funciones de añadir/guardar alumno, funciones de eliminarlo, buscar un alumno especifico, otra ara ordenar los guardados segun el criterio que quisiesemos y una ultima que mostrara los alumnos guardades en el momento que se requieren. Para ello se creará un fichero que será donde se almacenan los datos durante la ejecucion del programa. Programamos la fucnion leer ficha que lleva consigo la funcion leer alumno, la cual toma del fichero los datos del alumno.
Inicialmente se creo el menu principal, con un switch-case en el que se estructuraban las diferentes opciones.
La primera fucion que programamos fue la añadir un alumno, para ello creamos una estructura con las variables que iba a tener cada alumno, nombre, apellido, matricula, nota1 y nota2. Luego hicimos la funcion pedir alumno, en la que pedimos al usuario cada uno de los datos del alumno, y con otra funcion contamos el numero de alumnos que llevamos.
La segunda opcion es la de mostrar la ficha, esta opcion mostrara todos lo alumnos que previamente se han añadido, aqui programamos la funcion mostrar ficha, que mediante un bucle for y otra funcion mostrar alumno, imprime los datos de todos los alumnos guardados.






En la cuarta opción lo primero que nos preguntan es en que dato del alumno queremos basarnos para ordenar a los alumnos. Se hace una llamada a la función Menu2(), que nos muestra por pantalla las opciones entre las que podemos escoger para ordenar a los alumnos. En dicha función se nos pide que elijamos una opción, hasta que la opción elegida sea una de las posibles, esto lo logramos con un bucle do while. La función devuelve un número al main. Dicho número sirve como argumento para la siguiente función a la que se llama, MostrarTodosAlumnos. Esta función imprime todos los datos de todos los alumnos que se han introducido, con ayuda de un bucle for.