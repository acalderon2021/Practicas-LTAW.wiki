# 📚 Wiki del Proyecto: Tienda en node.js con servidor Web

## Contenidos

* [📝 Datos del proyecto](#datos-del-proyecto)
* [📌 Documentación Técnica](#-documentación-técnica)
* [🧑‍💻 Manual de Usuario](#-manual-de-usuario)
* [🚀 Mejoras](#-mejoras)
* [Licencia](https://github.com/acalderon2021/Practicas-LTAW/wiki/Pr%C3%A1ctica-1#licencia)
---
## Datos del proyecto
### Autor: Adrián Calderón González
### [Repositorio](https://github.com/acalderon2021/Practicas-LTAW/tree/main/P1)
### Objetivo: Crear una aplicación web que sea una tienda on-line estática. Crearé el servidor web (back-end) mediante node.js y la presentación al usuario (front-end)
### [Guión](https://github.com/myTeachingURJC/2024-2025-LTAW/wiki/L3:-Practica-1_1)

---

## 📌 Documentación Técnica

### Tecnologías utilizadas
- **Node.js**: Entorno de ejecución para JavaScript en el servidor
- **CSS**: Lenguaje de estilos  para dar formato visual
- **http**: Creación del servidor HTTP que gestiona las peticiones del navegador
- **fs**: Para leer archivos del sistema y devolverlos como respuesta
- **html**: Lenguaje de marcado para estructurar la tienda y los productos

### Estructura del Proyecto

La estructura del proyecto es la siguiente:

- `tienda.js`: Archivo principal que gestiona el servidor Http mediante node.js. El servidor analiza la URL solicitada y, según la ruta, lee y sirve el archivo correspondiente. Si se accede a /ls, lista directorios y archivos. Gestiona también los errores
- `styles.css`: Archivo que gestiona la interfaz principal de las páginas estáticas
- `index.html`: Página principal de la tienda
- `audi_s1.html`,`audi_s2.html`,`audi_s3.html`,`audi_s4.html`,`audi_rs2.html`: Páginas de los productos de la tienda. Incluyen estilo propio para añadir los visores de las imágenes
- `error.html`: Página de gestión de errores
- `Visuales`: Es un directorio que incluye todas las imágenes utilizadas, divididas a su vez en directorios



---

## 🧑‍💻 Manual de Usuario
El proceso de ejecución del proyecto es muy sencillo.
1. Clonar el repositorio  
Abre [este enlace](https://github.com/acalderon2021/Practicas-LTAW/tree/main/P1) en tu navegador. Haz un "git clone" de este repositorio o descárgalo en formato ZIP.


2. Requisitos  
La práctica requiere tener instalado:  
* Node.js


3. Ejecutar el proyecto  
Navega a la carpeta donde descomprimiste el repositorio y abre una terminal. Ejecuta el archivo `tienda.js` mediante el comando `node tienda.js`. Abre un navegador y conéctate a la dirección [localhost](http://localhost:8001), en el puerto 8001. Ahí tendrás la apariencia de una página web común.


Para detener el servidor de la tienda, haz `CTRL + C` en el terminal de ejecución.

---

## 🚀 Mejoras

Las mejoras que he incluido en esta práctica son:
* Recurso /ls, que es una puerta trasera. Al introducir este recurso en la URL, se genera una página dinámica que muestra un listado de los ficheros de la carpeta en la que está todo el contenido de la tienda. Hace un filtrado para no mostrar las sesiones de teoría relacionadas.

---

# Licencia
![](https://github.com/acalderon2021/Practicas-LTAW/blob/main/P0/wiki/Logo-cc-by-sa.svg)