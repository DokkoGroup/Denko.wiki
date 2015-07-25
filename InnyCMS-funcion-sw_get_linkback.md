
# {sw_get_linkback}
Obtiene el link a la página anterior.

### Parámetro  Opcional
- **default**: a que URL se dirige en caso de no encontrar el referer. Por default, este valor es <i>index.php</i>.

### Ejemplos:
```php
<a href="{sw_get_linkback}" title="volver">volver</a>

<a href="{sw_get_linkback default="caracteristicas.php"}" title="volver">volver al listado de características</a>
```