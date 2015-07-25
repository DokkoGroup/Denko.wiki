
# {swp_paginator}
Este bloque es utilizado para el paginado del listado. Dentro de éste se pueden acceder a variables para maquetar el paginador. Estas variables adquieren su valor de forma automática, es decir, se las asigna el listado que lo contiene. Estas variables son:

***dkp_actual:** nro de página actual.
***dkp_last:** nro de la última página (cantidad de páginas).
***dkp_begin:** a partir de cual nro de resultado se está mostrando.
***dkp_end:** hasta cual nro de resultado se está mostrando.
***dkp_results:** resultados por página

La única función propia de este filtro es [SW HRef Page](InnyCMS-funcion-swp_hrefpage)

### Ejemplo
```php
{swp_paginator name="bicicletas"}
  {assign var="buttonsTolerance" value=5}
  {assign var="ini" value=$dkp_actual-$buttonsTolerance}
  {assign var="top" value=$dkp_actual+$buttonsTolerance}
  {if $ini < 1}
    {assign var="ini" value=1}
  {/if}
  {if $top > $dkp_last}
    {assign var="top" value=$dkp_last}
  {/if}
    <div class="paginador">
    <center>
    &nbsp;
    {if $dkp_actual > 1}
      <a href="{swp_hrefpage number=$dkp_actual-1}" title="anterior">&laquo; anterior</a>
    {/if}
    {section name="pagbutts" start=$ini loop=$top+1}
      {if $dkp_actual == $smarty.section.pagbutts.index}
        <span class="actual">{$smarty.section.pagbutts.index}</span>
      {else}
      <a href="{swp_hrefpage number=$smarty.section.pagbutts.index}">{$smarty.section.pagbutts.index}</a>
      {/if}
    {/section}
    {if $dkp_actual != $dkp_last}
      <a href="{swp_hrefpage number=$dkp_actual+1}" title="siguiente">siguiente &raquo;</a>
    {/if}
    </center>
  </div>
{/swp_paginator}
```