En esta página se consignarán los avances del aprendizaje con los microcontroladores STM32 ARM Cortex M4. Se usarán las siguientes herramientas de desarrollo:

1. uVision de Klein.
2. IDE Cube de STM.
3. El libro de Muhammad Ali Mazidi: "STM32 ARM Programming for Embedded Systems".


# 1. Software ADSW-PQ-CLS Power Quality Library User's Guide
_20221209 09:30._

Este es el software de **evaluación**, no de **producción** que se entrega con el kit de desarrollo del ADE9430.
La guía del usuario es un documento PDF de 35 páginas.

## 1.2. Introducción
### 1.2.1. Propósito
ADSW-PQ-CLS Power Quality Library es un software licenciado que trabaja en conjunción con ADI AFE para cumplir con la norma IEC61000-4-30, de "Requerminetos de Calidad de Potencia". La librería de calidad de potencia comprende un conjunto simple de APIs que permite que un proveedor de soluciones de medida de energía, cumpla de manera rápida y facil los requerimientos de la norma IEC61000-4-30, Clase S.

### 1.2.2. Alcance de esta guía.
Este documento:

* Describe cómo instalar y como trabajar con el software de la librería ADSW-PQ-CLS Power Quality.
* Explica qué está incluído con el paquete.
* Explica cómo configurar el software para correr las aplicaciones de ejemplo que acompañan este paquete.

Se asume que se tiene conocimiento de las especificaciones técnicas de los circuitos integrados de medida de la serie ADE9xxx.

### 1.2.3. Siglas y términos

| Sigla       | Descripción |
| :---:        |    :----   |
| **ADI**      | Analog Devices, Inc.|
| **AFE**    | Analog Front End. This terminology is used to refer ADI Power Quality Metering ICs such as ADE9430.|
| **API**  | Application Programming Interface. |
| **ARM**  | Advanced RISC Microcontroller. |
| **RVC** | Rapid Voltage Change. |
| **I** | Current. |
| **INTRP** | Interruptions. |
| **ISR** | Interrupt Service Routines. |
| **CMSIS** | Cortex Microcontroller Software Interface Standard. |
| **Cortex** | A series of ARM Microcontroller core designs. |
| **HRM** | Hardware Reference Manual. |
| **PCT** | Percentage. |
| **V** | Voltage. |

### 1.2.4. Convenciones
A través de este documento, nos referiremos a tres importantes localizaciones de la instalación:

* La localización de la instalación de la **Librería de Power Quality**.
* La raiz de la instalación de la cadena de herramientas de **IAR**.
* La raiz de la instalación de la cadena de herramientas de **Keil**.

Cada uno de estos paquetes se pueden instalar en varios lugares, dependiendo del tipo de producto instalado y serán referidos como:

* **<PQLIB_root>**. Cuando se instala el archivo .pack, la localización de la instalación es específico de la cadena de herramientas. Por ejemplo, en la cadena de herramientas de Keil los contenidos del archivo pack son extraídos dentro del árbol de instalación de la cedena de herramientas, en el folder **<Keil_root>\ARM\Pack\AnalogDevices\ASW-PQ-CLS**.
* **<EWARM_root>**. El instalador del IAR Embedded Workbench for ARM coloca el producto en la localización C:\Program Files (x86)\IAR Systems\Embedded Workbench 7.5, para la respectiva versión, pero la localización puede variar dependiendo de las preferencias del usuario.
* **<Keil_root>**. El instalador por defecto coloca el producto en la localización C:\Keil_v5, pero la localización puede variar dependiendo de las preferencias del usuario.
      
### 1.2.5. Referencias

