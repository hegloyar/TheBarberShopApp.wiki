# Uso

Esta sección describe cómo utilizar la aplicación tanto para usuarios finales como para administradores del sistema.

## Usuario Final

1. **Inicio de sesión**
   - Ingrese su nombre de usuario y contraseña.
   - Si los datos son válidos, se accede al sistema.

2. **Gestión de Clientes**
   - Crear, editar o eliminar clientes desde el módulo correspondiente.
   - Los datos se almacenan automáticamente en la base de datos SQLite.

3. **Gestión de Citas**
   - Agende citas seleccionando cliente, fecha y servicio.
   - Las citas quedan registradas en el sistema con su respectiva validación.

## Usuario Administrador

1. **Inicialización de Base de Datos**
   - La primera vez que se ejecuta, se crean las tablas automáticamente.
   - Puede verificar esto desde el archivo `InicializadorDB.java`.

2. **Respaldo de Información**
   - Copie el archivo `baseDeDatos.db` para realizar respaldos manuales.
   - Se recomienda programar respaldos periódicos si la aplicación está en uso real.

3. **Actualización del Sistema**
   - Actualice el archivo JAR con cada nueva versión generada.
   - Mantenga el archivo de base de datos en una ubicación segura.
