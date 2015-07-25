
# {dk_js_hide}...{/dk_js_hide}

Ofusca un texto y retorna el código html que muestra el texto sin ofuscar usando Javascript. Esto es útil para evitar que los crawlers (includo google) vean cosas que no queremos (como una dirección de correo o un texto con poca relevancia que pueda perjudicar el posicionamiento)

### Opciones
* **...**: no tiene

### Ejemplos

## Emeplo 1:
```php
EMail: <span class="noQuieroQueLoVeaUnSpider">{dk_js_hide}{$email}{/dk_js_hide}</span>
```

## Emeplo 2:

```php
EMail: <span class="noQuieroQueLoVeaUnSpider">{dk_js_hide}me@example.com{/dk_js_hide}</span>
```

## Emeplo 3:

```php
{dk_js_hide}
<span class="estoNoSirveParaPosicionarPeroLoQuieroMostrarIgual">
Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco...
<img src="lorem.jpg"/>
</span>
{/dk_js_hide}
```