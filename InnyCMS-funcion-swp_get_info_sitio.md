
# {swp_get_info_sitio}
Retorna los datos principales del Sitio.
* **nombre_sitio**: nombre del sitio.
* **url**: URL del sitio.

### Parámetros:
*<i>Requeridos:</i>
- **assign**: variable del template donde se seteará la información del sitio.

### Ejemplos
```php
{swp_get_info_sitio assign="data_sitio"}
<head>
  <title>{data_sitio.nombre_sitio} :: Inicio</title>
  ...
</head>
```