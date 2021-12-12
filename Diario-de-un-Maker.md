![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/portada.png)

## Introducción
¡Hola! Bienvenido a **Diario de un Maker**. Aquí encontrarás una especie de diario personal en el que documentaremos toda nuestra aventura desarrollando a **SpiderBot**. Podrás leer tanto los logros como los problemas que nos vayan surgiendo por el camino.

## Capítulo 1. Nuestros primeros pasos en el diseño 3D.
Es la primera vez que nos adentramos en este mundo, nunca antes habíamos hecho diseños en 3D. Nosotros estamos aprendiendo a diseñar en [FreeCAD](https://www.freecadweb.org/) gracias a la siguiente [documentación](https://github.com/myTeachingURJC/Mecatronica/wiki/L3:-Dise%C3%B1o-3D.-FreeCAD) proporcionada por [Obijuan](https://github.com/Obijuan).

Para no meternos de golpe ya con el desarrollo de las piezas de nuestro **SpiderBot** hemos decidido comenzar diseñando los principales componentes hardware que tendrá nuestro robot (Ultrasonidos, servomotores... etc). De esta manera podremos practicar y además luego nos servirán para completar nuestro diseño 3D.

### ULTRASONIDO HC-SR04

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_1/HC-SR04_3D.png)

### MICRO-SERVO-SG90

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_1/micro-servo-sg90.png)

Las medidas exactas para el modelado perfecto del micro-servo-sg90 se han sacado a través de este [**_enlace_**](https://www.zonahobby.es/inicio/29-micro-servo-towerpro-sg90-analogico.html)

## Capítulo 2. Diseño 3d de las patas de SpiderBot
Una vez conseguido la toma de contacto con FreeCAD, damos un salto y empezamos a diseñar los primeros modelos de los componentes de nuestro Robot (las patas).

Nuestra idea es que las piernas estén compuestas por tres piezas. En primer lugar estaría la cadera, después la rodilla y por último el pie de apoyo.

### PIE DE APOYO

Decidimos comenzar diseñando el pie nombrado anteriormente utilizando el banco de trabajo Sketcher de FreeCAD.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_2/pata-apoyo-sketch.png)

Una vez hecho el boceto en 2D lo extruimos con la herramienta Extrude del banco de trabajo Part y de esta manera conseguimos sin ningún problema la pieza que queríamos. Para completar un poco más el diseño y comprobar que todas las medidas eran correctas decidimos acoplar el servomotor que anteriormente habíamos diseñado en 3D.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_2/pata-apoyo-vista.png)  

El siguiente paso fue realizar algunas modificaciones a la pata como por ejemplo, redondear bordes, o insertar un pico. Como tendremos que acoplar el servo a la pata y conectarla a la siguiente pieza (**rodilla**), necesitaremos crear un soporte que permita el giro sobre el eje del micro-servo.
![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_2/pata-apoyo.gif)  

### RODILLA

Nuestro siguiente objetivo fue diseñar la rodilla de la pata. Al igual que con la pieza anterior, diseñamos esta usando el banco de trabajo Sketcher obteniendo una primera versión de lo que teníamos en mente. En este caso la simetría jugaba a nuestro favor así que sólo diseñamos la mitad de la pieza.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_2/pata-rodilla-sketch_b.png)

Una vez hecho el boceto lo que hicimos es extruirla al igual que en el caso anterior y utilizamos la herramienta de espejo del banco Part para crear la otra mitad de la pieza de forma simétrica.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_2/pata-rodilla-fail.png)

Ahora queríamos redondear los bordes en el plano ZY (además de añadirle unos agujeros) y aquí comenzaron nuestros problemas... Nos dimos cuenta de que para crear Sketches en distintos planos necesitábamos haber creado el Sketch en el banco de trabajo Part Desing, por lo tanto nos tocó volver a repetir de nuevo el diseño de la pieza en dicho banco.

A parte de los agujeros con forma cilíndrica, necesitábamos hacerle otros para introducir la pieza del servo que nos permitía anclarlo a la pieza. Los Sketches que nos utilizamos para hacer dichos agujeros fueron los siguientes.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_2/agujeros-rodilla-sketches.png)

Y entonces finalmente tras redondear las aristas de nuestra pieza, el resultado final quedó tal cual que así.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_2/pata-rodilla.png)

Llegados a este punto ya disponíamos de dos piezas de nuestra pata final y uniéndolas a través de un servor-motor ya podíamos mover la pata apoyo respecto a un eje de giro de la rodilla.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_2/apoyo-y-rodilla-movimiento.png)

### PATA COXA
La Coxa es la parte de la pata de un insecto, por el cual esta se une al tórax. Es decir, para nuestra araña será la pieza que pueda unir una pata con la base además de permitirle rotación sobre el eje Z. Al igual que en el caso anterior (la rodilla), usamos el banco de trabajo Part Design para poder realizar Sketches en distintos planos. El Sketch principal de la pieza fue el siguiente.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_2/pata-coxa-sketch.png)

