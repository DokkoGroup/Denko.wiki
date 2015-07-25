
# {swp_lister}
Este bloque de Smarty se utiliza para mostrar todos los productos de un listado.

### Parámetros:
* <i>Requeridos</i>
- **name**: nombre del listado que se quiere mostrar. Si el sitio no posee un listado con este nombre, lo crea.
* <i>Opcionales:</i>
- **resultsPerPage**: resultados por página que mostrará el listado.
- **orderBy**: ordena el listado en base a un criterio. Por defecto ordena los productos de manera ascendente, tomando en cuenta el campo <i>posición</i>.
- **query**: query SQL para restingir los resultados del listado (aplica un whereAdd).
- **relatedId**: Id de producto. Se utiliza en caso de obtener sólo los productos relacionados a otro producto (relaciones de cardinalidad entre listados).
- **export**: campos del producto que se usarán para mostrar en el listado. Si no se setean estos campos, los trae a todos. Los campos del producto son:
# **id_producto**: ID del producto.
# **texto1**: texto primario.
# **texto2** a **texto10**: textos secundarios.
# **posicion**: número de posición del elemento en el listado.
# **id_listado**: ID del listado que lo contiene.
# **id_archivo:** ID del archivo del producto
# **ids_archivo:** arreglo con los IDs de los archivos del producto.

### Ejemplos

# Ejemplo 1: Listado de productos con una imagen por producto, ordenados por posición
```php
<table cellpadding="0" cellspacing="0">
{swp_lister name="bicicletas" resultsPerPage="30" orderBy="posicion DESC"}
    <tr>
        <td><img src="{swp_url}" border="0" /></td>
    \t<td><b>{$texto1|strip_tags|default:"&nbsp;"}</b></td>
    \t<td><b>{$texto2|strip_tags|default:"&nbsp;"}</b></td>
    \t<td>$ {$texto3|strip_tags|default:"&nbsp;"}</td>
    </tr>
{/swp_lister}
</table>
```

# Ejemplo 2: Listado de productos con dos archivos para descargar por producto, ordenados aleatoriamente
```php
<table cellpadding="2" cellspacing="2">
    <tr>
      <td>nombre</td>
      <td>version DOC</td>
      <td>version PDF</td>
    </tr>
{swp_lister name="archivos" resultsPerPage="30" orderBy="rand()"}
    <tr>
      <td><b>{$texto1|strip_tags|default:"&nbsp;"}</b></td>
      <td><a href="{swp_url type="file" id_archivo=$ids_archivo[0]}">descargar</a></td>
      <td><a href="{swp_url type="file" id_archivo=$ids_archivo[1]}">descargar</a></td>
    </tr>
{/swp_lister}
</table>
```

# Ejemplo 3: Listado de productos con varias imágenes por producto, ordenados por posición y luego por nombre (texto1, en este caso)
```php
<table cellpadding="2" cellspacing="2">
    <tr>
      <th>nombre</th>
      <th>imagenes</th>
    </tr>
{swp_lister name="archivos" resultsPerPage="30" orderBy="posicion desc, texto1 asc"}
    <tr>
      <td><b>{$texto1|strip_tags|default:"&nbsp;"}</b></td>
      <td>
        {foreach from=$ids_archivo item="id_archivo"}
          <img src="{swp_url}" />&nbsp;
        {/foreach}
      </td>
    </tr>
{/swp_lister}
</table>
```

# Ejemplo 4: Listado de productos con una imagen y varios archivos adjuntos por producto
```php
<table cellpadding="2" cellspacing="2">
{swp_lister name="archivos" resultsPerPage="30" orderBy="posicion DESC"}
    <tr>
      <!-- se asume que el 1er archivo es imagen -->
      <td><img src="{swp_url}"></td>
      <td><b>{$texto1|strip_tags|default:"&nbsp;"}</b></td>
      <td>
        <!-- El resto de los archivos son de descarga, por eso comienza desde el índice 1 -->
        {section name="archivos" start=1 loop=6 step=1}
          <a href="{swp_url id_archivo=ids_archivo[$smarty.section.archivos.index]}">descargar</a>
        {/section}
      </td>
    </tr>
{/swp_lister}
</table>
```

# Ejemplo 5: Listado de bandas en la que pertenece un guitarrista

```php
<table cellpadding="2" cellspacing="2">
{swp_lister name="bandas" resultsPerPage="30" relatedId=$smarty.session.id_guitarrista}
    <tr>
      <td><b>{$texto1}</b></td>
      <td>{$texto2}</td>
    </tr>
{/swp_lister}
</table>
```