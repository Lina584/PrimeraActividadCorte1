# ESP32: Definición, Arquitectura y Programación
 
## Introducción
 
Si has trabajado alguna vez con proyectos de electrónica, domótica o Internet de las Cosas (IoT), es casi seguro que en algún momento te has encontrado con el ESP32. Es una de esas placas que, una vez la conoces, terminas usando para todo: desde encender un LED hasta montar una estación meteorológica que sube datos a la nube. En este documento vamos a explicar qué es exactamente, cómo está construida por dentro, qué puede hacer a nivel de hardware, y qué conviene más a la hora de programarla: C o MicroPython.
 
---
 
## 1. ¿Qué es el ESP32?
 
El ESP32 es un **microcontrolador de bajo costo y bajo consumo** desarrollado por la empresa china **Espressif Systems**, pensado principalmente para proyectos de IoT gracias a que integra conectividad **Wi-Fi** y **Bluetooth** directamente en el mismo chip. Es el sucesor del popular ESP8266, y llegó mejorando casi todo: más pines, más potencia de procesamiento, más periféricos y, sobre todo, la posibilidad de trabajar con dos núcleos en lugar de uno.
 
Cuando hablamos de "ESP32" en realidad nos referimos a dos cosas distintas que suelen confundirse:
 
- **El chip ESP32**: es el circuito integrado en sí, el "cerebro" que contiene el procesador, la memoria y los módulos de radio.
- **La placa de desarrollo ESP32** (como la DevKit V1, la NodeMCU-32S o la WROOM-32): es una tarjeta que monta ese chip junto con un regulador de voltaje, un puerto USB, botones de reset/boot y los pines accesibles (headers), lista para conectarse a una computadora y programarse sin necesidad de circuitería adicional.
En pocas palabras: el chip es el motor, y la placa de desarrollo es el auto completo donde ese motor ya viene instalado y listo para conducir.
 
---
 
## 2. Estructura y Arquitectura del ESP32
 
Por dentro, el ESP32 es en realidad un **SoC (System on Chip)**, es decir, un sistema completo integrado en una sola pastilla de silicio. Esto significa que no es solo un procesador: trae consigo memoria, periféricos y módulos de comunicación inalámbrica, todo empaquetado junto.
 
### 2.1 Procesador (CPU)
 
- Utiliza núcleos **Xtensa LX6** (en las versiones más comunes), y puede venir en configuración de **un solo núcleo o doble núcleo**, funcionando normalmente entre **160 MHz y 240 MHz**.
- Cuando trae dos núcleos, se pueden repartir tareas: por ejemplo, un núcleo puede encargarse de la conexión Wi-Fi mientras el otro ejecuta la lógica del proyecto, evitando que las tareas de red "trababan" el programa principal.
- Incluye además un **coprocesador de ultra bajo consumo (ULP)**, capaz de seguir funcionando y monitoreando sensores incluso cuando el chip principal está en modo de sueño profundo, lo cual es clave para proyectos que dependen de batería.
### 2.2 Memoria
 
- Cuenta con **SRAM interna** (normalmente 520 KB) para procesar datos en tiempo real.
- Dispone de memoria **RTC** (algunos KB divididos en "rápida" y "lenta") que conserva datos incluso durante el modo *deep sleep*, útil para recordar variables entre ciclos de bajo consumo.
- La memoria de programa (Flash) no viene integrada en el chip en sí, sino como un componente externo soldado en el módulo (por ejemplo, 4 MB en los módulos WROOM más comunes), donde se guarda el firmware.
### 2.3 Conectividad inalámbrica
 
- **Wi-Fi 802.11 b/g/n**, que le permite conectarse a redes domésticas normales y comunicarse con servidores o servicios en la nube.
- **Bluetooth Classic y Bluetooth Low Energy (BLE)**, ideal para conectar sensores o dispositivos móviles con bajo consumo energético.
### 2.4 Periféricos integrados
 
