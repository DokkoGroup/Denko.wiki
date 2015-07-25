
# {swp_hrefpage}
Sirve para crear una URL hacia el nro de página que recibe como parámetro.

Esta función solo debe usarse dentro del bloque [SW Lister Paginator](InnyCMS-bloque-swp_paginator)

### Parámetro requerido:
***number**: número de página.

### Ejemplo
```php
<a href="{swp_hrefpage number=$dkp_actual-1}" title="anterior">&laquo; anterior</a>
```