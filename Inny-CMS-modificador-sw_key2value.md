
# {sw_key2value}
Dado el valor de un texto de tipo select, retorna el texto que corresponde a esa clave.

Recordar que el valor de un texto de tipo select contiene la clave, y no el valor del dato.

Este plugin sólo funciona con textos en productos de un listado; no funciona en contenidos.

En caso de usarse con un producto obtenido con el plugin [swp_get_producto](InnyCMS-funcion-swp_get_producto) o similar, debe setearse como 2do parámetro el ID del producto o el nombre del listado al que pertenece.

### Opciones

- **1er parámetro:** [INTEGER] Requerido. Numero del campo de texto (1 al 10)
- **2do parámetro:** [INTEGER|STRING] Opcional. ID del producto, o nombre del listado al que pertenece. Ese parámetro es requerido si el producto no está dentro del bloque [swl_lister](InnyCMS-bloque-swl_lister).

### Ejemplos

```
[listado_celulares]
item   = "celular"
nombre = "celulares"
texto_cantidad = "3"
texto_1_tipo = "text"
texto_1_nombre = "marca"
texto_2_tipo = "text"
texto_2_nombre = "modelo"
texto_3_tipo = "select"
texto_3_nombre = "color"
texto_3_parametros = "options:{1:negro,2:blanco,3:naranja}|default:1"
...
```

# Ejemplo 1: mostrar el campo de un producto dentro del bloque <i>swp_lister</i>

```php
<table cellpadding="0" cellspacing="0">
<tbody>
{swp_lister name="celulares" resultsPerPage="10"}
  <tr>
    <td>{$texto1}</td>
    <td>{$texto2}</td>
    <td>{$texto3|sw_key2value:3}</td> // tiene el valor 3 porque es el campo es "texto3"
  </tr>
{/swp_lister}
</tbody>
</table>
```

# Ejemplo 2: mostrar el campo de un producto fuera del bloque <i>swp_lister</i>

```php

// Obtengo el producto
{swp_get_producto id="666" assign="taza"}

// O puedo usar el plugin swp_get_producto_por_posicion
{swp_get_producto_por_posicion nombre_listado="tazas" posicion="3" assign="taza"}

// Esto muestra el color de la taza
{$taza.texto3|sw_key2value:3:666}

// Esto también muestra el color de la taza
{$taza.texto3|sw_key2value:3:"tazas"}
```