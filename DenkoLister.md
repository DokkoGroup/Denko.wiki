
### Denko Lister

El bloque [[DenkoLister]] es el bloque encargado de mostrar los resultados del [Denko DAOLister](DenkoDAOLister).

Se comporta como un bucle (por eso la estructura de bloque) que en cada ciclo imprime el contenido dentro de éste.

Sólo es utilizado dentro del bloque [Denko DAOLister](DenkoDAOLister).

Tag Smarty: **dk_lister**.

### Denko Lister Contents
Los Lister Contents sirven para formatear el contenido dentro de los [[DenkoLister]].

Sólo pueden invocarse dentro del bloque [[DenkoLister]].

El prefijo de los plugins Smarty que referencia a estas funciones es _dkc_.

Estos son los Lister Contents que actualmente están implementados:

*[Text (dkc_text)|#dkc_text]
*[URL (dkc_url)|#dkc_url]
*[Callback (dkc_callback)|#dkc_callback]
*[URL DAO Image (dkc_urldaoimg)|#dkc_urldaoimg]
*[Get DAO (dkl_getdao)|#dkl_getdao]

### Text#[|dkc_text]
El más simple de los Lister Contents. Solo muestra el contenido de la columna de un DAO.

Tag Smarty: **dkc_text**.

# Parámetros:
*<i>Obligatorios</i>
-**column**: nombre de la columna que se desea mostrar.
*<i>Opcionales:</i>
-**default**: valor que tomará por default en caso que la columna esté vacía.

## Ejemplo
Tabla usuario:

|*id_usuario*|*apellido*|*nombre*|*direccion*|*telefono*|
|------------|----------|--------|-----------|----------|
|1|Cibrián|José|Olmos 813|0223-4872754|
|2|Perez|Ramiro|Garay 1623|02293-436985|
|3|Ramirez|Carlos|Constitución 6123|0223-4348642|
|4|Alvarez|Roberto|9 de Julio 192||
|5|Castaña|Cacho|San Martín 6127|02293-443698|
|6|Perez|Juan|Garay 1623||
|7|Amarreala|Tomás|Jujuy 1823|011-42673548|

Código en Template:
```smarty
{dk_daolister name="usuarios" table="usuario" orderBy="apellido,nombre"}
  <table border="1">
    <tr>
      <td>Apellido y nombres</td>
      <td>Teléfono</td>
    </tr>
    {dk_lister export="apellido,nombre,telefono"}
    <tr>
      <td>{$apellido}, {$nombre}</td>
      <td>{dk_text column="telefono" default="sin teléfono"}</td>
    </tr>
    {/dk_lister}
  </table>
{/dk_daolister}
```

Resultado:

|*Apellido y nombres*|*telefono*|
|--------------------|----------|
|Alvarez, Roberto|sin teléfono|
|Amarreala,Tomás|011-42673548|
|Castaña, Cacho|02293-443698|
|Cibrián, José|0223-4872754|
|Perez, Juan|sin teléfono|
|Perez, Ramiro|02293-436985|
|Ramirez, Carlos|0223-4348642|

Igualmente este mismo resultado se puede obtener sin usar este plugin, de la forma:
```smarty
{dk_daolister name="usuarios" table="usuario" orderBy="apellido,nombre"}
  <table border="1">
    <tr>
      <td>Apellido y nombres</td>
      <td>Teléfono</td>
    </tr>
    {dk_lister export="apellido,nombre,telefono"}
    <tr>
      <td>{$apellido}, {$nombre}</td>
      <td>{$telefono|default:"sin teléfono"}</td>
    </tr>
    {/dk_lister}
  </table>
{/dk_daolister}
```

### URL#[|dkc_url]
Sirve para armar una URL con el contenido del DAO. Por lo general, esta URL se usa para armar un link.
Todo valor que se agregue al plugin, que no sean parámetros propios de la función, se agregarán a la URL como parámetros GET.

Tag Smarty: **dkc_url**.

# Parámetros:
*<i>Opcionales:</i>
-**url**: URL base (default: página actual).
-**column**: columna del DAO que se agregará a los parámetros GET (default: clave primaria).
-**default**: URL por defecto en caso que el valor obtenido en column sea nulo.
-**confirmMessage**: transformará la URL en un _confirm javascript_, de manera que se tendrá que confirmar para ir a la URL creada (requiere que se incluya el archivo _dk.common.js_ al template). Este parámetro es ideal para crear URL que deban ser confirmadas (_delete_, por ejemplo)

## Ejemplo
Tabla usuario:

|*id_usuario*|*apellido*|*nombre*|*direccion*|*telefono*|
|------------|----------|--------|-----------|----------|
|1|Cibrián|José|Olmos 813|0223-4872754|
|2|Perez|Ramiro|Garay 1623|02293-436985|
|4|Alvarez|Roberto|9 de Julio 192||
|5|Castaña|Cacho|San Martín 6127|02293-443698|

Código en Template:
```smarty
{dk_daolister name="usuarios" table="usuario" orderBy="apellido,nombre"}
  <table border="1">
    <tr>
      <td>Apellido y nombres</td>
      <td>Teléfono</td>
      <td>Llamar</td>
      <td>Editar</td>
      <td>&nbsp;</td>
    </tr>
    {dk_lister export="id_usuario,apellido,nombre,telefono"}
    <tr>
      <td>{$apellido}, {$nombre}</td>
      <td>
        <a href="{dkc_url url="phonecall.php" column="telefono" default="javascript:void(0);"}">
          llamar
        </a>
      </td>
      <td><a href="{dkc_url action="edit"}">editar</a></td>
      <td>
        <a href="{dkc_url url="actions.php" action="delete" confirmMessage="desea eliminar el usuario?"}">
          <img src="images/delete.gif">
        </a>
      </td>
    </tr>
    {/dk_lister}
  </table>
{/dk_daolister}
```

Resultado HTML:
```smarty
  <table border="1">
    <tr>
      <td>Apellido y nombres</td>
      <td>Teléfono</td>
      <td>Llamar</td>
      <td>Editar</td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>Alvarez, Roberto</td>
      <td><a href="javascript:void(0);">llamar</a></td>
      <td><a href="?action=edit&id_usuario=4">editar</a></td>
      <td>
        <a href="javascript:confirmAction('actions.php?action=delete&id_usuario=4','desea eliminar el usuario?')">
          <img src="images/delete.gif">
        </a>
      </td>
    </tr>
    <tr>
      <td>Castaña, Cacho</td>
      <td><a href="phonecall.php?telefono=02293-443698">llamar</a></td>
      <td><a href="?action=edit&id_usuario=5">editar</a></td>
      <td>
        <a href="javascript:confirmAction('actions.php?action=delete&id_usuario=5','desea eliminar el usuario?')">
          <img src="images/delete.gif">
        </a>
      </td>
    </tr>
    <tr>
      <td>Cibrián, José</td>
      <td><a href="phonecall.php?telefono=0223-4872754">llamar</a></td>
      <td><a href="?action=edit&id_usuario=1">editar</a></td>
      <td>
        <a href="javascript:confirmAction('actions.php?action=delete&id_usuario=1','desea eliminar el usuario?')">
          <img src="images/delete.gif">
        </a>
      </td>
    </tr>
    <tr>
      <td>Perez, Ramiro</td>
      <td><a href="phonecall.php?telefono=02293-436985">llamar</a></td>
      <td><a href="?action=edit&id_usuario=2">editar</a></td>
      <td>
        <a href="javascript:confirmAction('actions.php?action=delete&id_usuario=2','desea eliminar el usuario?')">
          <img src="images/delete.gif">
        </a>
      </td>
    </tr>
  </table>
```

### Callback#[|dkc_callback]
Se usa en caso de necesitar invocar una función de una clase DAO. Todos los parámetros (incluídos los parámetros de la _funcion_ y _var_) serán enviados al callback. La función que es llamada como callback debe tener el requisito de no recibir parámetros, o bien recibir solo por parámetro un arreglo del tipo <i>clave=>valor</i>, ya que de esta forma solo recibirá los valores enviados desde el plugin. Una alternativa (mejor en muchos casos) es [Get DAO|#dkl_getdao].

Tag Smarty: **dkc_callback**.

# Parámetros:
*<i>Obligatorios:</i>
-**function**: función que invocará el DAO.
*<i>Opcionales:</i>
-**var**: variable en donde guardará el resultado obtenido.

## Ejemplo
Tabla usuario:

|*id_usuario*|*apellido*|*nombre*|*direccion*|*telefono*|*id_tipo*|
|------------|----------|--------|-----------|----------|---------|
|1|Cibrián|José|Olmos 813|0223-4872754|1|
|2|Perez|Ramiro|Garay 1623|02293-436985|2|
|3|Ramirez|Carlos|Constitución 6123|0223-4348642|2|
|6|Perez|Juan|Garay 1623|  |1|
|7|Amarreala|Tomás|Jujuy 1823|011-42673548|1|

Tabla tipo:

|*id_tipo*|*nombre*|
|---------|--------|
|1| comprador|
|2| vendedor|

Supongamos que el DAO usuario tiene implementado el método getTipo
```php
function getTipo(){
  $daoTipo = DB_DataObject::factory('tipo');
  return $daoTipo->get($this->id_tipo);
}
```

Código en Template:
```smarty
{dk_daolister name="usuarios" table="usuario"}
  <table border="1">
    <tr>
      <td>Apellido y nombres</td>
      <td>Tipo</td>
    </tr>
    {dk_lister export="apellido,nombre,id_tipo"}
      {dkc_callback function="getTipo" var="daoTipo"}
      <tr>
        <td>{$apellido}, {$nombre}</td>
        <td>{$daoTipo->nombre|capitalize}</td>
      </tr>
    {/dk_lister}
  </table>
{/dk_daolister}
```

Resultado HTML:
```smarty
  <table border="1">
    <tr>
      <td>Apellido y nombres</td>
      <td>Tipo</td>
    </tr>
    <tr>
      <td>Cibrián, José</td>
      <td>Comprador</td>
    </tr>
    <tr>
      <td>Perez, Ramiro</td>
      <td>Vendedor</td>
    </tr>
    <tr>
      <td>Ramirez, Carlos</td>
      <td>Vendedor</td>
    </tr>
    <tr>
      <td>Perez, Juan</td>
      <td>Comprador</td>
    </tr>
    <tr>
      <td>Amarreala, Tomás</td>
      <td>Comprador</td>
    </tr>
  </table>
```

### URL DAO Image#[|dkc_urldaoimg]
Crea una URL que servirá para mostrar una imagen almacenada en una tabla en la DB.

Tag Smarty: **dkc_urldaoimg**.

# Parámetros:
*<i>Obligatorios:</i>
-**colimg**: columna donde estará almacenada la imagen.
*<i>Opcionales:</i>
- **resize**: parámetro que indica si la imagen será redimensionada (default: false).
- **quality**: porcentaje de calidad de la imagen, que vá desde el 0 al 100 (default: 100).
- **width**: ancho de la imagen (default: ancho original).
- **height**: alto de la imagen (default: alto original).

## Ejemplo
Tabla usuario:

|*id_usuario*|*apellido*|*nombre*|*direccion*|*telefono*|*foto*|
|------------|----------|--------|-----------|----------|------|
|1|Cibrián|José|Olmos 813|0223-4872754|*BLOB*|
|2|Perez|Ramiro|Garay 1623|02293-436985|*BLOB*|
|3|Ramirez|Carlos|Constitución 6123|0223-4348642|*BLOB*|
|6|Perez|Juan|Garay 1623|  |*BLOB*|
|7|Amarreala|Tomás|Jujuy 1823|011-42673548|*BLOB*|

Código en Template:
```smarty
{dk_daolister name="usuarios" table="usuario"}
<table border="1">
  <tr>
    <td>Foto</td>
    <td>Apellido y nombres</td>
  </tr>
  {dk_lister export="id_usuario,apellido,nombre"}
    <tr>
      <td>
        <img src="{dkc_urldaoimg url="ver_imagen.php" colimg="foto" resize="true" width="80" height="60"}" />
      </td>
      <td>{$apellido}, {$nombre}</td>
    </tr>
  {/dk_lister}
</table>
{/dk_daolister}
```

Resultado HTML:
```smarty
<table border="1">
    <tr>
      <td>Foto</td>
      <td>Apellido y nombres</td>
    </tr>
    <tr>
      <td>
        <img src="ver_imagen.php?id_usuario=1&action=image&colimg=foto&resize=true&width=80&height=60">
      </td>
      <td>Cibrián, José</td>
    </tr>
    <tr>
      <td>
        <img src="ver_imagen.php?id_usuario=2&action=image&colimg=foto&resize=true&width=80&height=60">
      </td>
      <td>Perez, Ramiro</td>
    </tr>
    <tr>
      <td>
        <img src="ver_imagen.php?id_usuario=3&action=image&colimg=foto&resize=true&width=80&height=60">
      </td>
      <td>Ramirez, Carlos</td>
    </tr>
    <tr>
      <td>
        <img src="ver_imagen.php?id_usuario=6&action=image&colimg=foto&resize=true&width=80&height=60">
      </td>
      <td>Perez, Juan</td>
    </tr>
    <tr>
      <td>
        <img src="ver_imagen.php?id_usuario=7&action=image&colimg=foto&resize=true&width=80&height=60">
      </td>
      <td>Amarreala,Tomás</td>
    </tr>
</table>
```

Para mostrar imagen, puede usarse la función <i>onImage()</i> de la clase <i>DAOActionPerformer</i>.

### Get DAO#[|dkl_getdao]
Asigna en una variable el DAO que se está usando en el DAOLister. Ésta, en muchos casos, quizás sea mejor alternativa que [DAO Callback|#dkc_callback] para invocar métodos del DAO.

Tag Smarty: **dkl_getdao**.

# Parámetros:
*<i>Obligatorios:</i>
-**assign**: nombre de la variable donde se capturará el DAO.

## Ejemplo
**Tabla usuario:**

|*id_usuario*|*apellido*|*nombre*|*direccion*|*telefono*|*id_tipo*|
|------------|----------|--------|-----------|----------|---------|
|1|Cibrián|José|Olmos 813|0223-4872754|1|
|2|Perez|Ramiro|Garay 1623|02293-436985|2|
|3|Ramirez|Carlos|Constitución 6123|0223-4348642|2|
|6|Perez|Juan|Garay 1623|  |1|
|7|Amarreala|Tomás|Jujuy 1823|011-42673548|1|

**Tabla tipo:**

|*id_tipo*|*nombre*|
|---------|--------|
|1| comprador|
|2| vendedor|

**Supongamos que el DAO usuario tiene implementado el método getTipo**
```php
function getTipo(){
  $daoTipo = DB_DataObject::factory('tipo');
  return $daoTipo->get($this->id_tipo);
}
```

**Código en Template:**
```php
{dk_daolister name="usuarios" table="usuario"}
  <table border="1">
    <tr>
      <td>Apellido y nombres</td>
      <td>Tipo</td>
    </tr>
    {dk_lister export="apellido,nombre,id_tipo"}
      {dkl_getdao assign="daoUsuario"}
      {assign var="daoTipo" value=$daoUsuario->getTipo()}
      <tr>
        <td>{$apellido}, {$nombre}</td>
        <td>{$daoUsuario->nombre|capitalize}</td>
      </tr>
    {/dk_lister}
  </table>
{/dk_daolister}
```

**Resultado HTML:**
```php
  <table border="1">
    <tr>
      <td>Apellido y nombres</td>
      <td>Tipo</td>
    </tr>
    <tr>
      <td>Cibrián, José</td>
      <td>Comprador</td>
    </tr>
    <tr>
      <td>Perez, Ramiro</td>
      <td>Vendedor</td>
    </tr>
    <tr>
      <td>Ramirez, Carlos</td>
      <td>Vendedor</td>
    </tr>
    <tr>
      <td>Perez, Juan</td>
      <td>Comprador</td>
    </tr>
    <tr>
      <td>Amarreala, Tomás</td>
      <td>Comprador</td>
    </tr>
  </table>
```