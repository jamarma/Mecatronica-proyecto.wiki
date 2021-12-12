![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_impresion_3D/portada.png)

## Introducción
El **modelado 3D** de **SpiderBot** fue una de las fases más **divertidas** en su proceso de creación, en ella eres libre de dar forma al propio robot que tú estás creando. Tras inspirarnos en varios modelos que encontramos por internet y coger distintas ideas, nos lanzamos a diseñar **nuestras propias** piezas para **SpiderBot**. En esta página encontrarás documentadas cuáles son cada una de esas **piezas** y además tendrás a tu disposición los archivos .stl... **¡podrás imprimirte tu propio SpiderBot!**

Si quieres ver de forma resumida cómo diseñamos cada una de las piezas, echa un vistazo a los capítulos de [Diario de un Maker](https://github.com/jmrtzma/Mecatronica-proyecto/wiki/Diario-de-un-Maker).

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_impresion_3D/ara%C3%B1a_completa.png)

## Índice de piezas
* 4 patas apoyo: [freecad](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/src/disenos/patas/pata-apoyo-derecha.FCStd) | [stl](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/src/disenos/patas/imprimir/patas-apoyo.stl)
* 4 rodillas: [freecad](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/src/disenos/patas/pata-rodilla.FCStd) | [stl](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/src/disenos/patas/imprimir/rodillas.stl)
* 4 coxas: [freecad](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/src/disenos/patas/pata-coxa.FCStd) | [stl](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/src/disenos/patas/imprimir/coxas.stl)
* 8 uniones para articulaciones: [freecad](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/src/disenos/patas/union-articulacion.FCStd) | [stl](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/src/disenos/patas/imprimir/union-articulaciones.stl)
* 1 base superior: [freecad](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/src/disenos/cuerpo/base_ara%C3%B1a.FCStd) | [stl](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/src/disenos/cuerpo/imprimir/base-arana-arriba.stl)
* 1 base inferior: [freecad](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/src/disenos/cuerpo/base_ara%C3%B1a.FCStd) | [stl](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/src/disenos/cuerpo/imprimir/base-arana-abajo.stl)

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_impresion_3D/piezas_pata.png)
![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_impresion_3D/piezas_cuerpo.png)

## Impresión 3D

Las impresoras 3D que se han usado para imprimir las piezas han sido:
* [**Prusa mk3s**](https://www.prusa3d.com/es/producto/kit-original-prusa-i3-mk3s-3/?currency=eur&gclid=EAIaIQobChMIjvqluYvc9AIVRajVCh3COA0QEAQYASABEgKeZPD_BwE)
* [**Creality CR-10**](https://www.banggood.com/es/Creality-3D-CR-10S-Pro-V2-Firmware-Upgrading-DIY-3D-Printer-Kit-300+300+400-Print-Size-With-Auto-Leveling-or-Dual-Gear-Extrusion-or-Resume-Print-or-Colorful-Touch-Screen-p-1557884.html?utm_source=googleshopping&utm_medium=cpc_organic&gmcCountry=ES&utm_content=minha&utm_campaign=minha-es-es-pc&currency=EUR&cur_warehouse=ES&createTmp=1&utm_source=googleshopping&utm_medium=cpc_bgs&utm_content=dcr&utm_campaign=dcr-ssc-es-es-all-0716&ad_id=533973139846&gclid=EAIaIQobChMI46yh94vc9AIVRIXVCh3DMgwhEAQYASABEgITrPD_BwE)

Cualquier otra impresora es igual de válida. Sin embargo, hay que tener en cuenta ciertos parámetros para que la impresión de las piezas se realice de la mejor manera posible:
1. **Velocidad** a la que se mueve el cabezal. Ver Figura
2. **Aceleración**. Define la curva de velocidad desde 0 hasta llegar a la velocidad definida. Ver Figura
3. **Diámetro de la boquilla** = 0.4 mm
4. **Altura de capa** = 0.12 mm
5. **Volumen de extrusión** = 238024,26 mm^3
6. **Extrusor y Diámetro del filamento**. Extrusor directo, diámetro del filamento = 1.75mm
7. **Temperatura de extrusión** = 215º y de cama = 65º
8. **Firmeza estructural e inercia**. Relleno tipo giroide del 40%
### Parámetros velocidad y aceleración

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_impresion_3D/parametros_impresion.jpeg)

El software de impresión 3d usado es [**PrusaSlicer**](https://www.prusa3d.com/page/prusaslicer_424/) al que se le pasa los ficheros .stl y genera código **gcode** (lenguaje de programación) que entiende la impresora 3D.

A continuación podemos ver una comparativa entre las piezas de FreeCad y las reales que llegamos a imprimir.

![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_impresion_3D/pata_apoyo_impresion.png)
![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_impresion_3D/rodilla_impresion.png)
![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_impresion_3D/coxa_impresion.png)
![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_impresion_3D/union_articulacion_impresion.png)
![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_impresion_3D/base_arriba_impresion.png)
![](https://github.com/jmrtzma/Mecatronica-proyecto/blob/main/wiki/dise%C3%B1o_impresion_3D/base_abajo_impresion.png)

## Autores
* Carlos Caminero ([Carlosalpha1](https://github.com/Carlosalpha1))
* Javier Martínez ([jmrtzma](https://github.com/jmrtzma))