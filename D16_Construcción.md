En esta página se explica el conocimiento y los procedimientos que se requieren para construir los prototipos del sistema.

# Soldadura de componentes de montaje superficial.
Este tipo de componentes son los que menos área o factor de forma ocupan en una circuito impreso. Algunos circuitos integrados solamente se construyen con este tipo de empaque. Por ello, se hace necesario dominar este tipo de montaje.

Lo que hemos visto es que lo más viable para realizar este tipo de soldadura es mediante el "horno de reflujo". Para ello, compré un horno sencillo marca Black and Decker, de convención natural. A este horno se le debe insertar una termocupla tipo K que será conectada a un conversor de temperatura Max6675.

## Conversor de temperatura MAX6675
Es un conversor análogo digital de 12 bits para una termocupla tipo K (Cromel alumel), con compensación de unión fría y resolución de 0,25 °C. Mide entre 0 °C y 700 °C. Detecta si se abre la conexión de la termocupla. La comunicación es una interfase serial SPI. 
El voltaje de alimentación puede ser 3 o 5 voltios. El tiempo de conversión está entre 0,17 y 0,22 segundos dependiendo del voltaje de alimentación.
El voltaje a medir (o digitalizar) es:
 
``Vout = (41 microvoltio/°C) * (T_remota - T_ambiente)``

