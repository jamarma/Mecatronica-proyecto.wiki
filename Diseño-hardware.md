![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_hardware/portada.png)

## Introducción
El diseño 3D de las piezas del robot y su impresión no lo es todo, necesitamos añadir diferentes componentes hardware a nuestro SpiderBot para culminar de darle vida. En esta página te vamos a informar sobre cada uno de esos componentes que hemos usado. Además al final de la página encontrarás un apartado con el [montaje]() completo.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_hardware/materiales.png)

## FPGA Alhambra II

Este será el corazón de SpiderBot. Es una FPGA open source, más concretamente la [FPGA Alhambra II](https://github.com/FPGAwars/Alhambra-II-FPGA).

### ¿Por qué hemos elegido esta placa?
Es el motor principal de la asignatura para la que estamos desarrollando este proyecto. Se nos proporcionó dicha FPGA y además una amplia [documentación](https://github.com/myTeachingURJC/Mecatronica/wiki/L5:-Dise%C3%B1o-digital.-FPGAs-Libres.-Icestudio) sobre cómo programarla con [icestudio](https://github.com/FPGAwars/icestudio). Además nos brinda 20 pines directamente embebidos, cosa que por ejemplo un **Arduino** o una **Raspberry Pi** no lo hace.

**La elección de la placa era libre**, pero viendo las ventajas que nos proporcionaba frente a las demás entonces decidimos seleccionarla. También cabe recalcar que uno de los retos que nos pusimos para el proyecto era "programar" a SpiderBot sin la ayuda de **ningún procesador**, entonces ya la decisión por la **FPGA** estaba más que clara.

### ¿Cuáles son sus características?
Toda la documentación completa la encontrarás [aquí](https://github.com/FPGAwars/Alhambra-II-FPGA), estas son las más generales:
* Hardware libre
* Compatible con código abierto e [icestudio](https://github.com/FPGAwars/icestudio)
* El dispositivo USB FTDI 2232H permite la programación de la FPGA y la interfaz UART en un PC
* Interruptor electrónico de ON/OFF
* 8 LEDs para su uso
* 2 botones para su uso
* 32 Mb de memoria flash para flujos de hasta 30 bits
* 20 pines de entrada/salida 3.3V (tolerancia 5V)
* Todos los pines de entrada/salida incluyen resistencias en serie de 200 ohms
* Oscilador MEMS de 12 MHZ
* Botón de reset
* Fuente de alimentación USB, dos conectores (hasta 4.8 A)

![](https://github.com/FPGAwars/Alhambra-II-FPGA/blob/master/doc/pinout/Alhambra%20II%20V1.0A%20-%20Pinout_v1.0_rev%202%20-%20150%20dpi.png)

## Micro-servo SG90

Estos serán los motores que proporcionen el **movimiento** a las patas de **SpiderBot**. Usaremos un total de **12 micro-servos SG90**, 3 en cada pata para asegurarnos una buena movilidad.

### ¿Por qué hemos elegido estos motores?

* En **primer lugar** analizamos lo que queríamos hacer: necesitamos mover las distintas prolongaciones de la pata unos determinados grados. Por lo tanto teníamos que usar **servomotores**.
* En **segundo lugar** ya sabéis que nos propusimos construir un robot de **bajo coste**, por lo tanto los servomotores no debían ser muy caros. Estos mencionados anteriormente son los que mejor relación **calidad-precio** tenían de todos los que encontramos.
* En **tercer lugar** os podéis imaginar que nuestro robot no iba a ser muy grande (al ser uno de bajo coste) y entonces necesitábamos unos servomotores que fueran **acorde a su tamaño**.

Juntando todas esas necesidades, los servomotores perfectos para **SpiderBot** claramente terminaron siendo los **micro-servos SG90**.

### ¿Cuáles son sus características?
* **Rango del ancho de pulso**: 900 a 2100 us
* **Ángulo límite**: 120º
* **Ancho de banda muerto**: 10 us
* **Posición de parada**: 1500 us
* **Longitud del cable**: 20 cm
* **Peso**: 9g

El micro-servo admite voltajes de entre **4.8 V y 6.0 V**, a continuación se puede ver una comparativa de su funcionamiento dependiendo del voltaje proporcionado.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_hardware/tabla_servo.png)

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_hardware/medidas_servo.png)

### Calibración
Una vez que uno compra unos servos o tiene que reutilizar uno ya usado, debe calibrarlos ya que el rotor no esta posicionado de la misma forma que el rotor de otro servo, lo que nos puede generar problemas a la hora de igualar los ángulos de las patas.
Para ello, hicimos un programa en **icestudio** para la [**calibración**](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/src/programas/calibracion.ice):

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_hardware/calibraci%C3%B3n_motores.png)

En la sección [**_diseño software_**](https://github.com/jmrtzma/Mecatronica-proyecto/wiki/Dise%C3%B1o-software) veremos el funcionamiento de este bloque en icestudio. Básicamente lo que estamos haciendo es fijar a 90 grados el rotor tanto si recibe un 1 como si recibe un 0 lógico. Una vez que hayamos calibrado todos los motores estaremos listos para insertarlos en las patas de la araña.

## Tornillería

Los tornillos y tuercas que hemos utilizado para el montaje de **SpiderBot** son:
* **32 tornillos** rosca chapa de 2x5 mm
* **5 tornillos** de 4x35 mm con sus respectivas **5 tuercas**

## Montaje de SpiderBot
Si has llegado hasta aquí es que quieres saber (una vez que tienes las [piezas impresas](https://github.com/jmrtzma/Mecatronica-proyecto/wiki/Dise%C3%B1o-e-Impresi%C3%B3n-3D) y todos los componentes hardware descritos anteriormente) cómo puedes **montar** tu propio **SpiderBot**. Pues bien, quédate que en este apartado te lo vamos a desvelar todo.

### Montaje de la pata apoyo
**Materiales necesarios:**
* 1 pata apoyo impresa
* 4 tornillos rosca chapa de 2x5mm
* 1 micro-servo SG90
* 1 unión para articulación

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_hardware/despiece_pata_apoyo.png)

### Montaje de la coxa
**Materiales necesarios:**
* 1 coxa impresa
* 4 tornillos rosca chapa de 2x5mm
* 1 micro-servo SG90
* 1 unión para articulación

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_hardware/despiece_coxa.png)

### Montaje pata completa
**Materiales necesarios:**
* 1 pata apoyo montada
* 1 rodilla impresa
* 1 coxa montada

Gracias a su diseño, una vez que has **montado** todos los componentes descritos anteriormente, únicamente tienes que **encajar** unas piezas con otras para obtener una pata de **SpiderBot** completa.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_hardware/pata_completa_real.png)

### Montaje base superior
**Materiales necesarios:**
* 1 base superior impresa
* 4 micro-servo SG90
* 8 tornillos rosca chapa de 2x5mm

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_hardware/despiece_base_arriba.png)

### Motaje base completa
**Materiales necesarios:**
* 1 base superior montada
* 1 base inferior impresa
* 5 tornillos e 4x35 mm con sus respectivas 5 tuercas
* 4 coxas o 4 patas completas

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_hardware/despiece_base_completa.png)

Llegados a este punto sólo quedaría **acoplar** el resultante de las **patas** a las **coxas** ya incrustadas en la base. O en caso de que se hayan montado las **patas** primero, puedes unirlas directamente a la base tal como se ve en el **despiece anterior** (pero con la **pata completa** en vez de sólo la **coxa**).

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_hardware/ara%C3%B1a_completa_1.jpg)

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_hardware/ara%C3%B1a_completa_2.jpg)

## Autores
* Carlos Caminero ([Carlosalpha1](https://github.com/Carlosalpha1))
* Javier Martínez ([jmrtzma](https://github.com/jamarma))