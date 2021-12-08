![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diseno_software/portada.png)

## Introducción
Una vez completado la etapa de creación y diseño hardware, el último paso es dar inteligencia al robot, es decir, diseñar su software. Para ello, hemos empleado la herramienta [**Icestudio**](https://github.com/FPGAwars/icestudio) que nos permite programar mediante **bloques** sobre la FPGA, a un nivel cercano al hardware, con la diferencia de que es muy **visual** y **fácil** de usar.  
Existen muchas colecciones de bloques o herramientas para Icestudio que abstraen la dificultad del desarrollo de ciertas actividades a bajo nivel, como puede ser la implementación de timers, puertas lógicas, multiplexores, contadores, movimiento de servo-motores, etc. En nuestro **robot arácnido**, hemos usado la [**Colección JEDI**](https://github.com/FPGAwars/Collection-Jedi) que nos ha permitido controlar micro-servos sg-90 y timers de manera sencilla.

## Movimiento de Micro-Servos SG-90
La herramienta de la Colección Jedi para el control de los micro servos se llama **ServoBit-90-Tower-Pro-SG90**, para acceder a ella, cargue la colección Jedi (debe instalarla antes), sobre el menú acceda a **Varios-2**->**Servos**->**TowerPro-SG90**->**Servobit**.  

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diseno_software/herramienta-servo-sg90.gif)

El funcionamiento del bloque es la siguiente:
* El Servo admite 3 entradas: La **entrada lógica**, **P1** y **P0**
* La **Entrada lógica** es el valor de bit que recibirá el Servo, es decir, un 1 o un 0. Puede ser la pulsación de una tecla, el resultado de una operación booleana, de una de las salidas de un demultiplexor, etc.
* **P1** corresponde a la posición que alcanzará el Servo cuando reciba un **1 lógico**
* **P0** corresponde a la posición que alcanzará el Servo cuando reciba un **0 lógico**
* Los valores que admitirán P1 y P0 corresponde al tiempo de **ancho de pulso** medido en **micro-segundos**

Si hacemos **doble click** en el bloque veremos más detalladamente su **funcionamiento interno**:  

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diseno_software/inspeccion-bloque-servo-sg90.png)

### Ejemplo
Para ello, nos crearemos un miniprograma en **Icestudio**. Queremos que el servo se mueva 90 grados cuando pulsemos el botón _sw1_ y vuelva a su posición inicial cuando lo soltemos. Entonces para saber cuantos microsegundos de ancho de pulso necesitamos usaremos una regla de 3 para el rango [500-2350] microsegundos siendo [0-180] sus grados alcanzables en los extremos. Con un ángulo de 90, es fácil, hay que determinar la mitad del rango [500-2350], es decir 1425.
El programa en icestudio quedaría así:  

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diseno_software/movimiento-micro-servo-sg-90.png)

El resultado sobre la FPGA sería el siguiente:

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diseno_software/video-micro-servo-sg90.gif)

Sencillo, ¿verdad?. Esta es la técnica que hemos usado para mover los 12 servos de los que consta nuestra araña robótica. Mas adelante, mostraremos como realizar movimientos de patas secuencial usando este bloque que nos proporciona la Colección Jedi.

## Timers
Nuestro robot es un **cuadrúpedo** (4 patas) y queremos que se desplace por su entorno, pero a partir de aquí, nos surge un problema: **la coordinación de patas**. En un robot diferencial, no tenemos ese problema, puesto que las ruedas giran al mismo tiempo aunque sus revoluciones sean distintas dependiendo del ángulo de giro que se quiere aplicar, sin embargo, cuando hablamos de un robot con patas, queremos que al desplazarse se mueva de manera coordinada, es decir, moviendo primero una pata, después la otra, etc. Entonces para ello, tenemos que aplicar timers, con la finalidad de controlar los servos de manera secuencial.

El enfoque es parecido a una **Máquina de Estados**. Empezamos en el primer estado (movimiento de la primera pata), cuando termina, transitamos al siguiente estado (movimiento de la segunda pata), etc.  
¿Cómo aplicamos los **timers**? Afortunadamente, la **Colección Jedi** nos proporciona varios bloques dedicados a Timers que nos abstraen de la complejidad interna (uso de hercios, reloj del sistema, etc). El bloque Timer que hemos usado para nuestro robot ha sido **timer-msec**. Para usarla, cargue la colleción Jedi si no la tiene y sobre el menú acceda a **Varios-2**->**Timers**->**timer-msec**

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diseno_software/herramienta-timer-msec.gif)

El funcionamiento del bloque es el siguiente:
* El timer-msec admite 2 entradas y tiene 2 salidas (p y tic)
* Una de las entradas es el **arranque del Temporizador**. Se activará cuando reciba un 1 lógico.
* Otra de las entradas es el tiempo de espera que estará el Temporizador actuando.
* La **salida p** es el ancho de pulso del temporizador. Emitirá un 1 lógico mientras dure la espera indicada por el programador.
* La **salida tic** emitirá un 1 lógico en el flanco de bajada del temporizador. En otras palabras, cuando termine el tiempo de espera, dicha salida se pondrá a 1.

