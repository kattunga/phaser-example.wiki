## Linux (Ubuntu)

### Instalamos un servidor http simple basado en node

instalamos nvm

    wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.33.8/install.sh | bash

cerramos el terminal y lo volvemos a abrir para que tome la instalación.

instalamos node

    nvm install node

instalamos http-server en forma global para nuestra sesión.

    npm install http-server -g

### Instalamos Visual Studio Code

Descargamos el archivo .deb de https://code.visualstudio.com/

Lo instalamos con un doble click o desde linea de comando

    dpkg -i code_xxxxxxxxxxxx_amd64.deb