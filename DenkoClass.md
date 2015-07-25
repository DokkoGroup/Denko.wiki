
### openDB
void **Denko::openDB**()

Esta función levanta el DB.ini y nada mas

### redirect
void **Denko::redirect**( string $url )

Esta función redirige el navegador a un nuevo URL

### hasEmailFormat
boolean **Denko::hasEmailFormat**( string $email )

Chequea que email tenga formato válido.

**Parámetros:**
*string _$email_: dirección de email.

### sessionStart
void **Denko::sessionStart**()

Abre una sesión en PHP.

### sessionDestroy
void **Denko::sessionDestroy**()

Destruye una sesión en PHP.

### curDate
string **Denko::curDate**()

Devuelve la fecha actual en un string con el formato año-mes-dia.

### curTime
string **Denko::curTime**()

Devuelve la hora actual en un string con el formato hora-minutos-segundos.

### curTimestamp
string **Denko::curTimestamp**()

Devuelve fecha y hora actual en un string con el formato "año-mes-dia hora:minutos:segundos"

### secsToDate
string **Denko::secsToDate**( string $secs )

Se le pasa un una cantidad de segundos y lo devuelve en un string con el formato "#dias, #horas.#min:#seg"

### summaryText
string **Denko::summaryText**( string $text [, integer $length] [, string $endWith] )

Se le pasa un texto, un tamaño deseado (por defecto 25 caracteres) y un forma de terminación (por defecto ...), y toma solo la cantidad de caracteres indicados del comienzo el texto, y le agrega la forma de terminación.

**Parámetros:**
*string _$text_: texto a resumir.
*integer _$length_: cantidad de caracteres a tomar (por defecto 25)
*string _$endWith_: forma de terminación (por defecto "...")

### createImage
blob **Denko::createImage**( blob $image , integer $width , integer $height , integer $quality , string $mime="image/jpeg" , bool $crop = false)

Retorna una imagen redimensionada al tamaño y calidad indicado.

**Parámetros**
*blob _$image_: imagen que redimensionar
*integer _$width_: nuevo ancho de la imagen.
*integer _$height_: nuevo alto de la imagen.
*integer _$quality_: porcentaje de calidad de la imagen (0 a 100)
*string _$mime_: mime de la imagen (opcional)
*bool _$crop_: define si se debe usar o no el modo crop (recorte) para el redimensionamiento de la imagen.

### array_remval
void **Denko::array_remval**( string $value , array &$array )

Remueve un valor de un arreglo. Notar que esta función modifica el arreglo.

**Parámetros**
* string _$value_: valor que remover.
* array _$array_: arreglo en donde remover el valor.

### arrayChangeKeysToLowerCase
array **Denko::arrayChangeKeysToLowerCase**( array $array )

Retorna una arreglo con sus claves renombradas a minúscula. El arreglo que es recibido por parámetro no es modificado.

**Parámetros**
* array _$array_: arreglo que se le pasa por parámetro (es tan obvio que no sé como describirlo).

### isInt
boolean **Denko::isInt**( integer $x )

Indica si una variable es un entero.

**Parámetros**
* string _$x_: numero que chequear.

### addOkMessage
void **Denko::addOkMessage**( string $key [, array $replaces ] [, array $constants ])

Agrega un mensaje de ok para mostrar luego en el template. Los mensajes son mostrados con el plugin Smarty dk_showmessages. los arreglos replaces y constantes se utilizan cuando el texto del mensaje se obtiene desde un archivo de configuraciones.

**Parámetros**
* string _$key_: mensaje que se mostrará
* array _$replaces_: mensajes que se reemplazaran (claves) y por cuales valores.
* array _$constants_: arreglo de constantes.

### addErrorMessage
void **Denko::addErrorMessage**( string $key [, array $replaces ] [, array $constants ])

Agrega un mensaje de error para mostrar luego en el template. Los mensajes son mostrados con el plugin Smarty dk_showmessages. los arreglos replaces y constantes se utilizan cuando el texto del mensaje se obtiene desde un archivo de configuraciones.

**Parámetros**
* string _$key_: mensaje que se mostrará
* array _$replaces_: mensajes que se reemplazaran (claves) y por cuales valores.
* array _$constants_: arreglo de constantes.

### addWarningMessage
void **Denko::addWarningMessage**( string $key [, array $replaces ] [, array $constants ])

Agrega un mensaje para mostrar luego en el template. Los mensajes son mostrados con el plugin Smarty dk_showmessages. los arreglos replaces y constantes se utilizan cuando el texto del mensaje se obtiene desde un archivo de configuraciones.

**Parámetros**
* string _$key_: mensaje que se mostrará
* array _$replaces_: mensajes que se reemplazaran (claves) y por cuales valores.
* array _$constants_: arreglo de constantes.

