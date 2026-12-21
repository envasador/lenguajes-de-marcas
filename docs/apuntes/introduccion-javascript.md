# UT4 Introducción a JavaScript

Con HTML has dicho qué es cada cosa y con CSS cómo se ve. Falta decidir qué pasa: qué ocurre al pulsar un botón, al rellenar un formulario o al llegar datos nuevos. De eso se encarga JavaScript.

No empiezas de cero. En Programación ya has escrito variables, condicionales, bucles y funciones en Python, y más adelante verás Kotlin. Lo que te falta es aprender cómo se dice todo eso en otro idioma y, sobre todo, dónde ese idioma no se comporta como esperas. Por eso esta unidad va comparando. En esta unidad no vas a tocar todavía la página: el DOM y los eventos llegan en las siguientes.

## Tres lenguajes, tres sitios

| | Python | Kotlin | JavaScript |
|---|---|---|---|
| Dónde lo vas a ejecutar | En tu equipo, con el intérprete | En la máquina virtual de Java o en Android | En el navegador (y en servidores con Node.js) |
| Cuándo se comprueban los tipos | Al ejecutar | Al compilar | Al ejecutar |
| Si mezclas un texto y un número | Suele dar error | Depende del orden, y se sabe al compilar | Convierte uno de los dos y sigue |
| Cómo se delimita un bloque | Sangría | Llaves | Llaves |

La fila que más te va a afectar es la tercera. JavaScript casi nunca se queja: si le pides algo que no tiene sentido, se inventa una respuesta y continúa. El error aparece más tarde y en otro sitio.

A pesar del nombre, JavaScript no tiene que ver con Java. Lo creó Brendan Eich en Netscape en 1995, en unos diez días, y el nombre fue una decisión comercial.

## Lenguajes de script de cliente y estándares

Un **lenguaje de script de cliente** es el que se ejecuta en el equipo de quien visita la página, dentro del navegador, y no en el servidor. Hoy, en la práctica, ese lenguaje es JavaScript. Hubo otros, como VBScript o JScript en Internet Explorer, que han desaparecido. También oirás hablar de **TypeScript**, que añade tipos a JavaScript: el navegador no lo entiende y hay que convertirlo a JavaScript antes de publicarlo.

La norma que define el lenguaje se llama **ECMAScript** y la mantiene Ecma International. JavaScript es la implementación de esa norma que traen los navegadores. La versión que lo cambió todo es **ES2015** (también llamada ES6), que trajo `let`, `const`, las funciones flecha y las plantillas de texto. Desde entonces sale una edición cada año, en junio.

!!! warning "Cuidado con los tutoriales antiguos"

    Si ves `var` por todas partes, es código anterior a ES2015 o escrito por costumbre. En este módulo se usa `const` y `let`.

## Dónde escribir tu código

### La consola

Abre las herramientas de desarrollo con `F12` y ve a la pestaña **Consola**. Funciona como el intérprete interactivo de Python: escribes una línea, pulsas `Enter` y ves el resultado. Es el sitio para probar todo lo que viene a continuación.

```javascript
console.log("Hola");            // como print() en Python y println() en Kotlin
console.table(["sol", "mar"]);  // muestra listas y objetos en forma de tabla
```

### Un fichero enlazado desde HTML

En tus proyectos el código va en un fichero aparte, igual que el CSS, y se enlaza desde el `<head>`:

```html
<script src="js/main.js" defer></script>
```

El atributo `defer` que viste en la UT2 hace que el fichero se ejecute cuando el navegador ya ha leído todo el documento. La primera línea de `main.js` debe ser esta:

```javascript
"use strict";
```

El modo estricto convierte en errores algunos descuidos que de otra forma pasarían en silencio, como usar una variable que no has declarado.

## La forma del código

El mismo programa en los tres lenguajes:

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

Los bloques van entre llaves y la condición entre paréntesis. La sangría ya no significa nada para el ordenador, pero sigue siendo obligatoria para quien lee. Cada instrucción termina en punto y coma: JavaScript intenta ponerlo por ti si te lo dejas, y no siempre acierta, así que escríbelo. Los nombres se escriben en `camelCase` (`precioFinal`), como en Kotlin, y no con guiones bajos como en Python.

## Variables

En Python creas una variable al darle un valor. Aquí, como en Kotlin, tienes que declararla y decidir si va a poder cambiar.

| Idea | Python | Kotlin | JavaScript |
|---|---|---|---|
| No se puede reasignar | Por convenio, `IVA = 0.21` | `val iva = 0.21` | `const iva = 0.21;` |
| Se puede reasignar | `total = 0` | `var total = 0` | `let total = 0;` |

