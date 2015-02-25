Y para finalizar, se definen los disparadores (triggers) a ejecutar para que se cumplan las restricciones establecidas en las operaciones de inserción o actualización (figura 5). Los disparadores se definen también mediante sentencias SQL, tal como se especifica en las especificaciones del formato geopackage.

[[imagenes/paso5.png]]

Este tipo de disparadores son necesarios ya que la gestión de restricciones mediante claves foráneas (*foreign keys*) requiere que SQLite esté compilado con las opciones adecuadas y además, en cada conexión a la base de datos se le debe activar la opción *PRAGMA foreign_keys* para que éstas funcionen correctamente.

Por otra parte, SQLite sólo soporta las variantes *RENAME TABLE* y *ADD COLUMN* de la sentencia *ALTER TABLE* por lo que solo es posible incluir una restricción mediante la instrucción *ADD CONSTRAINT* en la propia creación de la tabla.
