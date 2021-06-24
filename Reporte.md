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
Después de una revisión de los datos precargados, corregimos códigos en los Funct de las operaciones lógicas, tomando referencia el libro que nos proporciona el profesor. 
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
### En mi conclusión: (Roberto)
* En resumidas cuentas, esta actividad está basada en poder dar o implementar por ciertos tiempos de reloj transmita una ejecución a la unidad encargada de hacer la administración de instrucciones para poder implementar una reacción de operaciones dentro de la unidad encargada de hacer las operaciones, lo cual esto es almacenado en un módulo de registros de datos y después de ello esto se almacena en un módulo de instrucciones.
### En mi conclusión: (José)
* Esta fase del proyecto nos acerca a algo cercano a lo que es una arquitectura de procesador MIPS, cada vez está más cerca el final de la materia y se nota en la complejidad del trabajo. La actividad tuvo un grado de dificultad moderada, no maneje bien mi tiempo para realizarla y creo que se pudo realizar en mejor tiempo.
### En mi conclusión: (Hugo)
* Esta actividad fue muy pesada, con respecto al código, surgieron muchas dudas, y lo más enredoso fue cuando se realizó el módulo donde se tiene que instanciar todo, porque como incluye muchos cables, fue un caos para organizar y saber si estaban completamente bien, todo esto surge desde el TestBench, paso una cosa curiosa con respecto a un módulo, porque solamente se cambió el nombre de la salida y funciono, pero de ahí en más… El resto fue un poco “sencillo”. 
### En mi conclusión: (Martin)
* He tenido bastantes complicaciones con la simulación de los módulos, ya que, si dan valores, pero no los correctos o no hacen las operaciones, solo dejan los datos de los .txt precargados y ya no dan su función, también se me complico un poco entender la concatenación para los nuevos módulos y con la estructura de ellos, pero al final se logró. (La salida de mis sumadores no funcionaba por el nombre, cuando se lo cambie funciono). 

# Fase 2 del Proyecto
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

### Pseudocódigo del algoritmo "C"
* Método de gauss 
librerías entero main () 
inicio  entero num, i, j, k, x, y 
        imprimir (“SISTEMA DE ECUACIONES MÉTODO GAUSS”) 
        imprimir (“Di cuantas incógnitas tiene: ”)         
        leer (num) 
        flotante matriz [num][num+1],recu [1][num+1], incog[num], aux0, aux1, aux2,  ayuda 
         imprimir (“Introduce los valores de tu sistema de ecuaciones en la matriz”)          desde (i=0;i<num;i++) 
         inicio 
                 desde (j=0; j<num+1; j++)                  inicio                          imprimir (i+1, j+1)                          leer (k)                          matriz [i][j] = k                  fin fin 
imprimir (“Tu sistema seria el siguiente”) 
desde (i=0;i<num;i++) inicio 
        desde (j=0;j<num+1;j++) 
        inicio                 imprimir (matriz [i][j])         fin fin 
 
desde (i=0;i<num-1;i++) inicio         aux1 = matriz[i][i] 
        desde (j=i+1;j<num;j++) 
        inicio                 aux2 = matriz [j][i]                 desde (k=i;k<num+1;k++) 
                inicio                         aux0= matriz [i][k]                         recu [0][k] = aux0                         aux0 =aux0*aux2*(-1)                         matriz [i][k] = aux0                         aux0 = matriz [j][k]                         aux0 = aux0*aux1*1                         matriz [j][k] = aux0 
                 fin 
                 desde (y=0;y<num+1;y++) 
                 inicio 
                          aux0 = matriz [i][y] + matriz [j][k]                           matriz [j][k] = aux0 
                  fin 
                  desde(x=i;x<num+1;x++) 
                  inicio                           aux0 = recu [0][x]                             matriz [i][x] = aux0                    fin          fin fin 
imprimir (“Tu sistema triangulado sería el siguiente”) desde (i=0;i<num;i++) inicio         desde (j=0;j<num+1;j++) 
        inicio                 imprimir (matriz [i][j]) 
        fin fin 
k=1 x=0 desde(i=num-1;i>=0;i--) inicio          aux0 = matriz [i][i]          aux1 =matriz [i][i+k]          si (k==1) 
         inicio                  aux2 = aux1/aux0                  incog [x] = aux2 
 
                   desde (j=num-1;j>=0;j--)                    inicio 
                           ayuda = matriz [j][num - k]                            ayuda = ayuda * aux2 
                           matriz [j][num-k] = ayuda                     fin                     k++                     x++ fin si no  inicio         desde (y=i;y<num;y++) 
        inicio                  ayuda = matriz [i][y] 
                aux1 = aux1-ayuda 
         fin 
         aux2 = aux1/aux0          incog[x] = aux2          desde (j=i;j>=0;j--)          inicio 
                 ayuda = matriz [j][num-k]                  ayuda = ayuda*aux2 
                 matriz [j][num-k] = ayuda 
          fin           k++           x++   fin fin imprimir (“Tus incógnitas son: ”) desde (i=0;i<num;i++) inicio 
        imprimir (i+1, incog [num-i-1]) fin 
regresar (0) 