Usa `const` siempre y cambia a `let` solo cuando vayas a reasignar. Ojo con el nombre `var`: existe en JavaScript, pero no es el `var` de Kotlin que te interesa; se salta los bloques y permite declarar dos veces lo mismo.

`const` impide reasignar la variable, no modificar lo que contiene. Pasa igual con un `val` que apunta a una lista mutable:

```javascript
const modulos = ["LMSGI"];
modulos.push("Programación"); // correcto: la lista es la misma
modulos = [];                 // TypeError: no puedes cambiar a qué apunta
```

## Tipos de datos

Los tipos van con el valor, no con la variable, como en Python. Con `typeof` preguntas cuál es.

| Valor | Python | Kotlin | `typeof` en JavaScript |
|---|---|---|---|
| `"Cádiz"` | `str` | `String` | `"string"` |
| `42` y `3.5` | `int` y `float` | `Int` y `Double` | `"number"` los dos |
| Verdadero o falso | `True`, `False` | `true`, `false` | `"boolean"` |
| Sin valor | `None` | `null` | `null` y `undefined` |

No hay enteros y decimales por separado, así que `7 / 2` da `3.5`. Si quieres la parte entera, como con `//` en Python, usa `Math.trunc(7 / 2)`.

Hay dos formas de decir "nada". `undefined` es lo que hay cuando nadie ha puesto un valor; `null` es un vacío que pones tú a propósito. Y `typeof null` responde `"object"`, un error de 1995 que no se puede corregir sin romper media web.

### Textos

Las plantillas van entre acentos graves y hacen lo mismo que las *f-strings* de Python:

```javascript
const nombre = "Lucía";
const faltas = 2;
console.log(`${nombre} lleva ${faltas} faltas`);
```

### Conversiones que no has pedido

Aquí está la primera gran trampa:

```javascript
"5" + 1    // "51"  con +, el número se convierte en texto
"5" - 1    // 4     con -, el texto se convierte en número
"cinco" * 2 // NaN  "no es un número", pero no hay error
```

Python habría detenido el programa en las tres. Cuando un dato venga como texto (todo lo que escribe una persona en un formulario es texto), conviértelo tú con `Number()`.

## Operadores y comparaciones

Los aritméticos son los que conoces, incluido `**` para las potencias. Además tienes `++` y `--`, que existen en Kotlin pero no en Python. Los lógicos cambian de aspecto:

| Python | Kotlin y JavaScript |
|---|---|
| `and` | `&&` |
| `or` | `\|\|` |
| `not` | `!` |

Para comparar usa siempre `===` y `!==`. El doble igual `==` convierte los tipos antes de comparar y da resultados como que `0 == ""` es verdadero. No es el `==` de Python ni el de Kotlin.

```javascript
5 === "5"  // false
5 == "5"   // true, por eso no lo usamos
```

### Qué cuenta como falso

Dentro de un `if`, cualquier valor se interpreta como verdadero o falso. En JavaScript son falsos `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined` y `NaN`. Todo lo demás es verdadero.

!!! warning "La diferencia con Python"

    Una lista vacía en Python es falsa. En JavaScript, `[]` y `{}` son **verdaderos**. Para saber si una lista está vacía pregunta por `lista.length === 0`.

### Valores que pueden faltar

Los operadores `??` y `?.` te sonarán cuando llegues a Kotlin, porque hacen el papel de `?:` y `?.`:

```javascript
const alumno = { nombre: "Ana" };

console.log(alumno.tutor?.nombre);              // undefined, sin error
console.log(alumno.tutor?.nombre ?? "Sin tutor"); // "Sin tutor"
```

`??` solo usa el valor de reserva si lo de la izquierda es `null` o `undefined`. `||` lo usa con cualquier valor falso, así que `0 || 10` da `10` y `0 ?? 10` da `0`.

## Condicionales y bucles

`if`, `else if` (el `elif` de Python) y `while` funcionan como esperas. Para elegir entre varios valores está `switch`, parecido al `when` de Kotlin y al `match` de Python, con una diferencia: si no escribes `break`, la ejecución sigue en el caso siguiente.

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

El bucle `for` tiene dos formas que vas a usar. La clásica, con contador, sustituye a `range()`:

```javascript
for (let i = 0; i < 5; i++) {
  console.log(i); // 0, 1, 2, 3, 4
}
```

Y `for...of` recorre los elementos, como el `for ... in` de Python y de Kotlin. En JavaScript también existe `for...in`, pero recorre las posiciones y propiedades, no los valores. Si vienes de Python es muy fácil equivocarse:

```javascript
const colores = ["rojo", "verde"];

for (const color of colores) { console.log(color); } // rojo, verde
for (const color in colores) { console.log(color); } // 0, 1
```

## Funciones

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

La misma función se puede escribir como **función flecha**, que es como la verás casi siempre cuando se pasa a otra función:

```javascript
const precioFinal = (base, iva = 0.21) => base * (1 + iva);
```

Si el cuerpo es una sola expresión, no hacen falta llaves ni `return`. Si pones llaves, el `return` vuelve a ser obligatorio.

JavaScript no comprueba cuántos argumentos le pasas. Si faltan, valen `undefined`; si sobran, se ignoran. Una llamada como `precioFinal()` no da error: devuelve `NaN`.

## Arrays

Son las listas de Python. Los índices empiezan en 0.

| Quiero | Python | JavaScript |
|---|---|---|
| Saber cuántos hay | `len(lista)` | `lista.length` |
| Añadir al final | `lista.append(x)` | `lista.push(x)` |
| Quitar el último | `lista.pop()` | `lista.pop()` |
| Ver si contiene algo | `x in lista` | `lista.includes(x)` |
| El último elemento | `lista[-1]` | `lista.at(-1)` |

Si pides una posición que no existe no hay excepción: recibes `undefined`.

En lugar de las comprensiones de listas de Python se usan métodos que reciben una función, igual que en Kotlin:

```javascript
const notas = [4, 7, 9];

const aprobadas = notas.filter((nota) => nota >= 5);  // [7, 9]
const subidas = notas.map((nota) => nota + 1);        // [5, 8, 10]
const primera = notas.find((nota) => nota > 5);       // 7
const suma = notas.reduce((total, nota) => total + nota, 0); // 20
```

!!! warning "`sort()` ordena como si fueran textos"

    `[10, 9, 1].sort()` devuelve `[1, 10, 9]`. Para ordenar números tienes que decirle cómo comparar: `notas.sort((a, b) => a - b)`. Además, modifica el array original.

## Objetos

Un objeto agrupa datos con nombre. Se parece a un diccionario de Python, pero no necesitas comillas en las claves y puedes acceder con un punto. No tienes que definir una clase antes, como harías con una `data class` de Kotlin.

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

Con la **desestructuración** sacas varias propiedades a la vez, y con el operador `...` copias un objeto o un array cambiando lo que necesites:

```javascript
const { titulo, minutos } = corto;
const version = { ...corto, minutos: 12 };
```

Cuando un objeto viaja por la red lo hace como texto en formato **JSON**. `JSON.stringify(corto)` lo convierte en texto y `JSON.parse(texto)` lo devuelve a objeto, como `json.dumps` y `json.loads` en Python. Los usarás a fondo en las unidades de datos.

## Cuando algo falla

La consola te dice el tipo de error, un mensaje y la línea. Léelo entero antes de cambiar nada.

| Error | Qué suele significar |
|---|---|
| `SyntaxError` | Falta una llave, un paréntesis o una comilla. No se ejecuta nada del fichero |
| `ReferenceError` | Has usado un nombre que no existe, casi siempre una errata |
| `TypeError` | Has intentado algo que ese valor no permite, como leer una propiedad de `undefined` |

Para ver qué pasa paso a paso, abre la pestaña **Depurador** (*Sources* en Chrome), pulsa en el número de una línea para poner un punto de ruptura y recarga. El programa se detendrá ahí y podrás ver cuánto vale cada variable.

## Practica en la consola

Antes de ejecutar cada línea del primer ejercicio, escribe en un papel lo que crees que va a salir.

1. Predice el resultado de `"3" + 4 + 5`, `3 + 4 + "5"`, `Boolean("0")`, `Boolean([])`, `null ?? 0` y `typeof []`. Explica los que hayas fallado.
2. Elige un programa que hayas hecho en Python este curso, con al menos un bucle y una función, y pásalo a JavaScript en un fichero enlazado a una página. No debe haber errores en la consola.
3. A partir de un array de cinco películas, cada una con título, año y nota, muestra por consola: los títulos de las que tienen más de un 7, la nota media y la lista ordenada de la más antigua a la más reciente sin modificar la original.
4. Escribe una función que reciba el texto que escribiría una persona en un campo "edad" y devuelva si es mayor de edad. Decide qué responde si el texto está vacío o no es un número.

## Para seguir

- [Lenguaje JS, de Manz](https://lenguajejs.com/)
- [Fundamentos de JavaScript en javascript.info](https://es.javascript.info/first-steps)
- [Guía de JavaScript en MDN](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide)