El siguiente paso como siempre fue extruirlo y a continuación hacerle los respectivos agujeros en sus respectivos planos, obteniendo así una primera aproximación de la pieza.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_2/pata-coxa1.png)

Pensando que ya teníamos la versión final decidimos imprimirla, pero nos encontramos con un problema: la pieza que se puede ver encima de la coxa en la imagen anterior (que tiene dos agujeros) nos dió problemas de impresión. Por culpa de los agujeros que la atraviesan, los bordes de los laterales eran muy finos y a la impresora le costaba mucho imprimir esa parte. Finalmente entonces hicimos el siguiente cambio en el diseño.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_2/pata-coxa-comparacion.png)

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_2/pata-coxa-vista.png)

Por último uniendo todas las piezas obtendríamos la pata completa que nos proporcionará un alto grado de movimiento para nuestro SpiderBot. Podrá subir y bajar tanto la rodilla como la pata apoyo, y además podrá desplazar la pata completa hacia delante y hacia detrás gracias a la rotación en el eje Z de la coxa.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_2/pata-completa-movimiento.png)

### UNIÓN-ARTICULACIÓN
Esta pieza es clave para permitir movilidad entre articulaciones, se coloca debajo del motor provocando que la pieza comprometida gire en torno a su eje.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_2/union-articulacion-vista.png)

## Capítulo 3. Imprimiendo nuestras primeras piezas

Antes de nada queremos dar las gracias a [@JhonDL](https://github.com/JhonDL), porque gracias a él pudimos imprimir todas las piezas de SpiderBot. Nos cedió su propia impresora 3D y se encargo personalmente de imprimirnos todo. 

Entonces... una vez que teníamos el diseño completo de la pata nos propusimos lanzar al mundo de la impresión 3D, pero esto no sucedió directamente. Siguiendo los consejos de nuestro profesor, antes de imprimir las piezas originales decidimos imprimir unos "test". Esto nos permitiría comprobar si el tamaño de los distintos huecos/agujeros eran compatibles con nuestros motores, tornillos ...

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_3/tests.png)

Para nuestra sorpresa... ¡no entraban ni los tornillos ni el micro-servo en los test!. Menos mal que seguimos los consejos de [Obijuan](https://github.com/Obijuan) e hicimos esas pequeñas pruebas, sino llegados a este punto tendríamos 3 piezas inservibles y varias horas de impresión malgastadas.

Ahora, habiendo aprendido de los errores y modificando las piezas originales... ya dimos el paso e imprimimos las piezas completas.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_3/primera_impresion.png)

## Capítulo 4. Moviendo una pata por primera vez

Ya teníamos todo lo necesario para armar nuestra primera pata completa y eso no nos podía hacer más ilusión. Nada más tener todas las piezas en mano nos pusimos manos a la obra y... ¡completamos el montaje de nuestra primera estructura diseñada por nosotros de nuestras vidas!. En la página de [Diseño hardware](https://github.com/jmrtzma/Mecatronica-proyecto/wiki/Dise%C3%B1o-hardware) documentaremos cómo se arman las patas.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_3/pata_montada.jpg)

Si ya nos hizo ilusión verla montada, no os podéis imaginar la ilusión que nos hizo verla realizar sus primeros movimientos. Aunque al principio no fue todo tan bonito, era también nuestra primera vez programando directamente en hardware y no sabíamos como llevar a cabo muchas cosas. Tener en cuenta que lo que estamos usando es una FPGA (más información en [Diseño hardware](https://github.com/jmrtzma/Mecatronica-proyecto/wiki/Dise%C3%B1o-hardware) y [Diseño software](https://github.com/jmrtzma/Mecatronica-proyecto/wiki/Dise%C3%B1o-software)) y que no se puede programar directamente de la forma en la que por ejemplo haríamos con Arduino.

Lo primero de todo fue controlar los micro-servos usando [Icestudio](https://icestudio.io/), por no tener en cuenta los rangos de movimiento ni la calibración en una de las ejecuciones las piezas de la pata salieron volando... jaja. No sabíamos que los servomotores que estábamos usando podrían llegar a tener tanta fuerza.

Aprendiendo de todo lo anterior llegó un momento en que el movimiento básico ya lo teníamos controlado, pero no sabíamos como programar un comportamiento secuencial en bucle ni como aplicar timers en esta nueva forma de programar. Tras días de investigación todo eso lo terminamos por pulir y conseguimos... ¡nuestro primer movimiento secuencial!.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_4/video-1-pata-dm.gif)

En la sección [**Diseño software**](https://github.com/jmrtzma/Mecatronica-proyecto/wiki/Dise%C3%B1o-software) explicaremos como realizar esos movimientos.

## Capítulo 5. Diseño 3D de la base arácnida

La idea era crear una estructura de 2 piezas que se pudieran encajar sin necesidad de tornillos y tuviera soporte para la FPGA. Le hicimos huecos en la pieza de arriba con la intención de hacer pasar por ahí los cables de los servos para mejorar la estética del robot. La **primera aproximación** del diseño de la base fue la siguiente.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_5/base-primera-version.png)

Aunque esta base era ya perfectamente usable, decidimos realizar modificaciones en ella para darle un aspecto más arácnido. En primer lugar realizamos un boceto en Inkscape para tener las ideas claras de lo que íbamos a diseñar.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_5/boceto_base.png)

Y posteriormente plasmamos nuestra idea en FreeCad realizando el modelado 3D. En primer lugar diseñamos lo que sería la "tapa" de arriba, aquí es donde se encontrará el soporte para la FPGA Alhambra II.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_5/base_arriba.png)

Y a continuación diseñamos la "tapa" de abajo. Como se puede ver esta tiene además una especie de agujero dentro, hicimos esto con la idea de instalar dentro del cuerpo de SpiderBot una batería.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_5/base_abajo.png)

