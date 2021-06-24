## Equipo 5 Sección: D13
## Parte teórica del algoritmo
* En este parte se implementó la teoría del código para poder implementar el método de gauss para resolver ecuaciones, es decir que el método de Gauss
consiste en trasformar un sistema de ecuaciones en otro sistema pero que este misma se pueda visualizar que esta escalonada, esto se basa en ir eliminando las ecuaciones dependientes.
Pero antes de eso es necesario determinar si ambos miembros de una ecuación de sistema se le suma o se le resta la misma expresión siendo así que el sistema es equivalente. El método de Gauss consiste en utilizar el método de reducción de tal manera que cada ecuación tengamos una incógnita menos que en la ecuación siguiente.

* Colocamos como primera ecuación la que este con el coeficiente 1 o -1 en x.
Se hará la reducción con la posición 1ª y la 2ª, y esto nos dará la eliminación de los términos lo cual ser de la posición 2ª del término x.
Se hace lo mismo en la posición 1ª y 3ª para seguir eliminando términos de x.
A continuación, se eliminará la posición 2ª y 3ª para poder hacer reducción y eliminar los términos de y.
Y siendo así, tendremos la equivalencia escalonada. Y por último encontrar las soluciones.

## Función del programa
* Pasos para la ejecución: 
1.	Lo primero que se hará declarar las incógnitas que deseas tener “3”.
2.	Escribe los valores correspondientes a la fila y la columna Fila 1(“2,-1,1,0”) Fila 2 (“1,2,-2,5”) Fila 3 ("3,-4,-3,-5").
3.	La parte tres se acomoda de manera como una matriz, para poder ejecutar el método de gauss.
4.	Se crea el triángulo de la matriz que fue colocada anteriormente.
5.	Se obtiene las incógnitas de la matriz.

## Propuesta de código ensamblador
* Se planea hacer un programa que pueda resolver sistemas de ecuaciones lineales
3 x 3 como el ejemplo siguiente:

![Sistema 3 x 3 Ecuaciones lineales](https://uruguayeduca.anep.edu.uy/sites/default/files/2017-10/2017-10-18%2017_40_05-Configuraci%C3%B3n.png)

* El programa utilizara las operaciones como SLT, ADD, SUB, DIV, MUL, saltos,
para organizar la matriz de forma que se pueda resolver por Gauss y encontrar los
valores de x, y, z
Gauss requiere que se hagan reducciones en 2 ecuaciones con tal de llegar a una
diagonal de 1’s y debajo de la diagonal haya 0’s
