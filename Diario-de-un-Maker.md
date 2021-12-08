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

## Capítulo 3. Moviendo una pata por primera vez

Una vez que teníamos la primera pata-apoyo, rodilla y coxa decidimos empezar a montar nuestra primera pata. El resultado fue motivador, eramos capaces con 2 servos conectados a la FPGA, realizar un comportamiento secuencial. En la sección [**diseño software**](https://github.com/jmrtzma/Mecatronica-proyecto/wiki/Dise%C3%B1o-software) explicaremos como realizar esos movimientos.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_3/video-1-pata-dm.gif)

## Capítulo 4. Diseño 3D de la base arácnida

La idea era crear una estructura de 2 piezas que se pudieran encajar sin necesidad de tornillos y tuviera soporte para la FPGA. Le hicimos huecos en la pieza de arriba con la intención de hacer pasar por ahí los cables de los servos para mejorar la estética del robot. La **primera aproximación** del diseño de la base fue la siguiente.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_4/base-primera-version.png)

Aunque esta base era ya perfectamente usable, decidimos realizar modificaciones en ella para darle un aspecto más arácnido. En primer lugar realizamos un boceto en Inkscape para tener las ideas claras de lo que íbamos a diseñar.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_4/boceto_base.png)

Y posteriormente plasmamos nuestra idea en FreeCad realizando el modelado 3D. En primer lugar diseñamos lo que sería la "tapa" de arriba, aquí es donde se encontrará el soporte para la FPGA Alhambra II.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_4/base_arriba.png)

Y a continuación diseñamos la "tapa" de abajo. Como se puede ver esta tiene además una especie de agujero dentro, hicimos esto con la idea de instalar dentro del cuerpo de SpiderBot una batería.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_4/base_abajo.png)

Por último, añadir que abandonamos la idea de encajar las dos "tapas" sin tornillos porque pensamos que la "tapa" de abajo se podía caer al elevarse la araña. Entonces en su lugar hicimos agujeros que atravesasen todo el cuerpo y poder poner tornillos con sus respectivas tuercas.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_4/base_completa.gif)

## Capítulo 5. Visualizando el diseño 3D completo de nuestro SpiderBot

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/diario_de_un_maker/capitulo_5/freecad-arana.gif)

## Capítulo 6. Complentando el montaje de SpiderBot

(TODO)

## Capítulo 7. Sus primeros pasos

(TODO)

## Autores
* Carlos Caminero ([Carlosalpha1](https://github.com/Carlosalpha1))
* Javier Martínez ([jmrtzma](https://github.com/jmrtzma))