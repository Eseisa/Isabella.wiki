Se estudiarán las diferentes tecnologías, circuitos integrados, tarjetas y programaciones, para lograr la comunicación entre los sensores y el Módulo Inteligente, así como entre este y el Sistema de Supervisión en la nube.

***
Hasta la fecha (20220211) me he dado cuenta que casi todas las plataformas IOT funcionan usando el protocolo MQTT, sobre diferentes operativos. Estos sistemas operativos tienen características que no son compatibles entre sí. Ejemplos de estos diferentes operativos con los que he trabajado hasta ahora son:

1. **Windows en PC**. Trabajé con el Agente (Broker) Mosquitto en mi computador ROG y trabajó muy bien, asumiendo que cada pantalla (consola) CMD es un diferente Cliente. También, se asumió que una de las pantallas era un Agente. No pude obtener comunicación MQTT entre el ESP32 y el computador ROG.

2. **Linux, Ubuntu, en Digital Ocean**. Se logró poner en operación un Agente Mosquitto en Digital Ocean y logré comunicarme con el ESP32. Esta tarea del Agente en Digital Ocean, también la podría realizar un computador Rasberry Pi, pero no realicé dicha prueba. Debo desconectar o apagar este droplet para evitar pagar por este servicio que no estaré utilizando por ahora.

3. **Freertos en AWS**. Este es el sistema recomendado por el fabricante del integrado ESP32, Espressif. También se recomienda y se utilizó la plataforma de desarrollo **Platformio** sobre **Visual Studio Code**. Hasta ahora parece que esta es la plataforma más segura, completa y robusta para el desarrollo de aplicaciones en sistemas embebidos de IoT. Sin embargo, me pregunto si Azure IoT puede tener algún desarrollo similar. También podría tenerlo Google IoT. Vamos a averiguarlo.

Ya lo averigüé y encontré que existen los servicios y ofertas similares a los de AWS en **Azure IOT** y en **Google Cloud IOT**. Voy a estudiar inicialmente a **Azure IOT**. Luego debería estudiar a **Google Cloud IOT**. 

4. **Azure IoT**. Basado en el libro de Colin Dow de Oreilly. 

4.1. Componentes del sistema **Microsoft Azure IoT de frontera**.

Dispositivos {acción} << -- >> Azure IoT de frontera {Decisión} [local] || [remoto] Azure IoT de nube {aprendizaje}

4.1.1. Los **dispositivos** son sensores o actuadores físicos asociados a módulos. Sin embargo, pueden existir módulos que no tengan asociado ningún dispositivo, como por ejemplo un módulo de TensorFlow.

4.1.2. Las entidades de **Azure IoT de frontera** están conformados por tres componentes:

a. Módulos IoT de frontera.
b. Programas de corrida (Runtime) de los IoT de frontera.
c. Una Interfase basada en la nube.
  
