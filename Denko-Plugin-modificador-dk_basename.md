
# {dk_basename}

Devuelve la parte del path correspondiente al nombre del archivo

### Opciones
* **sufijo**: sufijo (ver la función <i>basename</i> de PHP para entender el comportamiento).

### Ejemplos
```php
<form method="post" action="{$smarty.server.PHP_SELF|dk_basename}">
...
</form>
```