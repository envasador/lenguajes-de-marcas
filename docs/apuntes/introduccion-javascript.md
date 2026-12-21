# UT4 Introducción a JavaScript

Durante el primer trimestre has construido páginas con HTML, que sirve para decir qué es cada parte del contenido, y les has dado aspecto con CSS. Esas páginas se ven bien, pero no hacen gran cosa: si quieres que al pulsar un botón aparezca algo nuevo, que un formulario avise de un error mientras se escribe o que un catálogo se filtre sin recargar, necesitas un lenguaje de programación que se ejecute en el navegador, y ese lenguaje es JavaScript.

La buena noticia es que no empiezas de cero. En Programación ya has trabajado con Python, así que sabes lo que es una variable, un condicional, un bucle o una función, y más adelante vas a aprender Kotlin. Por eso esta unidad no te vuelve a explicar qué es programar. Lo que hace es contarte cómo se escribe en JavaScript lo que ya conoces y detenerse en los sitios donde se comporta de una forma que no esperas, comparando con los otros dos lenguajes cuando eso ayude. La página en sí todavía no la vamos a tocar: eso llega en las siguientes unidades, con el DOM y los eventos.

## Qué es JavaScript

JavaScript lo creó Brendan Eich en 1995, mientras trabajaba en Netscape, y la primera versión la tuvo lista en unos diez días. A pesar del nombre, tiene muy poco que ver con Java; llamarlo así fue una decisión comercial para aprovechar la fama que Java tenía en aquel momento.

Se dice que es un **lenguaje de script de cliente** porque el código viaja desde el servidor hasta el equipo de quien visita la página y es su navegador el que lo ejecuta. Hubo otros lenguajes que intentaron ocupar ese lugar, como VBScript o JScript en Internet Explorer, pero han desaparecido. También oirás hablar de **TypeScript**, que es JavaScript con tipos añadidos; el navegador no lo entiende directamente, así que antes de publicarlo hay que convertirlo a JavaScript. Fuera del navegador, JavaScript se usa además en servidores gracias a Node.js.

Para que el mismo código funcione en Firefox, en Chrome y en Safari hace falta una norma común. Esa norma se llama **ECMAScript** y la mantiene la organización Ecma International. Cada navegador trae su propio motor, que implementa lo que dice la norma. La versión que más cambió el lenguaje fue la de 2015, conocida como **ES2015** o ES6, que trajo entre otras cosas `let`, `const`, las funciones flecha y las plantillas de texto. Desde entonces se publica una edición nueva cada año, en junio.

Esto te interesa por un motivo muy práctico: en internet hay muchísimos ejemplos escritos antes de 2015. Si encuentras un tutorial que declara todas las variables con `var`, lo más probable es que sea antiguo, y en este módulo vamos a usar siempre `const` y `let`.

## Cómo tratan los tipos los tres lenguajes

Antes de ver la sintaxis conviene que tengas clara una diferencia de fondo, porque explica buena parte de lo que te va a sorprender después. Un lenguaje tiene **tipado estático** cuando los tipos se comprueban antes de ejecutar el programa, y **tipado dinámico** cuando se comprueban mientras se ejecuta. Aparte de eso, se suele llamar de **tipado fuerte** al que no mezcla tipos distintos por su cuenta y de **tipado débil** al que los convierte sin que se lo pidas. Son dos ideas independientes, como se ve al poner los tres lenguajes juntos.

| | Python | Kotlin | JavaScript |
|---|---|---|---|
| Cuándo se comprueban los tipos | Dinámico, al ejecutar | Estático, al compilar | Dinámico, al ejecutar |
| Conversiones automáticas | Muy pocas (fuerte) | Muy pocas (fuerte) | Muchas (débil) |
| Escribir el tipo | Opcional y no se comprueba al ejecutar | Obligatorio si no se puede deducir | No se puede |
| Una variable puede cambiar de tipo | Sí | No | Sí |
| Números | `int` y `float` | `Int`, `Long`, `Double`, entre otros | `number` y `bigint` |
| Ausencia de valor | `None` | `null`, solo si el tipo lleva `?` | `null` y `undefined` |
| Cómo se ejecuta | Con un intérprete | Se compila, normalmente para la máquina virtual de Java | Lo compila sobre la marcha el motor del navegador |

