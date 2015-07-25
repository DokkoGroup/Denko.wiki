
# {dk_global}
Obtiene o setea el valor de una variable global de PHP.

### Parámetros

# Requeridos:
* **var**: nombre de la variable global.

# Opcionales:
* **assign**: variable del template a la que se asignará el resultado.
* **value**: valor a setear en caso de usar la funcion para setear variables globales.

### Ejemplos
```php
{dk_global var="bicicleta" value="dale masa, dale masa..."} {* aca le pongo un valor a la var. global bicicleta *}

{dk_global var="bicicleta" assign="valor_bicicleta"} {* aca recupero el valor de la var. global bicicleta en la local $valor_bicicleta *}

La bicicleta es: {dk_global var="bicicleta"} {* aca recupero el valor de la var global bicicleta y lo escribe en el template. *}
```