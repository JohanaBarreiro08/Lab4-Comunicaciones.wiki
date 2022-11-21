# Conceptos teoricos

## IoT
El internet de las cosas se trata de todos los objetos que tenemos a nuestro alcance dia a dia, los cuales mediante circuitos integrados y sensores podrán recolectar información que podrá ser intercambiada entre los propios dispositivos inteligentes o en algún servidor en internet el cual tendrá la función de analizar los datos para posteriormente optimizar los recursos y tomar acciones. Existen tres elementos prioritarios en IoT: la tecnologia embebida, laconectividad y los datos, estos tres factores hacen que hace que las características mas iportentes del IoT la inteligencia y la versatilidad surjan de forma natural. a inteligencia en el IoT surge directamente de los Datos, de su tratamiento, análisis y aplicación de técnicas de Inteligencia Artificial, principalmente Machine Learning y Deep Learning. Esto ha permitido a los sistemas IoT aprender de su entorno y tomar decisiones (o facilitar a terceros esta toma de decisiones). Por otro lado, la versatilidad surge: i) de la Tecnología Embebida debido a la gran variedad de tecnología y dispositivos existentes, ii) de la Conectividad por el hecho de que permite la comunicación entre dispositivos muy diferentes, y iii) de los Datos ya que estos le proporcionan una visión y comprensión de su entrono permitiendo que el sistema IoT se adapte a él. [10]

