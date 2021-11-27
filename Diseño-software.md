## Introducción
Una vez completado la etapa de creación y diseño hardware, el último paso es dar inteligencia al robot, es decir, diseñar su software. Para ello, hemos empleado la herramienta [**Icestudio**](https://github.com/FPGAwars/icestudio) que nos permite programar mediante **bloques** sobre la FPGA, a un nivel tan cercano al hardware como puede ser Ensamblador, con la diferencia de que es muy **visual** y **fácil** de usar.  
Existen muchas colecciones de bloques o herramientas para Icestudio que abstraen la dificultad del desarrollo de ciertas actividades a bajo nivel, como puede ser la implementación de timers, puertas lógicas, multiplexores, contadores, movimiento de servo-motores, etc. En nuestro **robot arácnido**, hemos usado la [**Colección JEDI**](https://github.com/FPGAwars/Collection-Jedi) que nos ha permitido controlar micro-servos sg-90 y timers de manera sencilla.

## Movimiento de Micro-Servos SG-90
La herramienta de la Colección Jedi para el control de los micro servos se llama **ServoBit-90-Tower-Pro-SG90**, para acceder a ella, cargue la colección Jedi (debe instalarla antes), sobre el menú pinche en **Varios-2**->**Servos**->**TowerPro-SG90**->**Servobit**.  

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diseno_software/herramienta-servo-sg90.gif)

El funcionamiento del bloque es la siguiente:
* El Servo admite 3 entradas: La **entrada lógica**, **P1** y **P0**
* La **Entrada lógica** es el valor de bit que recibirá el Servo, es decir, un 1 o un 0. Puede ser la pulsación de una tecla, el resultado de una operación booleana, de una de las salidas de un demultiplexor, etc.
* **P1** corresponde a la posición que alcanzará el Servo cuando reciba un **1 lógico**
* **P0** corresponde a la posición que alcanzará el Servo cuando reciba un **0 lógico**
* Los valores que admitirán P1 y P0 corresponde al tiempo de **ancho de pulso** medido en **micro-segundos**

Si hacemos doble click en el bloque veremos más detalladamente su **funcionamiento interno**:  

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diseno_software/inspeccion-bloque-servo-sg90.png)

### Ejemplo
Para ello, nos crearemos un miniprograma en **Icestudio**. Queremos que el servo se mueva 90 grados cuando pulsemos el botón _sw1_ y vuelva a su posición inicial cuando lo soltemos. Entonces para saber cuantos microsegundos de ancho de pulso necesitamos usaremos una regla de 3 para el rango [500-2350] microsegundos siendo [0-180] sus grados alcanzables en los extremos. Con un ángulo de 90, es fácil, hay que determinar la mitad del rango [500-2350], es decir 1425.
El programa en icestudio quedaría así:  

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diseno_software/movimiento-micro-servo-sg-90.png)

El resultado sobre la FPGA sería el siguiente:

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diseno_software/video-micro-servo-sg90.gif)

Sencillo, ¿verdad?. Esta es la técnica que hemos usado para mover los 12 servos de los que consta nuestra araña robótica. A continuación mostraremos como realizar movimientos de patas secuencial.