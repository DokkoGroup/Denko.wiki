
# {sw_filename}
Convierte una cadena de texto en un formato válido de nombre de archivo (sin extensión, obvio).
Por ejemplo, es muy útil para convertir el nombre de un listado a una url que referencia a un archivo PHP.

### Opciones
- **1er parámetro:** caracter con cual se reemplazará los espacios (default: ~_ ).

### Ejemplos

# Ejemplo 1: Botonera con links
```php
{sw_getconfig name="tipos_alojamientos" assign="alojamientos" type="text"}
{sw_linesplit value=$alojamientos assign="alojamientos"}
<ul>
{foreach from=$alojamientos item="alojamiento"}
  <li><a href="{$alojamiento|sw_filename}.php" title="{$alojamiento}">{$alojamiento}</li>
{/foreach}
</ul>
```