# 📚 Wiki del Proyecto:

## Índice

1. [📌 Documentación Técnica](#-documentación-técnica)
2. [🧑‍💻 Manual de Usuario](#-manual-de-usuario)
3. [🚀 Mejoras](#-mejoras-futuras)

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

- `main.js`: Archivo principal que inicia la aplicación Electron y crea la ventana principal.
- `preload.js`: Script que se ejecuta antes de que la página web se cargue en la ventana, utilizado para exponer APIs seguras al renderer.
- `chat-client.js`: Scrip que gestiona la lógica del cliente web para el chat
- `index.html`, `index.css`, `index.js`: Archivos que definen y controlan la interfaz de usuario de la aplicación (clientes) a través del navegador.
- `chat-server.js`: Script que gestiona el servidor de chat en tiempo real con Node.js, Express y Socket.IO.
- `renderer.js`, `renderer.html`, `renderer.css`: Script que definen y controlan la interfaz gráfica del servidor y la conectan con las funcionalidades de este servidor en Electron.
- `package.json`: Archivo de configuración del proyecto, que incluye dependencias y scripts.
- `logo-urjc.png`, `notificacion.mp3`: Archivos para completar la parte audiovisual



---

## 🧑‍💻 Manual de Usuario


---

## 🚀 Mejoras

