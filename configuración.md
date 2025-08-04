
## Archivos de configuración
- `ConexionSQLite.java`: define la ruta de conexión a la base de datos local.
- `InicializadorDB.java`: crea las tablas en caso de que no existan.

## Cambios comunes
- Para cambiar la ubicación de la base de datos, modifica la línea en `ConexionSQLite.java`:
  ```java
  String url = "jdbc:sqlite:./baseDeDatos.db";
