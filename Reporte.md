## _Fase 1 del Proyecto_
## Introducción:
### Procesador MIPS de 32 bits
* Origen: En la Universidad de Standford.
* Inventor: John L. Hennessy en 1981.
* Fecha de creación: 1985, su primer diseño fue el R2000.
* Tipo de procesador: R2000 (Lanzado en 1985), R3000 (Lanzado en 1988), R4000 (Lanzado en 1991), R8000 (Lanzado en 1994) y el R10,000 (Lanzado en 1995).
### Set de Instrucciones MIPS
* Instrucciones aritméticas (inmediatas con la ALU).
* Instrucciones de carga / almacenamiento.
* Instrucciones de desplazamiento.
* Instrucciones de salto y bifurcación.
* Instrucciones de coprocesador.
* Instrucciones especiales.
* Instrucciones de multiplicación / división.
### Definir el set de instrucciones a utilizar
### Describir el desarrollo de los elementos del punto anterior
* En el apartado anterior se muestra las tablas en formato ensamblador, muestra la sintaxis que debe de seguir para poder ejecutar correctamente la instrucción a utilizar, para esta primera fase solo serán las de tipo R, agregando 2 más de las que nos dio el profesor. 
## Objetivo
* Para esta primera fase del proyecto, se crearon módulos los cuales seguirán una serie de instrucciones de tipo R, las cuales abarcan desde la Suma hasta División y operadores Lógicos. En esta parte se crea una tabla en la que se muestra el formato en ensamblador, la cual es mas fácil de entender a comparación del código maquina.
# Desarrollo
* Para comenzar con esta fase se necesitó de implementar 15 módulos individuales, el Top Level en el que se instanciaron todos y el TestBench para comprobar la simulación, iniciamos con la memoria de instrucciones, la cual es un módulo con una entrada y una salida, un registro que va de los 32 bits a 0 y de 0 a 400 bits de ancho de palabra, a su vez, esta memoria fue precargada con un archivo .txt, y una concatenación de la salida a la memoria precargada con los datos de la entrada. 
(En la imagen 1). 

* Nuestro siguiente módulo es el pc, el cual es un módulo de 2 entradas y 1 salida, una de sus entradas es de 32 bits y es una entrada que hace que el ciclo se repita, ya que una salida de un módulo regresa a este mismo, su otra entrada es el Clk, donde se ejecuta la salida cuando hay un cambio de reloj positivo, de 0 a 1. (En la 
imagen 2). 

* Continuando con un Add, un módulo superior donde se tienen dos entradas y una salida, estas dos entradas se suman y a su salida arroja el resultado de esta operación. (Imagen 3).  

* El siguiente módulo es un multiplexor de tres entradas, un selector y dos entradas de datos, donde dependiendo de este selector a la salida de dicho módulo se arrojará la entrada 1 o la entrada 2 (Este módulo ira instanciado en 3 ocasiones). 
(Imagen 4).

* Nuestro siguiente módulo es un Shift Left 2, este módulo contiene una entrada y una salida, ambos de 32 bits y la función del módulo es hacer que el dato que le llegue a la entrada en binario, se recorran sus unos dos espacios a la izquierda y el nuevo resultado sea su salida. (Imagen 5). 

* Seguimos con la unidad de control, que es un módulo de una entrada de 6 bits, 7 
salidas de 1 bit y 1 salida de 3 bits, donde solo tienen un bit activo a la salida que va al selector del multiplexor, la salida que va a escribir en el banco de registros y la salida que va a la AluOp. (Imagen 6).  

* Tenemos también un módulo de memoria, donde se guardan algunos datos, pero para esta fase del proyecto está inicializada. (Imagen 7). 

* El siguiente módulo es nuestra ALU, que es el módulo encargado de las operaciones, donde se tienen 3 entradas y 2 salidas, dos entradas son de 32 bits donde irán los datos que se utilizaran para llevar a cabo las operaciones y la otra entrada es un caso, donde dependiendo los bits seleccionados, el módulo hará alguna operación aritmética o lógica, y también depende de cual. (Imagen 8). 

* Continuando con los módulos, el siguiente será otro multiplexor, ahora este de 3 entradas, dos de 5 bits y una salida de un bit, donde al igual que el anterior, dependiendo del dato establecido en el selector, la salida es la entrada 1 o la entrada 2. (Imagen 9). 

* Seguimos con el banco de registros, el cual cuenta con 5 entradas  y dos salidas, de estas 5 entradas, 3 son registros a escribir y/o guardar, el primero es Rs, donde se escribe la operación de la entrada 1, el segundo es Rt, donde se escribe la operacion2, el tercero es Rd y es donde se guarda el dato de la instrucción y el resultado de las dos operaciones, la otra entrada es una escritura de información que llega desde la salida de un multiplexor y la última entrada es un selector, y sus dos salidas van a una memoria precargada donde se escriben las dos primeras entradas, Rs y Rt. (Imagen 10).

* Nuestro siguiente modulo es un Signested que es un módulo de una entrada y una salida, el cual, su fusión es hacer duplicar los bits de entrada que le llegan a la hora de la salida, si entra un dato de número 5 en 16 bits, su salida será un numero 5 en 32 bits, esto se hace con una concatenación donde se va replicar 16 veces el bit más significado de la entrada y después de esa replicada de bits se coloca la entrada. (Imagen 11). 

* El siguiente módulo es una ALUControl, el cual se compone de 2 entradas y una salida, una entrada directa a un cable que viene con 6 bits de nuestra salida de la memoria de instrucciones y otra entrada que será nuestro primer caso como selector para elegir la función de realizar, pero dentro de este caso hay otro caso que se realizará dependiendo de los 6 bits mandados a la entrada principal. (Imagen 12). 

* Seguimos con un módulo de compuerta lógica And, el cual está compuesto por dos entradas y una salida, y la función de esta es hacer que la salida sean ambas entradas. (Imagen 13). 

* Nuestro último modulo es el DataPath, donde dentro de este se instancian todos los módulos anteriores con cables, esperando que el módulo se corra de manera que abarque todas nuestras operaciones de tipo R guardando los datos en el banco de registros, en las direcciones especificadas por el profesor. (de la Imagen 14 a la 
14.4).  

### Error en el .txt

## Resultados
### Memoria de instrucciones
![Memoria de instrucciones](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/Memoria%20de%20instrucciones.png)
### Banco de registros
![Banco de registros](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/Banco%20de%20registros.png)
# Diagrama del sistema
![Diagrama](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/Diagrama_proyecto_f_1.jpg)
# Referencias
* Patterson, D. A., & Hennessy, J. L. (2020). Computer Organization and Design MIPS Edition: The Hardware/Software Interface. Morgan Kaufmann.
# Conclusiones
* En mi conclusión: (Roberto)
En resumidas cuentas, esta actividad está basada en poder dar o implementar por ciertos tiempos de reloj transmita una ejecución a la unidad encargada de hacer la administración de instrucciones para poder implementar una reacción de operaciones dentro de la unidad encargada de hacer las operaciones, lo cual esto es almacenado en un módulo de registros de datos y después de ello esto se almacena en un módulo de instrucciones.
* En mi conclusión: (José)
Esta fase del proyecto nos acerca a algo cercano a lo que es una arquitectura de procesador MIPS, cada vez está más cerca el final de la materia y se nota en la complejidad del trabajo. La actividad tuvo un grado de dificultad moderada, no maneje bien mi tiempo para realizarla y creo que se pudo realizar en mejor tiempo.