Aquí es donde el ESP32 realmente se luce, porque no se queda solo en "procesar y conectar a internet": trae una cantidad enorme de periféricos de hardware listos para usar, como interfaces de comunicación (SPI, I2C, UART, CAN), conversores analógico-digital y digital-analógico, controladores PWM, sensores táctiles capacitivos, e incluso interfaz para conectar tarjetas SD. De estos hablaremos con más detalle en la siguiente sección.
 
Una particularidad importante de su arquitectura es la **matriz de multiplexación de pines (GPIO Matrix)**: casi cualquier función interna (I2C, SPI, PWM, UART, etc.) puede asignarse por software a casi cualquier pin físico, salvo algunas excepciones reservadas (como los pines conectados a la memoria Flash interna o los llamados "pines de strapping", que intervienen en el proceso de arranque y conviene evitar usar como entradas/salidas normales).
 
---
 
## 3. Características, Conexiones y Pines
 
### 3.1 Pines GPIO (entrada/salida de propósito general)
 
El ESP32 ofrece hasta **34 pines GPIO** programables (el número real disponible depende del módulo específico, ya que algunos están reservados internamente para la memoria flash). Cada uno puede configurarse como entrada o salida digital, y muchos admiten resistencias internas de *pull-up* o *pull-down*, lo que evita tener que añadir resistencias externas en varios casos.
 
> **Importante:** los pines GPIO trabajan a un nivel lógico de **3.3V**, no de 5V. Si necesitas conectar un sensor o módulo que trabaje a 5V, es necesario usar un conversor de nivel lógico para no dañar la placa.
 
### 3.2 Conversores ADC (Analógico a Digital)
 
- El ESP32 incluye conversores **ADC SAR de 12 bits**, distribuidos en dos bloques (ADC1 y ADC2), con hasta 18 canales en total.
- Al ser de 12 bits, cada lectura puede tomar **4096 valores posibles** (de 0 a 4095), lo que permite leer con bastante precisión sensores analógicos como potenciómetros, sensores de luz o de temperatura.
- Un detalle que conviene tener en cuenta en la práctica: **el ADC2 no puede usarse mientras el Wi-Fi está activo**, porque ambos comparten recursos internos. Por eso, en proyectos que usan conectividad Wi-Fi, se recomienda apoyarse solo en los canales de ADC1.
### 3.3 Conversor DAC (Digital a Analógico)
 
- Cuenta con **2 canales DAC de 8 bits**, ubicados en los pines GPIO25 y GPIO26.
- Permiten generar una señal de voltaje analógico real (no solo una simulación mediante PWM), lo cual es útil para aplicaciones como generación de audio simple, tonos, o niveles de referencia de voltaje.
### 3.4 PWM (Modulación por Ancho de Pulso)
 
- El módulo **LEDC** del ESP32 permite generar señales PWM de alta resolución en prácticamente cualquier pin GPIO, gracias a la matriz de multiplexación.
- Se usa comúnmente para controlar el brillo de LEDs, la velocidad de motores mediante drivers, o el ángulo de servomotores.
- Adicionalmente, el ESP32 incluye unidades **MCPWM** dedicadas específicamente al control de motores, con salidas complementarias pensadas para ese uso.
### 3.5 Otras interfaces de comunicación
 
| Interfaz | Función principal |
|---|---|
| **I2C** | Comunicación serie con sensores y pantallas usando solo 2 cables |
| **SPI** | Comunicación de alta velocidad, usada para pantallas, memorias SD, etc. |
| **UART** | Comunicación serie clásica, útil para depuración o módulos GPS/GSM |
| **CAN** | Comunicación robusta típica en aplicaciones automotrices |
| **I2S** | Transmisión de datos de audio digital |
| **Touch (táctil)** | Hasta 10 pines capacitivos para crear botones sin componentes extra |
 
Todo esto convierte al ESP32 en un componente extremadamente versátil: en una sola placa de pocos dólares se concentra lo que antes requería varios módulos separados.
 
---
 
