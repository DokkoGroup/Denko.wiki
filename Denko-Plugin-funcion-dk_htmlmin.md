
# {dk_htmlmin}
Filtro que minifica el tamaño de un HTML eliminando caracteres innecesarios tales como espacios, tabulados, saltos de línea, etc.

En caso de querer discontinuar la minificación en ciertos bloques de código, se puede encerrar el mismo entre {/strip} y {strip}.

### Ejemplo:
```php
require_once 'common.php';
################################################################################
# Crea la instancia de Smarty
$smarty = new Smarty();
# Carga el prefilter para minificar HTML
$smarty->load_filter('pre','dk_htmlmin');
# Carga el outputfilter para enviar los includes en el header
$smarty->load_filter('output','dk_include');
# Muestra el template
$smarty->display('index.tpl');
```