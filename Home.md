Bienvenido a la wiki del Equipo 5 Sección: D13
# Integrantes
## **_Roberto Hernandez Cano_**
## **_Jose Angel Sevilla Varela_**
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
### Salidas
### Función
## [Contador de programa](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/PC.v)
### Entradas
### Salidas
### Función
## [Unidad de Control](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/UC.v)
### Entradas
### Salidas
### Función
## [Datapath](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/Procesador.v)
### Entradas
### Salidas
### Función
## [Shift Left](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/ShiftL.v)
### Entradas
### Salidas
### Función
## [Sign Extension](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/SignExt.v)
### Entradas
### Salidas
### Función
## [Multiplexor](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/Mux.v)
### Entradas
### Salidas
### Función
## [Multiplexor de 5 bits](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/Mux5bit.v)
### Entradas
### Salidas
### Función
# Diagrama del sistema
![Diagrama](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/Diagrama_proyecto_f_1.jpg)