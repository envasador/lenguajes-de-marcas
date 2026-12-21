---
hide:
  - navigation
---

# Proyecto de recuperación del RA2 · Una guía en la web

Este proyecto es para ti si no has superado el RA2, el resultado de aprendizaje de HTML y CSS. Vas a construir una guía pequeña sobre un tema que te interese, con los datos de una API, para demostrar que sabes dar estructura a un contenido y darle después un aspecto cuidado.

No vas a programar nada. Los datos los lees tú y los escribes en tus páginas a mano.

**Fecha de entrega:** _por confirmar_.

## La API

Puedes seguir con la API que usaste en el Proyecto 1 o elegir otra. Si cambias, búscala en [Public APIs](https://github.com/public-apis/public-apis), comprueba que responde y que ofrece al menos una docena de elementos con textos, números e imágenes. No valen las de Pokémon ni las de *The Legend of Zelda*.

Tanto si la mantienes como si no, este trabajo es nuevo: empiezas un repositorio vacío y escribes las páginas desde el principio. Guarda las respuestas que utilices en una carpeta `datos/`.

Antes de escribir HTML, haz en el `README.md` una tabla con los campos de un elemento: cómo se llama cada uno en el JSON, qué tipo de dato es y qué significa para quien va a leer la guía. Cuando dudes sobre cómo marcar algo, vuelve a esa tabla.

## Fase 1 · La estructura

En esta fase solo hay HTML. No puede haber estilos de ningún tipo.

Tu guía tiene estas páginas:

- **Portada** (`index.html`): dice de qué trata la guía, de dónde salen los datos y destaca tres elementos.
- **Catálogo** (`catalogo.html`): al menos ocho elementos, agrupados según alguna categoría de los propios datos. De cada uno se ve su imagen, su nombre y dos datos.
- **Dos fichas**, dentro de la carpeta `fichas/`, con toda la información útil de un elemento. Las dos tienen exactamente la misma estructura.
- **Comparativa** (`comparativa.html`): una tabla que compara al menos seis elementos en cuatro datos, con un título y con las cabeceras de filas y columnas bien identificadas.
- **Propuesta** (`propuesta.html`): un formulario para proponer un elemento nuevo, con al menos seis campos. Cada uno corresponde al tipo de dato que recoge y el navegador comprueba lo que se pueda comprobar.

En alguna página tiene que haber un vídeo o un audio relacionado con el tema.

Todas las páginas están en español, comparten la cabecera, la navegación y el pie, y tienen un solo título principal. Cada contenido se marca según lo que significa. No uses `div` para montar la estructura ni saltos de línea para separar cosas. Las imágenes llevan un texto alternativo útil y sus dimensiones, y todos los enlaces funcionan, también desde las fichas.

Antes de cerrar la fase, pasa todas las páginas por el [validador del W3C](https://validator.w3.org/) y corrige los errores. Haz al menos seis commits que cuenten lo que has ido haciendo y marca el último con la etiqueta `rec-html`.

## Fase 2 · La presentación

Ahora das aspecto a la guía con un único fichero, `css/styles.css`, enlazado desde todas las páginas. El HTML apenas debería cambiar.

- Los colores, las tipografías y los espaciados que se repiten se definen una sola vez.
- Las clases siguen la metodología BEM en todo el sitio.
- Diseñas primero para un móvil de 360 px y después adaptas a pantallas mayores, con al menos dos puntos de ruptura. No puede aparecer desplazamiento horizontal.
- El catálogo cambia de número de columnas según el ancho y las fichas se organizan de forma distinta en móvil y en escritorio. Usa Flexbox y Grid.
- Hay un modo oscuro que sigue la preferencia del sistema.
- Los enlaces y botones cambian al pasar el ratón, y el formulario tiene diseñado el aspecto de un campo correcto y de uno incorrecto.

No hacen falta animaciones.

Valida la hoja de estilos en el [validador de CSS](https://jigsaw.w3.org/css-validator/), vuelve a validar el HTML y publica el sitio con GitHub Pages. Haz al menos otros seis commits y marca el último con la etiqueta `rec-css`.

## Cierre y defensa

Completa el README con estos apartados, escritos con tus palabras y hablando de tu sitio:

- **Lenguajes y estándares:** qué lenguajes hay en tu repositorio, para qué sirve cada uno, qué versión o estándar sigue y quién lo mantiene.
- **HTML de antes y de ahora:** una parte de tu marcado, cómo se habría resuelto en HTML 4.01 o en XHTML 1.0 y qué se gana ahora.
- **Hoja de estilos:** un cambio que hiciste en un solo sitio y se aplicó en todas las páginas.
- **Validación y publicación:** los resultados de los validadores y la dirección del sitio.

Haz al menos dos commits y marca el último con la etiqueta `rec-cierre`. Se corrige lo que esté en las tres etiquetas.

El proyecto termina con una **defensa** individual. Abriremos tu sitio y tu código y podré preguntarte cualquier cosa sobre ellos. Sobre todo te pediré que hagas cambios en el código en ese momento y que me expliques qué significa cada cosa que has escrito. Es obligatoria: sirve para comprobar que el proyecto es tuyo y que lo entiendes, así que no entregues nada que no sepas explicar.

## Cómo se evalúa

Cada criterio del RA2 se califica de 0 a 10 con estas tablas. Se valora el razonamiento: algo que no termina de funcionar, pero está bien planteado, también puntúa.

### 2.a · Lenguajes de marcas de la web, versiones y estándares

README, apartado «Lenguajes y estándares».

| Nivel | Descripción |
|---|---|
| Excelente (9–10) | Identifica y clasifica todos los lenguajes del repositorio e indica bien la versión o estándar de cada uno y quién lo mantiene. |
| Notable (7–8) | Los identifica y clasifica, con alguna imprecisión en versiones o responsables. |
| Suficiente (5–6) | Los enumera sin clasificarlos o sin precisar versiones y estándares. |
| Insuficiente (0–4) | Falta el apartado o confunde unos lenguajes con otros. |

### 2.b · Estructura de un documento HTML y sus secciones

Todas las páginas y la tabla de campos.

| Nivel | Descripción |
|---|---|
| Excelente (9–10) | Las partes de cada página se reconocen sin mirar las clases, la jerarquía de encabezados es continua y el marcado respeta la tabla de campos. |
| Notable (7–8) | La estructura es correcta, con algún dato presentado de forma más pobre de lo que permitía. |
| Suficiente (5–6) | Se reconocen las partes principales, pero la estructura cambia de una página a otra o hay saltos en los encabezados. |
| Insuficiente (0–4) | No se distinguen las partes, el contenido es de relleno o la página está montada con elementos genéricos. |

### 2.c · Etiquetas y atributos de HTML

Marcado, imágenes, multimedia y formulario.

| Nivel | Descripción |
|---|---|
| Excelente (9–10) | Cada contenido usa la etiqueta que mejor lo describe, los atributos están completos y no hay ningún `div` de estructura. |
| Notable (7–8) | Marcado semántico en casi todo el sitio, con alguna etiqueta mejorable o algún atributo que falta. |
| Suficiente (5–6) | Lo principal es correcto, pero varios contenidos se marcan por su aspecto o faltan atributos en imágenes o formulario. |
| Insuficiente (0–4) | Abusa de elementos genéricos o faltan los atributos básicos. |

### 2.d · Semejanzas y diferencias entre versiones de HTML

README, apartado «HTML de antes y de ahora».

| Nivel | Descripción |
|---|---|
| Excelente (9–10) | Compara con precisión una decisión de su sitio y explica qué comparten las versiones y qué aporta la actual. |
| Notable (7–8) | La comparación es correcta, pero no explica qué se gana. |
| Suficiente (5–6) | Habla de HTML5 en general y no de su sitio. |
| Insuficiente (0–4) | Falta o es incorrecta. |

### 2.e · Herramientas para crear documentos web

Historial de Git, etiquetas, GitHub Pages y carpeta `datos/`.

| Nivel | Descripción |
|---|---|
| Excelente (9–10) | Commits suficientes y descriptivos, las tres etiquetas en su sitio, sitio publicado y datos guardados. |
| Notable (7–8) | Está todo, pero los mensajes son genéricos o el trabajo se concentra en pocos días. |
| Suficiente (5–6) | El sitio funciona, pero faltan commits, alguna etiqueta o la carpeta `datos/`. |
| Insuficiente (0–4) | No está publicado o se ha subido todo en uno o dos commits. |

### 2.f · Ventajas de las hojas de estilo

Hoja de estilos y README.

| Nivel | Descripción |
|---|---|
| Excelente (9–10) | Un único fichero externo, nada repetido, BEM coherente y un ejemplo propio que explica la ventaja. |
| Notable (7–8) | Buena organización, con algún valor repetido o alguna clase fuera de BEM. |
| Suficiente (5–6) | La hoja es externa, pero está desordenada, BEM se aplica solo en parte o la explicación es genérica. |
| Insuficiente (0–4) | Hay estilos dentro del HTML o páginas sin la hoja de estilos. |

### 2.g · Aplicación de hojas de estilo

Sitio publicado, a 360 px y en escritorio, en claro y en oscuro.

| Nivel | Descripción |
|---|---|
| Excelente (9–10) | Diseño claro que parte del móvil, sin desplazamiento horizontal, con modo oscuro completo y los estados de enlaces, botones y campos. |
| Notable (7–8) | Completo y bien adaptado, con algún detalle descuidado en un ancho o un estado. |
| Suficiente (5–6) | Tiene diseño propio, pero falta el modo oscuro, algún estado o está pensado para escritorio y encogido. |
| Insuficiente (0–4) | Contenido cortado, desplazamiento horizontal generalizado o diseño mínimo. |

### 2.h · Validación de HTML y CSS

Validadores del W3C y README.

| Nivel | Descripción |
|---|---|
| Excelente (9–10) | Sin errores, avisos corregidos o justificados y resultados enlazados. |
| Notable (7–8) | Sin errores, con avisos sin justificar o algún resultado sin enlazar. |
| Suficiente (5–6) | Algún error menor que no afecta a la estructura. |
| Insuficiente (0–4) | Errores que rompen la estructura o no hay constancia de haber validado. |

### La defensa

La nota de cada criterio se confirma en la defensa. Si explicas y modificas lo que se te pide, se mantiene. Si dudas pero llegas a la solución con alguna ayuda, puede bajar. Si no sabes explicar ni modificar lo relacionado con un criterio, ese criterio no se supera aunque lo entregado esté bien.
