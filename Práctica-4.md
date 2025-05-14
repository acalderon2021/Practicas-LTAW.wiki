# 📚 Wiki del Proyecto: Aplicación de Chat con servidor Electron

## Contenidos
* [📝 Datos del proyecto](#datos-del-proyecto)
* [📌 Documentación Técnica](#-documentación-técnica)
* [🧑‍💻 Manual de Usuario](#-manual-de-usuario)
* [🚀 Mejoras](#-mejoras)
* [Licencia](https://github.com/acalderon2021/Practicas-LTAW/wiki/Pr%C3%A1ctica-4#licencia)
---

## Datos del proyecto
### Autor: Adrián Calderón González
### [Repositorio](https://github.com/acalderon2021/Practicas-LTAW/tree/main/P4)
### Objetivo: Convertir el servidor de Chat de la [práctica 3](https://github.com/acalderon2021/Practicas-LTAW/tree/main/P3) en una aplicación Electron nativa.
### [Guión](https://github.com/myTeachingURJC/2024-2025-LTAW/wiki/L11:-Practica-4_1)
---

## 📌 Documentación Técnica

### Tecnologías utilizadas
- **Electron**: Paquete para node.js que te permite crear aplicaciones de escritorio con interfaces gráficas usando las tecnologías web: HTML, Javascript y CSS.
- **Node.js**: Entorno de ejecución para JavaScript en el servidor.
- **Socket.IO**: Biblioteca para comunicaciones en tiempo real entre cliente y servidor.
- **NPM**: Gestor de paquetes que nos facilita la instalación y gestión de los módulos externos a usar.
- **Express**: Paquete de node.js para el desarrollo rápido de aplicaciones web.
- **Otros paquetes**: Colors, ip, qrcode

### Estructura del Proyecto

La estructura del proyecto es la siguiente:

- `main.js`: Archivo principal que inicia la aplicación Electron y crea la ventana principal. Obtiene la IP local del sistema, envía información del entorno al render, y comunica eventos entre el proceso principal y el render. También responde a eventos IPC.
- `preload.js`: Script que se ejecuta antes de que la página web se cargue en la ventana, utilizado para exponer APIs seguras al renderer.
- `chat-client.js`: Scrip que gestiona la lógica del cliente web para el chat
- `index.html`, `index.css`, `index.js`: Archivos que definen y controlan la interfaz de usuario de la aplicación (clientes) a través del navegador.
- `chat-server.js`: Script que gestiona el servidor de chat en tiempo real con Node.js, Express y Socket.IO.
- `renderer.js`, `renderer.html`, `renderer.css`: Scripts que definen y controlan la interfaz gráfica del servidor y la conectan con las funcionalidades de este servidor en Electron.
- `package.json`: Archivo de configuración del proyecto, que incluye dependencias y scripts.
- `package.json`: Asegura que las dependencias se instalen con las mismas versiones en todos los entornos.
- `logo-urjc.png`, `notificacion.mp3`: Archivos para completar la parte audiovisual.

En la interfaz del servidor se muestran:
* Versión de node
* Versión de Electron
* Versión de Chrome
* URL a la que se deben conectar los clientes para chatear
* QR para conexión directa
* Mensajes de los usuarios
* Botón de pruebas para enviar un mensaje a todos los clientes conectados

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
* ip
* qrcode  
Para instalar las dependencias de forma automática, ejecuta npm i en el directorio donde tengas el archivo package.json, y se hará de forma automática.

3. Ejecutar el proyecto  
Navega a la carpeta donde descomprimiste el repositorio y abre una terminal. En ella, ejecuta `npm start`. Este comando te abrirá directamente el servidor y la interfaz gráfica del mismo. Para conectar clientes y poder chatear, copia y pega la URL del servidor en el navegador o escanea el código QR que aparece en pantalla. Al entrar, se te pedirá un nombre de usuario y podrás chatear en tiempo real.  
Otra forma de ejecución más sencilla en ocasiones futuras es mediante la AppImage. Sigue los pasos indicados en [esta página de Juan Gonzalez-Gomez](https://github.com/myTeachingURJC/2024-2025-LTAW/wiki/S10:-Electron#empaquetando-la-aplicaci%C3%B3n-electron-versi%C3%B3n-12). Tras ello, dentro de ese repositorio, ejecuta `./chat-electron-0.1.0.AppImage` en el directorio de dicho archivo. Se abrirá inmediatamente la interfaz del servidor, que se abrirá automáticamente también. El resto del proceso es idéntico a la otra forma de ejecución.

**Información adicional**

Si encuentras algún error durante la ejecución, verifica que Node.js esté correctamente instalado y que todas las dependencias se hayan instalado sin problemas.

Para detener la aplicación, simplemente cierra la ventana que se abrió del servidor.

---

## 🚀 Mejoras

Las mejoras que he incluido en esta práctica son:
* Empaquetado de la app para Linux, mediante `npm run dist`, obteniendo la AppImage. Para ello, instalé el builder de electron y añadí lo necesario al `package.json`. Sin embargo, por el tamaño del fichero AppImage, no puedo subirlo a git. Tiene un tamaño de 318,4 MB y el límite son 100 MB.
* Mostrar la URL de conexión mediante un código QR en la interfaz gráfica. De esta manera la gente lo puede abrir fácilmente desde sus móviles sin escribir nada. Para ello, instalé mediante NPM el módulo `qrcode` y lo implementé en los ficheros correspondientes.
* Personalización de las interfaces del chat.
* Además de número de usuarios conectados, muestran los nicks de todos ellos.

---

# Licencia
![](https://github.com/acalderon2021/Practicas-LTAW/blob/main/P0/wiki/Logo-cc-by-sa.svg)