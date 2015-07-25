
# {sw_getconfig}
Retorna contenido (texto, imagen) correspondiente al sitio actual.

### Parámetros:
*<i>Requeridos</i>
- **name**: nombre del contenido. Si no existe lo crea.
*<i>Opcionales:</i>
- **assign**: nombre de variable a la que asignará el valor retornado. Digamos, la función _sw_getconfig_ siempre retorna el valor del contenido, excepto que se pase parámetro _assign_. De esta manera, no lo retorna, mas bien lo asigna a la variable definida en el parámetro _assign_.
- **default**: valor por defecto que tomará el contenido cuando es creado. Solo es necesario en los contenidos del tipo _string_.
- *thumb*: En caso de querer mostrar el preview de una imagen. Si este valor es true, también se pueden agregar las opciones:
* **width**: ancho de la imagen.
* **height**: alto de la imagen.
* **quality**: calidad de la imagen (10-99).
- **urltype**: fuerza a retornar el contenido como una URL de un tipo definido. Por ejemplo, un contenido que sea una imagen por defecto retornará la URL para mostrar una imagen, pero con _urltype="file"_ se obtiene el link para la descarga de la imagen.

### Ejemplos

# Ejemplo 1: Obtener y mostrar una configuración de texto
```php
<!-- MOSTRAR UNA CONFIGURACIÓN DE TEXTO -->
<div class="textoCopado">
  {sw_getconfig name="texto_principal"}
</div>

<!-- MOSTRAR UNA CONFIGURACIÓN DE TEXTO. ASIGNARLE UN TEXTO NORMAL POR DEFECTO -->
<h1>{sw_getconfig name="titulo_principal" default="Pernicious Rising"}</h1>

<!-- MOSTRAR UNA CONFIGURACIÓN DE TEXTO. ASIGNARLE UN TEXTO ENRIQUECIDO POR DEFECTO -->
{capture assign="contenido"}
  <center>
    <font color=red>The Atlantean sword beckons me</font>,
    <br />
    And I descend from <b>moon-shrouded skies</b>
    <br />
    Into the <i>Tower of the Black Serpent</i>...
    <br />
    Tales are told to me now in dreams,
    <br />
    Shadowed lyre strings,
    <br />
    And sweet whisperings...
    <br />
  </center>
{/capture}
{sw_getconfig name="contenido_principal" default=$contenido}
```

# Ejemplo 2: Obtener y mostrar una Imagen
```php
<h1>Esta es una imagen normal</h1>
<img src="{sw_getconfig name="portada" type="image" width="100" height="200"}" alt="imagen" />
<br />
<h1>Este es un thumb</h1>
<img src="{sw_getconfig name="portada" type="thumb" width="80" height="60"}" alt="thumb" />
```