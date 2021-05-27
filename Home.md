Welcome to the Equipo-5-SSPAC-D13 wiki!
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
# Diagrama del sistema
![Diagrama](https://github.com/Riflecake1699/Equipo-5-SSPAC-D13/blob/main/Diagrama_proyecto_f_1.jpg)