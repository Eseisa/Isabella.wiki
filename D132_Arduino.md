Es conveniente conocer y dominar la plataforma de desarrollo Arduino debido a que tiene un ecosistema con muchas tarjetas de extensión que tienen un desarrollo robusto y de bajo costo. La programación para las aplicaciones de dichas tarjetas es muy amplia y se puede adaptar a otras plataformas.

# Software de Arduino
El lenguaje de programación de Arduino es similar al lenguaje C, pero más simplificado.

Todos los programas de Arduino siempre deben tener dos funciones: **void setup(){}** y **void loop(){}**.  

Un sencillo ejemplo inicial de esta programación es:


`// Inicializa el puerto de salida.`

`void setup() {`
  
`  pinMode(LED_BUILTIN, OUTPUT);`

`}`



# Hardware de Arduino
El hardware del primer Arduino, UNO, estaba basado en el microcontrolador ATMEL (ahogara de MICROCHIP) de 8 bits, ATMega328P. Hay nuevas versiones de Arduino que utilizan microcontroladores de 32 bits. 