Si hacemos **doble click** en el bloque veremos más detalladamente su **funcionamiento interno**

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diseno_software/inspeccion-bloque-timer-msec.png)

### Ejemplo
Para el uso de timers necesario para el movimiento de las patas, hemos creado previamente un programa de prueba, consistente en el encendido de los Leds 0-3-7 de manera repetitiva usando timers de 400 milisegundos. Aqui se nos plantea 2 subobjetivos que tendremos en cuenta y debemos resolver:
#### Bucle Infinito
La idea es que se enciendan los leds 0-3-7 de manera secuencial y repetitiva. El bucle while-true que conocemos de los lenguajes de programación nos permite ejecutar sentencias de código de manera repetitiva e infinita. Pero, ¿como hacemos eso en el hardware?. Como dijimos anteriormente, en el Timer de icestudio se emite un **tic** siempre que termina el temporizador, de modo que esa salida nos servirá para **realimentar** el primer timer del primer led. Es decir, crearemos un bucle con los timers.
#### Activación del primer Timer.
Para la activación del primer timer necesitamos introducir un 1 lógico por la entrada "Arranque de Temporizador" cuando presionemos el botón SW1 de la FPGA. También, debe recibir un 1 del último timer, ya que lo que queremos es un bucle infinito. Por tanto, la mejor manera es unir la entrada del botón y la salida del último timer con una puerta lógica OR.

El programa en icestudio quedaría así:

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diseno_software/encendido-leds-timers.png)

El resultado sobre la FPGA sería el siguiente:

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diseno_software/video-timers-leds.gif)


## Movimiento de patas
Una vez aprendido qué herramientas usar para mover los servos y poner timers, ya seremos capaces de mover todas las patas.
Debido a la gran cantidad de servos que posee nuestro robot, hemos hecho un dibujo de la planta de la araña con la enumeración de los motores para saber que servos mover y cuales no.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diseno_software/enumeracion-servos.png)

La idea del **desplazamiento** consiste en mover hacia delante primero las patas delanteras y después las traseras, todas de manera secuencial, y en el paso final, rotar todas las articulaciones de la base con las coxas para generar el desplazamiento del cuerpo sobre el plano XY.

Para abordar este objetivo, primero debemos ser capaces de mover la primera pata.
### Movimiento de 1 pata.
Tomando como guía el apartado [**Movimiento de Micro Servos SG90**](https://github.com/jmrtzma/Mecatronica-proyecto/wiki/Dise%C3%B1o-software#movimiento-de-micro-servos-sg-90), tenemos que mover 3 servos a los que hemos llamado SERVO D0, SERVO D1 y SERVO D2, debido a su colocación en la FPGA. Para ello, tenemos que idear una máquina de estados (estados IDLE, 0, 1, y 2):
* En el **estado IDLE**, no moveremos nada,
* En el **estado 0**, moveremos el servo d0 (pata apoyo) y d1 (coxa-rodilla) para levantar la pata.
* En el **estado 1**, moveremos el servo d2 (base-coxa) para generar una rotación en Z.
* En el **estado 2**, moveremos los servos d0 (pata apoyo) y d1 (coxa-rodilla) para bajar la pata.
* En el **estado 3** - **retorno a IDLE** moveremos de nuevo el servo d2 (base-coxa) para recuperar. Cuando probemos con más patas, esta rotación solo ocurrirá en el último estado. Lo llamaremos, **estado de recuperación**. En realidad es el punto de retorno de nuestro bucle infinito que es "caminar".
Como podréis imaginar, son varios detalles a tener en cuenta. Para la secuencia de los estados hemos usado timers de esta manera:

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diseno_software/secuencia-estados.png)

El pistoletazo de salida de nuestra máquina de estados lo determina la pulsación del botón SW1 que manda un 1 lógico al demultiplexor para su activación. Una vez que comienza el bucle, en el primer temporizador no hacemos nada (IDLE) y en los restantes aplicamos los estados. La etiqueta **restart** es lo que llamaríamos el estado de transición número 3 hacia el estado inactivo. Cada transición se realiza mediante la salida **tic** de cada timer, que manda un solo bit a 1 a la entrada del siguiente cuando termina el contador.

El siguiente paso es atribuir a cada Servo los estados en los que son los protagonistas del movimiento. Por ejemplo, el servo D0 tendrá que alcanzar la posición marcada por P1 cuando esté en el **estado 0** o en el **estado 1**. Para estas relaciones hemos usado **puertas lógicas OR**. El resultado aplicado a los 3 servos es el siguiente:

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diseno_software/estados-servos-pata-1.png)

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diseno_software/video-movimiento-1-pata.gif)

