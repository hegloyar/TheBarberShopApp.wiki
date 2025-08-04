# 1 -Resumen Ejecutivo

TheBarberShopApp es una aplicación de escritorio desarrollada en Java con arquitectura en capas que permite gestionar de forma integral la operación de una barbería, enfocándose en dos procesos clave: el manejo de clientes y la administración de citas. Esta solución nace de la necesidad detectada en pequeñas y medianas barberías de contar con una herramienta tecnológica accesible, eficiente y fácil de usar que les permita mejorar la organización de sus servicios y la experiencia de sus clientes.

### 1.1 -Problema identificado  
Muchas barberías operan actualmente con métodos manuales o herramientas no especializadas (como hojas de cálculo o agendas físicas), lo que genera errores, pérdida de información, duplicidad de citas, baja eficiencia operativa y una atención poco personalizada. Esta falta de sistematización limita el crecimiento y profesionalización del negocio.

### 1.2 -Solución propuesta  
Se desarrolló TheBarberShopApp como una solución local, multiplataforma y ligera, que ofrece funcionalidades básicas pero esenciales para la operación diaria:  
 •Registro, edición y eliminación de clientes.    
 •Programación, consulta y gestión de citas.    
 •Interfaz gráfica amigable y simple, desarrollada con Swing.  
 •Persistencia de datos a través de SQLite.  
 •Arquitectura modular que facilita su mantenimiento y futura ampliación.  

### 1.3 -Arquitectura
La aplicación está organizada en una arquitectura de 5 capas:    
1.Capa de Presentación: Formulario de Login, vista principal, formularios de clientes y citas.    
2.Capa de Controlador: Encargada de conectar la interfaz con la lógica de negocio.    
3.Capa de Modelo: Entidades como Cliente, Cita y Usuario. 
4.Capa de Acceso a Datos (DAO): Encargada de interactuar directamente con la base de datos SQLite.  
5.Base de Datos: Persistencia local mediante SQLite, fácil de implementar y mantener.  

Esta arquitectura garantiza un diseño limpio, escalable y alineado con buenas prácticas de desarrollo de software.  
