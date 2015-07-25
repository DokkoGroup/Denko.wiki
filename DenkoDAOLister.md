El DAOLister sirve para listar resultados obtenidos a partir de un DAO. Se le pueden aplicar filtros  ([DAOLister Filter](Denko-DAOLister-Filter)) y paginado ([DAOLister Paginator](DenkoPaginator)).

### Parámetros

# Requeridos:
* _name_: nombre del DAO lister.

# Opcionales:
* _query_: query que se aplicará al DAO (_whereAdd_).
* _selectFields_: campos de la tabla a solicitar con el query ($dao->selectAdd() + $dao->selectAdd(selectFields).
* _selectAdd_: campos a agregar en la solicitud de la tabla ($dao->selectAdd(selectAdd).
* _groupBy_: groupBy que se aplicará al DAO.
* _orderBy_: orderBy que se aplicará al DAO.
* _resultsPerPage_: resultados por página.
* _dao_: DAO que usará el DAO Lister. Se utiliza en el caso de listar usando un dao externo. La única condición que debe cumplir este DAO es que no haya invocado el método _find()_. Si no se especifíca este parámetro creará el DAO (ver parámetro _table_).
* _table_: Tabla de la DB con la que se creará el DAO. En caso de no existir este parámetro, asume que la tabla se llama igual al nombre del DAOLister.
* _config_: nombre del archivo de configuración.
* _configFolder_: carpeta donde se aloja el archivo de configuraciones. Por default la carpeta es _../config/_.

El nombre del bloque Smarty que contendrá el DAOLister es _dk_daolister_.

### Principales funcionalidads del [DAOLister](DenkoDAOLister)
* [Denko Lister](DenkoLister): Se utiliza para ciclar sobre el DAO.
* [Denko Paginator](DenkoPaginator): Sirve para paginar los resultados.
* [Denko DAOLister Filters](Denko-DAOLister-Filter): Filtros del [DAOLister](DenkoDAOLister).
* [Denko DAOLister Order]: Agregar métodos de ordenamiento a los [DAOLister](DenkoDAOLister).

### Ejemplos
Por ejemplo, en la DB tenemos la tabla usuario:

|*id_usuario*|*apellido*|*nombre*|*direccion*|*dni*|
|------------|----------|--------|-----------|-----|
|1|Cibrián|José|Olmos 813|13243718|
|2|Perez|Ramiro|Garay 1623|10737712|
|3|Ramirez|Carlos|Constitución 6123|21823816|
|4|Alvarez|Roberto|9 de Julio 192|13526348|
|5|Castaña|Cacho|San Martín 6127|15273849|
|6|Perez|Juan|Garay 1623|10737712|
|7|Amarreala|Tomás|Jujuy 1823|12734997|

Y queremos generar un listado de usuarios en donde solo mostraremos los campos _nombre_ y _apellido_ y ordenados por _apellido_ y luego por el _nombre_:

```smarty
{dk_daolister name="usuarios" table="usuario" orderBy="apellido,nombre"}
  <table border="1">
    <tr>
      <td>Apellido</td>
      <td>Nombre</td>
    </tr>
    {dk_lister export="apellido,nombre"}
    <tr>
      <td>{$apellido}</td>
      <td>{$nombre}</td>
    </tr>
    {/dk_lister}
  </table>
{/dk_daolister}
```

El resultado será:

|*apellido*|*nombre*|
|----------|--------|
|Alvarez|Roberto|
|Amarreala|Tomás|
|Castaña|Cacho|
|Cibrián|José|
|Perez|Juan|
|Perez|Ramiro|
|Ramirez|Carlos|