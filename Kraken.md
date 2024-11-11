Nuestra experiencia con Kraken no fue positiva, aunque al revisar la documentación y realizar el tutorial, inicialmente logramos realizar la instalación y posteriormente intentamos ejecutar la herramienta con el ejemplo que venía agregado por default, presentando desde ese momento un error. Posteriormente procedimos a realizar modificaciones tanto el feature como en los steps definitions para validar que se pudiera realizar una ejecución, continuando con bloqueos para ver una ejecución en curso. Teniendo en cuenta lo anterior relacionamos los pros y contras de la herramienta:

PROS: 
* Se brindan funcionalidades distintas si se compara con otras APIS, lo que es interesante. El hecho de permitir comunicar dos usuarios amplía el espectro de las pruebas que se pueden realizar, más aún cuando existen muchas aplicaciones que tienen ese tipo de comunicación. 

* Utiliza Gherkin que es un lenguaje mas universal y sencillo de utilizar incluso para quienes no están muy relacionados con el desarrollo de software. 

* Tiene registro de evidencia, lo cual es muy útil para llevar la trazabilidad de las ejecuciones. 

* La estructura interna de los archivos y directorios que se manejan es muy sencilla de entender, lo que facilita tener un aprendizaje rápido. 

CONTRAS: 
* Aunque su instalación puede realizarse de forma rápida en comparación con otras herramientas, presenta muchos problemas de compatibilidad con las versiones de Node y Cucumber. 
* Existe poca o nula documentación para la solución de problemas en la instalación. Aquí la variedad de ambientes en los que se puede realizar la instalación es alta y no tener una wiki con esos casos, daña la experiencia y afecta la imagen de la herramienta.
* El manejo de las dependencias no es sencillo de entender. No se encuentra de una forma clara el archivo donde se pueden revisar / modificar si se llegase a necesitar. 
* Los conflictos entre las librerías que se instalan de forma  global y las que están instaladas de forma local, generan bastantes bloqueos. 
* En el README se indican los prerequisitos para la instalación, pero están muy abiertos, es decir, se cree que instalando las ultimas versiones todo va a funcionar de forma correcta y no es así. 
* La ultima actualización se realizó hace dos años, lo que hace pensar que podría ser una herramienta obsoleta para el mercado a pesar de ofrecer un servicio importante para varios sectores de la industria en la actualidad. 

Tuvimos bastantes errores que íbamos solucionando, sin embargo llegamos a un punto de no retorno con el conflicto entre la versión global de Cucumber y la versión local, la cual por más configuraciones, reinstalaciones y revisiones que realizamos, no pudimos solucionar. 
            