1. Analog Devices: <PQLIB_root>\documentation
* ADSW-PQ-CLS.x.y.z_ReleaseNotes.pdf (where x.y.z is the product version)
* ADSW-PQ-CLS.x.y.z_UsersGuide.pdf (where x.y.z is the product version)
* <PQLIB_root>\documentation\pqlib_api_documentation.html. API Reference Manual (hyper linked)
2. IAR: <EWARM_root>\arm\doc (http://www.iar.com)
* IAR Embedded Workbench® for ARM
* IDE Project Management and Building Guide for ARM
* C/C++ Compiler Development Guide for ARM
* C-Spy Debugging Guide for ARM
3. Keil: <Keil_root>\ARM\Hlp (http://www.keil.com)
* Keil MDK for Cortex-M micro controller
* Release notes
4. ARM CMSIS pack (www.keil.com/cmsis/pack)

### 1.2.6. Información adicional.
Para más información visite www.analog.com.

## 1.3. Visión general del producto

### 1.3.1. Visión general del AFE ADI Power Quality Monitoring
El ADE9430 es un dispositivo de monitoreo de energía multifásico totalmente integrado y de alta precisión con tecnología avanzada, características de monitoreo de calidad de energía basadas en estándares. Tradicionalmente, se esperaba que los usuarios tomaran las medidas básicas desde el AFE e hicieran el procesamiento restante en la MCU para cumplir con los estándares de calidad de energía como IEC61000-4-30. Sin embargo, esto exige un conocimiento profundo de los estándares y características de AFE. ADI Power Quality Library es una pieza de software que está diseñada para ejecutarse en una MCU junto con el código del usuario para calcular los resultados de calidad de energía basados ​​en los estándares.

### 1.3.2. Visión general del Software del Sistema
La biblioteca de calidad de energía consta de una serie de archivos fuente, encabezados de descripción de API y archivos de configuración para que los clientes puedan trabajar con la AFE dentro de su propia aplicación. La biblioteca de calidad de energía se puede ver como una biblioteca de funciones que junto con el código del usuario relacionado con la metrología se ejecutan en la MCU. La biblioteca calcula los parámetros de calidad de energía según lo requerido por la norma IEC61000-4-30 Clase S.
En la siguiente figura se observa la visión general del hardware y del software del ADE9430. 

![ADE9430_Hardware_Software](https://github.com/Eseisa/Isabella/blob/main/ADE9430_Hardware_Software.jpg)

La biblioteca de calidad de energía está diseñada para funcionar con una gama de MCU y una variedad de cadenas de herramientas. Se debe consultar la sección de especificaciones para MCU, cadenas de herramientas y entornos operativos compatibles. La versión actual liberada se basa en las API CMSIS-DSP para la implementación de algoritmos DSP como FFT e IIR.

### 1.3.3. Visión general de ejemplos de hardware del sistema
El ejemplo proporcionado con la biblioteca de calidad de energía se ejecuta en las plataformas de evaluación del sistema ADE9430. La plataforma de evaluación consta de un STM32 NUCLEO-F413ZH conectado al ADE9430. Los ejemplos han sido diseñados para ejecutarse con la cadena de herramientas de Keil y los controladores CMSIS para este procesador proporcionados por Keil. En la figura siguiente se muestra la visión general de un ejemplo del hardware y software del sistema. 

![ADE9430_Kit_Ejemplo](https://github.com/Eseisa/Isabella/blob/main/ADE9430_Kit_Ejemplo.jpg)

### 1.3.4. Estructura del directorio
Los archivos de soporte de la cadena de herramientas de Keil se colocan en la carpeta de instalación de Keil (por ejemplo, C:\Keil_v5\ARM\Pack\AnalogDevices\ADSW-PQ-CLS).
La siguiente lista detalla el contenido de cada directorio en la instalación. <PQLIB_root> se refiere al directorio C:\Keil_v5\ARM\PACK\AnalogDevices\ADSW-PQ-CLS\<versión> que contiene el contenido de la distribución Power Quality Library CMSIS-Pack.

* <PQLIB_root>/documentation: This directory contains complete HTML documentation for all the Power Quality Library API, as well as the Release Notes.
* <PQLIB_root>/examples: This directory contains example projects.
* <PQLIB_root>/include: This directory contains the Power Quality Library include files and AFE register description header files.
* <PQLIB_root>/lib: This directory contains the Power Quality Library source files for production version or the library in object form for evaluation version.
* <PQLIB_root>/license: This directory contains the software license agreement.




