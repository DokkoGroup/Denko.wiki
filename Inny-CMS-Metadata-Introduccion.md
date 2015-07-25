

El principal motivo de utilizar la metadata es para que los contenidos y listados sean más claros para los usuarios del Sitio Web.

### Ventajas
* Los nombres son más claros, de otra manera se muestran como se definieron en el template. Por ejemplo, usando la metadata el usuario vería que su listado se llama "Listado de Bicicletas Mountain Bike" en lugar "listado_bicicletas_mb".
* La actualización de los datos es más clara. La entrada de datos (input) está más acorde al tipo de dato en cuestión. Por ejemplo, si el texto corresponde a un precio (o sea, solo un número) no es necesario mostrar un WYSIWYG, mas bien mostrar un INPUT TEXT.

### Tener en cuenta
* La metadata debe definirse en el archivo _CONFIG.ini_, junto con el ID del sitio.
* La especificación de los valores debe ser en [formato INI](http://es.wikipedia.org/wiki/INI_(extensi%C3%B3n_de_archivo)).
* Cada metadata definida para un contenido o un listado debe estar en su propia sección. El nombre de la sección debe ser el nombre definido en el template, y un prefijo. El prefijo de una sección referente a un listado debe ser <i>listado~_</i>, y el de un contenido debe ser <i>contenido~_</i>.
* Los parámetros extra se setean de la forma _nombre1:valor1|nombre2:valor2..._.

### Ejemplos
```
[contenido_portada_texto]
nombre = "Texto la portada"
tipo = "richtext"

[contenido_portada_imagen]
nombre = "Imagen la portada"
tipo = "image"
parametros = "width:640|height:480|quality:90"

[listado_celulares]
nombre = "Catálogo de celulares"
item = "celular"
archivo_cantidad = "1"
archivo_tipo = "image"
archivo_parametros = "width:320|height:240|quality:75"
texto_cantidad = "2"
texto_1_nombre = "nombre"
texto_1_tipo = "text"
texto_2_nombre = "descripción"
texto_2_tipo = "textarea"
```

```php
<img src="{sw_getconfig type="image" name="portada_imagen" mode="url"}" />
<br />
{sw_getconfig name="portada_texto" type="richtext"}


<table cellpadding="2" cellspacing="2">
  <thead>
    <tr>
      <th>&nbsp;</th>
      <th>nombre</th>
    </tr>
  </thead>
  <tbody>
  {swp_lister name="celulares" resultsPerPage="30" orderBy="posicion desc, texto1 asc"}
    <tr>
      <td><img src="{swp_url type="thumb" width="80" height="60"}" /></td>
      <td>
        <h1>{$texto1}</h1>
        <p>{$texto2}</p>
      </td>
    </tr>
  </tbody>
  {/swp_lister}
</table>
```