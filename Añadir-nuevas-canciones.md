# Para agregar nuevas canciones a ZXQM es muy facil, ahora te mostrare las 2 maneras.

## MANERA 1 [LOCAL]

Para agregar una cancion de manera local tendras que hacer lo siguente:

1. Descargar el proyecto.
2. Agregar el archivo de audio en `source/audios/`.
3. Agregar la portada de la cancion [255x255] en `source/audios/`.
4. Entrar en el archivo `player.js` ubicado en `source/scripts/` mediante tu editor de codigo.
5. Ahi encontraras unas Arrays llamadas `filenames` y `imgfilenames`.
6. Agrega una coma al final y pon entre comillas el nombre de los archivos de imagen y de audio. EJEMPLO: `var filenames = ["placeholder.ogg", "NenaMaldicion.mp3", "song1.ogg", "nuevacancion.mp3"];`
`var imgfilenames = ["placeholder.ogg", "NenaMaldicion.jpg", "song1.jpg", "nuevacancion.jpg"];`
7. Agrega un archivo Json que contenga el nombre y artista de la cancion en la carpeta `source/others/json/`
