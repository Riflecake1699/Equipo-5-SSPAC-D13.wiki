## Introducción:
### Camino de datos
* Unidad funcional utilizada para operar o mantener un dato dentro de un procesador. En la implementación MIPS, los elementos del camino de datos incluyen las memorias de instrucciones y datos, el banco de registros, la unidad aritmético-lógica (ALU), y sumadores.
### Contador de programa(PC)
* Registro que contiene la dirección de la instrucción del programa que está siendo ejecutada.
### Banco de registros
* Elemento de estado que consiste en un conjunto de registros que pueden ser leídos y escritos proporcionando el identificador del registro al que se desea acceder.
### Extensión de signo
* Incrementar el tamaño de un dato mediante la replicación del bit de signo del dato original en los bits de orden alto del dato destino más largo.
### Dirección destino de salto
* Dirección especificada en un salto que se convierte en la nueva dirección del contador de programas (PC) si se realiza el salto. En la arquitectura MIPS, el destino del salto viene dado por la suma del campo de desplazamiento de la instrucción y la dirección de la instrucción siguiente al salto.
### Opcode 
* Campo que denota la operación y formato de una instrucción.
### Segmentación (pipelining)
* Técnica de implementación que solapa la ejecución de múltiples instrucciones, de forma muy similar a una línea de ensamblaje.
### Instrucción tipo R 
* El tipo de formato de las instrucciones de tipo R (R es de tipo registro), y el número de operandos que están en una operación de este tipo que siempre se implementa en tres. Estos operadores siempre registran el modo de direccionamiento empleando, siendo así un registro.

## Objetivo
* Realizar la implementación del “single datapath” de MIPS de 32 bits para ejecutar instrucciones tipo R.
Se implementarán los módulos para el contador de programa, la unidad de control, la memoria de instrucciones, entre otros.
## [Adder](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/Adder.v)
### Entradas
* E1 - Operando de 32 bits 
* E2 - Operando de 32 bits
### Salida
* S - Resultado de 32 bits
### Función
* Hacer una suma de 32 bits
## [ALU](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/ALU.v)
### Entradas
* OP1 - Operando de 32 bits
* OP2 - Operando de 32 bits
* Sel - Selector de 4 bits
### Salidas
* zf - Bandera de resultado cero
* Res - Resultado de operación 32 bits
### Función
* Realiza operaciones aritméticas y lógicas del procesador, depende de su selector para saber que operación realiza
## [ALU Control](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/ALUControl.v)
### Entradas
* Func - Parte de la memoria de instrucciones 6 bits
* ALUOp - Viene de la unidad de control 3 bits
### Salida
* Sel - Selector de 4 bits que va a la ALU
### Función
* Recibe la parte Func de la memoria de instrucciones y ALUOp de la unidad de control, así decide que operación mandar a la ALU
## [Banco de Registros](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/BancReg.v)
### Entradas
* RegEn - Habilita la escritura en el banco de registros - 1bit
* RR1 - Lectura de dirección 1, lee una palabra de 5 bits para encontrar una dirección del banco de registros (Este seria el $rs)
* RR2 - Lectura de dirección 2, lee una palabra de 5 bits para encontrar una dirección del banco de registros (Este seria el $rt)
* WriteRegister - Palabra de 5 bits, dirección donde se escribe la palabra de 32 bits que entra en WriteData (Este seria el $rd)
* WriteData - Palabra de 32 bits de entrada, solo se guarda cuando esta activo RegEn
* Banco - Memoria de 32 direcciones para palabras de 32 bits
### Salidas
* RD1 - Salida de 32 bits que va al operador 1 de la ALU
* RD2 - Salida de 32 bits que va al operador 2 de la ALU
### Función
* Guardar los datos que se utilizan para la operación
## [Memoria de instrucciones](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/InsMem.v)
### Entradas
* InsAd - Dirección de 32 bits de la memoria de instrucciones, viene del contador de programa
### Salidas
* Ins - Instruccion de 32 bits que son 4 palabras de 8 bits de la memoria concatenados
### Función
* Recibe el contador de programa para conseguir una instrucción y mandarla a la salida
## [Contador de programa](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/PC.v)
### Entradas
* PCI - Entrada de 32 bits, múltiplo de 4 
* CLK - Entrada de reloj
### Salidas
* PCO - Salida de 32 bits, múltiplo de 4 y entrada de la memoria de instrucciones
### Función
* Lleva el control de las instrucciones que se realizan en el siguiente periodo d reloj
## [Unidad de Control](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/UC.v)
### Entradas
* OP - Entrada de 6 bits, es un fragmento de la instrucción de 32 bits, sus bits mas significativos
### Salidas
* RegDst -
* Branch -
* MemRead - 
* MemToReg -
* ALUOp -
* MemWrite -
* ALUSrc -
* RegWrite -
### Función
## [Datapath](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/Procesador.v)
### Entradas
### Salidas
### Función
## [Shift Left](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/ShiftL.v)
### Entradas
* E - Palabra de 32 bits
### Salidas
* S - Palabra de 32 bits que se recorrió a la izquierda 2 bits
### Función
* Hace un corrimiento de 2 bits a la palabra de entrada
## [Sign Extension](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/SignExt.v)
### Entradas
* E - Palabra de 16 bits
### Salidas
* S - Palabra de 32 bits
### Función
* Extiende la palabra de 16 bits a una de 32 bits para poder ser operada
## [Multiplexor](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/Mux.v)
### Entradas
* E1 - Palabra de 32 bits
* E2 - Palabra de 32 bits
* Sel - Selector de salida de 1 bit
### Salidas
* S - Palabra de 32 bits E1 o E2
### Función
* Concentra dos entradas en una salida, según el selector es cual entrada estará en la salida
## [Multiplexor de 5 bits](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/Mux5bit.v)
### Entradas
* E1 - Palabra de 5 bits
* E2 - Palabra de 5 bits
* Sel - Selector de salida de 1 bit
### Salidas
* S - Palabra de 5 bits
### Función
* Concentra dos entradas en una salida, según el selector es cual entrada estará en la salida
# Desarrollo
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
