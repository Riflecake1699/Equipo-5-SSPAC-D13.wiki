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
## [Memoria de instrucciones](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/InsMem.v)
## [Contador de programa](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/PC.v)
## [Unidad de Control](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/UC.v)
## [Datapath](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/Procesador.v)
## [Shift Left](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/ShiftL.v)
## [Sign Extension](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/SignExt.v)
## [Multiplexor](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/Mux.v)
## [Multiplexor de 5 bits](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/Mux5bit.v)
# Diagrama del sistema
![Diagrama](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/Diagrama_proyecto_f_1.jpg)