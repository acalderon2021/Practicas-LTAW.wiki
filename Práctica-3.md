# 📚 Wiki del Proyecto: Aplicación Web de Chat con WebSockets

## Contenidos

* [📝 Datos del proyecto](#datos-del-proyecto)
* [📌 Documentación Técnica](#-documentación-técnica)
* [🧑‍💻 Manual de Usuario](#-manual-de-usuario)
* [🚀 Mejoras](#-mejoras)
* [Licencia](https://github.com/acalderon2021/Practicas-LTAW/wiki/Pr%C3%A1ctica-3#licencia)
---
## Datos del proyecto
### Autor: Adrián Calderón González
### [Repositorio](https://github.com/acalderon2021/Practicas-LTAW/tree/main/P3)
### Objetivo: Crear una aplicación Web de Chat utilizando websockets a través de la biblioteca Socket.io. 
### [Guión](https://github.com/myTeachingURJC/2024-2025-LTAW/wiki/L9:-Practica-3_1)

---
## 📌 Documentación Técnica

### Tecnologías utilizadas

- **Node.js**: Entorno de ejecución para JavaScript en el servidor.
- **Socket.IO**: Biblioteca para comunicaciones en tiempo real mediante WebSockets entre cliente y servidor.
- **NPM**: Gestor de paquetes que nos facilita la instalación y gestión de los módulos externos a usar.
- **Express**: Paquete de node.js para el desarrollo rápido de aplicaciones web.
- **Otros paquetes**: Colors, ip y otros paquetes propios de node que no requieren instalación

### Estructura del Proyecto

- `public/`: Directorio que contiene los archivos accesibles por los usuarios para la ejecución del chat.
  - `chat-client.js`: Script que gestiona la lógica del cliente web para el chat.
  - `index.html`, `index.css`, `index.js`: Archivos que definen y controlan la interfaz de usuario de la aplicación (clientes) a través del navegador.
  - `logo-urjc.png`, `notificacion.mp3`: Archivos para completar la parte audiovisual.

- `chat-server.js`: Script que gestiona el servidor de chat en tiempo real con Node.js, Express y Socket.IO.
- `package.json`: Archivo que incluye dependencias del proyecto. Útil para instalarlas de forma automática.




---

## 🧑‍💻 Manual de Usuario  
Para ejecutar esta práctica no se requieren conocimientos muy avanzados de ningún software. A continuación, se detallan los pasos.
1. Clonar el repositorio  
Abre [este enlace](https://github.com/acalderon2021/Practicas-LTAW/tree/main/P4) en tu navegador. Haz un "git clone" de este repositorio o descárgalo en formato ZIP.


2. Instalar dependencias  
La práctica requiere tener instalado:
* Node.js
* NPM (lo puedes instalar según esta documentación: [S8: NPM. Paquetes para node.js](https://github.com/myTeachingURJC/2024-2025-LTAW/wiki/S8:-NPM.-Paquetes-para-node.js))
* Socket.io
* Express
* Colors  
Para instalar las dependencias de forma automática, ejecuta `npm i` en el directorio donde tengas el archivo `package.json`, y se hará de forma automática.



3. Ejecutar el proyecto  
Navega a la carpeta donde descomprimiste el repositorio y abre una terminal. En ella, ejecuta `node chat-server.js`. El servidor del chat se abrirá. A continuación abre un navegador y conéctate a [tu dirección localhost en el puerto 8080](http://localhost:8080/). Al abrir el navegador, introduce un nickname o elige conectarte en Anónimo. Ya podrás chatear. Puedes probar a abrir más pestañas para conectarte y hablar entre ellas.  
Estos son los comandos que puedes ejecutar:  
* /help: Mostrará una lista con todos los comandos soportados
* /list: Devolverá el número de usuarios conectados
* /hello: El servidor nos devolverá el saludo
* /date: Nos devolverá la fecha
* /dm (usuario) (mensaje): Enviará un mensaje privado
* @(usuario) (mensaje): Mencionará a un usuario

**Información adicional**

Si encuentras algún error durante la ejecución, verifica que Node.js esté correctamente instalado y que todas las dependencias se hayan instalado sin problemas.

Para detener la aplicación de chat, haz `CTRL + C` en el terminal de ejecución del servidor y cierra las ventanas cliente del navegador.


---

## 🚀 Mejoras

Las mejoras que he incluido en esta práctica son:
* Incluir sonidos cuando se reciben mensajes
* Permitir que los usuarios tengan nicknames o puedan acceder en Anónimo
* Añadir la funcionalidad de "El usuario x está escribiendo..."
* Mostrar los usuarios que están conectados
* Mensajes directos entre usuarios mediante "/dm", que no será visible para el resto de usuarios
* Mención en el chat mediante "@" con mensaje especial para el usuario mencionado
* Configuración de los colores del texto y la interfaz

# Licencia
![](https://github.com/acalderon2021/Practicas-LTAW/blob/main/P0/wiki/Logo-cc-by-sa.svg)