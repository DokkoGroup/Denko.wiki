**Prefijo**: <i>contenido~_</i>

* **nombre**: nombre del contenido.
* **tipo**: [tipo de dato](Inny-CMS-Metadata-Tipos-de-Datos).
* **ayuda**: texto de ayuda para el cliente que se muestra en el Inny CMS.
* **parametros**: parametros y valores extra para este contenido (en su mayoría, dependen del [tipo de dato](Inny-CMS-Metadata-Tipos-de-Datos)).
- **required**: Indica si el valor del contenido es requerido. Por defecto su valor es **false**.
- **private**: Indica si el valor del contenido podrá editarlo el cliente. Por defecto su valor es **false**.
- **permission**: Indica los permisos que tendrá el cliente sobre el contenido. Se usará la primera letra en mayúscula de cada acción (Baja, Modificación y Vista). Ej: permission:MV. <i>(NOTA: Si se accede desde el tracker se asume que tiene todos los permisos, para probar esta funcionalidad se debe acceder al inny desde clientes)</i>.

### Ejemplos
```
; TITULO DE LA PORTADA
[contenido_portada_titulo]
nombre = "Título de portada"
tipo = "text"

; IMAGEN DE LA PORTADA
[contenido_portada_imagen]
nombre = "Imagen de Portada"
tipo = "image"
ayuda = "La imagen que se carga en este contenido es la que se muestra en la portada del sitio."
parametros = "permission:MV|width:320|height:240|quality:75"

; SPEECH DE LA PORTADA
[contenido_portada_speech]
nombre = "Texto de portada"
tipo = "string"
```