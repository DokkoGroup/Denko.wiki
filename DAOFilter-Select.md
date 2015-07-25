Este [DAOLister Filter](Denko-DAOLister-Filter) ofrece la ventaja filtrar en vase a valores que se muestran en un desplegable (select).

### Parámetros en Declaración (dkf_declare)

# Parámetros Requeridos:
***table**: nombre de la tabla (FK en el DAO) con la que se quiere filtrar.
***display**: columna de la tabla que se mostrará en el input.
ó sinó:
***values**: valores que tendrá el input. Es un arreglo de la forma "value:text", separado por "|" (por ejemplo "M:masculino|F:femenino").
***queryToApply**: query que se aplicará al DAO.

# Parámetros Opcionales:
***queryToApply**: query que se aplicará al DAO (solo es opcional en caso que NO se haya declarado el parámetro "table").
***queryOnInput**: query que se aplicará para cargar los valores en el input (solo se aplica cuando se haya declarado el parámetro "table").

### Parámetros en Invocación (dkf_input)

# Parámetros Opcionales:
***showAllText**: texto en la opción "ver todos" (por defecto "-- show all --").
***autoSubmit**: se usa en caso que el filtro se aplique ni bien cambie de estado.
***disableShowAllOption**: se usa en caso que se desee no mostrar la opción "-- ver todos --". Por defecto, la opción se muestra.

### Ejemplos
Supongamos en la DB la tabla Usuario, que tiene la FK <i>id_tipo</i> a la taba Tipo:

# Tabla Usuario

|*nya*|*id_tipo*|*sexo*|
|-----|---------|------|
|María Alvarez |2|F|
|Tomás Amarreala|1|M|
|Cacho Castaña|1|M|
|Josefina Cibrián|3|F|
|Juan Perez|2|M|
|Sailor Jupiter|3|F|
|Carlos Ramirez|2|M|

# Tabla Tipo

|*id_tipo*|*nombre*|
|---------|--------|
|1|Administracion|
|2|Ventas|
|3|Desarrollo|

Este sería un ejemplo de listado con el filtro [DAOFilter Select](DAOFilter-Select). En este caso filtraremos por tipo, usando los parámetros **table** y (obviamente) **display**, y otro [DAOFilter Select](DAOFilter-Select) para filtrar por sexo, usando **values** y **queryToApply**.
----

# TPL:
```php
<table>
  {dk_daolister table="usuario" name="us"}
    {dkf_declare
      type = "select"
      name = "tipo"
      table = "tipo"
      display = "nombre"
    }
    {dkf_declare
      type = "select"
      name = "sexo"
      values = "M:Masculino|F:Femenino"
      queryToApply = "sexo = '@VALUE@'"
    }
    <tr>
    {dk_filters name="filters"}
      <td>{dkf_input name="tipo" autoSubmit="true" showAllText="- ver todos los tipos -"}</td>
      <td>{dkf_input name="sexo"}</td>
      <td><input type="submit" value="filtrar" /></td>
    {/dk_filters}
    </tr>
    {dk_lister export="nya"}
      <tr>
        <td colspan="3">{$nya}</td>
      </tr>
    {/dk_lister}
  {/dk_daolister}
</table>
```

# HTML:
```php
<table>
  <tr>
    <form name="filters" method="get">
      <td>
        <select name="dkf_us_tipo" onchange="javascript:document.filters.submit();">
          <option value="all">- ver todos los tipos -</option>
          <option value="1">Administracion</option>
          <option value="2">Ventas</option>
          <option value="3">Desarrollo</option>
        </select>
      </td>
      <td>
        <select name="dkf_us_sexo">
          <option value="all">-- show all --</option>
          <option value="M">Masculino</option>
          <option value="F">Femenino</option>
        </select>
      </td>
      <td><input type="submit" value="filtrar" /></td>
    </form>
  </tr>
  <tr>
    <td colspan="3">María Alvarez</td>
  </tr>
  <tr>
    <td colspan="3">Tomás Amarreala</td>
  </tr>
  <tr>
    <td colspan="3">Cacho Castaña</td>
  </tr>
  <tr>
    <td colspan="3">Josefina Cibrián</td>
  </tr>
  <tr>
    <td colspan="3">Juan Perez</td>
  </tr>
  <tr>
    <td colspan="3">Sailor Jupiter</td>
  </tr>
  <tr>
    <td colspan="3">Carlos Ramirez</td>
  </tr>
</table>
```

Ahora supongamos que queremos restringir este listado para que solo muestre los usuarios del tipo "Venta" y "Desarrollo". Entonces el filtro **tipo** solo tendría que mostrar estos valores. Para ello, usamos en el filtro el parámetro **queryOnInput**.

Aclaración: Si bien <i>"id_tipo != 1"</i> es un query bastante simple, podría ir otro más sofisticado, ya que básicamente aplica un <i>whereAdd</i>.
----

# TPL:
```php
<table>
  {dk_daolister table="usuario" name="us" query="id_tipo != 1"}
    {dkf_declare
      type = "select"
      name = "tipo"
      table = "tipo"
      display = "nombre"
      queryOnInput = "id_tipo != 1"
    }
    {dkf_declare
      type = "select"
      name = "sexo"
      values = "M:Masculino|F:Femenino"
      queryToApply = "sexo = '@VALUE@'"
    }
    <tr>
    {dk_filters name="filters"}
      <td>{dkf_input name="tipo" autoSubmit="true" showAllText="- ver todos los tipos -"}</td>
      <td>{dkf_input name="sexo"}</td>
      <td><input type="submit" value="filtrar" /></td>
    {/dk_filters}
    </tr>
    {dk_lister export="nya"}
      <tr>
        <td colspan="3">{$nya}</td>
      </tr>
    {/dk_lister}
  {/dk_daolister}
</table>
```

# HTML:
```php
<table>
  <tr>
    <form name="filters" method="get">
      <td>
        <select name="dkf_us_tipo" onchange="javascript:document.filters.submit();">
          <option value="all">- ver todos los tipos -</option>
          <option value="2">Ventas</option>
          <option value="3">Desarrollo</option>
        </select>
      </td>
      <td>
        <select name="dkf_us_sexo">
          <option value="all">-- show all --</option>
          <option value="M">Masculino</option>
          <option value="F">Femenino</option>
        </select>
      </td>
      <td><input type="submit" value="filtrar" /></td>
    </form>
  </tr>
  <tr>
    <td colspan="3">María Alvarez</td>
  </tr>
  <tr>
    <td colspan="3">Josefina Cibrián</td>
  </tr>
  <tr>
    <td colspan="3">Juan Perez</td>
  </tr>
  <tr>
    <td colspan="3">Sailor Jupiter</td>
  </tr>
  <tr>
    <td colspan="3">Carlos Ramirez</td>
  </tr>
</table>
```