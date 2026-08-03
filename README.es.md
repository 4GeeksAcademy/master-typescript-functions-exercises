<!-- hide -->

<div align="center">

# Master TypeScript: Funciones

![Certificado por 4Geeks Academy](https://img.shields.io/badge/4Geeks%20Academy-certified-2563eb?style=flat-square)
![Autocorregido con LearnPack](https://img.shields.io/badge/LearnPack-auto--graded-2563eb?style=flat-square)
[![Abrir en Codespaces](https://img.shields.io/badge/Open%20in-Codespaces-fb5a1f?style=flat-square&logo=github)](https://codespaces.new/?repo=4GeeksAcademy/master-typescript-functions-exercises)

</div>

![Portada de la serie interactiva Master TypeScript: el logo azul de TypeScript con las letras TS junto a las palabras Master TypeScript e interactive](https://raw.githubusercontent.com/4GeeksAcademy/master-typescript-functions-exercises/main/preview.jpeg)

> 💡 La portada corresponde a toda la serie Master TypeScript. Este repositorio es el paquete de **Funciones**: 42 de esos ejercicios.

_These instructions are also available in [English](https://github.com/4GeeksAcademy/master-typescript-functions-exercises/blob/HEAD/README.md) :us:_

<!-- endhide -->

Master TypeScript: Funciones es un tutorial de LearnPack con 42 ejercicios autocorregidos, del 001 al 042, verificados por 225 casos de test de Jest. Escribes cada solución en un archivo `app.ts` en modo estricto que ya trae la firma declarada, y el runner lo transpila antes de ejecutar los tests. El temario cubre comparaciones booleanas, longitud de strings, fórmulas aritméticas y geométricas, un promedio de arreglos y un procedimiento `void`. Las instrucciones vienen en inglés y español.

<!-- hide -->

## 📋 Sobre este tutorial

- **Dificultad:** fácil (principiante a intermedio-bajo)
- **Ejercicios:** 42 ejercicios evaluados más una introducción `00-Welcome`, 43 carpetas en total
- **Casos de test:** 225 tests de Jest, entre 3 y 9 por ejercicio
- **Tecnologías:** TypeScript 5.9 con `strict: true`, Node.js 22, Jest 29, LearnPack
- **Evaluación:** aislada — cada ejercicio se compila y se testea por separado
- **Idiomas:** instrucciones en inglés y español en todas las carpetas

<!-- endhide -->

## 🎯 ¿Qué vas a aprender?

Este paquete es deliberadamente estrecho: machaca la mecánica de escribir una función hasta que te sale sin pensar. A lo largo de los 42 ejercicios practicas:

- **Declarar una función con parámetros tipados.** Entre los 65 parámetros de los archivos base hay 47 de tipo `number`, 17 de tipo `string` y uno `number[]`, así que te acostumbras a leer una firma antes de escribir el cuerpo.
- **Elegir un tipo de retorno y respetarlo.** Las 42 firmas base declaran `boolean` 21 veces, `number` 19 veces, `string` una y `void` una — y en `005-checkAge` los tests esperan un string aunque la anotación base diga `boolean`, así que también aprendes a fiarte del test antes que de la anotación.
- **Expresiones booleanas y operadores de comparación.** `>`, `<`, `===`, el módulo para la paridad, y combinaciones con `&&` y `||`.
- **Procedimientos `void`.** La diferencia entre una función que devuelve un valor y otra que solo ejecuta una acción.
- **Resolver sin atajos.** Un ejercicio prohíbe `.length` a propósito, para obligarte a razonar con `substring()` o `slice()`.
- **Leer un test como si fuera la especificación.** Cada ejercicio te dice exactamente con qué valores te van a llamar y qué tiene que salir.

## 👀 ¿Qué vas a construir?

Cuarenta y dos funciones pequeñas, cada una en su carpeta y con su archivo de tests. Agrupadas por lo que entrenan:

- **`001`–`005`, reglas de edad.** `isOldEnoughToDrink`, `isOldEnoughToDrive`, `isOldEnoughToVote`, `isOldEnoughToDrinkAndDrive` y `checkAge`, que devuelve `"Welcome, Adrian!"` o `"Go home, Adrian!"` según la edad.
- **`006`–`010`, strings.** `getFullName` une nombre y apellido con un solo espacio; `getLengthOfWord`, `getLengthOfTwoWords` y `getLengthOfThreeWords` suman longitudes; `isSameLength` compara dos palabras.
- **`011`–`024`, booleanos.** `isGreaterThanTen`, `isLessThan30`, `equalsTen`, `isLessThan`, `isGreaterThan`, `isEqualTo`, `isEven`, `isOdd`, `areBothOdd`, `isEitherEven`, `isOddLength`, `isEvenLength`, `computeAverageLengthOfWords` e `isEvenAndGreaterThanTen`.
- **`025`–`037`, aritmética y geometría.** `average`, `cube`, `square`, `computePower`, `computeSquareRoot`, `doubleSquareRootOf`, además de áreas y perímetros de triángulos, rectángulos y círculos — incluido `computeTripledAreaOfARectangle`, donde `(2, 4)` tiene que devolver `24`.
- **`038`–`039`, lógica compuesta.** `isEitherEvenOrAreBoth7` e `isEitherEvenAndLessThan9` combinan dos condiciones sobre dos parámetros.
- **`040`–`042`, la recta final.** `computeAverageOfNumbers` recibe un `number[]` y debe devolver `0` si el arreglo viene vacío; `getStringLength` tiene que funcionar sin `.length`; `printUserBadge` es el único procedimiento `void` y escribe `[Level 2] Ana` en la consola.

## 🎓 ¿Qué necesitas antes de empezar?

- **JavaScript básico.** Variables, `if/else`, operadores aritméticos y de comparación, y template literals. Con eso basta: los ejercicios no piden clases, ni código asíncrono, ni más estructuras de datos que un único arreglo de números.
- **No hace falta TypeScript previo.** Cada `app.ts` ya trae la firma declarada, por ejemplo `function isEven(num: number): boolean`. Lo tuyo es el cuerpo, así que aprendes las anotaciones de tipo leyéndolas.
- **Node.js.** El workflow de integración continua del repositorio corre sobre Node 22, y la imagen del dev container es `javascript-node:22`.
- **Un editor de código.** El repositorio incluye `.devcontainer` y `.gitpod.yml`, así que una pestaña del navegador también sirve como entorno.

## ✅ ¿Cómo funciona la corrección automática?

La evaluación es aislada: cada ejercicio se compila y se testea por su cuenta, y nada de lo que escribas en una carpeta puede romper otra.

- **Tú editas `app.ts`.** El plugin de TypeScript para LearnPack que viene en este repositorio llama a `ts.transpileModule` sobre ese archivo y **sobrescribe `app.js`** con el resultado antes de cada ejecución y de cada test.
- **Un error de compilación detiene todo.** Si TypeScript reporta un error, el plugin lanza un `CompilationError` con archivo, línea y columna en lugar de ejecutar los tests.
- **`test.js` carga `app.js` con `rewire`.** Así es como el corrector alcanza una función que nunca exportaste, con líneas del estilo `rewire("./app.js").__get__("isEven")`.
- **Las assertions son explícitas.** La mayoría de ejercicios comprueban tres cosas: que la función existe, que devuelve el tipo correcto y que devuelve el valor exacto esperado — por ejemplo `expect(computeAreaOfATriangle(102, 93)).toBe(4743)`.
- **Dos ejercicios además leen tu código fuente.** `041-getStringLength` falla si encuentra `.length` en el archivo, y `042-printUserBadgeVoid` exige que aparezca `console.log`.

## 💡 ¿Qué errores conviene evitar?

- **Devolver, no imprimir.** 41 de los 42 ejercicios evalúan el valor devuelto. El `console.log` solo está para que tú veas la salida; nunca satisface un test — salvo en `042-printUserBadgeVoid`, que es justo lo contrario: tiene que imprimir y no debe devolver nada.
- **No edites `app.js`.** Se regenera desde `app.ts` en cada ejecución, así que tus cambios desaparecen sin avisar.
- **Usa `Math`, no constantes redondeadas.** `computeAreaOfACircle(4)` debe devolver exactamente `50.26548245743669` y `computeSquareRoot(21)` debe devolver `4.58257569495584`, así que hacen falta `Math.PI` y `Math.sqrt`; con `3.14` no pasa.
- **Lee el orden de los argumentos al pie de la letra.** En `014-isLessThan` la regla es "`num2` es menor que `num1`", lo que significa que `isLessThan(9, 3)` tiene que devolver `true`.
- **El nombre de la función no siempre es el de la carpeta.** La carpeta `012-isLessThanThirty` espera una función llamada `isLessThan30`, y `042-printUserBadgeVoid` espera `printUserBadge`.
- **`040-computeAverageOfNumbers` tiene un caso borde.** Un arreglo vacío debe devolver `0`, no `NaN`.
- **El archivo de tests es el contrato.** Cuando el enunciado de un ejercicio y las assertions de su `test.js` parezcan no coincidir, mandan las assertions: abre `test.js` y lee los valores esperados.

## ❓ Preguntas frecuentes

### ¿Necesito saber JavaScript antes de empezar?

Un poco. Conviene que manejes variables, `if/else` y operadores aritméticos. Todo lo demás — anotar un parámetro como `number`, declarar un tipo de retorno, entender `void` — te lo van presentando los propios archivos base.

### ¿Puedo hacer los ejercicios sin instalar nada?

Sí. El repositorio incluye configuración de dev container, así que abrirlo en GitHub Codespaces o en Gitpod instala LearnPack, Jest y el plugin de TypeScript por ti. En local son tres comandos: `npm i @learnpack/learnpack -g`, luego `learnpack plugins:install file:$(pwd)/learnpack-typescript-plugin` y luego `learnpack start`.

### ¿Qué es LearnPack y por qué lo necesita este tutorial?

[LearnPack](https://learnpack.co) es el motor de ejercicios: sirve las instrucciones, te da los botones **Run** y **Test**, y te dice qué assertions pasaron. Este repositorio además trae su propio plugin, `learnpack-typescript-plugin`, que añade el paso de compilación de TypeScript que LearnPack no hace por sí solo.

### ¿Por qué cada ejercicio tiene `app.ts` y también `app.js`?

`app.ts` es tu archivo. `app.js` es la salida compilada que ejecuta Node y que los tests importan con `rewire`. Está versionado para que el runtime siempre tenga un punto de entrada, pero se reescribe desde tu TypeScript en cada ejecución.

### ¿Qué hago si me atasco en un ejercicio?

Abre el `test.js` de esa carpeta. Ahí están las entradas exactas que usa el corrector y los valores exactos que espera, y eso suele dejar claro el requisito. Cada README de ejercicio también trae un bloque de ejemplo y, en muchos casos, una pista.

### ¿Las instrucciones están en español?

Sí. Las 43 carpetas de ejercicios contienen `README.md` y `README.es.md`, y LearnPack cambia el idioma de todo el tutorial de una vez.

<!-- hide -->

## 📚 Tutoriales relacionados

- [Master TypeScript: Arrays](https://github.com/4GeeksAcademy/master-typescript-arrays-exercises) — el siguiente paquete natural de esta serie.
- [Master TypeScript: Objects](https://github.com/4GeeksAcademy/master-typescript-objects-exercises) — formas de objetos, interfaces y propiedades tipadas.
- [Fundamentos de TypeScript con Práctica para Desarrolladores JavaScript](https://4geeks.com/es/interactive-exercise/fundamentos-de-typescript-con-practica-para-desarr) — el complemento teórico de estos ejercicios.
- [Tutorial para Practicar Funciones de Javascript](https://4geeks.com/es/interactive-exercise/javascript-functions-exercises-tutorial-es) — las mismas ideas sin tipado estático.
- [Domina Javascript Practicando](https://4geeks.com/es/interactive-exercise/master-javascript-exercises-es) — un set de ejercicios de JavaScript más amplio.

## 🚀 Cómo empezar

Abre el repositorio en un entorno ya configurado y ponte a resolver:

- [Abrir en GitHub Codespaces](https://codespaces.new/?repo=4GeeksAcademy/master-typescript-functions-exercises)
- [Abrir en Gitpod](https://gitpod.io#https://github.com/4GeeksAcademy/master-typescript-functions-exercises)

Los dos entornos instalan LearnPack, Jest y el plugin de TypeScript automáticamente. Cuando la terminal esté lista, ejecuta `learnpack start`.

## 💻 Instalación local

1. Instala LearnPack de forma global:

    ```bash
    npm i @learnpack/learnpack -g
    ```

2. Instala el plugin de TypeScript incluido en este repositorio:

    ```bash
    learnpack plugins:install file:$(pwd)/learnpack-typescript-plugin
    ```

3. Arranca el tutorial:

    ```bash
    learnpack start
    ```

También puedes revisar los tipos de todos los ejercicios de una vez desde la raíz del repositorio con `npm run typecheck`, que ejecuta `tsc --noEmit` sobre `exercises/**/*.ts`.

## 📝 Cómo están organizados los ejercicios

Todo vive en [`exercises/`](https://github.com/4GeeksAcademy/master-typescript-functions-exercises/tree/HEAD/exercises), una carpeta por ejercicio y ordenadas por número. La carpeta `00-Welcome` es la introducción y solo contiene instrucciones. Cada una de las 42 carpetas evaluadas contiene:

- `README.md` y `README.es.md` — el enunciado, un bloque de ejemplo y a menudo una pista.
- `app.ts` — el archivo que editas, con la firma ya declarada y un comentario `// your code here`.
- `app.js` — el punto de entrada compilado, regenerado desde `app.ts` por el plugin.
- `test.js` — las assertions de Jest que corrigen tu solución.
- Una solución de referencia oculta, que LearnPack no muestra como archivo editable.

La configuración de compilación está en `tsconfig.json` (`target: ES2019`, `module: CommonJS`, `strict: true`) y los metadatos del paquete en `learn.json`. Un workflow de GitHub Actions ejecuta `learnpack audit` en cada push y cada pull request a `main`.

## 🤝 Colaboradores

Creado por [@alesanchezr](https://twitter.com/alesanchezr) y [otros colaboradores](https://github.com/4GeeksAcademy/master-typescript-functions-exercises/graphs/contributors) de [4Geeks Academy](https://4geeksacademy.com/).

¿Encontraste una errata, un enunciado confuso o un test que no cuadra? Abre un issue o un pull request — los paquetes de ejercicios mejoran sobre todo con el feedback de quien los hace.

<!-- endhide -->
