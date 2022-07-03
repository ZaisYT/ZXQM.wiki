## MANERA 1 [LOCAL]

Para agregar una cancion de manera local tendras que hacer lo siguente:

1. Descargar el proyecto.
2. Agregar el archivo de audio en `source/audios/`.
3. Agregar la portada de la cancion [255x255] en `source/images/`.
4. Agrega un archivo llamado `6.json` (REEMPLAZA EL 6 POR EL ID DE LA CANCION) en `source/others/json/` que tenga el siguiente formato: 
```
{
    "name": "Nueva Cancion", --> NOMBRE DE LA CANCION
    "artist": "Nuevo Artista", --> NOMBRE DEL ARTISTA
    "file": "archivo.mp3", --> NOMBRE DEL ARCHIVO DE AUDIO
    "imgfile": "archivo.jpg" --> NOMBRE DEL ARCHIVO DE LA IMAGEN
}
```
5. Ahora estaria finalizado solo entra a player.html y agrega la id en el query `?id=`. 
EJEMPLO: 
```
player.html?id=6
```

## MANERA 2 [PAG OFICIAL]

Para añadir una cancion en nuestra pagina puedes de estas 2 formas.

1. [Contactarnos](zxqm.cf/contact.html)

2. Subir una Pull Request en github con este formato
```
Nombre de la cancion: example
Artista: example
Link de referencia: youtube.com/?watch=example
Tu correo: example@zxqm.cf
Tu nombre: example name
```

## MANERA 3 [APLICACION]

Para agregar una cancion en nuestra aplicacion puedes hacerlo de esta manera.

1. Descargar el codigo de la aplicacion por medio de [este link](https://github.com/ZaisYT/ZXQM-APP) --> https://github.com/ZaisYT/ZXQM-APP