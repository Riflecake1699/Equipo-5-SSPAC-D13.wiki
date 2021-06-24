# _Fase 1 del Proyecto_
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
## Desarrollo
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

## Error en el .txt
Después de una revisión de los datos precargados, corregimos códigos en los Funct de las operaciones lógicas, tomando referencia el libro que nos proporciona el profesor. 
## Resultados
### Memoria de instrucciones

### Banco de registros

## Diagrama del sistema
![Diagrama](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/Diagrama_proyecto_f_1.jpg)
## Referencias
* Patterson, D. A., & Hennessy, J. L. (2020). Computer Organization and Design MIPS Edition: The Hardware/Software Interface. Morgan Kaufmann.
## Conclusiones
### En mi conclusión: (Roberto)
* En resumidas cuentas, esta actividad está basada en poder dar o implementar por ciertos tiempos de reloj transmita una ejecución a la unidad encargada de hacer la administración de instrucciones para poder implementar una reacción de operaciones dentro de la unidad encargada de hacer las operaciones, lo cual esto es almacenado en un módulo de registros de datos y después de ello esto se almacena en un módulo de instrucciones.
### En mi conclusión: (José)
* Esta fase del proyecto nos acerca a algo cercano a lo que es una arquitectura de procesador MIPS, cada vez está más cerca el final de la materia y se nota en la complejidad del trabajo. La actividad tuvo un grado de dificultad moderada, no maneje bien mi tiempo para realizarla y creo que se pudo realizar en mejor tiempo.
### En mi conclusión: (Hugo)
* Esta actividad fue muy pesada, con respecto al código, surgieron muchas dudas, y lo más enredoso fue cuando se realizó el módulo donde se tiene que instanciar todo, porque como incluye muchos cables, fue un caos para organizar y saber si estaban completamente bien, todo esto surge desde el TestBench, paso una cosa curiosa con respecto a un módulo, porque solamente se cambió el nombre de la salida y funciono, pero de ahí en más… El resto fue un poco “sencillo”. 
### En mi conclusión: (Martin)
* He tenido bastantes complicaciones con la simulación de los módulos, ya que, si dan valores, pero no los correctos o no hacen las operaciones, solo dejan los datos de los .txt precargados y ya no dan su función, también se me complico un poco entender la concatenación para los nuevos módulos y con la estructura de ellos, pero al final se logró. (La salida de mis sumadores no funcionaba por el nombre, cuando se lo cambie funciono). 

# _Fase 2 del Proyecto_
## Introducción:
* Los tipos de instrucciones son de transferencia de datos, salto condicionales e instrucciones de operaciones inmediatos. (Imagen 16).
Podremos ver lo que son las operaciones de transferencia muy comunes, la de carga y almacenamiento de una palabra. 
Los 16 bits de dirección significan que una instrucción de carga puede alargar cualquier palabra dentro de la región entre 215 0 32768 bytes de la dirección del registro rs, como también existen otras atracciones de trasferencia las cuales se llaman load upper inmediata, lui, que sirve para almacenar 16 bits de la parte alta de una constante de un registro.  
Instrucciones de salto condicional, se puede colocar de manera beq como también bne, estas instrucciones son iguales a la if, si no se cumple se implementará lo que sigue, ejemplo que es ir a la sentencia de la etiqueta L1 si el valor de rs no es igual al valor de rt, y de la otra manera solo cambiaria en vez de “no es igual” “es igual a”. ejemplo de la estructura de ambas instrucciones(Imagen 18).

### Parte Teórica del algoritmo
*  En este parte se implementó la teoría del código para poder implementar el método de gauss para resolver ecuaciones, es decir que el método de Gauss consiste en trasformar un sistema de ecuaciones en otro sistema pero que este misma se pueda visualizar que esta escalonada, esto se basa en ir eliminando las ecuaciones dependientes. 
Pero antes de eso es necesario determinar si ambos miembros de una ecuación de sistema se le suma o se le resta la misma expresión siendo así que el sistema es equivalente. El método de Gauss consiste en utilizar el método de reducción de tal manera que cada ecuación tengamos una incógnita menos que en la ecuación siguiente. 
Colocamos como primera ecuación la que este con el coeficiente 1 o -1 en x. Se hará la reducción con la posición 1ª y la 2ª, y esto nos dará la eliminación de los términos lo cual ser de la posición 2ª del término x. 
Se hace lo mismo en la posición 1ª y 3ª para seguir eliminando términos de x. 
A continuación, se eliminará la posición 2ª y 3ª para poder hacer reducción y eliminar los términos de y. 
Y siendo así, tendremos la equivalencia escalonada. Y por último encontrar las soluciones. 

## Objetivo
* La segunda fase del proyecto este vasado en implementar varios módulos más, los cuales estos módulos son llamados buses, los cuales estos módulos están implementados con una entrada de reloj. Además de esto se implementarán dentro de un módulo de instrucciones se ajustará para poder trabajar las instrucciones de tipo I. 

