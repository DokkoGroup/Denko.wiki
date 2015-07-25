* [ID_SITIO|#config_ID_SITIO]: ID del Sitio
* [TINY_MODE|#config_TINY_MODE]: Indica que el sitio será en modo tiny.
* [ADMIN_CONFIGS|#config_ADMIN_CONFIGS]: Indica si el sitio administrará configuraciones privadas.
* [REGISTER_USERS|#config_REGISTER_USERS]: Indica si el sitio tendrá registro de usuarios.
* [ADMIN_CATEGORIES|#config_ADMIN_CATEGORIES]: Indica si el sitio administrará sus categorías (categorías del DSE).

### [Configuración ID_SITIO|#config_ID_SITIO]#[|config_ID_SITIO]
ID del sitio. Esta configuración debe ser lo primero que se debe setear antes de desarrollar un sitio. Se debe pedir este número de ID al administrador del innyCMS. De más está decir que su valor es requerido.

### [Configuración TINY_MODE|#config_TINY_MODE]#[|config_TINY_MODE]
Indica que el sitio será en modo <i>tiny</i>. El modo tiny es un modo reducido (tiny) del [[InnyCMS]], que se instala en un servidor del cliente. Su valor por defecto es **0**.

### [Configuración ADMIN_CONFIGS|#config_ADMIN_CONFIGS]#[|config_ADMIN_CONFIGS]
Indica si el sitio administrará configuraciones privadas, que sólo suelen editarse por el administrador del innyCMS. Su valor por defecto es **0**.

### [Configuración REGISTER_USERS|#config_REGISTER_USERS]#[|config_REGISTER_USERS]
Indica si el sitio tendrá registro de usuarios disponible. El nombre reservado para este listado es <i>usuarios_registrados</i>. Es decir, su metadata debe setearse en este listado. Su valor por defecto es **0**.

### [Configuración ADMIN_CATEGORIES|#config_ADMIN_CATEGORIES]#[|config_ADMIN_CATEGORIES]
Indica si el sitio administrará sus categorías (categorías del DSE). Se usa en caso que algún listado del sitio sea buscable. Su valor por defecto es **0**.