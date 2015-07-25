
# {dk_showmessages}
Muestra mensajes de error, ok y alerta.

Los mensajes son seteados desde PHP por las funciones Denko::addOkMessage, Denko::addErrorMessage y/o Denko::addWarningMessage. Dentro del bloque se setean las varibles:
* **dkm_type**: tipo de mensaje (puede ser 'OK', 'ERROR' o 'WARNING').
* **dkm_message**: mensaje.

### Parámetros Opcionales
* **type**: Tipo de mensaje que se desea mostrar ('ERROR', 'OK' o 'WARNING'). Si no está seteado este parámetro mostrará todos los mensajes, sin importar el tipo.

### Ejemplos

# Ejemplo 1: Muestro todos los mensajes
```php
{dk_showmessages}
  {if $dkm_type == "OK"}
    <span class="message_ok">{$dkm_message}</span>
  {elseif $dkm_type == "ERROR"}
    <span class="message_error">{$dkm_message}</span>
  {else}
    <span class="message_warning">{$dkm_message}</span>
  {/if}
{/dk_showmessages}
```
<BR>

# Ejemplo 2: Muestro sólo los mensajes de error
```php
{dk_showmessages type="ERROR"}
    <span class="message_error">{$dkm_message}</span>
{/dk_showmessages}
```