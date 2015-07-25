Dentro de este bloque se pondrán los filtros ([DAOLister Filter](Denko-DAOLister-Filter)) que se hayan definido para el [DAOLister](DenkoDAOLister). Básicamente crea un <i>FORM</i> donde se pondrán los inputs que actuarán como filtros.

Tag Smarty: **dk_filters**

### Parámetros

# Requeridos:
***name**: nombre del form.

# Opcionales:
***hiddens**: nombre de filtros extra (que no son [DAOLister Filter](Denko-DAOLister-Filter)) que se agregarán al bloque. Estos nombres deben estar separados por ','.

### Ejemplo
```php
<table>
  {dk_filters name="filtros" hiddens="sexo"}
  <tr>
    <td>Nombre:&nbsp;{dkf_input name="nombre" class="text"}</td>
    <td>Tipo:&nbsp;{dkf_input name="tipo" showAllText="- ver todos -"}</td>
    <td>Sexo:&nbsp;
      <select name="sexo">
        <option value="M">Masculino</option>
        <option value="F">Femenino</option>
      </select>
    </td>
    <td><input type="submit" value="filtrar" /></td>
  </tr>
  {/dk_filters}
</table>
```