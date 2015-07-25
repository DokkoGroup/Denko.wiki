
# {swp_get_producto_por_posicion}
Obtiene los datos de un producto. Puede asignarlos directamente en el template o a una variable.
Los datos que se obtienen del producto son los sgtes:
* **texto1**: texto primario.
* **texto2** a **texto10**: textos secundarios.
* **contador1** a **contador5**: valores de los contadores del producto.
* **indice1** a **indice3**: índices del producto.
* **id_archivo**: ID del archivo principal del producto.
* **ids_archivo**: arreglo con los IDs de los archivos del producto.
* **posicion**: número de posición del elemento en el listado.
* **id_listado**: ID del listado que lo contiene.
* **aud_ins_date**: fecha de inserción del producto.
* **aud_upd_date**: fecha de última actualización del producto.

### Parámetros:
* <i>Requeridos</i>
- **nombre_listado**: nombre del listado al que pertenece el producto.
- **posicion**: posición del producto en el listado.
* <i>Opcionales:</i>
- **assign:** nombre de la variable donde se asignará el resultado (default: lo setea en variables de template).

### Ejemplos

# Ejemplo 1: Obtengo los datos de un producto, y los muestro
```php
  {swp_get_producto_por_posicion nombre_listado="bicicletas" posicion="4"}
  <ul>
    <li>Nombre: {$texto1}</li>
    <li>Descripcion: {$texto2}</li>
    <li>Observación: {$texto3}</li>
    <li>Puntuación: {$contador2}</li>
    <li>Imágenes:
      <ul>
        {foreach from=$ids_archivo item="id_imagen"}
          <li><img src="{swp_url id_archivo=$id_imagen}" alt="{$texto1}"/></li>
        {/foreach}
      </ul>
    </li>
  </ul>
```

# Ejemplo 2: Obtengo los datos de un producto, los asigno a una variable, y luego los muestro
```php
  {swp_get_producto_por_posicion nombre_listado="bicicletas" posicion="4" assign="bicicleta"}
  <ul>
    <li>Marca: {$bicicleta.texto1}</li>
    <li>Modelo: {$bicicleta.texto2}</li>
    <li>Año: {$bicicleta.texto3}</li>
    <li>Imagen:
        <br />
        <img src="{swp_url id_archivo=$bicicleta.id_archivo}" alt="{$bicicleta.texto1}: {$bicicleta.texto2}"/>
    </li>
  </ul>
```