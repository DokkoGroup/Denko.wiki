
# {dk_plural}

Reglas para pluralizar un sustantivo en castellano:
# Si el sustantivo termina en vocal no tónica, se añade -s. Por ejemplo sala - salas, coche – coches. Los sustantivos terminados en -é (acentuada) también hacen el plural en –s, por ejemplo bebé – bebés.
# Si el sustantivo termina en -í o -ú (tónicas), se añade -es. Por ejemplo esquí - esquíes, ñandú - ñandúes, marroquí – marroquíes. Se está generalizando el pluralizar estas palabras añadiendo sólo -s (esquís, ñandús) como parte de un proceso de regularización del sistema morfológico del español. Algunas gramáticas establecen que las palabras terminadas en -á (tónica) se les añade también –es al hacer el plural (faralá - faralaes).
# Si el sustantivo termina en consonante (excepto z), se añade -es. Por ejemplo papel - papeles, álbum - álbumes. La gran mayoría de las palabras que terminan en -y siguen esta regla como ley - leyes, rey - reyes. Sin embargo hay excepciones como palabras cuya y en el plural suena [i], no  [y]: jersey - jerséis.
# Si el sustantivo termina en -z, ésta se cambia a c y se añade -es. Por ejemplo lápiz - lápices, matiz – matices.
# Los sustantivos que acaban en -s o -x y no son agudos, permanecen invariables para formar el plural, por ejemplo el viernes - los viernes, el tórax - los tórax, el virus – los virus, el cumpleaños – los cumpleaños.
# Sustantivos que sólo admiten la forma singular. Por ejemplo el cenit, el este, el oeste, el norte, el sur, la sed, la salud.
# Sustantivos que sólo admiten la forma plural, por ejemplo las gafas, las nupcias, las tenazas, las vacaciones, los víveres.
# Sustantivos que se pueden usar en su forma singular y plural: el pantalón/los pantalones, la tijera/las tijeras.
# Los apellidos tienden a no pluralizarse, pero se está haciendo más común la pluralización entre los hablantes de español, por ejemplo los González, los García, los Navarrete (los González, los Garcías, etc.).
# En los sustantivos compuestos, sólo el segundo elemento puede pluralizarse, siguiendo las reglas de pluralización, por ejemplo la pelirroja - las pelirrojas, el ferrocarril - los ferrocarriles.

### Opciones
* **composedAction**: Decide que hacer cuando el sustantivo es compuesto. Los posibles valores son:
- <i>all</i>: Se pluralizan todas las palabras. Esta es la acción por defecto.
- <i>last</i>: Convierte a plural solo la última palabra del sustantivo.
- <i>Número</i>: El número de palabra a pluralizar. Por ejemplo si es 0, se pluraliza solo la primer palabra; 1 solo la segunda palabra, etc. Si este valor, es mayor al número total de palabras, se plica la cción por defecto.

### Ejemplos
```php
<h1>{$string|dk_plural}</h1>
```