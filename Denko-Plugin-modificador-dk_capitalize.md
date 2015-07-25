
# {dk_capitalize}
Capitaliza una cadena de texto.

La ventaja con el con el plugin nativo de Smarty capitalize es que capitaliza todo texto en mayúscula y los caracteres especiales (Ñ, vocales con acento, etc) los muestra de forma correcta.

### Opciones
* **charset**: charset de la cadena de texto (default: ISO-8859-1).

### Ejemplos

# Usando capitalize de Smarty:
```php
{assign var="texto" value="
"hola, soy un burócrata que decidió prohibir la ingesta de carne de ñandú y pingüino patagónico. TAMBIÉN SE PROHIBE AÑORAR OTRAS ÉPOCAS."}
{$texto|capitalize}
```
**Mostrará:** Hola, Soy Un Burócrata Que Decidió Prohibir La Ingesta De Carne De ñandú Y Pingüino Patagónico. TAMBIÉN SE PROHIBE AÑORAR OTRAS ÉPOCAS.

# Usando sw_capitalize:
```php
{assign var="texto" value="
"hola, soy un burócrata que decidió prohibir la ingesta de carne de ñandú y pingüino patagónico. TAMBIÉN SE PROHIBE AÑORAR OTRAS ÉPOCAS."}
{$texto|sw_capitalize}
```
**Mostrará:** Hola, Soy Un Burócrata Que Decidió Prohibir La Ingesta De Carne De Ñandú Y Pingüino Patagónico. También Se Prohibe Añorar Otras Épocas.