## Desarrollo
* Al momento de implementar la segunda fase del proyecto partimos de la primera parte del módulo, teniendo en base los 15 módulos ya elaborados, ya teniendo estos módulos unidos se comenzarán a implementar una unión entre los módulos de buses que se crearon en esta parte del código, tomaremos de referencia la imagen 19 para poder dar referencia de los distintos módulos a implementar. 

* Comenzamos por implementar los nuevos módulos, los cuales corresponden a los Buffers, en los cuales tienen ciertas entradas y sus respectivas salidas, llevan un bloque, el cual corresponde a un “Always” que simplemente establece que todo lo que entra sale, sin tener ninguna modificación. (Imagen 20). 

* Después fue implementar el Buffer2, en total serán 4 Buffers, los cuales cambian solo en las entradas y salidas.  Buffer2 (imagen 20 y 20.1), Buffer3 (Imagen 21), Buffer4 (Imagen 22). 

* En la Unidad de Control se implementaron las nuevas instrucciones de tipo I, se tomaron bases del libro con respecto a la distribución de los bits para entrada de OP, las instrucciones son (Beq, Sw, Lw, Addi, Ori, Slti y la Andi). (Imagen 23, 23.1 y 23.2). 

* Enseguida de modificar la Unidad de Control, pase a la ALU Control, en la cual se agregó un nuevo case para las operaciones de tipo I. (Imagen 24 y 24.1). 

* Referente al Banco de Registros, solamente se cambió el archivo de la fase 1, por el referente a la fase 2, el cual contiene las nuevas instrucciones de tipo I. (Imagen 25). 

* Como ultimas partes fue la implementación de “Procesador” en el cual se hizo la implementación para los nuevos buffers y el acomodo de dichos cables. (Imagen 26, imagen 26.1, imgen26.2, imagen 26.3, imagen 26.4). 

* Como última parte se hizo un TestBench, para no estar ejecutando directamente del procesador y que se haga de manera autónoma. (Imagen 27). 

## Error en el .txt
* Después de una revisión de los datos precargados, corregimos códigos en los correspondientes a una función, la cual es la Sw, que marcaba mal. 

## Resultados
### Repartición de bits de la UC:
### Memory List:
### Banco de Registro:

## Conclusiones
### En mi conclusión: (Martín)
* Esta fase nos dio demasiados problemas, tuvimos reuniones varias de extensas horas para intentar debuguear el código y todos fueron sin el 100% de éxito, hasta el momento, la fase más complicada y con la que menos contento me quedo con lo obtenido. 

### En mi conclusión: (Hugo)
* En esta etapa tuve varios problemas, los cuales fueron en cuestión de implementar las nuevas instrucciones que son correspondientes al tipo I, a pesar de que se hicieron muchos cambios respectos a los módulos, solo conseguimos ejecutar una sola función, a pesar de pedir ayuda con varias personas, siguieron saliendo los mismos problemas. 

### En mi conclusión: (José)
* Esta fase nos ha dado muchas dificultades, los ciclos de reloj que se usan para las instrucciones cambian por el uso de los buffers, esto provocó que nuestra practica no funcionara de la manera deseada.

### En mi conclusión: (Roberto)
* En mi conclusión está basada en las distintas instrucciones de tipo i y de tipo r, siendo que estas mismas instrucciones al momento de implementarlo no fueron adaptadas de manera adecuada, provocando que varios de los resultados no salgan adecuadamente, pero esto se logró implementar más conocimiento sobre los errores. 

# _Fase 3 del Proyecto_
## Introducción
* Las instrucciones son Una bifurcación se puede ver como un salto incondicional, es decir, la instrucción obliga a la máquina a seguir siempre el salto. 

### Tipos de Instrucciones J. 
* Jic
* J
* JR.

## Objetivo
* La tercera fase del proyecto este vasado en implementar pocos módulos más, y otros tantos que no se implementaran, aunque estén presentes en el Datapath, los cuales están implementados con una entrada de reloj. Además de esto se implementarán dentro de un módulo de instrucciones se ajustará para poder trabajar las instrucciones de tipo J que hacen un salto repetitivo. 

## Desarrollo
* Al momento de implementar la tercera fase del proyecto partimos de la segunda fase ya implementada, la cual ya teniendo alguno de estos módulos se comenzarán a implementar, unos quedando instanciados pero inutilizables y otros que son funcionales, logrando que las instrucciones tipo J se ejecuten de manera correcta, como lo muestra la siguiente imagen. (Imagen 28.) 

* Comenzaremos a describir los módulos ya implementados, comenzamos con el PC. Modulo que sirve para dejar salir lo mismo que le entra y que hace los cambios del ciclo reloj. (imagen 29.) 

