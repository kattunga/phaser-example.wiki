### Que necesitamos

* Un editor: Visual Studio Code
* Un servidor web simple: Node
* Un framework Phaser

Vamos a necesitar un servidor web local para trabajar, para esto usamos node.

    npm install http-server -g

Creamos una carpeta en nuestra computadora donde guardar nuestro juego

Supongamos que la la carpeta la creamos en 

    ~/git/juegos/prueba

adentro guardamos en engine de phaser

https://github.com/photonstorm/phaser/releases/download/v3.3.0/phaser.min.js  

dentro creamos otra carpeta llamada assets donde vamos a guardar alguna imagenes para el juego

http://labs.phaser.io/assets/skies/space3.png  
http://labs.phaser.io/assets/sprites/phaser3-logo.png  
http://labs.phaser.io/assets/particles/red.png  

En el raiz de nuestro proyecto donde guardamos el engine creamos 2 archivos:

index.html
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

abrimos la consola en la carpeta exterior y ejecutamos el servidor web

```
christian@katt-lnvo:~/git/juegos$ http-server prueba
Starting up http-server, serving prueba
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