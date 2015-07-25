
# {sw_is_content}
Retorna si un dato tiene contenido, o simplemente está vacío.

### Parámetros:
*<i>Requeridos</i>
- **content**: contenido que evaluar.
*<i>Opcionales:</i>
- **assign**: nombre de variable a la que asignará el valor retornado.

### Ejemplos
```php
{sw_is_content content=$texto1 assign="is_content"}
{if $is_content}
  {$texto1}
{else}
  El contenido aún está vacío...
{/if}
```