### getConfig
void **Denko::getConfig**( string $name, int $indice1 = null, int $indice2 = null, bool $autoCreateConfig = true, $useCache=true) {

Obtiene el valor de la configuración (tabla configuracion) para el nombre que se pasa por parámetro.

**Parámetros**
* string $name nombre de la configuración
* int $indice1 valor del campo indice1 de la configuración
* int $indice2 valor del campo indice2 de la configuración
* boolean $autoCreateConfig establece que en el caso de no encontrarse presente la configuración, la misma sea creada
* boolean $useCache Indica si se debe utilizar el valor de la cache para mejorar la performance (es recomendable no utilizar cache en scripts que ejecutan por tiempo prolongado, ya que si otro script cambia la configuración o se cambia directamente en la base de datos, la caché no se actualiza automáticamente).

### setConfig
void **Denko::setConfig**( string $name, int $indice1 = null, int $indice2 = null, bool $autoCreateConfig = true) {

Modifica el valor de una configuración ya existente.

**Parámetros**
* string $name nombre de la configuración a agregar
* string $value valor de la configuración a agregar
* int $indice1 valor del campo indice1 de la configuración a agregar
* int $indice2 valor del campo indice2 de la configuración a agregar

### accessFilter
void **Denko::accessFilter**( string $validIPs = null) {

Valida que la IP desde donde se accede al sistema sea una IP permitida, de no ser así se realiza un "Forbidden".

**Parámetros**
* string $validIPs (opcional) contiene las IP's válidas, definidas por rangos, de acceder al sistema. Si no está definida esta variable se buscará el grupo de IP's válidas en la configuración "ip-access-filter". - En caso de omitir este parámetro, se obtienen las direcciones IP válidas desde la configuración 'ip-access-filter' ($validIPs = Denko::getConfig('ip-access-filter');)
**Ejemplos de uso**
* Denko::accessFilter();
* Denko::accessFilter('10.0.0.2,192.168.0.0/16');

### getIP
void **Denko::getIP**( boolean $allowForwardedHeader) {

Obtiene la IP desde donde se está accediendo al sistema.

**Parámetros**
* boolean $allowForwardedHeader indica si debe considerarse HTTP_X_FORWARDED_FOR

### validIP
void **Denko::validIP**( string $ip) {

Valida que la IP pasada por parámetro posea un formato válido.

**Parámetros**
* string $ip la IP que se desea validar.

### removeAccents
string **Denko::removeAccents**( string $cadena) {

Retorna un texto sin acentos ni eñes.

**Parámetros**
* string $cadena el string a procesar

### jsHide
string **Denko::jsHide**( string $cadena) {

Ofusca un texto y retorna el código html que muestra el texto sin ofuscar usando Javascript. Esto es útil para evitar que los crawlers (includo google) vean cosas que no queremos (como una dirección de correo o un texto con poca relevancia que pueda perjudicar el posicionamiento)

**Parámetros**
* string $cadena el string a ofuscar

### getBaseHref
string **Denko::getBaseHref**() {

Retorna la URL base del proyecto: Muy util para hacer el link al home en lugar de index.php, para implementar el plugin dk_basehref, para indicar el base href de un sitio, para concatenar a las canonicals de un sitio, para colocar delante de un link javascript, etc.

Contempla el caso de desarrollo en localhost vs. producción sin problemas.

Con la primer llamada, cachea el resultado en una variable global para ahorrar procesamiento en llamadas posteriores.

### timeTrack
string **Denko::timeTrack**( string $name , string $msg = null ) {

Permite llevar facilmente un tracking del tiempo de ejecucion de un script PHP.

Cada timer o tracker se identifica con un nombre (el primer parametro, siempre presente).

Se debe ejecutar la primera vez siempre de la forma Denko::timeTrack('NOMBRE DEL TIMER'); para inicializar el timer y luego, se lo llama de la forma Denko::timeTrack('NOMBRE DEL TIMER','Accion realizada'); para obtener el tracking de cada accion.

Retorna el texto del tracking (NO LO MUESTRA POR PANTALLA).

**Parámetros**
* string $name nombre del timer
* string $msg mensaje Accion realizada en cada paso del timer (null para inicializar el timer)

**Ejemplo 1:**
```php
Denko::timeTrack('EnvioMails');  // Inicializa un timer que se llama 'EnvioMails'

// hago cosas, por ejemplo:
$mails=buscarDestinatarios();
echo Denko::timeTrack('EnvioMails','Búsqueda de destinatarios');
// Va a mostrar cuanto tiempo tardo la función buscarDestinatarios()

// hago mas cosas, por ejemplo:
foreach($mails as $mail){
     $mail->send();
}
echo Denko::timeTrack('EnvioMails','Envio de '.$mails->count().' emails');
// Va a mostrar cuanto tiempo tardo el envío de todos los mails y también
// cuanto tiempo hace que se inició el timer.
```
**Ejemplo 2:** También se pueden usar varios timers simultáneos
```php
Denko::timeTrack('EnvioMails');  // Inicializa un timer que se llama 'EnvioMails'
$mails=buscarDestinatarios();
echo Denko::timeTrack('EnvioMails','Búsqueda de destinatarios');

Denko::timeTrack('EnvioUnMail'); // Inicializa un nuevo timer 'EnvioUnMail'
foreach($mails as $mail){
     $mail->send();
     // Va a mostrar el tiempo que tarda cada mail.
     echo Denko::timeTrack('EnvioUnMail','Envio del mail a '.$mail->destinatario);
}

echo Denko::timeTrack('EnvioMails','Envio de '.$mails->count().' emails');
// Va a mostrar cuanto tiempo tardo el envío de todos los mails
```

### setMySQLReadUncommited
void **Denko::setMySQLReadUncommited**( ) {

Setea la base de datos *[[MySQL]]* para que los querys de tipo *SELCT* sobre tablas *[[InnoDB]]* no se frenen cuando la tabla tenga un lock de escritura.

Se implementa ejecutando el query: SET SESSION TRANSACTION ISOLATION LEVEL READ UNCOMMITTED

Para detalles visitar: <http://dev.mysql.com/doc/refman/5.0/es/set-transaction.html>

*NOTA: Usar solo si se sabe que esto no afecta al sistema*.

No tiene valor de retorno

**Parámetros**
* no usa

**Ejemplo 1:**
```php
Denko::openDB();
Denko::setMySQLReadUncommited();
```