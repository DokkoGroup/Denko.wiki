
# {sw_translate}
Traduce el texto de un Contenido o un Producto.

Retorna la traducción de una cadena, dependiendo del idioma actual del sitio.

Si recibe language_code, utiliza ese idioma, sino utiliza el de la variable global $speech_lang.

Si no hay un idioma seteado, utiliza es_AR

### Opciones
- ** Primer parámetro:** código del lenguaje (default: <i>es~_AR</i>).

### Ejemplos
```php
// Ejemplo con Contenido
{sw_getconfig name="contenido_index" assign="contenido_index"}
Español: {$contenido_index|sw_translate:"es_AR"}
Inglés: {$contenido_index|sw_translate:"en_UK"}
Idioma seteado en $speech_lang: {$contenido_index|sw_translate}

// Ejemplo con Producto
{sw_get_producto id="666" assign="planta"}
<p>{$planta.texto3|sw_translate:$smarty.cookies.lang}</p>

```