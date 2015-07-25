
# {dk_include}
Incluye un archivo JS o CSS al template. Evita que un archivo se incluya más de una vez.

### Parámetros

# Requeridos:
* **file**: ruta del archivo.

# Opcionales:
* **ignoreVersion**: Ignora la versión del archivo. Por default, se agrega una versión del archivo para evitar el cacheo del archivo.
* **version**: versión del archivo. Por defecto, le agrega fecha y hora de update del archivo (ymdHis)
* **inline**: indica si el archivo será agregado dentro del header del HTML (FALSE), o en la linea donde se pidió (TRUE).