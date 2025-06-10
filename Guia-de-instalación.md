# Requisitos
Para poder clonar el proyecto necesitaras lo siguiente:
#### Software para el desarollo
* Java JDK17
* Eclipse V 2025-3
* Mysql sever V8.0
#### Librerías descargadas de Maven
* mysql diver j 9.3.0
* lombok

## Organización del proyecto
### organización de paquetes
* **com.ipartek**: este paquete contendrá las claves java que cargara el proyecto.
* **com.ipartek.modelo**: Gestión de la DB.
* **com.ipartek.modelo.dto**: Clases que se encargan de enlazar con las tablas de la BD.
* **com.ipartek.menu**: Aquí están los servlets que gestionan el enlazado del menú de navegación.
* **com.ipartek.gestion**: Aquí están todos los servlets que se encargan de de las modificaciones que afectan a la BD, la creación de nuevos elementos, modificación y borrado.
* **com.ipartek.usuarios**: Aquí están los servlets de que gestionan el inicio y cierre de sesion,

## Organizacion de las vistas
La interfaz de usuario esta realizada con **HTML** y **CSS**, los archivos están en formato JSP utilizando la sintaxis antigua.

## Configurar el proyecto
Para poder arrancar el proyecto sera necesario contar con un BD
se suministra el código SQL con las tablas y datos de prueba para poder crear dicha BD en MySql. se encuentra [AQUI](https://github.com/lops16/App_media_library/tree/main/SQL)