![](https://github.com/JohanaBarreiro08/Lab4-Comunicaciones/blob/main/IoT.png)

## Modulo RFID
La RFID es un sistema de identificación de productos que puede parecer similar al código de barras tradicional pero cuenta con grandes ventajas. A diferencia del código de barras, que utiliza la imagen para identificar una etiqueta colocada en un producto, la RFID utiliza las ondas de radio para comunicarse con un microchip, estos cuentan con una gran capacidad de almacenamiento de datos, por lo que permitirán guardar mucha más información que las etiquetas de código de barras tradicional. Su tecnología hace que sean muy difíciles de duplicar lo que aumenta su seguridad y además, permiten realizar la lectura de forma prácticamente instantánea, a distancia y sin necesidad de línea de visión.\\
Sumado a lo anterior la tecnología RFID permite identificar y transmitir la información sobre varios objetos a la vez, todo esto la convierte en una tecnologia muy opcionada para el uso industrial y cotidiano en la actualidad, la podemos ver presente en entornos como logistica y control de inventarios, hospitales, tarjetas de credito, ingreso electronico, ganaderia y comercio en general. Ademas este es muy utilizado par el manejo de inventarios pues al pasar la mercancía, la antena detecta el Tag o la etiqueta inteligente y emite una señal al lector, que es quien valida la información contenida en la etiqueta. El lector, a su vez, envía la información al sistema central del cliente, donde se actualizan los datos al momento. [5]

![](https://github.com/JohanaBarreiro08/Lab4-Comunicaciones/blob/main/RFID.jpg)

## Protocolo SPI
La Serial Peripheral Interface , es un protocolo de comunicación común en los sistemas de microcontroladores. Los sensores, las pantallas de cristal líquido y las tarjetas de memoria son ejemplos de dispositivos que utilizan SPI. Es más rápido que UART e I2C, otras ventajas son que el pulso del reloj dicta el flujo de datos y no necesita definir la velocidad de transmisión SPI. SPI utiliza un esquema maestro-esclavo y opera en comunicación bidireccional simultánea. Solo es posible un dispositivo maestro y la cantidad de esclavos, en general, depende de la cantidad de pines Slave Select (SS) en el dispositivo maestro.

![](https://github.com/JohanaBarreiro08/Lab4-Comunicaciones/blob/main/SPI%20(1).png)
    
El canal SPI fue diseñado para aplicaciones de trasmisión de datos a velocidades altas (10 Mbps) y distancias cortas, del orden de 10 a 20 cms, ó bien dentro de un mismo PCB (circuito impreso), entre 2 circuitos integrados como podrían ser un  microcontrolador y otro dispositivo, por ejemplo, un circuito integrado con la función RFID. Las señales de trasmisión de datos y control del canal SPI, usan niveles de voltaje TTL ó bien 3.3 volts, dependiendo de la tecnología de fabricación del dispositivo.  en lo que se refiere a la comunicación SPI, los datos se transfieren siempre en ambas direcciones. Corresponde a los dispositivos maestro y esclavo saber si un byte recibido contiene información útil o no. [6-7]

## Protocolo USSD
A la hora de realizar o crear un programa con el protocolo USSD existen varias alternativas, sin embargo una de las más solicitadas es por medio de el módulo de arduino GSM/GPRS con una sim para la comunicación por medio de telefonía móvil. Con este módulo es posible enviar y recibir mensajes SMS, realizar llamadas de voz y conectarse a una red de internet TCP IP.[19] GSM es el sistema de comunicación que utilizan los teléfonos y es un estándar en Europa, su primera función es realizar llamadas de voz, sin embargo este protocolo permite enviar datos por mensaje de texto (SMS) o internet a una velocidad muy baja. El GPRS es una extensión de GSM pero este se encarga en ofrecer un servicio mejorado para la transmisión de datos, ya que el GMS por si solo lo hace muy lento, esta transmisión de datos mejora sobre todo en la parte de la conexión internet, pues la velocidad de transmisión de datos llega a los 171 kb/s mientras que la velocidad de transmisión del GMS es solo de 9 kb/s. Por tal motivo este módulo es una gran alternativa a la hora de realizar este tipo de protocolos de comunicación, ya que con las características que este presenta puede convertir un arduino en  un celular. su precio va desde los 30.000 COP hasta más de 100.000 COP. [8]

![](https://github.com/JohanaBarreiro08/Lab4-Comunicaciones/blob/main/tarjeta-gps-gprs-sim900.png)

Si bien el modulo de arduino GSM/GPRS es muy completo, existen alternativas mucho más económicas, como es el caso de Node-RED el cual es un entorno de programación por medio de flujos que se conectan entre sí por nodos, es un programa más que todo visual donde apenas se puede programar, esto hace que cualquier persona pueda crear un programa sin necesidad de estar en el mundo de la programación o la ingeniería.Fue creada en el 2013 por el grupo de tecnologías y servicios de IBM. Node-Red está creada a partir de node js la cual permite programar por medio de javaScript. Actualmente es el mayor entorno de programación de código abierto que existe y está siendo utilizado por grandes empresas por su facilidad a la hora de programar y su versatilidad a la hora de realizar automatizaciones de bots hasta en domótica.[9]

## Protocolo MQTT
"MQTT son las siglas MQ Telemetry Transport, aunque en primer lugar fue conocido como Message Queing Telemetry Transport." (“MQTT: Características e Importancia en el IoT - Murky Robot”) Es un protocolo de comunicación machine-to-machine de tipo message queue. Está basado en la pila TCP/IP como base para la comunicación. En el caso de MQTT cada conexión se mantiene abierta y se “reutiliza” en cada comunicación. MQTT fue creado por el Dr. Andy Stanford-Clark de IBM y Arlen Nipper de Arcom en 1999 como un mecanismo para conectar dispositivos empleados en la industria petrolera.(“¿Qué es MQTT? Su importancia como protocolo IoT - Luis Llamas”). El protocolo MQTT se maneja como un servicio de mensajería entre un maestro y aprendiz, de tal manera que el primero dirige los datos y el siguiente los publica y transmite a infraestructuras de clientes, donde estos se conectan a un servidor central que se le denomina broker. La transmisión de los datos o mensajes (topics) se realiza a través de suscriciones donde el cliente recibirá información únicamente filtrada por la suscripción a la cual se encuentra adscrito. [12]

![](https://github.com/JohanaBarreiro08/Lab4-Comunicaciones/blob/main/mqtt.png)

 La seguridad siempre debe ser un factor importante a considerar en cualquier sistema de comunicación M2M. (“¿Qué es MQTT? Su importancia como protocolo IoT - Luis Llamas”) El protocolo MQTT propone distintas medidas de seguridad que se pueden implementar para proteger los datos que contienen las comunicaciones entre dispositivos, el SLL/TLS puede ser una solución para suplir la necesidad de proteger los datos, pues es una forma de encriptar todos los contenidos que se envían por la comunicación. En muchos casos, la autentificación consiste en una contraseña y usuario. Por último, también es posible configurar el bróker esto para monitorear las conexiones externas o anónimas para proteger los datos del usuario. [12]

## Protocolo HTTP


## Ubidots
La plataforma Ubidots refleja nuestros valores y nuestra cultura. Conozca los principios que guían a nuestro equipo, nuestro desarrollo de productos y nuestro compromiso con el cliente, ayudando a construir juntos nuestro futuro conectado. Creemos que la visión del mundo de los países "desarrollados" frente a los "en desarrollo" está desactualizada. En cambio, hay lugares mágicos, no países, que se convierten en imanes de ideas, capital y talento de todo el mundo, inspirando a equipos con un propósito para construir productos globales que generen riqueza y cambio en las comunidades locales. América Latina es el hogar de muchos de estos lugares, y el crecimiento de Ubidots desde Medellín solo ha fortalecido este espíritu mientras alienta a miles de compañeros emprendedores de IOT a construir negocios de clase mundial sin salir de casa.
![](https://github.com/JohanaBarreiro08/Lab4-Comunicaciones/blob/main/ubi.png)

## Node-Red



# Esquematico
![](https://github.com/JohanaBarreiro08/Lab4-Comunicaciones/blob/main/esquema.jpeg)
## Listado de materiales
* DHT11
* ESP 32
* Arduino uno
* FSR
* CNY
* RFID

Para as medición de temperatura y humedad del ambiente se utilizará el sensor de arduino DHT11, con la finalidad de monitorear el ambiente en el que están las mermeladas y así evitar que estas se vean afectadas o dañadas por cambios bruscos en la temperatura o se puedan llenar de hongos en ambientes muy húmedos. Una de las ventajas de este módulo es que no se verá presente el ruido en las mediciones que este envíe, lo que lo hace una gran alternativa para recolectar datos de humedad y temperatura por su precisión y además por su bajo costo, este sensor cuenta con tres pines, un pin de alimentación el cual recibe de 3.3v a 5v, un pin digital para la transmisión de datos y por último un pin con conexión a tierra. Para la medición de temperatura este sensor varía de 0°C hasta los 50°C y su resolución es de 1°C(8 bits). Por otra parte para las mediciones de humedad su rango va de los de 20% RH a 90% RH con una resolución de 1% RH. [1]

![](https://github.com/JohanaBarreiro08/Lab4-Comunicaciones/blob/main/humedad.png)

Se utilizará el integrado ESP32, el cual integra GPIO, I2C, PWM, 1-Wire y ADC. Este sistema embebido tiene entre sus características principales es que es capaz de conectarse a internet, por lo que es implementada para desarrollar aplicaciones para la IOT, además puede acoplar diferentes sensores y otros dispositivos por sus GPIOs. Cuenta con 17 pines de salida digitales, su voltaje de entrada es de 5v, soporta 2.4 GHz de Wi-Fi y cuenta con un protocolo integrado TCP/IP. [2]

![](https://github.com/JohanaBarreiro08/Lab4-Comunicaciones/blob/main/Esp.png)

Dentro del proyecto se utilizará para capturar todas las mediciones de los sensores y además de eso por medio de conexión Wi-Fi enviar los datos a ubidots.

![](https://github.com/JohanaBarreiro08/Lab4-Comunicaciones/blob/main/rfid.png)

La tecnología RFID o lo que sus siglas significan identificación por radio frecuencia es un dispositivo capaz de identificar objetos por medio de un identificador llamado UID. Esto se genera mediante un campo electromagnético que hace que los electrones se muevan por la antena de la etiqueta y alimenten al chip del lector, cuando se alimenta dicho chip es capaz de enviar los datos almacenados de la antena y enviarlos al lector, estos datos pueden ser tratados por medio de un microcontrolador como un arduino o un ESP. [3]
En el caso del proyecto, se utiliza un módulo RFID para el control de stock, la lectura del chip mostrará un mensaje que fue configurado anteriormente por un arduino y este enviara ese mensaje cada vez que sea leído el chip y será enviado a través de un puerto serial hacia una aplicación en node red para posteriormente visualizarla en telegram. 

![](https://github.com/JohanaBarreiro08/Lab4-Comunicaciones/blob/main/cny.jpg)

El CNY70 es un sensor infrarrojo capaz de identificar colores y superficies, esto por medio de dos diodos donde uno de ellos envía una luz infrarroja y el otro recibe dicha señal de luz, el funcionamiento de este sensor depende mucho de la superficie de los objetos específicamente su capacidad de reflejar la luz, por lo cual es bueno apra identificar colores y superficies, ya que cada color refleja la luz de forma diferente.  [4]
La implementación de este sensor dentro del monitoreo para la fábrica de mermeladas es por el lado de la identificación de colores, pues al momento de detectar un color diferente al de la mermelada va a emitir una alerta debido a que esta podría estar en mal estado.

![](https://github.com/JohanaBarreiro08/Lab4-Comunicaciones/blob/main/peso.jpg)

Se usó un sensor de fuerza de arduino para controlar el peso que tendría cada una de las mermeladas y así llevar un control en el llenado de las mismas, estos sensores son resistivos por lo que funcionan como una resistencia variable por lo que a mayor fuerza menor resistencia, estas lecturas pueden tratarse por medio de un microcontrolador como lo puede ser arduino, es una gran alternativa cuandos e desea conocer la fuerza o presión que ejerce algún objeto puesto que su funcionamiento es sencillo y es muy económico sin olvidar que algunos de estos sensores logran mediciones de hasta 0.5N.  [11]


## Esquema del circuito
![](https://github.com/JohanaBarreiro08/Lab4-Comunicaciones/blob/main/esquema.jpeg)

# Resultados 


# Concluciones
Con este proyecto se logro entregar una aplicación funcional y completa que permita mantener un control y manejo de calidad constante para la fabrica lo que generara ventas y ganancias mas altas para la empresa y favorecerá su escalada a nivel industrial. Además de permitirnos afianzar los conocimientos adquiridos en la materia de comunicaciones sobre los diferentes entornos y protocolos de
comunicación evidenciando como pueden aplicar a pequeña, medina y gran escala. Podemos concluir que en el protocolo HTTP lo mas importante es tener un token, ya que gracias a este es que se genera la comunicación entre una nube (servidor) y un Cliente. Además, este protocolo es de gran ayuda ya que da facilidad en el momento de implementar o usar este tipo de comunicación.  Además se comprobó una vez más la importancia de la conexión a internet entre los dispositivos y el mundo que abre esto para los procesos de comunicación entre diversos dispositivos y plataformas, node red es una muestra de ello, ya que por medio de su sencilla programación por bloques fue posible crear varios bots y tener el monitoreo de la fábrica en tiempo real en el celular.\\

Además se evidencio que para poder generar una óptima comunicación con el protocolo MQTT se debe implementar el token que proporciona la plataforma y de igual forma se debe implementar el APILabel de cada variable a la que se le desea enviar los datos censados lo que se le llamaría como publish, y de igual forma ocurre a la hora de recibir algún dato de la plataforma a lo que se le llama subscribe. En cuanto al protocolo RFID se pudo concluir que si funcionamiento es de fácil acceso y de gran utilidad en el ámbito industrial además de que esta tecnología cuenta con la facilidad de lograr impulsa ampliamente las pequeñas empresas al ser de fácil acceso e implementación, además de esto su versatilidad lo convierte en una alternativa eficaz en los primeros pasos de la automatización industrial convirtiéndose en un gran aliado para este fin. Su sistema de detección al ser de corto alcance pero recibir gran cantidad de datos a la vez es ampliamente utilizado en el caso de control de stock en las empresas para mantener un riguroso conteo de lo que se necesita producir y la materia que se tiene. 
# Referecias
[1] "Cómo utilizar el DHT11 para medir la temperatura y humedad con Arduino". Programar fácil con Arduino. https://programarfacil.com/blog/arduino-blog/sensor-dht11-temperatura-humedad-arduino/ (accedido el 21 de noviembre de 2022).
[2]  "ESP32 Wifi + Bluetooth en un solo lugar". Programar fácil con Arduino. https://programarfacil.com/esp8266/esp32/ (accedido el 21 de noviembre de 2022).
[3] "Lector RFID RC522 control de acceso RFID con Arduino". Programar fácil con Arduino. https://programarfacil.com/blog/arduino-blog/lector-rfid-rc522-con-arduino/ (accedido el 21 de noviembre de 2022).
[4] "Sensor CNY70". Dualtronica. https://dualtronica.com/sensores/78-sensor-cny70.html (accedido el 21 de noviembre de 2022).
ISHIKAWA, K. ¿Qu ́e es el control total de calidad? Bogot ́a: Editorial
Norma, 2003.
https://www.tdx.cat/bitstream/handle/10803/6877/CAPITOL2.pdf
[5] Tecnipesa. Qué es y cómo funciona la tecnología RFID. 2021. [Online]
https://www.tecnipesa.com/blog/69-tecnologia-rfid-que-ventajas-tiene
[6] Prometec. M  ́ODULO GSM/GPRS: LLAMAR Y ENVIAR SMS. 2018.
[Online]
https://www.prometec.net/gprs-llamar-enviar-sms
[7] Valle, L. Introducci ́on a Node-RED y Raspberry Pi con un sistema de
alarma con Arduino.[Online]
https://programarfacil.com/blog/raspberry-pi/
introduccion-node-red-raspberry-pi/#Que es Node-RED
[8]

[9]


[10] Escalante, J. IoT: Qué es, para qué sirve y cómo funciona. 2021. [Online]. 
https://openwebinars.net/blog/iot-que-es-para-que-sirve-y-como-funciona/

[11]"Sensor de Fuerza o Presión MF01 - HETPRO/TUTORIALES". HeTPro-Tutoriales. https://hetpro-store.com/TUTORIALES/sensor-de-fuerza-o-presion-mf01/ (accedido el 21 de noviembre de 2022).

[12] L. Llamas, “¿Qué es mqtt? Su Importancia como protocolo iot,” Luis Llamas, 17-Apr-2019. [Online]. Available: https://www.luisllamas.es/que-es-mqtt-su-importancia-como-protocolo-iot/.