
# {dk_hasmessages}
Averigua si existen mensajes que mostrar

### Parámetros Opcionales
* **type**: Tipo de mensaje ('ERROR', 'OK' o 'WARNING').

### Ejemplos

# Ejemplo 1: Muestro todos los mensajes
```php
{dk_hasmessages assign="hasmessages"}
{if $hasmessages}
  {dk_showmessages}
    {if $dkm_type == "OK"}
      <span class="message_ok">{$dkm_message}</span>
    {elseif $dkm_type == "ERROR"}
      <span class="message_error">{$dkm_message}</span>
    {else}
      <span class="message_warning">{$dkm_message}</span>
    {/if}
  {/dk_showmessages}
{/if}
```

# Ejemplo 2: Muestro sólo los mensajes de error
```php
{dk_hasmessages type="ERROR" assign="has_error_messages"}
{if $has_error_messages}
  {dk_showmessages type="ERROR"}
      <span class="message_error">{$dkm_message}</span>
  {/dk_showmessages}
{/if}
```