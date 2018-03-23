## Linux (Ubuntu)

### Instalamos un servidor web simple

Nuestro juego estará en una página web simple, para poder desarrollarlo en nuestra computadora vamos a necesitar tener instalado un servidor web básico que nos permita mostrar esta página web, que va a estar en nuestra máquina, en un navegador como puede ser el chrome.

Este servidor esta hecho en node.js que es un lenguaje de programación. Por lo cual vamos a instalar: el instalador de node, el node y el servidor web en este orden.

Abrimos un terminal de linea de comandos en nuestra maquina para ejecutar los siguientes comandos.

instalamos nvm (instalador de node)

    wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.33.8/install.sh | bash

cerramos el terminal y lo volvemos a abrir para que tome la instalación.

instalamos node

    nvm install node

instalamos http-server en forma global para nuestra sesión.

    npm install http-server -g

### Instalamos Visual Studio Code

Visual Studio Code es un editor de archivos especializado para programar.

Descargamos el archivo .deb de https://code.visualstudio.com/

Lo instalamos con un doble click o como alternativa abrimos la carpeta donde se descargo y con el botón derecho del mouse tenemos la opción de abrir la linea de comando en esa carpeta.  
En la linea de comando ejecutamos la siguiente orden, reemplazando las x por la versión del archivo que descargamos.

    dpkg -i code_xxxxxxxxxxxx_amd64.deb