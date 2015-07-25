Este filtro se usa cuando se necesite filtrar por entradas del tipo texto.

### Parámetros Requeridos:
***queryToApply**: Query que se aplicará con el valor ingresado.

### Ejemplo:
**Supongamos este código en el template:**
```php
{dk_daolister table="usuario" name="usuario"}
  {dkf_declare
    name = "por_nombre"
    type = "text"
    queryToApply = "nombre like '%@VALUE@%'"
  }

  ...

  <table>
  {dk_filters}
    <tr>
      <td>Buscar por Nombre: {dkf_input name="por_nombre" class="copada"}</td>
    </tr>
  {/dk_filters}
  </table>

  ...

{/dk_daolister}
```

**El código HTML sería:**
```php
<table>
  <tr>
    <td>Buscar por Nombre: <input name="dkf_usuario_por_nombre" class="copada" /></td>
  </tr>
</table>
```