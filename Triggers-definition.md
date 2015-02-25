And finally, triggers are defined to run for the restrictions in the insert or update operations to be met. 

Triggers are also defined using SQL statements, as specified in the specifications of the GeoPackage format.

[[imagenes/paso5.png]]

Such triggers are necessary because the management of constraints by foreign keys requires SQLite to be compiled with the appropriate options and also, on each connection to the database, you must enable the *PRAGMA foreign_keys* option for these to function properly.

Moreover, SQLite only supports the *RENAME TABLE* and *ADD COLUMN* variants of the *ALTER TABLE* statement, making it possible to include a restriction by an *ADD CONSTRAINT* statement only in the very creation of the table.