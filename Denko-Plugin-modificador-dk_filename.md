
# {dk_filename}

Convierte una cadena a nombre válido de archivo.

### Opciones
* **replaceSpaces**: caracter con cual se reemplazarán los espacios (default: ~_).

### Ejemplos
```php
<a href="download/{$archivo.id_archivo}/{$archivo.filename|dk_filename}">descargar</a>
```