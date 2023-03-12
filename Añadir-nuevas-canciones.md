> _Nota: Ya no existe manera de agregar canciones de manera local.  
> Por favor lee el artículo de Funciones para saber más._

# Subir canciones.

> ## Requisitos básicos.
> Para subir una canción a zxqm será necesario tener una cuenta en [GitHub](https://github.com/join).  
> _Es necesario tener una cuenta en GitHub para hacer cambios en el registro._

## Procedimiento.
### 1. Subir la canción al servidor y obtener su enlace raw.
> Para hacer esto ve al GitHub de [ZXQM-FILES](https://github.com/ZaisYT/ZXQM-FILES) y sube tu canción al repositorio de `/audios`.  
> Luego puedes obtener la canción raw dándole click a la canción, haciendo click derecho en `View Raw` y luego copiar el vínculo.  
>   
> O También puedes obtener el enlace raw modificando este ejemplo:  
> `https://github.com/ZaisYT/ZXQM-FILES/blob/main/audios/{nombre de la canción}.mp3?raw=true`
### 2. Subir la portada de la canción al servidor y obtener su enlace raw.
> Para hacer esto ve al GitHub de [ZXQM-FILES](https://github.com/ZaisYT/ZXQM-FILES) y sube tu canción al repositorio de `/images`.  
> Luego puedes obtener la canción raw dándole click a la canción, haciendo click derecho en el botón `Download` y luego copiar el vínculo.  
>   
> O También puedes obtener el enlace raw modificando este ejemplo:  
> `https://github.com/ZaisYT/ZXQM-FILES/raw/main/images/{nombre de la portada}.jpeg`
### 3. Subir el resto de los datos de la canción al servidor.
> Para hacer esto ve al GitHub de [ZXQM-FILES](https://github.com/ZaisYT/ZXQM-FILES) y modifica el archivo `Song-API.json` ubicado en el directorio root.  
> A continuación agrega los datos al final del archivo JSON:   
> ```
> {
>     "name": "[Nombre de la canción]",
>     "file": "[Raw link de la canción obtenido en el primer paso.]",
>     "imgfile": "[Raw link de la portada de la canción obtenido en el segundo paso.]",
>     "artists": {
>         "1": "[Nombre del artista.]"
>         [Añadir más artistas con el formato de arriba en caso de ser necesario.]
>     }
> },
> ```  
### 4. ¡Disfrutar en ZXQM!