Por último, añadir que abandonamos la idea de encajar las dos "tapas" sin tornillos porque pensamos que la "tapa" de abajo se podía caer al elevarse la araña. Entonces en su lugar hicimos agujeros que atravesasen todo el cuerpo y poder poner tornillos con sus respectivas tuercas.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_5/base_completa.gif)

## Capítulo 6. Visualizando el diseño 3D completo de nuestro SpiderBot

Llegados a este punto ya teníamos el diseño en 3D de todas las piezas que iba a componer a SpiderBot, y como la base era bastante grande comparada con las patas iba a tardar más tiempo en imprimir y por lo tanto hasta dentro de unos días no íbamos a poder ver la araña completa montada (teníamos muchas ganas de por fin poder ver lo que habíamos estado creando durante todo este tiempo). Entonces nos hicimos la siguiente pregunta: "¿Por qué no recreamos a SpiderBot en 3D y de esta manera podemos verlo montado?"

Y... ¡eso hicimos!. Lo montamos directamente en 3D y nos quedamos flipando con el resultado. Nuestras ganas de ver a SpiderBot en la realidad aumentaron todavía más.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_6/freecad-arana.gif)

## Capítulo 7. Complentando el montaje de SpiderBot

Las piezas impresas iban llegando, y poco a poco íbamos montando las 3 patas restantes y por último la base. Afortunadamente, la FPGA entraba perfectamente en el soporte que habíamos puesto en la base superior. Así que, ya teníamos todo para terminar su construcción. Tenemos que destacar que la cantidad de Servos que teníamos que conectar era impresionante. Para no perdernos durante el camino y tener controlado que servo estábamos controlando y cual no, hicimos previamente un mapa de la araña con los motores enumerados. El mapa lo podréis ver en la sección [**Movimiento de patas**](https://github.com/jmrtzma/Mecatronica-proyecto/wiki/Dise%C3%B1o-software) de **_Diseño Software_**

#### Montaje durante las clases de prácticas de Mecatrónica
![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_7/montaje-clase.jpg)

#### Finalizando montaje

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_7/montaje-final.jpg)

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_7/montaje-final-2.jpg)

#### Problema de la calibración

Un error que cometimos fue no calibrar los servos de las patas mientras las montábamos por lo que tuvimos en más de alguna ocasión la necesidad de desmontar las patas para realizar esta operación. La calibración como explicaremos la sección correspondiente de [**Diseño Hardware**](https://github.com/jmrtzma/Mecatronica-proyecto/wiki/Dise%C3%B1o-hardware) es importante porque nos permite igualar al mismo ángulo todos los rotores de los micro-servos. En la siguiente imagen veréis cómo nos quedaba la araña cuando estaba mal calibrada (OJO, no cometáis el mismo error):

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_7/mala-calibracion.jpg)

## Capítulo 8. Progamando sus pasos

La programación del movimiento de las patas la hacíamos a la par mientras montábamos la araña. Hemos de decir que programar un cuadrúpedo con una FPGA era muy difícil. Programar una pata no era tarea fácil y el hecho de incorporar nuevas hacía que la dificultad aumentara de manera exponencial. Era todo un reto. Finalmente terminábamos con un programa en Icestudio a primera vista poco depurable como el siguiente:

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_8/moviendo-4-patas-icestudio.png)

Asusta, pero veréis en [**Diseño Software**](https://github.com/jmrtzma/Mecatronica-proyecto/wiki/Dise%C3%B1o-software) que se puede entender medianamente bien.

Una vez programada las 4 patas, el momento de la verdad ya había llegado... Pero antes, damos por finalizado el Diario de un Maker, os animamos a seguir con la siguientes secciones para descubrir la verdad.

Siguiente: [**Diseño e Impresión 3D**](https://github.com/jmrtzma/Mecatronica-proyecto/wiki/Dise%C3%B1o-e-Impresi%C3%B3n-3D)

## Autores
* Carlos Caminero ([Carlosalpha1](https://github.com/Carlosalpha1))
* Javier Martínez ([jmrtzma](https://github.com/jmrtzma))