En la práctica, Kotlin te avisa de un error de tipos antes de que el programa arranque, Python te lo dice cuando la ejecución llega a esa línea y JavaScript muchas veces no te lo dice, porque convierte el valor y continúa.

## Dónde escribir tu código

El sitio más rápido para probar cosas es la consola del navegador. Abre las herramientas de desarrollo con `F12`, ve a la pestaña **Consola** y verás que funciona como el intérprete interactivo de Python: escribes una línea, pulsas `Enter` y aparece el resultado. Para mostrar algo desde un programa se usa `console.log()`, que hace el papel de `print()` en Python y de `println()` en Kotlin.

```javascript
console.log("Hola");
console.table(["sol", "mar"]); // muestra listas y objetos en forma de tabla
```

La consola está bien para experimentar, pero lo que escribes en ella se pierde al recargar. En tus proyectos el código irá en un fichero aparte, igual que hiciste con el CSS, enlazado desde el `<head>` del documento.

```html
<script src="js/main.js" defer></script>
```

El atributo `defer`, que ya apareció en la UT2, le dice al navegador que descargue el fichero mientras sigue leyendo el HTML y que no lo ejecute hasta haber terminado, de manera que cuando tu código empiece a funcionar la página ya estará construida. Al principio de ese fichero vas a escribir siempre la siguiente línea:

```javascript
"use strict";
```

Con ella activas el modo estricto. JavaScript es muy permisivo por razones históricas y deja pasar descuidos que luego cuesta mucho localizar, como dar valor a una variable que nunca has declarado porque te has equivocado en una letra. En modo estricto ese descuido se convierte en un error y te enteras en el momento.

## La forma del código

Antes de entrar en detalles, mira el mismo programa escrito en los tres lenguajes. Recorre una lista de notas y dice cuáles están aprobadas.

=== "Python"

    ```python
    notas = [4, 7, 9]

    for nota in notas:
        if nota >= 5:
            print(f"{nota}: aprobado")
        else:
            print(f"{nota}: suspenso")
    ```

=== "Kotlin"

    ```kotlin
    fun main() {
        val notas = listOf(4, 7, 9)

        for (nota in notas) {
            if (nota >= 5) {
                println("$nota: aprobado")
            } else {
                println("$nota: suspenso")
            }
        }
    }
    ```

=== "JavaScript"

    ```javascript
    const notas = [4, 7, 9];

    for (const nota of notas) {
      if (nota >= 5) {
        console.log(`${nota}: aprobado`);
      } else {
        console.log(`${nota}: suspenso`);
      }
    }
    ```

Lo primero que salta a la vista es que los bloques van entre llaves, como en Kotlin, y que la condición del `if` va entre paréntesis. La sangría deja de tener significado para el ordenador, aunque tienes que seguir cuidándola porque quien lee tu código sí la necesita. Las instrucciones terminan en punto y coma. Si te lo dejas, JavaScript intenta ponerlo por su cuenta, pero no siempre lo coloca donde tú pensabas, así que es mejor escribirlo. Y los nombres se escriben en `camelCase`, por ejemplo `precioFinal`, en lugar de separar las palabras con guiones bajos como hacías en Python.

## Variables y constantes

En Python una variable nace en el momento en que le das un valor. En JavaScript, igual que en Kotlin, primero hay que declararla y decidir si va a poder cambiar. Con `const` declaras un nombre que no se puede reasignar, como el `val` de Kotlin, y con `let` uno que sí.

```javascript
const iva = 0.21;
let total = 0;

total = 100 * (1 + iva); // correcto
iva = 0.10;              // TypeError
```

La costumbre que te conviene adquirir es escribir `const` siempre y cambiarlo por `let` únicamente cuando veas que necesitas reasignar. Así, al leer un programa, un `let` avisa de que ese valor va a cambiar más adelante. También existe `var`, pero no lo confundas con el de Kotlin: es la forma antigua de declarar, se salta los límites de los bloques y permite declarar dos veces el mismo nombre sin protestar.

