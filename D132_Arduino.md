Es conveniente conocer y dominar la plataforma de desarrollo Arduino debido a que tiene un ecosistema con muchas tarjetas de extensión que tienen un desarrollo robusto y de bajo costo. La programación para las aplicaciones de dichas tarjetas es muy amplia y se puede adaptar a otras plataformas.

# Software de Arduino
El lenguaje de programación de Arduino es similar al lenguaje C, pero más simplificado.

Todos los programas de Arduino siempre deben tener dos funciones: **void setup(){}** y **void loop(){}**.  

Un sencillo ejemplo inicial de esta programación es:


`// Inicializa el puerto de salida.`

`void setup() {`
  
`pinMode(LED_BUILTIN, OUTPUT);`

`}`

`// La función loop() hace que el programa corra eternamente.`

`void loop() {`

`digitalWrite(LED_BUILTIN, HIGH); // Enciende el led.`

`delay(1000); // Incluye un retardo de 1 segundo.`

`digitalWrite(LED_BUILTIN, LOW); // Apaga el led.`

`delay(1000); // Incluye otro retardo de 1 segundo.`

`}`




# Hardware de Arduino
El hardware del primer Arduino, UNO, estaba basado en el microcontrolador ATMEL (ahogara de MICROCHIP) de 8 bits, ATMega328P. Hay nuevas versiones de Arduino que utilizan microcontroladores de 32 bits. 