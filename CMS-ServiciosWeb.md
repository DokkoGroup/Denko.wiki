
### Utilización y manipulación de Metadata de Contenidos y Listados
* [Introducción](Inny-CMS-Metadata-Introduccion)
* [Metadata Principal](Inny-CMS-Metadata-Metadata-Principal)
* [Metadata para los Contenidos](Inny-CMS-Metadata-Metadata-para-los-Contenidos)
* [Metadata para los Listados](Inny-CMS-Metadata-Metadata-para-los-Listados)
* [Tipos de datos](Inny-CMS-Metadata-Tipos-de-Datos)
* [API](Inny-CMS-API)

### Listado de plugins Smarty propios del Inny CMS

## Bloques
* [swl_lister](InnyCMS-bloque-swl_lister): obtiene todos los listados de un subgrupo de listados.
* [swp_lister](InnyCMS-bloque-swp_lister): muestra todos los resultados de un listado.
* [swp_paginator](InnyCMS-bloque-swp_paginator): es utilizado para el paginado del listado.

## Funciones

* [sw_get_ga_code](InnyCMS-funcion-sw_get_ga_code): retorna el código correspondiente al google analytics.
* [sw_get_linkback](InnyCMS-funcion-sw_get_linkback): Obtiene el link a la página anterior.
* [sw_getconfig](InnyCMS-funcion-sw_getconfig): retorna contenido (texto, imagen) correspondiente al sitio actual.
* [sw_is_allowed_img_mimetype](InnyCMS-funcion-sw_is_allowed_img_mimetype): retorna si el mime de una imagen es soportado por el sistema.
* [sw_is_content](InnyCMS-funcion-sw_is_content): retorna si un dato tiene contenido, o simplemente está vacío.
* [sw_linesplit](InnyCMS-funcion-sw_linesplit): version de swp_split adaptada a los textos de un producto.
* [swp_get_fileinfo](InnyCMS-funcion-swp_get_fileinfo): obtiene información acerca de un archivo.
* [swp_get_info_listado](InnyCMS-funcion-swp_get_info_listado): obtiene información acerca de un listado.
* [swp_get_info_sitio](InnyCMS-funcion-swp_get_info_sitio): retorna los datos principales del Sitio.
* [swp_get_listado](InnyCMS-funcion-swp_get_listado): obtiene el DAO de un listado correspondiente al sitio actual.
* [swp_get_producto](InnyCMS-funcion-swp_get_producto): obtiene todos los datos de un producto, incluyendo los ids de sus archivos.
* [swp_get_producto_por_posicion](InnyCMS-funcion-swp_get_producto_por_posicion): igual que [swp_get_producto](InnyCMS-funcion-swp_get_producto), pero dada la posición del producto en su listado.
* [swp_hrefpage](InnyCMS-funcion-swp_hrefpage): sirve para crear una URL hacia el nro de página que recibe como parámetro.
* [swp_split](InnyCMS-funcion-swp_split): convierte en arreglo los datos contenidos en un texto.
* [swp_url](InnyCMS-funcion-swp_url): crea la url correspondiente al archivo del producto.

## Modificadores
* [sw_capitalize](Inny-CMS-modificador-sw_capitalize): Capitaliza una cadena de texto.
* [sw_extension](Inny-CMS-modificador-sw_extension): retorna la extensión del nombre de un archivo.
* [sw_filename](Inny-CMS-modificador-sw_filename): convierte una cadena de texto en un formato válido de nombre de archivo.
* [sw_key2value](Inny-CMS-modificador-sw_key2value): Obtiene el valor correspondiente a una clave de un texto del tipo select.
* [sw_lower](Inny-CMS-modificador-sw_lower): Convierte a minúsculas todos los caracteres de una cadena.
* [sw_strip_tags](Inny-CMS-modificador-sw_strip_tags): Elimina todos los tags y entidades HTML de un texto.
* [sw_text_to_html](Inny-CMS-modificador-sw_text_to_html): Convierte los saltos de línea de un texto plano en entidades <i>~<br~></i>.
* [sw_translate](Inny-CMS-modificador-sw_translate): Retorna la traducción de una cadena, dependiendo del idioma actual del sitio.
* [sw_transurl](Inny-CMS-modificador-sw_transurl): Retorna la URL correspondiente a un archivo, dependiendo del idioma actual del sitio.
* [sw_upper](Inny-CMS-modificador-sw_upper): Convierte a mayúsculas todos los caracteres de una cadena.

## Más plugins Smarty
Para la maquetación de sitios webs, pueden usarse también los [plugins del Denko framework](Denko-Listado-de-plugins-Smarty) (sobre todo los modificadores).