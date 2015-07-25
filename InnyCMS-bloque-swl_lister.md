
# {swl_lister}
Este bloque de Smarty se utiliza para obtener los datos de todos los listados de un sitio, o sólo un subconjunto de ellos. Se puede definir un subconjunto de listados marcándolos con un flag en el parámetro filter del listado.

Los valores del listado a los que se puede obtener acceso de lectura son:son:

* **id_listado**: ID del listado.
* **nombre**: nombre del listado.
* **alias**: nombre del listado que figura en el inny.
* **cantidad_productos**: cantidad de productos que tiene el listado.
* **id_sitio**: ID del sitio que contiene el listado.
* **metadata**: metadata correspondiente al listado.
* **filtro**: filtro asociado al listado.
* **aud_ins_date**: fecha de inserción del listado.
* **aud_upd_date**: fecha de actualización del listado.

### Parámetros:
* <i>Requeridos</i>
- **name**: nombre del listado que se quiere mostrar. Si el sitio no posee un listado con este
* <i>Opcionales</i>
- **filter**: filtro (etiqueta) que indica un subgrupo de listados.

### Ejemplos

```
[listado_bicicletas]
item = "bicicleta"
nombre = "listado de bicicletas"
parametros = "filter:vehiculo"
...

[listado_camiones]
item = "camión"
nombre = "listado de camiones"
parametros = "filter:vehiculo"
...

[listado_verduras]
item = "verdura"
nombre = "verdulería"
...
```

# Ejemplo 1: Obtengo todos los listados de un sitio
```php
<ul>
  {swl_lister name="full"}
  <li>{$nombre} ({$cantidad_productos})</li>
  {/swl_lister}
</ul>
```

# Ejemplo 2: Obtengo solo los listados flagueados como <i>vehículo</i>
```php
<ul>
  {swl_lister name="full" filter="vehiculo"}
  <li><a href="vehiculos/{$id_listado}/{$nombre}.php">{$nombre} ({$cantidad_productos})</li>
  {/swl_lister}
</ul>
```