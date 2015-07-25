
# {dk_config_load}
Se utiliza para cargar los archivos multi-idioma

### Parámetros opcionales
- **section**: nombre de la sección que se desea cargar. De no estar se cargará todo el archivo.
- **lang**: se utiliza para definir el idioma que desea cargar. En caso de no estar se utilizará la variable GLOBAL $speech_lang, la cual de ser vacía usa por defecto 'es_AR'.

### Ejemplos:
```php
{dk_config_load}
{dk_config_load section="contacto"}
{dk_config_load section="contacto" lang="en_UK"}
```