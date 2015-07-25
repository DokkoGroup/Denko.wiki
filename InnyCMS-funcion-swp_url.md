
# {swp_url}
Esta función sirve para crear la url correspondiente al archivo del producto.

### Parámetros (opcionales):
* **id_archivo**: Id del producto al que hará referencia la URL. Por defecto, asume el que tendrá seteado el template en ese momento (en caso de no estar seteado, lanzará un error).
* **type**: tipo de URL que generará. type sólo puede tener estos valores:
- **image:** genera la url para mostrar la imagen (este valor es por defecto).
- **file:** genera la url para descarga del archivo.
- **flash:** genera la url para mostrar un flash.
- **thumb:** genera la url para mostrar la imagen con tamaño menor. Recibe estos parámetros adicionales:
* **width:** ancho de la imagen (default: 60)
* **height:** alto de la imagen (default: 60)
* **quality:** calidad de la imagen. Debe ser entre 10 y 100 (default: 80)
**Tener en cuenta**: Si sólo se pasa uno de los parámetros de tamaño (width o height), el faltante lo calcula en proporción al seteado.
- **crop:** genera la url para mostrar la imagen recortada para rellenar el espacio requerido. Recibe estos parámetros adicionales:
* **width:** ancho de la imagen (obligatorio)
* **height:** alto de la imagen (obligatorio)
* **quality:** calidad de la imagen. Debe ser entre 10 y 100 (default: 80)
**Tener en cuenta**: Si sólo se pasa uno o ninguno de los parámetros width / height, el modo crop opera igual que el modo thumb.

### Ejemplos

# Ejemplo 1: mostrar una imagen
```php
<table cellpadding="0" cellspacing="0">
{swp_lister name="bicicletas"}
  <tr>
    <td>{$texto1}</td>
    <!-- NO se pasan por parámetro la variables:
         - type: por defecto el type es "image"
         - id_archivo, porque asume que el valor seteado es $id_archivo
    -->
    <td><img src="{swp_url type="image"}" border="0" /></td>
  </tr>
{/swp_lister}
</table>
```

# Ejemplo 2: Ejemplo para un archivo de descarga
```php
<table cellpadding="0" cellspacing="0">
{swp_lister name="bicicletas"}
  <tr>
    <td>{$texto2}</td>
    <!-- NO se pasa por parámetro la variable id_archivo, porque asume que el valor
         seteado es $id_archivo
    -->
    <td><a href="{swp_url type="file"}" border="0" />descargar</a></td>
  </tr>
{/swp_lister}
</table>
```

# Ejemplo 3: Ejemplo de listado con imagen de producto y un archivo de descarga
```php
<table cellpadding="0" cellspacing="0">
  <tr>
    <td>foto</td>
    <td>nombre</td>
    <td>descripción</td>
    <td>archivo</td>
  </tr>
  {swp_lister name="bicicletas"}
  <tr>
    <!-- Acá el parámetro type="image" lo uso de gusto.... -->
    <td><img src="{swp_url type="image"}" border="0" /></td>
    <td>{$texto1}</td>
    <td>{$texto2}</td>
    <td><a href="{swp_url type="file" id_archivo=$ids_archivo[1]}" border="0" />descargar</a></td>
  </tr>
  {/swp_lister}
</table>
```

# Ejemplo 4: Mostrar imagen de producto, sin estar dentro de un listado.
```php
  <img src="{swp_url type="image" id_producto="66"}" border="0" />
```

# Ejemplo 5: Armar link de descarga de un producto, sin estar dentro de un listado.
```php
  <a href="{swp_url type="file" id_producto="66"}">descargar</a>
```

# Ejemplo 6: Mostrar una imagen en modo CROP
```php
  <img src="{swp_url type='crop' width='62' height='46'}" alt="" width="62" height="46"/>
```