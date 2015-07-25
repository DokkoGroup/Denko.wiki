
# {swp_get_fileinfo}
Obtiene información acerca de un archivo. La información que retorna es:
* **filename**: nombre original del archivo
* **mime**: MIME del archivo
* **size**: tamaño (en bytes) del archivo
* **description**: descripción del archivo cargada desde el [[InnyCMS]]

### Parámetros:
* <i>Opcionales:</i>
- **id**: id del archivo (default: lo obtiene de la variable $id_archivo que este seteada en ese momento en el template). Si el archivo no existe, no asigna valor alguno.
- **assign:** nombre de la variable donde se asignará el resultado (default: lo setea en variables de template).

### Ejemplos

# Ejemplo: Muestro un ícono de descarga dependiendo el tipo (mime) del archivo
```php
<table cellpadding="2" cellspacing="2">
  {swp_lister name="archivos" resultsPerPage="30" orderBy="posicion DESC"}
    {swp_get_fileinfo}
    {if !empty($mime)} {* Primero me fijo si hay archivo que descargar *}
      <tr>
        <td>
          {if $mime == "application/msword"}
            <img src="images/icon_word.gif" />
          {elseif $mime == "application/pdf"}
            <img src="images/icon_pdf.gif" />
          {/if}
        </td>
        <td><a href="{swp_url type="file"}" title="descargar el archivo {$filename}">{$filename}</a></td>
      </tr>
    {/if}
  {/swp_lister}
</table>
```