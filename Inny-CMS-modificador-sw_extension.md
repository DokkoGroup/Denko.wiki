
# {sw_extension}
Obtiene la extensión del nombre de un archivo

### Ejemplos
```php
{if $filename|sw_extension == "doc"}
  Este archivo es un WORD
{else}
  Este archivo no es un WORD
{/if}
{* Este caso contempla que la extensión pueda estar en mayúscula *}
{if $filename|sw_extension|lower == "doc"}
  Este archivo es un WORD
{else}
  Este archivo no es un WORD
{/if}
{* Este ejemplo es más pro *}
{assign var="extension" value=$filename|sw_extension|lower}
{if $extension == "doc"}
   <img src="images/icon_word.gif" />
{elseif $extension == "pdf"}
   <img src="images/icon_pdf.gif" />
{else}
   <img src="images/icon_other.gif" />
{/if}
```