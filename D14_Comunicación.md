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

* 4.1.2.1. Módulos IoT de frontera.
* 4.1.2.2. Programas de corrida (Runtime) de los IoT de frontera.
* 4.1.2.3. Una Interfase basada en la nube.

4.1.2.1. Módulos IoT de frontera.
Estos módulos son programas de ejecución que corren reglas o lógicas del negocio. Son implementados como contenedores compatibles con Docker. Los módulos Azure IoT de frontera contienen servicios de Azure o código hecho a la medida del cliente y son la unidad más pequeña manejada por Azure IoT.

Hay cuatro elementos en un **Módulo IoT de frontera**:
* Imagen de módulo.
* Instancia de módulo.
* Identidad del módulo.
* Gemelo (twin) del módulo.

Una **Imagen de módulo** contiene aplicaciones que utilizan la administración, las comunicaciones y las características de seguridad de los programas de corrida (Runtime) del Azure IoT de frontera.
Las Imágenes de módulo existen en la nube y pueden ser utilizadas en diferentes soluciones, en diferentes localizaciones. Cada vez que una Imagen de módulo se despliega en un dispositivo, se crea una nueva instancia de ese módulo después que el programa de corrida del IoT de frontera es iniciado.

Cada módulo debe tener su propia **identidad** después que se inicia.
A cada instancia de módulo le corresponde un gemelo de módulo, con la misma identidad. El gemelo de módulo se usa para configurar la instancia de módulo. Los gemelos de módulo son documentos JSON que almacenan la información del módulo y sus propiedades de configuración.

4.1.2.2. Programas de corrida (Runtime) de los Azure IoT de frontera.
Estos programas localizados en los Azure IoT de frontera o computadores de frontera, tales como un Raspberry Pi es responsable de varias funciones:

* **Instalación**. Es el responsable de la instalación y actualización de la carga de trabajo de en el dispositivo de frontera.
* **Seguridad**. Es responsable de mantener los estándares de seguridad de Azure IoT de frontera en los dispositivos de frontera.
* **Operación**. Asegura que los módulos de IoT de frontera estén siempre corriendo.
* **Monitoreo**. Reporta a la nube, mediante monitoreo remoto, la salud de los módulos.
* **Comunicaciones**. Maneja las comunicaciones: a. Entre los módulos que están en el dispositivo de frontera. b. Entre el dispositivo de frontera y la nube. c. Entre los dispositivos aguas abajo, tales como sensores y el dispositivo de frontera.

4.1.2.3. Una Interfase basada en la nube.
Permite a los usuarios manejar y monitorear los dispositivos de frontera IoT.
El servicio en la nube permite lo siguiente:

* Crear y configurar la carga de trabajo que será corrida en un dispositivo específico.
* Enviar una carga de trabajo a un conjunto de dispositivos.
* Monitorear las cargas de trabajo que están corriendo en los dispositivos de campo.


       
  