Hay un matiz que suele despistar. Lo que `const` impide es que el nombre pase a apuntar a otra cosa, pero si lo que guarda es una lista o un objeto, su contenido se puede modificar.

```javascript
const modulos = ["LMSGI"];
modulos.push("Programación"); // correcto: la lista sigue siendo la misma
modulos = [];                 // TypeError
```

## Tipos de datos

Como en Python, el tipo lo tiene el valor y no la variable, y si quieres saber cuál es puedes preguntarlo con `typeof`. Los textos son de tipo `"string"` y los valores `true` y `false`, que aquí se escriben en minúscula, son de tipo `"boolean"`. Con los números hay una diferencia importante: no existen los enteros por un lado y los decimales por otro, todo es `"number"`. Por eso `7 / 2` da `3.5`, y cuando quieras quedarte con la parte entera, lo que en Python hacías con `//`, tendrás que escribir `Math.trunc(7 / 2)`.

Para representar la ausencia de valor hay dos palabras. `undefined` es lo que te encuentras cuando nadie ha puesto nada, por ejemplo en una variable que has declarado sin darle valor, mientras que `null` es un vacío que escribes tú a propósito, como el `None` de Python. Si preguntas por `typeof null` te responderá `"object"`. Es un fallo de la primera versión del lenguaje que no se ha corregido porque muchas páginas dejarían de funcionar.

Los textos se pueden escribir entre comillas simples o dobles. Si los escribes entre acentos graves tienes una plantilla, que funciona como las *f-strings* de Python y te deja meter expresiones dentro con `${ }`.

```javascript
const nombre = "Lucía";
const faltas = 2;
console.log(`${nombre} lleva ${faltas} faltas`);
```

### Las conversiones automáticas

Cuando mezclas un número y un texto, Python se detiene y te da un error. Kotlin te obliga a resolverlo antes de ejecutar, salvo cuando empiezas la suma por un texto. JavaScript, en cambio, convierte uno de los dos por su cuenta y sigue adelante.

```javascript
"5" + 1     // "51", porque con + el número pasa a ser texto
"5" - 1     // 4, porque con - el texto pasa a ser número
"cinco" * 2 // NaN
```

El último resultado, `NaN`, significa *Not a Number* y aparece cuando una operación numérica no tiene sentido. Fíjate en que tampoco en ese caso hay un error: el programa continúa con ese valor y el problema se manifiesta más tarde, a veces muy lejos de donde se originó. Ten especial cuidado con los datos que escribe una persona en un formulario, porque llegan siempre como texto. Antes de hacer cuentas con ellos, conviértelos tú con `Number()`.

## Operadores y comparaciones

Los operadores aritméticos son los que ya conoces, incluido `**` para las potencias. A ellos se suman `++` y `--`, para sumar o restar uno, que Kotlin también tiene y Python no. Los operadores lógicos cambian de aspecto: donde en Python escribías `and`, `or` y `not`, ahora escribes `&&`, `||` y `!`.

Las comparaciones merecen más atención. JavaScript tiene dos operadores de igualdad. El doble igual, `==`, convierte los tipos antes de comparar, con lo que acaba considerando iguales cosas que no lo son, como `0` y un texto vacío. El triple igual, `===`, compara sin convertir nada. Usa siempre `===` y su contrario `!==`, y ten presente que el `==` de aquí no es el que conoces de Python ni el de Kotlin.

```javascript
5 === "5" // false
5 == "5"  // true
```

### Qué se considera falso

Cualquier valor puede ir dentro de un `if`, y JavaScript decide si cuenta como verdadero o como falso. Los que cuentan como falsos son `false`, `0`, `-0`, `0n`, el texto vacío, `null`, `undefined` y `NaN`; todos los demás cuentan como verdaderos. Si vienes de Python hay una sorpresa esperándote, porque allí una lista vacía es falsa y aquí tanto `[]` como `{}` son verdaderos. Para saber si una lista está vacía tienes que preguntar por su longitud, con `lista.length === 0`.

### Cuando un valor puede faltar

