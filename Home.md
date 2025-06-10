# Plataforma de Recomendaciones Multimedia

## Descripción General

Este proyecto es una **plataforma web de recomendaciones de contenido multimedia** que permite a los usuarios descubrir nuevas **series**, **películas** y **canciones**, ademas de poder subir ellos sus propias recomendaciones

La plataforma ha sido desarrollada utilizando **Java EE** para la lógica, **JSP** para la generación dinámica de páginas web, y **MySQL** como sistema de gestión de bases de datos.

---

## Objetivos del Proyecto

- Permitir a los usuarios registrar sus gustos y calificar contenido.
- Administrar eficientemente el catálogo multimedia (películas, series, canciones).
- Implementar una arquitectura limpia y modular con JavaEE.
- Diseñar una interfaz amigable y dinámica con JSP.

---

## Tecnologías Utilizadas

- **Backend:** Java EE (Servlets, EJB, JPA)
- **Frontend:** JSP, HTML, CSS, JavaScript
- **Base de Datos:** MySQL
- **Servidor de Aplicaciones:** Apache Tomcat

---

## Características Principales

- Autenticación de usuarios
- Panel de administración para gestión de catálogo
- Visualicacion del contenido subido por otros usuarios

---

## Estructura del Proyecto
### Organizacion de paquetes
* **com.ipartek**: este paquete contendra las claves java que cargara el proyecto
* **com.ipartek.modelo**: Gestion de la DB
* **com.ipartek.modelo.dto**: Clases que se encargan de enlazar con las tablas de la BD

