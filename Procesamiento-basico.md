En este primer proceso se ha implementado la exportación básica del modelo BTA "sin restricciones".

La representación de los elementos se realiza utilizando el esquema de tablas mínimo requerido en el estándar del formato GeoPackage.

El proceso se realiza en un único paso:

### Exportación básica sin restricciones

En primer lugar, se almacena la información topográfica en formato geopackage.

[[imagenes/paso1.png]]

Las funcionalidades de lectura y escritura del formato GeoPackage que implementa la versión 2015 de FME solamente incluye el esquema de tablas mínimo para la representación de elementos, por lo que en este primer paso y de forma automática se crean únicamente las siguientes tablas: 
- *gpkg_spatial_ref_sys*: Tablas con sistemas de coordenadas
- *gpkg_contents*: Tabla de contenidos (nombre de tablas, tipos de datos,…)
- *gpkg_geometry_columns*: Tabla de geometrías
- *tabla de elementos*.

[[imagenes/paso2.png]]

Este primer proceso es común tanto para la producción básica como para la producción que incluye restricciones (constraints)
