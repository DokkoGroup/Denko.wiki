
# {dk_link_imgoutover}
Crea un link compuesto por una imagen, que cambia en el mouseover. Este plugin requiere la inclusión del archivo <i>dk.common.js</i>.

### Parámetros

# Requeridos:
* **url**: URL hacia donde se dirige el link.
* **imgout**: imagen que tendrá cuando el mouse no está sobre el link.
* **imgover**: imagen que tendrá cuando el mouse está sobre el link.

### Ejemplos:
```php
{dk_include file="js/dk.common.js" inline="false"}
<ul>
  <li>
    {dk_link_imgoutover
      url = "bicicletas.php"
      imgout = "images/bicicletas_normal.gif"
      imgover = "images/bicicletas_over.gif"
    }
  </li>
  <li>
    {dk_link_imgoutover
      url = "autos.php"
      imgout = "images/autos_normal.gif"
      imgover = "images/autos_over.gif"
    }
  </li>
</ul>
```