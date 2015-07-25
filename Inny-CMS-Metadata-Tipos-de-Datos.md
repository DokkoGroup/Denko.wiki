* **Parámetros comunes dependiendo el tipo**
- [Parámetros comunes a todos los tipos|#parametros_comunes]
- [Parámetros comunes al tipo texto|#parametros_texto]
- [Parámetros comunes al tipo archivo|#parametros_archivo]

* **Tipos de Texto**#[|tipo_texto]
- [checkbox|#tipo_checkbox]: checkbox.
- [date|#tipo_date]: fecha.
- [email|#tipo_email]: tipo de datos con formato de email.
- [float|#tipo_float]: número real.
- [integer|#tipo_integer]: número entero.
- [radio|#tipo_radio]: opciones radiobutton.
- [richtext|#tipo_richtext]: texto en editor enriquecido (WYSIWYG).
- [select|#tipo_select]: desplegable con opciones.
- [text|#tipo_text]: texto simple, de una sola línea.
- [textarea|#tipo_textarea]: textarea.

* **Tipos de Archivo**#[|tipo_archivo]
- [file|#tipo_file]: archivo binario.
- [flash|#tipo_flash]: archivo flash.
- [image|#tipo_image]: archivo de imagen.
- [sound|#tipo_sound]: archivo de audio.

### [Parámetros comunes a todos los tipos|#parametros_comunes]#[|parametros_comunes]
Estos parámetros son válidos para todo tipo de datos, indistintanmente si es contenido o producto.

* **required**: indica que el dato es requerido (obligatorio). Puede tomar los valores **true** o **false**. Por defecto es **false**.
* **multilang**: indica que este campo será multilenguaje.

### [Parámetros comunes al tipo texto|#parametros_texto]#[|parametros_texto]
* **unique**: indica que el valor de este campo será único en el listado. Puede obtener los valores:
- no: este campo no será único (default).
- cs: Case sensitive. El valor será único respetando mayúsculas y minúsculas
- ci: Case insensitive. El valor será único, sin importar mayúsculas y minúsculas

Este parámetro sólo es válido en los sgtes tipos de datos: <i>text</i>, <i>integer</i>, <i>float</i>, <i>date</i>, <i>time</i>, <i>datetime</i>, <i>email</i>.

Por ejemplo, acá indico que la imagen de la portada debe ser obligatoria
```
[contenido_imagen_portada]
nombre = "imagen de portada"
tipo="image"
parametros = "width:640|height:480|quality:90|required:true"
```

Acá indico que el modelo del celular debe ser obligatorio, pero no su descripción.
```
[listado_celulares]
nombre = "Catálogo de Celulares"
item="celular"
archivo_cantidad="1"
archivo_tipo="image"
archivo_parametros="width:320|height:200|quality:75"
texto_cantidad = "2"
texto_1_nombre = "modelo"
texto_1_tipo = "text"
texto_1_parametros="required:true"
texto_2_nombre = "descripcion"
texto_2_tipo = "textarea"
```

### [Parámetros comunes al tipo archivo|#parametros_archivo]#[|parametros_archivo]
* **description**: descripción adjunta a un archivo (default: none).
```
[listado_bicicletas]
nombre = "bicicletas"
item = "bicicleta"

archivo_cantidad = "8"
archivo_tipo = "image"
archivo_nombre = "foto"
archivo_parametros = "description:detalle de la foto"

// LOGO
archivo_1_nombre = "logo"
archivo_1_parametros = "description:none"

// BANNER
archivo_2_nombre = "banner"
archivo_2_tipo = "flash"
archivo_2_parametros = "description:none"
...
```

### [Tipo checkbox|#tipo_checkbox]#[|tipo_checkbox]
Checkbox. Input asociado: **INPUT CHECKBOX**.

# Parámetros:
* **checked**: indica si tendrá el valor chequeado cuando se edite por 1era vez. Valores: [true~|false]. Por defecto tendrá el valor **false**.
```
[listado_publicidades_verano]
item = "publicidad"
nombre = "Publicidades de verano"
texto_cantidad = "4"
texto_1_nombre = "Nombre"
texto_2_nombre = "Cliente"
texto_3_nombre = "Descripcion"
texto_3_tipo = "richtext"
texto_4_nombre = "Destacado"
texto_4_tipo = "checkbox"
...
```

El contenido guardado para los tipos de datos checkbox es **0** ó **1** (0 si no fué tildado, 1 si lo fué).
```php
<h1>Publicidades Destacadas</h1>
<ul>
{swp_lister name="publicidades_verano"}
 {if $texto4 == "1"}
  <li>{$texto1}</li>
 {/if}
{/swp_lister}
</ul>
```

### [Tipo date|#tipo_date]#[|tipo_date]
Fecha. Input asociado: **JS CALENDAR**.

# Parámetros:
* **format**: formato de fecha. Los especificadores de conversión deben ser los mismos que los utilizados por la función de PHP [strftime](http://ar2.php.net/manual/es/function.strftime.php). El valor por defecto es **%d-%m-%Y**.
```
[contenido_fecha_apertura]
nombre="Fecha de Apertura"
tipo="date"
parametros="format:%Y/%m/%d"
```

### [Tipo email|#tipo_email]#[|tipo_email]
Tipo de datos con formato de email. Input asociado: **INPUT TEXT**

# Parámetros opcionales:
* **multiple**: indica si se acepta más de un email. En caso de ser así, deben estar separados por comas. Por defecto eset valor es **false**.
* **pattern**: patrón de la expresión regular que valida el formato del email.
```
[contenido_contacto]
tipo = "email"
nombre = "e-mail de contacto"

[contenido_cadena_de_emails]
tipo = "email"
nombre = "cadena de emails"
parametros = "multiple:true"
```

### [Tipo float|#tipo_float]#[|tipo_float]
Número real. Input asociado: **INPUT TEXT**.

# Parámetros opcionales:
* **min**: Valor mínimo requerido.
* **max**: Valor máximo requerido.
* **thousands_sep**: separador de miles.
* **dec_point**: punto decimal. Por defecto es **,**.
```
[listado_cds]
nombre="CDs de promoción"
item="CD"
texto_cantidad="2"
texto_1_nombre="marca"
texto_1_tipo="text"
texto_2_nombre="precio"
texto_2_tipo="float"
...
```

### [Tipo integer|#tipo_integer]#[|tipo_integer]
Número entero. Input asociado: **INPUT TEXT**.

# Parámetros opcionales:
* **min**: Valor mínimo requerido.
* **max**: Valor máximo requerido.
* **thousands_sep**: separador de miles.
```
[listado_camiones]
item="camión"
nombre="Camiones"
texto_cantidad="3"
texto_tipo="text"
texto_1_nombre="Marca"
texto_2_nombre="Tara Máx"
texto_2_tipo="integer"
...
```

### [Tipo radio|#tipo_radio]#[|tipo_radio]
Opciones radiobutton. Input asociado: **INPUT RADIO**

# Parámetros requeridos:
* **options**: arreglo con las opciones que tendrá el radio. Cada opción estará compuesta de la forma "clave:valor".

# Parámetros opcionales:
* **default**: opción por defecto. Debe ser la clave, y no el valor de la opción.
```
[listado_to_sirius]
nombre = "ballenas voladoras"
item = "ballena"
texto_1_tipo = "text"
texto_1_nombre = "peso"
texto_2_tipo = "radio"
texto_2_nombre = "destino"
texto_2_parametros = "options:{1:betelgeuse,2:arcturus,3:canopus,7:sirius}|default:7"
```
Cuando se obtiene el valor, retorna la clave y no el valor.

### [Tipo richtext|#tipo_richtext]#[|tipo_richtext]
Texto enriquecido y formateado con HTML. Input asociado: **WYSIWYG**.

# Parámetros opcionales:
* **toolbar**: toolbar del wysiwyg. Por defecto asume la que está seteada en la configuración. Para más detalles: [ckeditor toolbar config](http://docs.cksource.com/CKEditor_3.x/Developers_Guide/Toolbar).
* **plaintext**:fuerza la inserción sin formato al copiar y pegar. Por defecto en <i>false</i>.

# Toolbar por default:
```
[Source,-,Bold,Italic,Underline,Strike,NumberedList,BulletedList,-,Outdent,Indent,JustifyLeft,JustifyCenter,JustifyRight,JustifyBlock,Link,Unlink]
```

```
[listado_bicicletas]
nombre = "Bicicletas"
item="bicicleta"
texto_cantidad = "2"
texto_parametros = "required:true"
texto_1_nombre = "modelo"
texto_1_tipo = "text"

texto_2_nombre = "descripción"
texto_2_tipo = "richtext"
texto_2_parametros = "toolbar:[Source,-,Bold,Italic,Underline,Strike]|plaintext:true"
...
```

### [Tipo text|#tipo_text]#[|tipo_text]
Texto simple, de una sola línea. Input asociado: **INPUT TEXT**.
```
[listado_celulares]
item="celular"
nombre = "Listado de Celulares"
texto_cantidad = "6"
texto_tipo = "text"
texto_nombre = "modelo"
...
```

### [Tipo textarea|#tipo_textarea]#[|tipo_textarea]
Sirve para texto el cual no es necesario que esté enriquecido con HTML. Input asociado: **TEXTAREA**.
```
[contenido_sinopsis]
nombre = "Sinopsis"
tipo="textarea"
parametros="required:true"
```

En una maqueta HTML, para mostrar el texto de un textarea (ya sea de un contenido o de un producto) es recomendable usar el modificador [sw_text_to_html](Inny-CMS-modificador-sw_text_to_html).
```php
{sw_getconfig name="sinopsis" assign="sinopsis_value"}
{$sinopsis_value|sw_text_to_html}
```

### [Tipo select|#tipo_select]#[|tipo_select]
Desplegable con opciones. Input asociado: **INPUT TEXT**

# Parámetros requeridos:
* **options**: arreglo con las opciones que tendrá el select. Cada opción estará compuesta de la forma "clave:valor".

# Parámetros opcionales:
* **default**: opción por defecto. Debe ser la clave, y no el valor de la opción.
```
[listado_from_mars]
nombre = "ballenas voladoras"
item = "ballena"
texto_1_tipo = "text"
texto_1_nombre = "peso"
texto_2_tipo = "select"
texto_2_nombre = "origen"
texto_2_parametros = "options:{1:marte,2:plutón,3:saturno}|default:2"
```
Cuando se obtiene el valor, retorna la clave y no el valor.

### [Tipo file|#tipo_file]#[|tipo_file]
Archivo de cualquier formato y/o extensión (PDF, DOC, TXT, XLS, etc).

# Ejemplo 1: mostrar el archivo de un contenido
```
[contenido_noticias]
nombre = "Archivo de noticias"
tipo = "file"
```
```php
<a href="{sw_getconfig name="noticias"}" title="descargar">descargar noticias</a>
```

# Ejemplo 2: mostrar el archivo de un producto
```
[listado_noticias]
item="noticia"
nombre = "Noticias"
archivo_cantidad = "2"
archivo_1_nombre = "imagen adjunta"
archivo_1_tipo = "image"
archivo_1_parametros = "width:80|height:60|quality:70"
archivo_2_nombre = "archivo de noticia"
archivo_2_tipo = "file"
...
```
```php
<ul>
{swp_lister}
  <li>
    <img src="{swp_url id_archivo=$id_archivo type="image"}" alt="imagen" />
    <br />
    <a href="{swp_url id_archivo=$ids_archivo[1] type="file"}" title="descargar">descargar noticia</a>
  </li>
{/swp_lister}
</ul>
```

### [Tipo flash|#tipo_flash]#[|tipo_flash]
Archivo flash. Extensiones soportadas: **SWF**

# Ejemplo 1: mostrar el flash de un contenido
```
[contenido_publicidad]
nombre = "Publicidad"
tipo = "flash"
```
```php
{sw_getconfig name="publicidad" assign="url_publicidad"}
<embed
  type="application/x-shockwave-flash"
  src="{$url_publicidad}"
  flashvars="width=320&height=200&file={$url_publicidad}"
  style="width:320px;height:200px;"
/>
```

# Ejemplo 2: mostrar el flash de un producto
```
[listado_publicidades]
nombre="publicidades"
item="publicidad"
archivo_cantidad = "1"
archivo_1_nombre = "archivo de publicidad"
archivo_1_tipo = "flash"
...
```
```php
<table class="listado_publicidades">
{swp_lister}
  {swp_url id_archivo="$id_archivo" type="flash" assign="url_publicidad"}
  <tr>
    <td>
      <embed
        src="{$url_publicidad}"
        flashvars="width=320&height=200&file={$url_publicidad}"
        style="width:320px;height:200px;"
      />
    <td>
  </tr>
{/swp_lister}
</table>
```

### [Tipo image|#tipo_image]#[|tipo_image]
Archivo de imagen.

# MIMEs de imagenes soportados#[|supported_mime_image]:
* **image/gif**: MIME para los archivos GIF.
* **image/jpeg** (GEKO) y **image/pjpeg** (IE): MIME para los archivos JPEG.
* **image/png**: MIME para los archivos PNG. (NOTA: Cualquier imagen que cuya profundidad de color sea menor a 32 bits la transformará en una de 32 bits para poder mantener la transparencia).

# Parámetros:
* **width**: ancho de la imagen (default: 200)
* **height**: alto de la imagen (default: 200)
* **quality**: calidad de compresión de la imagen (default: 90). Se recomienda que entre más chico sea el tamaño de la imagen, menor debe ser la calidad de compresión.
* **resize**: indica si la imagen debe redimensionarse (default: true). Sirve para contenidos y listados donde importa conservar el tamaño original de la imagen.
```
[contenido_logo_header]
nombre = "Logo del header"
tipo = "image"
parametros = "width:215|height:105|quality:85|required:true"
```
Para mostrar una imagen de un producto, debe usarse el plugin [swp_url](InnyCMS-funcion-swp_url). Para mostrar la de un contenido, usar el plugin [sw_getconfig](InnyCMS-funcion-sw_getconfig).

### [Tipo sound|#tipo_sound]#[|tipo_sound]
Archivo de sonido. Extensiones soportadas: **MP3**

Para reproducir audio, se recomienda el reproductor [dewplayer](http://www.alsacreations.fr/dewplayer).

# Ejemplo 1: mostrar el audio de un contenido
```
[contenido_apertura]
nombre = "apertura"
tipo="sound"
```
```php
{sw_getconfig name="apertura" assign="url_apertura"}
<embed
  type="application/x-shockwave-flash"
  src="player/dewplayer.swf?mp3={$url_apertura}.sound"
  allowScriptAccess="sameDomain"
  quality="high"
  name="dewplayer"
  wmode="transparent"
/>
```

# Ejemplo 2: mostrar el audio de un producto
```
[listado_discos]
nombre="item"
item="disco"
archivo_cantidad = "2"
archivo_1_nombre = "portada"
archivo_1_tipo = "image"
archivo_1_parametros = "width:400|height:400|quality:85"
archivo_2_nombre = "sample"
archivo_2_tipo = "sound"
...
```
```php
{swp_get_producto id=$smarty.get.id_producto assign="disco"}
<div class="disc_info">
  <div class="portada"><img src="{swp_url id_archivo=$disco.id_archivo}" alt="portada"/></div>
  <div class="sample">
    <embed
      type="application/x-shockwave-flash"
      src="player/dewplayer.swf?mp3={$disco.ids_archivo[1]}.sound"
      allowScriptAccess="sameDomain"
      quality="high"
      name="dewplayer"
      wmode="transparent"
    />
  </div>
</div>
```