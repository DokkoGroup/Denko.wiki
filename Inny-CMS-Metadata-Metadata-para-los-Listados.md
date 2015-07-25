

**Prefijo**: <i>listado~_</i>
* **item**: item del listado (por ejemplo, si el listado es de heladeras, el item será _heladera_). Por defecto este valor es _elemento_.
* **nombre**: nombre del listado
* **ayuda**: texto de ayuda general sobre el listado para el cliente, que se muestra en el Inny CMS.
* **parámetros**: parámetros del listado
- **filter**: flag para agrupar subconjuntos de listados. Estos listados se pueden recuperar usando el plugin [swl_lister](InnyCMS-bloque-swl_lister).
- **private**: indica si el listado podrá ser editado por el cliente o no. Es útil si se necesita crear un listado para, por ejemplo, una botonera de acciones. Su valor por defecto es **false**.
- **searchable**: indica si el listado es buscable, es decir, tendrá buscador (DSE). Por defecto **false**.
- **order**: indica el ordenamiento (dado por su posición en el listado) que tendrá el listado al mostrarse. Su valor por defecto es **asc**.
- **limit**: indica la cantidad máxima de elementos que tendrá el listado. Su valor por defecto es **none**.
- **permission**: indica los permisos que tendrá el cliente sobre los productos del listado. Se usará la primera letra en mayúscula de cada acción (Alta, Baja, Modificación, Vista y Orden). Ej: permission:BMO.
<i>(NOTA 1: Si se accede desde el tracker se asume que tiene todos los permisos, para probar esta funcionalidad se debe acceder al inny desde clientes)</i>.

