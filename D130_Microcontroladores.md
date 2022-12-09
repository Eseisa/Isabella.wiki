Se estudiarán, se seleccionarán, se programarán y se probarán los microcontroladores que servirán de base para el Módulo Inteligente.

***
++ 20220202
### Familias de microcontroladores del proyecto

Las familias de microcontroladores con las que se trabajarán son dos:

* MCS51 8051.
* STM32.

### Microcontroladores MCS51 8051
Estos microcontroladores son de 8 bits y dispongo de varios de ellos, comprados hace más de 20 años. El inventario de este tipo de microcontroladores es el siguiente:

#### Microcontroladores 8051 antiguos
* SC87C51CCN40: 1 unidad. 40 pines, empaque plástico rectangular.
* SC87C51CCA44: 2 unidades con bases o socket. 44 pines, empaque cerámico cuadrado.
* SC87C51CCA44: 5 unidades sin bases o socket. 44 pines, empaque cerámico cuadrado.
* S87C552-4A68: 4 unidades sin bases. 68 pines, empaque cerámico cuadrado.
* D8751H: 1 unidad, con ventana, rectangular.
* DS1220Y. Memoria RAM con batería.

Para programar estos microcontroladores se puede utilizar el editor "Visual Studio Code" el cual utiliza como compilador, ensamblador y enlazador el SDCC (Small Devices C Compiler). El tamaño del código no está restringido, pero no puede construir librerías.

#### Microcontroladores recientes 8051
Para el desarrollo con microcontroladores 8051 recientes, cuya producción y comercialización aún está vigente, se utilizarán los microcontroladores de Silicon Labs. Esta firma actualmente fabrica y comercializa circuitos integrador y tarjetas de desarrollo basados en 8051 y amplio desarrollo para IOT.

### Microcontroladores STM32
Para el desarrollo más avanzado se utilizarán las familias de circuitos integrados con arquitectura ARM, especialmente la familia CORTEX M3 y M$. Esta familia es fabricada por las empresas ST y Silicon Labs. La razón principal es la lectura de los medidores de calidad de energía ADE9430,  [[D131_STM32NUCLEO_F446RE | D131_STM32NUCLEO_F446RE]].

### Iniciativas de IOT
Hay varias empresas que están desarrollando iniciativas de IOT. Una de ellas es Silicon Labs y otra es STM. Vale la pena estar pendientes de los desarrollos de ambas, porque estos incluyen código con Inteligencia Artificial (AI). 


-- 