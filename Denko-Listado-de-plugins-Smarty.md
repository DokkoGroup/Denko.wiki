
## Bloques
* [dk_fetch](Denko-Plugin-bloque-dk_fetch): Se usa para fetchear un DAO.
* [dk_showmessages](Denko-Plugin-bloque-dk_showmessages): Muestra mensajes de error, ok y alerta.
* [dk_js_hide](Denko-Plugin-bloque-dk_js_hide): Ofusca un texto y lo muestra por Javascript para que no sea indexado por spiders.

## Funciones
* [dk_basehref](Denko-Plugin-funcion-dk_basehref): Obtiene el host base del sitio.
* [dk_baseurl](Denko-Plugin-funcion-dk_baseurl): *DEPRECADA, HAY QUE USAR: [dk_basehref](Denko-Plugin-funcion-dk_basehref)*
* [dk_browser_update](Denko-Plugin-funcion-dk_browser_update): Retorna el código para informar a los usuarios que deben actualizar el navegador.
* [dk_config_load](Denko-Plugin-funcion-dk_config_load): Carga una sección o la totalidad del archivo de speech.
* [dk_eval](Denko-Plugin-funcion-dk_eval): Evalúa y retorna el valor de una variable.
* [dk_get_config_vars](Denko-Plugin-funcion-dk_get_config_vars): Obtiene una configuración del archivo de texto _~*.conf_ de Smarty.
* [dk_getconfig](Denko-Plugin-funcion-dk_getconfig): Obtiene el valor de una configuración.
* [dk_global](Denko-Plugin-funcion-dk_global): Obtiene o setea el valor de una variable global de PHP
* [dk_hasmessages](Denko-Plugin-funcion-dk_hasmessages): Averigua si existen mensajes que mostrar.
* [dk_hidden_inputs](Denko-Plugin-funcion-dk_hidden_inputs): Crea hidden inputs en función a los parámetros GET.
* [dk_include](Denko-Plugin-funcion-dk_include): Incluye un archivo JS o CSS al template.
* [dk_include_target](Denko-Plugin-funcion-dk_include_target): Indica donde se pondran los archivos CSS y JS que se incluirán.
* [dk_link_imgoutover](Denko-Plugin-funcion-dk_link_imgoutover): Crea un link compuesto por una imagen, que cambia en el mouseover.
* [dk_url](Denko-Plugin-funcion-dk_url): Genera una URL, agregando los parámetros del plugin como parámetros GET.
* [dk_htmlmin](Denko-Plugin-funcion-dk_htmlmin): Minifica el tamaño de un HTML eliminando caracteres innecesarios tales como espacios, tabulados, saltos de línea, etc.

## Modificadores
* [dk_basename](Denko-Plugin-modificador-dk_basename): Devuelve la parte del path correspondiente al nombre del archivo.
* [dk_byteformat](Denko-Plugin-modificador-dk_byteformat): Muestra un número en bytes, kilobytes o megabytes.
* [dk_capitalize](Denko-Plugin-modificador-dk_capitalize): Capitaliza una cadena de texto.
* [dk_escape_jsurl](Denko-Plugin-modificador-dk_escape_jsurl): Escapa una URL para ser usada en javascript.
* [dk_filename](Denko-Plugin-modificador-dk_filename): Convierte una cadena a nombre válido de archivo.
* [dk_friendly_url](Denko-Plugin-modificador-dk_friendly_url): Convierte una URL en Friendly URL.
* [dk_gdate](Denko-Plugin-modificador-dk_gdate): Retorna una fecha formateada tipo gmail.
* [dk_htmlwrap](Denko-Plugin-modificador-dk_htmlwrap): Similar al wordwrap de PHP, pero en texto HTML.
* [dk_js_hide](Denko-Plugin-modificador-dk_js_hide): Ofusca un texto y lo muestra por Javascript para que no sea indexado por spiders.
* [dk_lower](Denko-Plugin-modificador-dk_lower): Cambia a minúsculas una cadena de texto.
* [dk_number_format](Denko-Plugin-modificador-dk_number_format): Formatea un número, aplicando la función number_format de PHP.
* [dk_pad](Denko-Plugin-modificador-dk_pad): Rellena una cadena de texto con caracteres.
* [dk_plural](Denko-Plugin-modificador-dk_plural): Pasa un sustantivo a plural
* [dk_ucfirst](Denko-Plugin-modificador-dk_ucfirst): Convierte a mayúsculas el primer caracter de una cadena de texto.
* [dk_upper](Denko-Plugin-modificador-dk_upper): Cambia a mayúsculas una cadena de texto.
* [dk_urlformat](Denko-Plugin-modificador-dk_urlformat): Formatea una cadena en URL.
* [dk_trim](Denko-Plugin-modificador-dk_trim): Quita Espacios duplicados y caracteres especiales como: '\
','\\r', etc.

## Outputfilters
* [dk_include](Denko-Plugin-outputfilter-dk_include):

### Denko DAOLister
* [dk_daolister](Denko-DAOLister-bloque-dk_daolister):
* [dk_lister](Denko-DAOLister-bloque-dk_lister):
* [dkc_callback](Denko-DAOLister-funcion-dkc_callback):
* [dkc_text](Denko-DAOLister-funcion-dkc_text):
* [dkc_url](Denko-DAOLister-funcion-dkc_url):
* [dkc_urldaoimg](Denko-DAOLister-funcion-dkc_urldaoimg):
* [dkl_export](Denko-DAOLister-funcion-dkl_export):
* [dkl_getdao](Denko-DAOLister-funcion-dkl_getdao):

### Denko DAOLister Paginator
* [dkp_ini](Denko-DAOLister-Paginator-bloque-dkp_ini):
* [dkp_hrefpage](Denko-DAOLister-Paginator-funcion-dkp_hrefpage):

### Denko DAOLister Filter
* [dk_filters](Denko-DAOLister-Filter-bloque-dk_filters):
* [dkf_declare](Denko-DAOLister-Filter-funcion-dkf_declare):
* [dkf_input](Denko-DAOLister-Filter-funcion-dkf_input):

### Denko DAOLister Order
* [dko_declare](Denko-DAOLister-Order-funcion-dko_declare):
* [dko_url](Denko-DAOLister-Order-funcion-dko_url):

### Denko DAOLister Multiaction
* [dkma_actions](Denko-DAOLister-Multiaction-funcion-dkma_actions):
* [dkma_checkbox](Denko-DAOLister-Multiaction-funcion-dkma_checkbox):
* [dkma_declare](Denko-DAOLister-Multiaction-funcion-dkma_declare):
* [dkma_url](Denko-DAOLister-Multiaction-funcion-dkma_url):