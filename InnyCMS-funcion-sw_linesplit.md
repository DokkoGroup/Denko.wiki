
# {sw_linesplit}
Al igual que el plugin [swp_split](InnyCMS-funcion-swp_split), convierte en arreglo los datos contenidos en un texto. La diferencia es que el delimitador será el ~<br~>, limpia todo el contenido de tags HTML, no retorna índices vacíos, elimina todos los saltos de línea y elimina todos los espacios al comienzo y final (o sea, aplica trim). Es ideal para contenidos que están separados por lineas y deben manipularse por separado (por ejemplo listados de mails, items de botoneras, etc).

### Parámetros
* <i>Requeridos</i>
- **value**: valor que será trozado
- **assign**: nombre de la variable a la que se asignará el arreglo de valores

### Ejemplos
```php
{sw_linesplit value=$texto2 delimiter="
" assign="texto2"}
```