## 4. Programar el ESP32: ¿C o MicroPython?
 
Una de las grandes decisiones al empezar un proyecto con ESP32 es con qué lenguaje programarlo. Las dos opciones más comunes son **C/C++** (a través del framework Arduino o del ESP-IDF oficial de Espressif) y **MicroPython** (una versión de Python adaptada para microcontroladores). Ninguna es "mejor" de forma absoluta; todo depende de qué está buscando quien desarrolla el proyecto.
 
### 4.1 Programar en C
 
**Ventajas:**
- Mayor **rendimiento y velocidad de ejecución**, al tratarse de un lenguaje compilado que se ejecuta muy cerca del hardware.
- **Menor consumo de memoria RAM y Flash**, lo cual es clave en proyectos donde los recursos son limitados o se necesita optimizar al máximo.
- Acceso más directo y detallado a los periféricos internos del chip (temporizadores, interrupciones, registros), lo que da mucho más control sobre el comportamiento exacto del hardware.
- Es el lenguaje "nativo" del ESP-IDF, el framework oficial de Espressif, por lo que suele tener mejor soporte, documentación más completa y actualizaciones más rápidas frente a nuevas funciones del chip.
**Desventajas:**
- Curva de aprendizaje más pronunciada, especialmente para quienes recién empiezan en programación o vienen de lenguajes más "amigables".
- El proceso de desarrollo suele ser más lento: hay que compilar el código antes de subirlo, lo cual alarga el ciclo de prueba y error.
- La gestión manual de memoria y la sintaxis más estricta hacen que sea más fácil cometer errores difíciles de depurar (como fugas de memoria o punteros mal usados).
### 4.2 Programar en MicroPython
 
**Ventajas:**
- Sintaxis mucho más **sencilla y legible**, ideal para prototipos rápidos, fines educativos o para quienes están comenzando en la electrónica y programación.
- No requiere compilación: el código se puede probar casi al instante, incluso línea por línea desde una consola interactiva (REPL), lo que agiliza muchísimo las pruebas.
- Reduce la cantidad de código necesario para tareas comunes, ya que trae muchas funciones y librerías ya integradas.
**Desventajas:**
- **Rendimiento más bajo** comparado con C, al ser un lenguaje interpretado y no compilado directamente a código máquina.
- Consume **más memoria RAM**, lo que puede ser un problema en proyectos que ya están al límite de los recursos del chip.
- Menor control de bajo nivel sobre el hardware: algunas funciones muy específicas del chip pueden no estar disponibles o tardar más en implementarse en comparación con el ESP-IDF en C.
- La comunidad y documentación, aunque activa, es más pequeña que la de C/Arduino, por lo que a veces es más difícil encontrar soluciones a problemas puntuales.
### 4.3 ¿Cuál elegir?
 
En términos generales, **C conviene** cuando el proyecto necesita máximo rendimiento, bajo consumo de recursos, o control fino sobre el hardware (por ejemplo, productos comerciales o sistemas críticos en tiempo real). **MicroPython conviene** cuando la prioridad es la velocidad de desarrollo, el aprendizaje o la creación rápida de prototipos, donde no es tan crítico exprimir cada kilobyte de memoria disponible.
 
---
  
## Referencias

 - Espressif Systems — *ESP32 Series Datasheet*: https://documentation.espressif.com/esp32_datasheet_en.html
- Espressif Systems — *Documentos técnicos* (Technical Reference Manual, Hardware Design Guidelines, etc.): https://www.espressif.com/en/support/documents/technical-documents
- Espressif Systems — *ESP-IDF Programming Guide*: https://docs.espressif.com/projects/esp-idf/en/latest/esp32/
- Espressif Systems — *ESP32-WROOM-32 Datasheet* (módulo de la placa de desarrollo): https://www.espressif.com/sites/default/files/documentation/esp32-wroom-32_datasheet_en.pdf
- MicroPython — *ESP32 Quick Reference*: https://docs.micropython.org/en/latest/esp32/quickref.html

 
