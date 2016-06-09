Los navegadores pueden soportar enlaces e imágenes pero debemos de tener en cuenta a aquellos que solo despliegan o muestran formato de solo texto.


Cuando un navegador no soporta abrir algún tipo de archivo este tratara de abrir el archivo en alguna aplicación o con algún plugin de tu computadora.


Pero que hay de "Flash" el cual a sido uno de los plugins que se ha extendido por años.


BBC y CNN News utilizan este plugin para mostrar sus videos. 


Aunque el uso de Flash tiene sus desventajas debido a que puede crashear tu navegador o quizá notes una mayor lentitud en tu computadora, podrás notar que tarda mas en cargar tu sitio Web.


## Que trata de hacer HTML5 con esto?

Para hacer mas placentera la experiencia de usuario introduce la etiqueta **video ** como tambien la de **audio**.
 
**Primera opcion para mostrar un video**

    `<video src="http://disintlmedia-a.akamaihd.net/emea/kaltura/content/r71v1/entry/data/561/636/1_7e5nerdu_0_q0gqynin_2.mp4" width="500px" heigh="500px" controls>
</video>`


**Segunda opcion para mostrar un video**

   `<video width="500px" heigh="500px" controls>`

        <source  src="http://disintlmedia-a.akamaihd.net/emea/kaltura/content/r71v1/entry/data/561/636/1_7e5nerdu_0_q0gqynin_2.mp4"  type="video/mp4">

        <source src="movie.ogg" type="video/ogg">


        Texto que aparece si tu navegador no soporta el video con ninguno de los formatos.


    `</video>`