El protocolo [Open Graph](https://ogp.me/) permite que cualquier página lleve incrustada información adicional a modo de metadatos, permitiendo que esta se convierta en un 'objeto enriquecido', útil para redes sociales y lectores RSS.

El objetivo de esta entrada es simple, tenemos una tarea en la que debemos trabajar con XML para hacer feeds RSS. Durante varias clases nos hemos topado con el mismo problema, lectores como Feedly o Inoreader no logran representar las imágenes que estamos tratando de incrustar. Sin embargo, en ciertos enlaces parece que el lector si representa la imagen, aunque no la que hemos definido.

Revisando estos sitios e inspeccionando el head, podemos ver unas etiquetas `meta` especiales con el atributo `og:image` y un valor con referencia a un enlace, este nos lleva a una imagen.

Por ejemplo, dado [un sitio](https://pablomagaz.com/blog), inspeccionamos el contenido del documento y abrimos la sección head, buscamos dentro de ella hasta encontrar el meta que buscamos

```HTML
<meta property="og:image" content="https://pablomagaz.com/assets/images/share/ElBlogIsomorfico.png">
```

Si navegamos hasta la dirección que hat dentro de la propiedad `content` podremos ver una imagen como la siguiente:
<br>
<div align="center">
    <img src="https://pablomagaz.com/assets/images/share/ElBlogIsomorfico.png" width="500">
</div>

Curiosamente es la misma que el lector representa.

Haciendo más pruebas con [otra web](https://developers.google.com/web/fundamentals/performance/http2) realizando el mismo procedimiento nos encontramos con el mismo resultado:
```HTML
<meta property="og:image" content="https://developers.google.com/web/images/social-webfu-16x9.png">
```
<br>
<div align="center">
    <img src="https://developers.google.com/web/images/social-webfu-16x9.png" width="500">
</div>

Entonces vemos que se sigue el mismo patrón, al introducir en nuestro feed un enlace a un sitio, el lector buscará dentro de este la etiqueta de la que hablamos (siguiendo el protocolo Open Graph), si la encuentra, la representará, si no, no mostrará nada.

He preparado un script sencillo para comprobar si una web contiene esta etiqueta:
```JavaScript
const find = () => {
    let metas = Object.values(document.getElementsByTagName('meta'))
    
    l1:
    for (let i = 0; i < metas.length; i++) {
        const el = Object.values(metas[i].attributes);
        for (let e = 0; e < el.length; e++) {
            if (el[e].value === 'og:image') {
                console.log(metas[i].content)
                break l1;
            }
        }

    }
}
```

Para ejecutarlo basta con abrir la Dev Tools y entrar en la consola, pegar el snippet mostrado arriba y lanzar la función (`find()`).
Si la búsqueda da resultado, mostrará por consola el enlace, si no, devolverá `undefined`

Este protocolo incorpora más propiedades a parte de la `og:image`, así como descripciones, títulos, vídeo, etc., pero lo que nos interesa para esta tarea es dicha etiqueta, por lo tanto, podemos incrustar en nuestros documentos dicha etiqueta de la siguiente forma:

```HTML
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta property="og:image" content="https://#ENLACE_A_LA_IMAGEN">
    ...
```
Cuando el lector analice nuestro sitio, obtendrá la imagen y la mostrará en el resumen.