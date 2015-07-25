Sirven para filtrar resultados de un [DAOLister](DenkoDAOLister). Para que funcionen correctamente, deben estar dentro del bloque [Denko DAOLister Filters](Denko-DAOLister-Filters).

### Declaración
En caso de usarse filtros, primero deben ser declarados. En la declaración de un filtro van todos los seteos que tendrá (nombre, tipo, etc).

**@VALUE@**: constante que representa el valor ingresado en el input.

**Importante**: La declaración de los filtros debe hacerse inmediatamente después de la apertura del [DAOLister](DenkoDAOLister).

# Parámetros Requeridos:
***name**: nombre del filtro.
***type**: tipo de filtro.

Tag Smarty: **dkf_declare**.

### Invocación
Para ubicar un filtro, previamente declarado, en el template.

# Parámetros Requeridos:
***name**: nombre del filtro.

Tag Smarty: **dkf_input**.

### Tipos de Filtros
Los tipos de filtros hasta ahora son:
***[DAOFilter Text](DAOFilter-Text)**: se usa cuando se necesite filtrar por entradas del tipo texto.
***[DAOFilter Select](DAOFilter-Select)**: cuando se necesite filtrar por valores en un desplegable.