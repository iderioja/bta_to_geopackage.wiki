**Introducción**

[GeoPackage](http://www.geopackage.org/) es un formato abierto para el intercambio y almacenamiento de todo tipo de información geográfica (datos vectoriales y tiles ráster)  publicado por el Open Geospatial Consortium, cuya especificación se puede consultar en http://www.geopackage.org/spec/

La información topográfica 1:5000 de La Rioja se encuentra inicialmente almacenada y estructurada en la base de datos Oracle Spatial del Gobierno de La Rioja, de acuerdo con el modelo de datos de la [Base Topográfica Armonizada 1:5.000](http://www.csg-cnc.es/web/cnccontent/bta.html), definida por el Consejo Superior Geográfico de España.

Para la distribución de la información topográfica se ha elegido GeoPackage, por ser un formato de almacenamiento público, sencillo y potente que ofrece ventajas con respecto a otros formatos de almacenamiento.

Este formato permite integrar en un único fichero toda la información vectorial y ráster. Además de poder utilizar el lenguaje SQL para la explotación de la información y de disponer de una codificación bien definida.

Para abordar el proyecto, se han diseñado con el software [FME](http://www.safe.com/fme/) dos procesos de exportación que consisten en la conversión de la información topográfica almacenada en Oracle Spatial a geopackage. Ambos procesos comparten la primera fase de tratamiento el primer paso de exportación a geopackage.

   * [[Procesamiento básico|Procesamiento basico]]
   * [[Definicion de constraints|Definición de constraints]]
      * paso 1
      * paso 2
      * Paso 3

