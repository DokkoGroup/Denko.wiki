
# {dk_eval}
Evalúa y retorna el valor de una variable.

### Parámetros

# Requeridos:
* **var**: nombre de la variable en el template.

# Opcionales:
* **assign**: variable del template a la que se asignará el resultado.

### Ejemplos
```php
{dk_eval var="smarty.get."|cat:$nombre_variable_get assign="valor_variable_get"}
```