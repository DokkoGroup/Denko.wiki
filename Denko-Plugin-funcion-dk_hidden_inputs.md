
# {dk_hidden_inputs}
Crea hidden inputs en función a los parámetros GET.

### Parámetros

# Opcionales:
* **ignore**: variables que se ignorarán en la creación de inputs.

### Ejemplos:
```php
<form method="get" action="{$smarty.server.PHP_SELF|dk_basename}">
  {dk_hidden_inputs ignore="nombre"}
  <input type="text" name="nombre" value="{$smarty.get.nombre}" />
  &nbsp;
  <input type="submit" value="enviar" />
</form>
```