<i>(NOTA 2: Tener en cuenta que los permisos de Alta y Modificación no contemplan el de Vista, por lo tanto al usar alguno de estos se debe agregar el de Vista</i>.

### [Configuraciones para los textos|#configuraciones_textos]#[|configuraciones_textos]
* **texto_cantidad**: cantidad de campos de texto por elemento. Este valor puede ser 0. Su valor por defecto es <i>3</i>. El máximo es 20.
* **texto_nombre**: nombre que tendrá todo campo de texto, excepto aquellos que se declaren usando <i>texto_i_nombre</i>.
* **texto_ayuda**: ayuda general para todos los textos de este listado, que se muestra en el Inny CMS.
* **texto_parametros**: parametros y valores extra para los campos de texto. La mayoría depende del tipo de texto. Estos parámetros funcionarán para todo campo de texto, a excepción de aquellos que se seteen usando <i>texto_i_parametros</i>.
* **texto_prioridad**: indica que campos de textos mostrarán un resumen de su contenido en el listado de productos del CMS. En caso que no se deseen mostrar textos, su valor debe ser **none**. Por defecto su valor es <i>1,2,3</i>.
* **texto_orden**: indica el orden en que se mostrarán los campos de texto. En caso de estar presente este parámetro se deberá indicar el orden para los n campos definidos.<i>Ej: texto_cantidad=5 - texto_orden="5,1,4,2,3"</i>.
* **texto_tipo**: [tipo de texto|Inny CMS - Metadata: Tipos de Datos#tipo_texto] de todos los campos de texto, a excepcion de los que se declaren usando <i>texto_i_tipo</i>.
* **texto_i_tipo**: tipo de dato para el texto de la posición i. Por defecto su valor es [richtext|Inny CMS - Metadata: Tipos de Datos#tipo_richtext].
* **texto_i_nombre**: nombre para el texto de la posición i.
* **texto_i_ayuda**: ayuda específca para el texto de la posición i de este listado, que se muestra en el Inny CMS.
* **texto_i_parametros**: parámetros para el texto de la posición i.

### [Configuraciones para los archivos|#configuraciones_archivos]#[|configuraciones_archivos]
* **archivo_cantidad**: cantidad de archivos que puede adjuntarse por elemento. Este valor puede ser 0. Por defecto, este valor es 3.
* **archivo_nombre**: nombre que tendrá todo archivo adjunto, excepto aquellos que se declaren usando <i>archivo_i_nombre</i>.
* **archivo_ayuda**: ayuda general para todos los archivos de este listado, que se muestra en el Inny CMS.
* **archivo_tipo**: [tipo de archivo|Inny CMS - Metadata: Tipos de Datos#tipo_archivo] de todos los archivos adjuntos al producto, a excepcion de los que se declaren usando <i>archivo_i_tipo</i>.
* **archivo_parametros**: parametros y valores extra para los archivos. La mayoría depende del tipo de archivo. Estos parámetros funcionarán para todo archivo relacionado al producto, a excepción de aquellos que se seteen usando <i>archivo_i_parametros</i>.
* **archivo_i_nombre**: nombre del archivo de la posición i.
* **archivo_i_ayuda**: ayuda específica para el archivo de la posición i de este listado, que se muestra en el Inny CMS.
* **archivo_i_tipo**: tipo del archivo de la posición i. Por defecto su valor es [file|Inny CMS - Metadata: Tipos de Datos#tipo_file].
* **archivo_i_parametros**: parametros del archivo de la posición i.

### [Configuraciones para los contadores|#configuraciones_contadores]#[|configuraciones_contadores]
* **contador_cantidad**: cantidad de contadores que tendrá cada producto del listado.
* **contador_nombre**: nombre de los contadores. por defecto el valor es <i>contador</i>.
* **contador_parametros**: parametros para los contadores:
- <i>default</i>: valor de reseteo que tendrá el contador (default: 0).
- <i>step</i>: valor que se incrementará (y decrementará) cada paso del contador (default: 1).
* **contador_i_nombre**: nombre del contador de la posición i.
* **contador_i_ayuda**: ayuda específica para el contador de la posición i de este listado, que se muestra en el Inny CMS.
* **contador_i_parametros**: parámetros del contador de la posición i.

Para ver la API de los contadores, [hacé click acá|Inny CMS - API#api_contadores].

```
[listado_videos]
nombre = "videos"
item = "video"
contador_cantidad = "2"
contador_1_nombre = "puntaje"
contador_2_nombre = "visitas"
contador_2_ayuda = "Este contador se utiliza para llevar un registro de visitas"
...
```

### [Configuraciones para las cardinalidades|#configuraciones_cardinalidades]#[|configuraciones_cardinalidades]
* **cardinalidad**: arreglo con los listados y las cardinalidades hacia esos listados.
* **cardinalidad_parametros**: arreglo de parámetros. Los parámetros válidos son los siguientes
* **display**: este parámetro es utilizado para ocultar los listados relacionados que se muestran en el inny. El valor por defecto es 'true' para todas las relaciones y los valores que recibe pueden ser los siguientes
* **false**: Oculta todas las relaciones.
* **{listado1:true, listado2:false}**: Oculta solo el listado2 (en este caso no hace falta escribir 'listado1:true' ya que es 'true' por defecto.

Para ver la API de las cardinalidades, [hacé click acá|Inny CMS - API#api_cardinalidades].

```
[listado_bandas]
item = "banda"
cardinalidad = "bateristas:0,1|guitarristas:1,2|fanaticos:0,N"
cardinalidad_parametros = "display:{bateristas:false,fanaticos:false}"
...

[listado_guitarristas]
item = "guitarrista"
cardinalidad = "bandas:1,3"
cardinalidad_parametros = "display:false"
...

[listado_bateristas]
item = "baterista"
cardinalidad = "bandas:1,2"
...

[listado_fanaticos]
item = "fanático"
cardinalidad = "bandas:1,N"
...
```

Si bien en el ejemplo anterior se seteaban las relaciones en cada listado, hay veces que no es necesario hacerlo.

En este ejemplo, sólo quiero que las relaciones se establezcan respecto a cada "banda" y a cada "fanático".

```
[listado_bandas]
item = "banda"
cardinalidad = "bateristas:0,1|guitarristas:1,2|fanaticos:0,N"
cardinalidad_parametros = "display:{bateristas:false,fanaticos:false}"
...

[listado_guitarristas]
item = "guitarrista"
...

[listado_bateristas]
item = "baterista"
...

[listado_fanaticos]
item = "fanático"
cardinalidad = "bandas:1,N"
...
```

### Ejemplos

# Ejemplo 1: Metadata para un listado con archivos de un mismo tipo
```
[listado_cabana]
nombre = "Cabañas"
item = "cabaña"
archivo_nombre = "Galeria de Fotos"
archivo_cantidad = "10"
archivo_tipo = "image"
archivo_parametros = "width:640|height:480|quality:90"
...
```

# Ejemplo 2: Metadata para un listado con distintos tipos de archivo y texto
```
; Listado de Motos
[listado_motos]
nombre = "Motos en venta"
item = "moto"

; Metadata de los archivos
;   1. Logo de la marca
;   2. Archivo de especificaciones técnicas
;   3 - 7. Galería de imágenes de 640x480
archivo_cantidad = "6"
archivo_nombre = "foto"
archivo_tipo = "image"
archivo_parametros = "width:640|height:480"
archivo_1_nombre = "logo"
archivo_1_parametros = "width:240|height:240|quality:80|required:true"
archivo_1_ayuda = "Este es el logo de modelo de moto."
archivo_2_nombre = "especificaciones"
archivo_2_tipo = "file"
archivo_2_parametros = "required:true"

; Metadata de los textos
; Todos los textos son del tipo text, a excepción del año, precio y descripción
; Todos los textos son requeridos, a excepción de la descripción

texto_cantidad = "6"
texto_tipo = "text"
texto_parametros = "required:true"
texto_1_nombre = "marca"
texto_2_nombre = "modelo"
texto_3_nombre = "medidas"
texto_3_ayuda = "Se describen las medidos de las motos que se encuentran en venta."
texto_4_nombre = "año"
texto_4_tipo = "integer"
texto_5_nombre = "precio"
texto_5_tipo = "float"
texto_6_nombre = "descripción"
texto_6_tipo = "textarea"
texto_6_parametros = "required:false"
```