
# {dk_fetch}
Se usa para fetchear un DAO

### Parámetros Requeridos
* **dao**: Dao que fetchear.

### Ejemplo
```php
<table cellpadding="2" cellspacing="2">
  {dk_fetch dao=$daoUsuario}
    <tr>
      <td>nombre: {$daoUsuario->nombre}</td>
      <td>dni: {$daoUsuario->dni}</td>
      <td>sexo: {$daoUsuario->sexo}</td>
    </tr>
  {/dk_fetch}
</table>
```