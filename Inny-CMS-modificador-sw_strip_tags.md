
# {sw_strip_tags}
Elimina todos los tags y entidades HTML de un texto. La diferencia con el plugin **strip_tags** de Smarty es que este plugin además decodifica las entidades HTML (ej: &nbsp;).

### Parámetros
***longitud**: en caso que se desee truncar el resultado.

### Ejemplos
```php
{$texto1|sw_strip_tags:100}
```