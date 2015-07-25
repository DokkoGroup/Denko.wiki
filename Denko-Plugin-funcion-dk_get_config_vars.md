
# {dk_get_config_vars}
Obtiene una configuración del archivo de texto *.conf de Smarty.

### Parámetros

# Requeridos:
* **name**: nombre de la configuración.

# Opcionales:
* **assign**: variable del template a la que se asignará el resultado.

### Ejemplos
```php
<h1>{dk_get_config_vars name="tipo_"|cat:$nombre_tipo}</h1>
```