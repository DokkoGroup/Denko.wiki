
# {dko_url}

Retorna la URL que ordenará el listado

### Parámetros Requeridos
* **name:** [STRING] nombre del filtro.
* **order:** [STRING] método de ordenamiento [asc|desc].

### Ejemplo
```php
{dk_daolister name="afiliados" table="afiliado"}

    // DECLARACIONES DE LOS FILTROS DE ORDENAMIENTO
    {dko_declare
        name    = "ordPorFechaNacimiento"
        column  = "fecha_nacimiento"
        default = "asc"
    }
    {dko_declare
        name    = "ordPorNombre"
        onAsc   = "apellido asc,nombres asc"
        onDesc  = "apellido desc,nombres desc"
        default = "asc"
    }

    <table>
        <thead>
        <tr>
            <td>
                Nacimiento:
                <a href="{dko_url name="ordPorFechaNacimiento" method="asc"}">Asc</a>
                <a href="{dko_url name="ordPorFechaNacimiento" method="desc"}">Desc</a>
            </td>
            <td>
                Nombre:
                <a href="{dko_url name="ordPorNombre" method="asc"}">Asc</a>
                <a href="{dko_url name="ordPorNombre" method="desc"}">Desc</a>
            </td>
        </tr>
        </thead>
        <tbody>
        {dk_lister export="fecha_nacimiento,apellido,nombres"}
            <tr>
                <td>{$fecha_nacimiento}</td>
                <td>{$apellido}, {$nombres}</td>
            </tr>
        {/dk_lister}
        </tbody>
    </table>
{/dk_daolister}
```