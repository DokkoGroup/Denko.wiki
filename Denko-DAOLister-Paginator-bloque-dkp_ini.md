
# {dkp_ini}
Se utiliza para maquetar el paginador de un listado. Sólo dentro de este bloque puede accederse a las variables relacionadas al paginador
* **dkp_actual:** nro de página actual.
* **dkp_last:** nro de la última página del listado
* **dkp_begin:** límite inferior de resultados que muestran en la página actual
* **dkp_end:** límite superior de resultados que muestran en la página actual
* **dkp_results:** Total de resultados del listado.

### Ejemplo
```php
// EJEMPLO DE PAGINADOR
{dkp_ini}

<table class="paginador" cellpadding="0" cellspacing="0">
<tbody>
    <tr>
        <td class="resultados">Resultados: <b>{$dkp_begin}</b> - <b>{$dkp_end}</b> de <b>{$dkp_results}</b></td>
\t<td class="paginado">
            Paginas:
            {if $dkp_actual > 1}
            &nbsp;&nbsp;&nbsp;&nbsp;
            <a href="{dkp_hrefpage number=$dkp_actual-1}">&laquo;&nbsp;Anterior</a>&nbsp;&nbsp;&nbsp;&nbsp;
            <a href="{dkp_hrefpage number=1}">1</a>
            {/if}
            {if $dkp_actual > 3}
            &nbsp;...&nbsp;
            {/if}
            {if $dkp_actual > 2}
            &nbsp;<a href="{dkp_hrefpage number=$dkp_actual-1}">{$dkp_actual-1}</a>&nbsp;
            {/if}
            &nbsp;<b>{$dkp_actual}</b>&nbsp;
            {if $dkp_actual < $dkp_last-0} &nbsp;<a href="{dkp_hrefpage number=$dkp_actual+1}">{$dkp_actual+1}</a>&nbsp; {/if}
            {if $dkp_actual < $dkp_last-3}
            ...&nbsp;<a href="{dkp_hrefpage number=$dkp_last}">{$dkp_last}</a>&nbsp;
            {else}
            {if $dkp_actual < $dkp_last-1} &nbsp;<a href="{dkp_hrefpage number=$dkp_actual+2}">{$dkp_actual+2}</a>&nbsp; {/if}
            {if $dkp_actual < $dkp_last-2} &nbsp;<a href="{dkp_hrefpage number=$dkp_actual+3}">{$dkp_actual+3}</a>&nbsp; {/if}
            {/if}
            {if $dkp_actual < $dkp_last}
            &nbsp;&nbsp;&nbsp;&nbsp;<a href="{dkp_hrefpage number=$dkp_actual+1}">Siguiente&nbsp;&raquo;</a>
            {/if}
        </td>
    </tr>
</tbody>
</table>
{/dkp_ini}
```