Es muy habitual querer leer un dato que quizá no esté. El operador `?.` intenta acceder a una propiedad y, si lo de la izquierda es `null` o `undefined`, devuelve `undefined` en lugar de dar un error. El operador `??` permite indicar un valor de reserva para esos casos. Cuando llegues a Kotlin reconocerás los dos, porque allí existen `?.` y `?:` con la misma intención.

```javascript
const alumno = { nombre: "Ana" };

console.log(alumno.tutor?.nombre);                // undefined
console.log(alumno.tutor?.nombre ?? "Sin tutor"); // "Sin tutor"
```

Verás que mucha gente usa `||` para poner valores de reserva. Funciona de otra manera, porque salta con cualquier valor falso, de modo que `0 || 10` da `10` mientras que `0 ?? 10` da `0`. Si el cero es un dato válido, y en unas faltas de asistencia o en un precio lo es, necesitas `??`.

## Condicionales y bucles

El `if` ya lo has visto. El `elif` de Python se escribe `else if`, y el bucle `while` funciona como esperas. Cuando hay que elegir entre varios valores concretos de una misma variable puedes usar `switch`, que se parece al `when` de Kotlin y al `match` de Python con una diferencia que da muchos disgustos: si no escribes `break` al final de un caso, la ejecución continúa por el siguiente.

```javascript
switch (dia) {
  case "sábado":
  case "domingo":
    console.log("Descanso");
    break;
  default:
    console.log("Clase");
}
```

En el ejemplo se aprovecha precisamente ese comportamiento para que el sábado y el domingo compartan el mismo mensaje.

Para repetir algo un número de veces, donde en Python usabas `range()` aquí se escribe un `for` con tres partes: el valor inicial, la condición para seguir y lo que ocurre al final de cada vuelta.

```javascript
for (let i = 0; i < 5; i++) {
  console.log(i); // del 0 al 4
}
```

Para recorrer los elementos de una lista se usa `for...of`, que equivale al `for ... in` de Python y de Kotlin. El problema es que JavaScript también tiene un `for...in` que hace otra cosa, ya que recorre las posiciones y no los valores. Es un error muy fácil de cometer por costumbre.

```javascript
const colores = ["rojo", "verde"];

for (const color of colores) { console.log(color); } // rojo, verde
for (const color in colores) { console.log(color); } // 0, 1
```

## Funciones

Declarar una función se parece bastante a lo que ya sabes, con la palabra `function` en lugar de `def` o `fun`. También puedes dar valores por defecto a los parámetros.

=== "Python"

    ```python
    def precio_final(base, iva=0.21):
        return base * (1 + iva)
    ```

=== "Kotlin"

    ```kotlin
    fun precioFinal(base: Double, iva: Double = 0.21): Double {
        return base * (1 + iva)
    }
    ```

=== "JavaScript"

    ```javascript
    function precioFinal(base, iva = 0.21) {
      return base * (1 + iva);
    }
    ```

Hay una segunda forma de escribirlas, la **función flecha**, que vas a encontrar continuamente, sobre todo cuando una función se le pasa a otra como argumento. Si el cuerpo es una sola expresión puedes prescindir de las llaves y del `return`; en cuanto pones llaves, el `return` vuelve a ser necesario.

```javascript
const precioFinal = (base, iva = 0.21) => base * (1 + iva);
```

Otra cosa que conviene saber es que JavaScript no comprueba cuántos argumentos le pasas a una función. Los que sobran se ignoran y los que faltan valen `undefined`, así que llamar a `precioFinal()` sin nada no produce un error, sino que devuelve `NaN`.

## Arrays

Lo que en Python llamabas lista aquí se llama *array*. Se escribe entre corchetes y las posiciones empiezan en cero. Para saber cuántos elementos tiene se consulta la propiedad `length`, con `push()` añades uno al final y con `pop()` quitas el último. Puedes comprobar si contiene un valor con `includes()` y obtener el último con `at(-1)`. Si pides una posición que no existe no salta ninguna excepción, simplemente recibes `undefined`.

En Python transformabas y filtrabas listas con comprensiones. En JavaScript, como en Kotlin, se hace con métodos que reciben una función y la aplican a cada elemento: `filter()` se queda con los que cumplen una condición, `map()` crea un array nuevo transformando cada uno, `find()` devuelve el primero que la cumple y `reduce()` va acumulando hasta obtener un único resultado.

