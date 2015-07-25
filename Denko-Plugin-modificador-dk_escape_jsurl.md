
# {dk_escape_jsurl}
Escapa una URL para ser usada en javascript.

### Ejemplos
```php
{capture assign="url"}{dkc_url
  url="action.php"
  action="delete"
  ref=$smarty.server.REQUEST_URI|dk_escape_jsurl
  confirmMessage="¿Desea eliminar el usuario?"
}{/capture}

<a href="{$url}"><img src="images/delete.gif" /></a>
```