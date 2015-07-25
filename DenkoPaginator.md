Este bloque es utilizado para el paginado del listado. Dentro de éste se pueden acceder a variables para maquetar el paginador. Estas variables adquieren su valor de forma automática, es decir, se las asigna el DAOLister que lo contiene. Estas variables son:

***dkp_actual**: Nro de página actual.
***dkp_last**: Nro de la última página (cantidad de páginas).
***dkp_begin**: A partir de cual nro de resultado se está mostrando.
***dkp_end**: Hasta cual nro de resultado se está mostrando.
***dkp_results**: Resultados por página

La única función propia de este filtro es [Paginator HRef Page|#dkp_hrefpage]

Tag Smarty: **dkp_ini**

### Paginator HRef Page#[|dkp_hrefpage]
Esta función sirve para crear una URL hacia el nro de página que recibe como parámetro.

Tag Smarty: **dkp_hrefpage**

# Parámetro Obligatorio:
***number**: número de página.

### Ejemplo
```php
{dkp_ini}
  <table>
    <tr>
      <td>Resultados: {$dkp_begin} - {$dkp_end} de {$dkp_results}</td>
      <td>P&aacute;ginas:&nbsp;&nbsp;</td>
      {if $dkp_actual > 1}
        <td>
          <a href="{dkp_hrefpage number=$dkp_actual-1}">anterior</a>
          <a href="{dkp_hrefpage number=1}" class="Number">1</a>
        </td>
      {/if}
      {if $dkp_actual > 3}
        <td>&nbsp;...&nbsp;</td>
      {/if}
      {if $dkp_actual > 2}
        <td>&nbsp;<a href="{dkp_hrefpage number=$dkp_actual-1}">{$dkp_actual-1}</a>&nbsp;</td>
      {/if}
      <td>&nbsp;<b>{$dkp_actual}</b>&nbsp;</td>
      {if $dkp_actual < $dkp_last}
        <td>&nbsp;<a href="{dkp_hrefpage number=$dkp_actual+1}">{$dkp_actual+1}</a>&nbsp;</td>
      {/if}
      {if ($dkp_actual+1) < $dkp_last}
        <td>&nbsp;...&nbsp;<a href="{dkp_hrefpage number=$dkp_last}">{$dkp_last}</a>&nbsp;</td>
      {/if}
      {if $dkp_actual < $dkp_last}
        <td>&nbsp;<a href="{dkp_hrefpage number=$dkp_actual+1}">siguiente</a></td>
      {/if}
    <tr>
  <table>
{/dkp_ini}
```