Creamos una carpeta en nuestra computadora donde guardar nuestros juegos

    ~/juegos

dentro de esta carpeta creamos otra con el nombre del juego que vamos a hacer en este ejemplo.

    ~/juegos/ejemplo

Dentro de esta carpeta vamos a guardar un archivo que nos brinda el framework para poder desarrollar de forma simple un juego en lenguaje javascript.

Descargamos el archivo de la siguiente dirección y lo guardamos en la carpeta `~/juegos/ejemplo`.  
Hace click con el botón derecho del mouse en el link siguiente y selecciona `Guardar enlace como...`

https://github.com/photonstorm/phaser/releases/download/v3.3.0/phaser.min.js  

Dentro de la carpeta ejemplo creamos otra carpeta llamada `assets` donde vamos a guardar algunas imágenes que vamos a usar para armar nuestro juego ejemplo.

    ~/juegos/ejemplo/assets

Dentro de esta carpeta vamos a guardar los siguientes archivos, los descargamos de la misma manera.

http://labs.phaser.io/assets/skies/space3.png  
http://labs.phaser.io/assets/sprites/phaser3-logo.png  
http://labs.phaser.io/assets/particles/red.png  

En el raíz de nuestro proyecto `~/juegos/ejemplo` vamos a crear 2 archivos nuevos:

Uno de estos archivos va a ser una pagina web básica (en blanco) que va a contener el juego en una ventana y el otro archivo es el código de nuestro juego.

Estos 2 archivos podemos crearlos cuan cualquier editor de texto simple.

El primer archivo es nuestra página web, se va a llamar `index.html`

```
<!DOCTYPE html>
<html>
<head>
    <script src="phaser.min.js"></script>
</head>
<body>
    <script src="index.js"></script>
</body>
</html>
```

index.js

```
var config = {
    type: Phaser.AUTO,
    width: 800,
    height: 600,
    physics: {
        default: 'arcade',
        arcade: {
            gravity: { y: 200 }
        }
    },
    scene: {
        preload: preload,
        create: create
    }
};

var game = new Phaser.Game(config);

function preload ()
{
    this.load.image('sky', 'assets/skies/space3.png');
    this.load.image('logo', 'assets/sprites/phaser3-logo.png');
    this.load.image('red', 'assets/particles/red.png');
}

function create ()
{
    this.add.image(400, 300, 'sky');

    var particles = this.add.particles('red');

    var emitter = particles.createEmitter({
        speed: 100,
        scale: { start: 1, end: 0 },
        blendMode: 'ADD'
    });

    var logo = this.physics.add.image(400, 100, 'logo');

    logo.setVelocity(100, 200);
    logo.setBounce(1, 1);
    logo.setCollideWorldBounds(true);

    emitter.startFollow(logo);
}
```

Usando el botón derecho del mouse abrimos el terminal la carpeta exterior `~/juegos`.

y ejecutamos el siguiente comando que va a prender el servidor web de nuestra máquina para poder ver la página web que creamos.

    http-server ejemplo

Si está bien vemos que el comando devuelve los siguientes mensajes.

```
Starting up http-server, serving ejemplo
Available on:
http://127.0.0.1:8080
http://10.10.10.8:8080
Hit CTRL-C to stop the server
```

abrimos el explorador en la dirección http://127.0.0.1:8080 y veremos nuestro primer juego

## Que es lo que hicimos?

Creamos 3 elementos:
* Un fondo
* Un objeto que se mueve
* Otro objeto que sigue al anterior (fuego)