```javascript
const notas = [4, 7, 9];

const aprobadas = notas.filter((nota) => nota >= 5);         // [7, 9]
const subidas = notas.map((nota) => nota + 1);               // [5, 8, 10]
const primera = notas.find((nota) => nota > 5);              // 7
const suma = notas.reduce((total, nota) => total + nota, 0); // 20
```

Con `sort()` hay que andarse con ojo. Si no le indicas cómo comparar, convierte los elementos en texto y los ordena alfabéticamente, de manera que `[10, 9, 1].sort()` devuelve `[1, 10, 9]`. Para ordenar números hay que pasarle una función, como en `notas.sort((a, b) => a - b)`. Además, `sort()` modifica el array original, así que si quieres conservarlo tienes que hacer antes una copia.

## Objetos

Un objeto sirve para agrupar bajo un mismo nombre varios datos relacionados. Se parece a un diccionario de Python, aunque las claves no necesitan comillas y se puede acceder a ellas con un punto. A diferencia de lo que harás en Kotlin con una `data class`, no hace falta definir ninguna clase antes de crearlo.

```javascript
const corto = {
  titulo: "Marea baja",
  minutos: 14,
  generos: ["drama", "documental"],
};

console.log(corto.titulo);
console.log(corto["minutos"]);
corto.premiado = true; // se pueden añadir propiedades en cualquier momento
```

Dos sintaxis te van a ahorrar mucho código. La **desestructuración** permite sacar varias propiedades a variables de una sola vez, y los tres puntos, `...`, copian el contenido de un objeto o de un array dentro de otro, con la posibilidad de cambiar algún valor por el camino.

```javascript
const { titulo, minutos } = corto;
const version = { ...corto, minutos: 12 };
```

Cuando un objeto tiene que viajar por la red o guardarse, se convierte en texto con formato **JSON** mediante `JSON.stringify()`, y `JSON.parse()` hace el camino contrario. Son los equivalentes de `json.dumps` y `json.loads` en Python, y los vas a usar a fondo en las unidades dedicadas a los datos.

## Cuando algo falla

Vas a ver muchos errores en la consola, y es completamente normal. Cada uno indica su tipo, un mensaje y la línea donde se ha producido, así que léelo entero antes de cambiar nada. Un `SyntaxError` quiere decir que hay algo mal escrito, como una llave o una comilla sin cerrar, y en ese caso no se ejecuta ni una línea del fichero. Un `ReferenceError` aparece cuando usas un nombre que no existe, casi siempre por una errata. Un `TypeError` indica que has intentado hacer con un valor algo que no admite, y el caso más frecuente es leer una propiedad de `undefined`.

Cuando no hay ningún error pero el resultado no es el que esperabas, abre la pestaña **Depurador** (en Chrome se llama *Sources*), haz clic en el número de una línea para poner un punto de ruptura y recarga la página. El programa se detendrá en esa línea y podrás avanzar paso a paso viendo cuánto vale cada variable.

## Practica en la consola

1. Antes de ejecutar nada, escribe en un papel lo que crees que dará cada una de estas expresiones: `"3" + 4 + 5`, `3 + 4 + "5"`, `Boolean("0")`, `Boolean([])`, `null ?? 0` y `typeof []`. Después compruébalas y explica las que hayas fallado.
2. Elige un programa que hayas hecho en Python este curso, con al menos un bucle y una función, y pásalo a JavaScript en un fichero enlazado a una página. No debe quedar ningún error en la consola.
3. Crea un array con cinco películas, cada una con su título, año y nota. Muestra los títulos de las que tienen más de un 7, la nota media y la lista ordenada de la más antigua a la más reciente sin modificar la original.
4. Escribe una función que reciba lo que una persona ha escrito en un campo "edad" y diga si es mayor de edad. Decide qué debe responder si el texto está vacío o no es un número.

## Para seguir

Si quieres otra explicación de lo mismo, tienes [Lenguaje JS, de Manz](https://lenguajejs.com/), los [fundamentos de javascript.info](https://es.javascript.info/first-steps) y la [guía de JavaScript de MDN](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide).
