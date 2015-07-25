
# |dk_js_hide

Ofusca un texto y retorna el código html que muestra el texto sin ofuscar usando Javascript. Esto es útil para evitar que los crawlers (includo google) vean cosas que no queremos (como una dirección de correo o un texto con poca relevancia que pueda perjudicar el posicionamiento)

### Opciones
* **charset**: charset (default: _ISO-8859-1_).

### Ejemplos

## Emeplo 1:
```php
EMail: <span class="noQuieroQueLoVeaUnSpider">{$email|dk_js_hide}</span>
```

## Emeplo 2:
```php
EMail: <span class="noQuieroQueLoVeaUnSpider">{'me@example.com'|dk_js_hide}</span>
```