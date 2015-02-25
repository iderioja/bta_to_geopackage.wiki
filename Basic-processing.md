In this first process it has been implemented the basic exportation of the BTA "unrestricted" model.

The representation of the elements is done using the minimun tables schema required in the GeoPackage standard format.

The process is carried out in one single step:


### Basic unrestricted export

Firstly, the topographic information is stored in geopackage format.

[[imagenes/paso1.png]]

The reading and writing functionalities of the GeoPackage format implemented in the 2015 version of FME includes only the minimal tables schema for the representation of elements, so in this first step and automatically only the following tables are created:

* gpkg_spatial_ref_sys: Tables with coordinate systems
* gpkg_contents: Contents table (names of tables, data types,...)
* gpkg_geometry_columns: Geometries table
* elements table

[[imagenes/paso2.png]]

This first process is the same for both basic production and production which includes restrictions (constraints)