* El siguiente modulo implementado en esta fase es un sumador, el cual le entran dos datos por diferentes entradas y a su salida arroja la suma de dichos datos. (imagen 30). 

* El próximo modulo a implementar es la memoria de instrucciones, que es el ultimo modulo implementado para hacer el funcionamiento del ciclo Fetch.(Imagen 31). 

* El siguiente modulo será el shift-left, que en esta ocasión tendrá un funcionamiento diferente, ya que, en vez de hacer un corrimiento de bits, su función es agregar dos bits a los bits totales que entran por el módulo, en este caso entran 26 bits y a su salida se arrojan 28 bits. Cabe mencionar que esos dos bits agregados, se agregan a la derecha.(Imagen 32). 
También cabe mencionar que este archivo lleva un .mem ya precargado con los datos a implementar acerca de las instrucciones. (en este caso las tipo J). 

* Continuando, el siguiente modulo implementado son los multiplexores, que en este caso su utilizaron 5, 4 desactivados y uno que, si es vital para el funcionamiento de este código, el cual le llega la entrada del sumador del ciclo Fetch y es el mismo dato el que sale. (Imagen 33). 

* El siguiente modulo será un banco de registros, el cual con una memoria de datos .mem ya precargada, nos servirá como almacenamiento para dar la acción a donde guardar o leer los datos obtenidos. (imagen 34).

* Nuestro próximo modulo implementado es la ALU, la unidad encargada de realizar las operaciones a la cual a través de dos entradas arroja un conjunto de bits que son una instrucción a realizar. (Imagen 35) 

* El siguiente modulo mencionado es uno que en la fase 1 no había tenido protagonismo y en la fase 2 cambia, ya que guardaba un dato en su primer registro, en esta nueva fase, nuevamente será un módulo inutilizado. (Imagen 36) 

* A la par de este, tenemos nuestro siguiente modulo que es una ALU Control, esta manda una señal a la ALU y desde aquí se elige y opera que instrucción arrojara. 
(Imagen 37 y 37.1). 

* Continuamos con un módulo implementado desde la fase 1, que es la unidad de control, para esta fase se tuvo que hacer una pequeña modificación, la cual fue agregar una repartición de bits para las instrucciones J en donde todo va apagado menos en un nuevo modulo no mencionado, un Jump. (imagen 38) 
Esta seria la manera en la que se reparten los bits que entran a la unidad de control para las instrucciones tipo J. 
En las fases anteriores mostramos como se reparten según las instrucciones tipo R o 
I. 

*  Por último, pero no menos importante, concluimos con modulo que es nuevo en esta fase, un Jump, dicho modulo se encarga de agregar dos bits mas a la entrada y dejarlos salir a el nuevo conjunto por su salida. (Imagen 39.) 

## Conclusiones
### En mi conclusión: (Martín)
* Concluyo con el que funcionamiento del datapath es dependiendo de las instrucciones implementadas y aunque este cuente con muchos módulos no se necesitan todos para hacer funcionar cada tipo de instrucción, algunos necesitaran mas que otros. 

### En mi conclusión: (Hugo)
* Para esta fase se podría decir que fue un poco más sencilla, ya que solamente fueron implementados otros dos módulos, los cuales fueron implementados en fases anteriores, solamente que esta vez con un nuevo objetivo, se logró realizar en poco tiempo, cuestión de dos días, de ahí en más todo salió bien. 

### En mi conclusión: (José)
* Durante la implementación de esta fase hubo una que otra complicación que se pudieron solucionar, en las pruebas encontramos datos extraños en la simulación y al final se logro la implementación correcta para que el procesador lograra un funcionamiento correcto para las instrucciones de tipo R, I, J y las branch. 

### En mi conclusión: (Roberto)
* En mi conclusión está basada en cómo se fueron determinado las distintas instrucciones que al momento de ejecutarlas se fueron determinado varias localizaciones en la memoria como en el banco de registro, estás están basadas en los distintos módulos creados en las facetas anteriores que determinaron el conocimiento de creación de software con Hardware. 

## Referencias
* AprendeAProgramar. (s.f.). Obtenido de
 
https://www.aprenderaprogramar.com/index.php?option=com_content&view=article&id=938:ejerciciosde-programacion-en-c-paso-de-pseudocodigo-a-codigo-bucles-condiciones-arregloscu00539f&catid=82&Itemid=210

* Aquitectura MIPS. (s.f.). Obtenido de
 
http://www.fdi.ucm.es/profesor/jjruz/ec-is/temas/Tema%205%20%20Repaso%20ruta%20de%20datos.pdf 

* MetodoGaus. (s.f.). Obtenido de 
http://recursostic.educacion.es/descartes/web/materiales_didacticos/sistemas_de_ecuaciones_lineales_2bcnt/metodo_de_gauss.htm
 
