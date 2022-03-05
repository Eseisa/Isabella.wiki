En esta página se explica el conocimiento y los procedimientos que se requieren para construir los prototipos del sistema.

# Soldadura de componentes de montaje superficial.
Este tipo de componentes son los que menos área o factor de forma ocupan en una circuito impreso. Algunos circuitos integrados solamente se construyen con este tipo de empaque. Por ello, se hace necesario dominar este tipo de montaje.

Lo que hemos visto es que lo más viable para realizar este tipo de soldadura es mediante el "horno de reflujo". Para ello, compré un horno sencillo marca Black and Decker, de convención natural. A este horno se le debe insertar una termocupla tipo K que será conectada a un conversor de temperatura Max6675.

## Conversor de temperatura MAX6675
Es un conversor análogo digital de 12 bits para una termocupla tipo K (Cromel (Nickel cromo) alumel (Nickel aluminio)), con compensación de unión fría y resolución de 0,25 °C. Mide entre 0 °C y 700 °C. Detecta si se abre la conexión de la termocupla. La comunicación es una interfase serial SPI. 
El voltaje de alimentación puede ser 3 o 5 voltios. El tiempo de conversión está entre 0,17 y 0,22 segundos dependiendo del voltaje de alimentación.
El voltaje a medir (o digitalizar) es:
 
``Vout = (41 microvoltio/°C) * (T_remota - T_ambiente)``

El circuito realiza la compensación de temperatura.

### Comunicación serial SPI desde el MAX6675

La comunicación serial se logra con tres pines: CS, SCK, SO. CS: Selector del chip, con nivel bajo. SCK: Entrada de reloj serial. SO: Salida serial de datos.
El proceso de lectura es el siguiente:

1. Aplique un cero a CS, para seleccionar el chip.
2. Aplique una señal de reloj en el pin SCK para leer el resultado de la conversión en el pin SO.
3. Cuando se aplica un cero en CS se para inmediatamente cualquier proceso de conversión. Cuando se aplica un uno en CS se inicia un nuevo proceso de conversión.
4. Al aplicar un cero en CS se saca el primer bit en el pin SO. Una lectura completa de la interfase serial requiere de 16 ciclos de reloj. 
5. Lea los 16 bits de salida en el eje de caída del reloj.
6. El primer bit, D15, es un bit de signo fantasma y es siempre cero. 
7. Los bits D14 a D3 contienen el valor de la temperatura convertida en el orden de MSB a LSB.
8. El bit D2 es normalmente cero y va a uno cuando se abre la termocupla. Este bit es el sensor de termocupla abierta. Para que esto funcione se requiere que el lado T- de la termocupla esté conectado a tierra.
9. El bit D1 es bajo para proveer un identificador ID del dispositivo.
10. El bit D0 es un bit de tres estados.
      
Hay varios circuitos para Arduino, pero deseo realizar este ejercicio primero en BeagleBone o con ESP32. Leeré los libros de Steven Barret: "Bad to the Bone" y el de Derek Molloy: "Exploring BeagleBone".

### Comunicación serial SPI desde el BeagleBone Black Wireless (BBBW)
Los pines de SPI que se utilizarán son:

1. SPI0 (El BBBW tiene dos SPI, 0 y 1. Solamente se usará por ahora el SPI0). El BBBW actúa como Maestro y el MAX6675 actúa como esclavo. Los pines son así: CS (P9_17); SO (P9_21); SCK (P9_22).

2.   
 