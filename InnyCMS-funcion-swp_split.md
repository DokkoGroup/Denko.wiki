
# {swp_split}
Convierte en arreglo los datos contenidos en un texto. Fue pensado para el caso de guardar texto en una de los campos de un producto (_texto1_, _texto2_ o _texto3_) y luego mostrarlo de manera separada (por ejemplo, como varios datos en una tabla, o una lista de emails).

Para los casos típicos, donde el contenido se separan por líneas y el texto no está enriquecido con contenido HTML, conviene utilizar el plugin [sw_linesplit](InnyCMS-funcion-sw_linesplit).

### Parámetros:
* <i>Requeridos</i>
- **value**: valor que será trozado
- **assign**: nombre de la variable a la que se asignará el arreglo de valores
- **delimiter**: delimitador de las subcadenas

* <i>Opcionales:</i>
- **regex:** indica si el delimitador es una expresión regular (default: false)
- **allowEmpty:** indica si el arreglo contendrá items vacíos (default: false)

### Ejemplos
```php
{swp_split value=$texto2 delimiter="
" assign="texto2"}
```