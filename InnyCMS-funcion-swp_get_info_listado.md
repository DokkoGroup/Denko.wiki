
# {swp_get_info_listado}
Retorna los datos principales del Listado. Los valores que se obtienen son:
* **id_listado**: ID del listado.
* **nombre**: nombre del listado.
* **cantidad_elementos**: cantidad de elementos del listado.

### Parámetros:
*<i>Requeridos:</i>
- **name**: nombre del listado
- **assign**: variable del template donde se seteará la información del listado

### Ejemplos
```php
{swp_get_info_listado assign="data_listado" name="bicicletas"}
<a href="vehiculos/{$data_listado.id_listado}/{$data_listado.nombre}.php">bicicletas ({$data_listado.cantidad_elementos})</a>
```