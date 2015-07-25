
# {sw_transurl}
Obtiene la URL de un archivo, que depende del idioma actual de la página. Los archivos deben ponerse dentro de la carpeta <i>images</i>, subdivido en carpetas que se llamarán igual que el código del idioma. Por ejemplo, si el sitio es multi-idioma y tiene los idiomas "es" y "en", tienen que estar estas dos carpetas (que se llamarán <i>es</i> y <i>en</i>) dentro de la carpeta <i>images</i>. Y, obviamente, cada carpeta tendrá los mismos archivos, que serán equivalentes en contenido pero no en idioma.

### Opciones
- **1er parámetro:** código del lenguaje (default: <i>es~_AR</i>).

### Ejemplos
```php
// Ejemplo con Contenido
{assign var="url_archivo" value="logo.gif"|$smarty.cookies.lang}
<img src="{$url_archivo}" />
```