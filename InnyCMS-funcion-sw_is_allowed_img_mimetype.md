
# {sw_is_allowed_img_mimetype}
Retorna si el mime de una imagen es soportado por el sistema.

### Parámetros:
*<i>Requeridos</i>
- **mime**: mime de la imagen
*<i>Opcionales:</i>
- **assign**: nombre de la variable a la que se asignará el resultado.

### Ejemplos
```php
<table cellpadding="2" cellspacing="2">
  {swp_lister name="archivos" resultsPerPage="30" orderBy="posicion DESC"}
    <tr>
    {foreach from=$ids_archivo item="id_archivo"}
      <td>
        {swp_get_fileinfo id=$id_archivo assign="fileinfo"}
        {sw_is_allowed_img_mimetype mime=$fileinfo.mime assign="is_allowed"}
        {if $is_allowed}
          <img src="images/icon_image.gif" />
        {else}
          <img src="images/icon_binary_file.gif" />
        {/if}
      </td>
    {/foreach}
    </tr>
  {/swp_lister}
</table>
```