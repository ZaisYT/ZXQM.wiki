# Para agregar nuevas canciones a ZXQM es muy facil, ahora te mostrare las 2 maneras.

## MANERA 1 [LOCAL]

Para agregar una cancion de manera local tendras que hacer lo siguente:

1. Descargar el proyecto.
2. Agregar el archivo de audio en `source/audios/`.
3. Agregar la portada de la cancion [255x255] en `source/images/`.
4. Entrar en el archivo `player.js` ubicado en `source/scripts/` mediante tu editor de codigo.
5. Ahi encontraras unas Arrays llamadas `filenames` y `imgfilenames`.
6. Agrega una coma al final y pon entre comillas el nombre de los archivos de imagen y de audio. 
EJEMPLO:
```
var filenames = ["placeholder.ogg", "NenaMaldicion.mp3", "song1.ogg", "nuevacancion.mp3"];

var imgfilenames = ["placeholder.ogg", "NenaMaldicion.jpg", "song1.jpg", "nuevacancion.jpg"];
```
7. Agrega un archivo Json llamado `3.json` (REEMPLAZA EL 3 POR EL NUMERO DE LA CANCION EN EL ARRAY) que contenga el nombre y artista de la cancion en la carpeta `source/others/json/`. 
EJEMPLO: 
```
{
    "name": "Nueva Cancion",
    "artist": "Nuevo Artista"
}
```
8. Ahora estaria finalizado solo entra a player.html y agrega la id en el query `?id=`. 
EJEMPLO: 
```
player.html?id=3
```
(recuerda que las ids son por orden de array [de 0 a inf]).

## MANERA 2 [PAG OFICIAL]

Para añadir una cancion en nuestra pagina puedes de estas 2 formas.

1. [Contactarnos](zxqm.cf/contact.html)

2. Subir una Pull Request en github  con este formato
```
Nombre de la cancion: example
Artista: example
Link de referencia: youtube.com/?watch=example
Tu correo: example@zxqm.cf
Tu nombre: example name
```