### Movimiento de 2 o más patas
A medida que queremos mover más patas más difícil es el diseño, ya que tendremos más estados a tener en cuenta. Es importante indicar lo siguiente: Los Servos de Rotación que unen la base con las coxas tienen la desventaja de que tienen que aguantar su posición de avance hasta que finalicen todos los estados para que en el último (**estado de recuperación** - etiqueta **restart**) todos los servos de la base se muevan para desplazar el cuerpo. Por tanto, en los primeros servos de rotación se acumulará un árbol de puertas lógicas **OR** con estados. Esa es una desventaja que hace difícil programar la acción de caminar. Pero, obtendremos el movimiento deseado

En el programa de icestudio [**_pata-1-2-3-4.ice_**](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/src/programas/pata-1-2-3-4.ice) podréis ver el desarrollo de la acción "Caminar" de nuestro SpiderBot.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diseno_software/video-movimiento-4-patas.gif)

## Música
Una de las cualidades de nuestro robot es que es capaz de reproducir música con un zumbador mientras se mueve. Una de las ventajas que nos proporciona el hardware en comparación con el software que nosotros como programadores conocemos (lenguajes C++, Python, etc) es la **concurrencia**. Con Hardware, todo actúa al mismo tiempo, sin embargo, con el software las instrucciones se ejecutan de manera secuencial y la concurrencia no es más que una ilusión que nos genera el procesador. En este caso, al operar directamente con la FPGA, pensamos en la idea de aportar música al robot a través de su pin número 13.

Para ello, hemos usado la herramienta **MusicPlayer** (sacada del programa [_SampleMusicPlayer.ice_](https://github.com/FPGAwars/icestudio-blocks/tree/master/examples)) creado por **Josep Montoliu i Sanahuja**.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diseno_software/music-player.png)

El funcionamiento es el siguiente:
* El bloque admite 2 entradas y 2 salidas
* La **entrada Len1T** nos sirve para indiciar los hercios por pulso de tiempo (pulso de negra)
* En la **entrada Song** le asignamos una canción dada en binario. Cada línea que introduzcamos puede ser una nota musical o un silencio
  * Los 3 primeros bits corresponden a la duración (000 - redonda, 001 - blanca, 010 - negra, 011 - corchea)
  * Los 5 siguientes bits corresponden a la nota (00000 - silencio, 00001 - DO en Tercera, 11110 - FA en Quinta)
* La **salida LEDS** está dedicada a representar en binario las notas sobre los leds de la FPGA
* La **salida Speaker** devuelve el valor PWM de la nota actual. Esta salida la conectamos al pin donde se encuentra conectado nuestro zumbador (pin 13) para producir sonido.

Para nuestro robot hemos querido meter la Marcha Imperial de Star Wars. Queremos que la música suene cuando el usuario pulse el botón SW2 y deje de sonar cuando vuelva a darle. Para ello hemos usado un bloque "Counter" Binario de tal manera que siempre que reciba un 1 lógico, la salida del bloque va rotando entre 0 y 1 provocando el cese o reanudación del sonido. Posteriormente, hemos pasado la canción entera (del pentagrama) a binario (8 bits por nota).  
El programa en Icestudio queda así:

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diseno_software/marcha-imperial-music-player.png)

Tal y como mostramos en el siguiente vídeo, la idea es que mientras nuestro robot mueva las patas suene la Marcha Imperial de Star Wars:

[![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diseno_software/youtube-spider-bot-idea-principal.png)](https://youtu.be/z6lPO9jfj6E)

## Y entonces, quiso andar...
#### Error cometido.
La araña al final no consiguió andar como esperábamos. El problema se debía a 2 factores:
* Hicimos muy grande el cuerpo y sin darnos cuenta, a pesar de ser piezas impresas en 3D, aumentamos mucho el peso que podían soportar los motores. Por lo tanto, cuando queríamos mover una pata, la araña se caía.
* A la FPGA le costaba dar alimentación a los 12 motores. Dependíamos de un cargador externo que alimentara a la placa con 5 Voltios y 2 Amperios. Aún así, la potencia ha resultado ser muy escasa. Con cualquier esfuerzo adicional, el robot dejaba de moverse.

En el siguiente video, podréis ver el intento de nuestro robot por andar:

[![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diseno_software/youtube-spider-bot.png)](https://youtu.be/2VF9EY3oTk4)

**SPIDERBOT 1.0**
Esta es la primera versión de SPIDER-BOT, nuestra primera toma de contacto con un robot de 4 patas. A pesar de habernos equivocado al final, no todo ha sido en vano, se trata de un proyecto de Makers, un proyecto de Software Libre y como no, contamos con la esperanza de que algún día, esta wiki sirva de inspiración y de ayuda para aquel con las ganas y motivaciones suficientes para sacar adelante SPIDER BOT 2.0

**¡Muchas Gracias!**

## Autores
* Carlos Caminero ([Carlosalpha1](https://github.com/Carlosalpha1))
* Javier Martínez ([jmrtzma](https://github.com/jmrtzma))
