- **[Manipulación del Sitio|#api_sitio]**

* [getDaoSitioActual|#api_getDaoSitioActual]: Retorna el DAO del sitio con cual se está trabajando.
* [getIdSitioActual|#api_getIdSitioActual]: Retorna el ID del Sitio con cual se está trabajando.
* [haySitioLogueado|#api_haySitioLogueado]: Verifica si actualmente se está trabajando en un sitio.

- **[Información de tipos de datos|#api_tiposdato]**
* [isSupportedType|#isSupportedType]: Verifica que un tipo de dato exista.
* [isSupportedDataType|#isSupportedDataType]: Verifica si el tipo de dato es válido.
* [isSupportedFileType|#isSupportedFileType]: Verifica si el tipo de archivo es válido.
* [isTextType|#isTextType]: Verifica que el tipo de dato sea del subtipo texto.

- **[Manipulación de Listados|#api_listados]**
* [getIdListadoByName|#getIdListadoByName]: Retorna el ID del listado correspondiente al nombre y al sitio actual.

- **[Manipulación de Productos|#api_productos]**
* [getProducto|#getProducto]: retorna un producto.
* [insertarProducto|#insertarProducto]: inserta un producto.
* [editarProducto|#editarProducto]: edita un producto.
* [eliminarProducto|#eliminarProducto]: elimina un producto.
* **[API de Productos|#api_detalle_productos]**
- [API para los Textos|#api_textos]
- [API para los Archivos|#api_archivos]
- [API para los Contadores|#api_contadores]
- [API para las Cardinalidades|#api_cardinalidades]
- [API para los Índices|#api_indices]
- [API para las Categorías|#api_categorias]

- **[Manipulación de Contenidos|#api_contenidos]**
* [editarContenido|#editarContenido]: edita los valores de un contenido
* [borrarContenido|#borrarContenido]: borra el valor de un contenido

### [Manipulación del Sitio|#api_sitio]#[|api_sitio]

## [getIdSitioActual|#api_getIdSitioActual]#[|api_getIdSitioActual]
Retorna el ID del Sitio con cual se está trabajando

```php
$id_sitio = Inny::getIdSitioActual();
```

## [getDaoSitio|#api_getDaoSitio]#[|api_getDaoSitio]
Retorna el DAO del sitio actual.
```php
$daoSitio = Inny::getDaoSitio();
```

### [Información de tipos de datos|#api_tiposdato]#[|api_tiposdato]

## [isSupportedType|#isSupportedType]
Verifica si un tipo de dato es soportado por el [[InnyCMS]].

# Parámetros:
* **tipo** [<i>string</i>]: nombre del tipo de dato.
```php
// Esto retorna TRUE
$is_supported = Inny::isSupportedType("text");

// Esto retorna FALSE
$is_supported = Inny::isSupportedType("pterodactilo");
```

## [isSupportedDataType|#isSupportedDataType]
Verifica si el tipo de dato corresponde a los tipos de texto.

# Parámetros:
* **tipo** [<i>string</i>]: nombre del tipo de dato.
```php
// Esto retorna TRUE
$is_supported = Inny::isSupportedDataType("text");

// Esto retorna FALSE
$is_supported = Inny::isSupportedDataType("file");
```

## [isSupportedFileType|#isSupportedFileType]
Verifica si el tipo de dato corresponde a los tipos de archivo.

# Parámetros:
* **tipo** [<i>string</i>]: nombre del tipo de dato.
```php
// Esto retorna TRUE
$is_supported = Inny::isSupportedFileType("flash");

// Esto retorna FALSE
$is_supported = Inny::isSupportedFileType("checkbox");
```

### [isTextType|#isTextType]
Verifica si el tipo de dato corresponde a los tipos de texto, y si realmente son tratados como texto. O sea, si el tipo de dato pertenece al subconjunto (<i>text</i>,<i>textarea</i>,<i>richtext</i>).

# Parámetros:
* **tipo** [<i>string</i>]: nombre del tipo de dato.

```php
// Esto retorna TRUE
$is_supported = Inny::isTextType("richtext");
$is_supported = Inny::isTextType("text");

// Esto retorna FALSE
$is_supported = Inny::isTextType("image");
$is_supported = Inny::isTextType("integer");
$is_supported = Inny::isTextType("checkbox");
```

### [Manipulación de Listados|#api_listados]#[|api_listados]

## [getIdListadoByName|#getIdListadoByName]
Retorna el ID del listado correspondiente al nombre y al sitio actual.

# Parámetros:
* **nombre_listado** [<i>string</i>]: Nombre del listado.
```php
$id_listado = Inny::getIdListadoByName("bicicletas");
```

### [Manipulación de Productos|#api_productos]#[|api_productos]

## [getProducto|#getProducto]
Retorna un producto. En caso que exista y pertenezca al listado, retorna el DAO, sinó NULL.

# Parámetros:
* **id_producto** [<i>integer</i>]: ID del DAO Producto.
* **nombre_listado** [<i>string</i>]: nombre del listado al que pertenece el producto.

```php
$daoProducto = Inny::getProducto(25,"bicicletas");
```

## [insertarProducto|#insertarProducto]
Inserta un producto y devuelve el id_producto del producto agregado.

# Parametros:
* **data** [<i>array</i>]: arreglo de datos
* **nombre_listado** [<i>string</i>]: nombre del listado al que pertenece el producto
```php
int Inny::insertarProducto($data,$nombre_listado);
```

## [editarProducto|#editarProducto]
Edita un producto.

# Parametros:
* **data** [<i>array</i>]: arreglo de datos.
* **nombre_listado** [<i>string</i>]: nombre del listado al que pertenece el producto.
* **id_producto** [<i>integer</i>]: ID del producto.
```php
Inny::editarProducto($data,$nombre_listado,$id_producto);
```

## [eliminarProducto|#eliminarProducto]
Elimina un producto.

# Parametros:
* **nombre_listado** [<i>string</i>]: nombre del listado al que pertenece el producto.
* **id_producto** [<i>integer</i>]: ID del producto.
```php
Inny::eliminarProducto($nombre_listado,$id_producto);
```

### [API para los Productos|#api_detalle_productos]#[|api_detalle_productos]

## [API para los Textos|#api_textos]#[|api_textos]

La API del Inny ofrece funcionalidad para setear valores de los textos.

```
[listado_autos]
nombre = "autos deprecados"
item = "auto"
texto_cantidad = "3"
texto_1_nombre = "nombre"
texto_1_tipo = "text"
texto_2_nombre = "año"
texto_2_tipo = "integer"
texto_3_nombre = "color"
texto_3_tipo = "integer"
texto_3_parametros = "multilang:true"
...
```

```php
Inny::editarProducto(

    // Nombres y valores de los campos de texto
    array(
      'texto' => array(
        'texto1' => 'taunus',
        'texto2' => 1980,

        // Si el campo de texto es multilenguaje, deben setearse los valores en un arreglo
        'texto3' => array(
          'es_AR' => 'rojo',
          'en_UK' => 'red',
          'br_PT' => 'vermelho'
        )
      )
    ),

    // Nombre del listado al que pertenece el producto
    $nombre_listado,

    // ID del producto
    $id_producto
);

```

## [API para los Archivos|#api_archivos]#[|api_archivos]

La API del Inny ofrece funcionalidad para setear los archivos al producto.

```
[listado_autos]
nombre = "autos deprecados"
item = "auto"
archivo_cantidad = "5"
archivo_tipo = "image"
archivo_parametros = "width:640|height:480|quality:90"
archivo_1_nombre = "logo"
archivo_1_parametros = "width:200|height:200|quality:70"
archivo_2_nombre = "detalles"
archivo_2_tipo = "file"
archivo_2_parametros = "description:detalles del archivo"
...
```

```php

// Seteo la descripción para el archivo 2
$datosArchivo2 = $_FILES['archivo_detalles'];
$datosArchivo2['description'] = 'este archivo no es muy interesante';

// Inserto el producto
Inny::insertarProducto(
    array(
      'archivo' => array(
        'archivo1' => $_FILES['archivo_logo'],
        'archivo2' => $datosArchivo2,
        'archivo3' => $_FILES['archivo_imagen1'],
        'archivo4' => $_FILES['archivo_imagen2'],
        'archivo5' => $_FILES['archivo_imagen3']
      )
    ),

    // Nombre del listado al que pertenece el producto
    $nombre_listado
);

```

Los datos para validar e insertar/editar el archivo deben extraerse del arreglo $_FILES.

La descripción (en caso que la tenga) debe agregarse junto con los demás datos (del arreglo $_FILES) del archivo.

## [API para los Contadores|#api_contadores]#[|api_contadores]

La API del Inny ofrece funcionalidad para setear valores en un contador.

```php
Inny::editarProducto(
    array(
      'contador' => array(
        $numero_de_contador => array('action' => $accion, 'value' => $valor),
        ...
      )
    )
    $nombre_listado, // Nombre del listado al que pertenece el producto
    $id_producto     // ID del producto
);
```
* **numero_de_contador**: numero del contador del producto.
* **action**: acción que se quiere efectuar al contador:
- **set**: setea el valor de un contador. El valor debe especificarse en el parámetro <i>value</i>.
- **reset**: reseta el contador (setea el valor <i>default</i> seteado en la metadata).
- **step**: incrementa el contador en <i>step</i> (seteado en el parámetro <i>step</i> en la metadata).
- **inc**: incrementa el valor de un contador. El valor debe especificarse en el parámetro <i>value</i>.
- **stepBack**: decrementa el contador en <i>step</i> (seteado en el parámetro <i>step</i> en la metadata).
- **dec**: incrementa el valor de un contador. El valor debe especificarse en el parámetro <i>value</i>.
* **value**: valor que se quiere setear/incrementar/decrementar en el contador. Solo es requerido en las acciones <i>set</i>, <i>inc</i>, <i>dec</i>.

## Ejemplo
```php
Inny::editarProducto(
    array(

      'contador' => array(

        // Resetear el contador 3
        3 => array('action' => 'reset'),

        // Setear el valor 56 en el contador 1
        1 => array('action' => 'set', 'value' => 56),

        // Avanzar el valor del contador 2
        2 => array('action' => 'step'),

        // Incrementar en 3 el valor del contador 5
        5 => array('action' => 'inc', 'value' => 3),

        // Decrementar en 8 el valor del contador 4
        4 => array('action' => 'dec', 'value' => 8)

      )
    ),

    // Nombre del listado al que pertenece el producto
    $nombre_listado,

    // ID del producto
    $id_producto
);
```

## [API para las Cardinalidades|#api_cardinalidades]#[|api_cardinalidades]

La API del Inny ofrece funcionalidad para establecer relaciones entre los productos.

```php
Inny::editarProducto(
    array(
      'cardinalidad' => array(
        $nombre_listado_1 => $ids_productos_listado_1,
        ...
        $nombre_listado_N => $ids_productos_listado_N,
      )
    )
    $nombre_listado, // Nombre del listado al que pertenece el producto
    $id_producto     // ID del producto
);
```
* **nombre_listado** [<i>string</i>]: nombre del listado con el cual se establece una relacion de cardinalidad.
* **ids_productos_listado** [<i>array</i>]: IDs de productos del listado con los cuales se quiere establecer una relacion.

## Ejemplo
```
[listado_bandas]
item = "banda"
cardinalidad = "bateristas:0,1|guitarristas:1,2"
...

[listado_bateristas]
item = "baterista"
cardinalidad = "banda:1,2"
...

[listado_guitarristas]
item = "guitarrista"
cardinalidad = "banda:1,3"
...

```

# Ejemplo 1: Establezco las relaciones en una llamada
```php
Inny::editarProducto(
    array(
      'cardinalidad' => array(

        // listado de bateristas: el id 12 corresponden a un baterista
        'bateristas' => array(12),

        // listado de guitarristas: los ids 23 y 71 corresponden a guitarristas
        'guitarristas' => array(23,71)
      )
    ),

    // Nombre del listado al que pertenece el producto
    'bandas',

    // ID de la banda
    164
);
```

# Ejemplo 2: Establezco las relaciones en llamadas distintas
```php
Inny::editarProducto(
    array(
      'cardinalidad' => array(
        'bateristas' => array(12),
      )
    ),
    'bandas',
    164
);

Inny::editarProducto(
    array(
      'cardinalidad' => array(
        'guitarristas' => array(23)
      )
    ),
    'bandas',
    164
);

Inny::editarProducto(
    array(
      'cardinalidad' => array(
        'guitarristas' => array(71)
      )
    ),
    'bandas',
    164
);

```

## [API para los Índices|#api_indices]#[|api_indices]

La API del Inny ofrece funcionalidad para setear valores en los índices del producto.

```php
Inny::editarProducto(
    array(
      'indice' => array(
        'indice1' => 34,
        'indice3' => 86
      )
    ),

    // Nombre del listado al que pertenece el producto
    $nombre_listado,

    // ID del producto
    $id_producto
);

```

## [API para las Categorías|#api_categorias]#[|api_categorias]

La API del Inny ofrece funcionalidad para establecer las categorías del producto.

```php
Inny::editarProducto(
    array(
      'dse' => array(
        'categories' => array(23,45,78), // IDs de categorías
        'so_field' => array(
          0 => 3, // Valor del so_field 0
          1 => 2  // Valor del so_field 1
        )
      )
    ),

    // Nombre del listado al que pertenece el producto
    $nombre_listado,

    // ID del producto
    $id_producto
);
```

### [Manipulación de Contenidos|#api_contenidos]#[|api_contenidos]

## editarContenido#[|editarContenido]

edita los valores de un contenido

# Parámetros:
* **nombre** [<i>string</i>]: nombre de la configuración.
* **data** [<i>array</i>]: arreglo de datos de la configuración. Las variables principales que componen este arreglo (<i>valor</i>, <i>filtro</i> y <i>privado</i>) no son requeridas.

```smarty
// Esto retorna TRUE
Inny::editarContenido(

    // Nombre de la configuración
    "nombre_contenido",

    // Datos para el contenido
    array(

        // Valor de la configuración en caso de texto simple
        "valor" => "hola",

        // Valor de la configuración en caso de texto multilenguaje
        "valor" => array(
            "es_AR" => "hola",
            "en_UK" => "hello"
        ),

        // Valor de la configuración en caso de archivo
        "valor" => $_FILES["variable_con_datos_del_upload"],

        // Filtro
        "filtro" => "nombre_de_filtro",

        // Privado
        "privado" => true // [true | false]
    )
);
```

## borrarContenido#[|borrarContenido]

borra el valor de un contenido

# Parámetros:
* **nombre** [<i>string</i>]: nombre de la configuración.

```php
// Esto retorna TRUE
Inny::borrarContenido("contenido_nombre");
```