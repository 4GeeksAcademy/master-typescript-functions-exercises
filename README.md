<!-- hide -->

<div align="center">

# Master TypeScript: Functions

![Certified by 4Geeks Academy](https://img.shields.io/badge/4Geeks%20Academy-certified-2563eb?style=flat-square)
![Auto-graded with LearnPack](https://img.shields.io/badge/LearnPack-auto--graded-2563eb?style=flat-square)
[![Open in Codespaces](https://img.shields.io/badge/Open%20in-Codespaces-fb5a1f?style=flat-square&logo=github)](https://codespaces.new/?repo=4GeeksAcademy/master-typescript-functions-exercises)

</div>

![Cover of the Master TypeScript interactive series: the blue TypeScript logo with the letters TS next to the words Master TypeScript and interactive](https://raw.githubusercontent.com/4GeeksAcademy/master-typescript-functions-exercises/main/preview.jpeg)

> 💡 The cover belongs to the whole Master TypeScript series. This repository is the **Functions** package: 42 of those exercises.

_These instructions are also available in [Español](https://github.com/4GeeksAcademy/master-typescript-functions-exercises/blob/HEAD/README.es.md) :es:_

<!-- endhide -->

Master TypeScript: Functions is a LearnPack tutorial with 42 auto-graded exercises, numbered 001 to 042, checked by 225 Jest test cases. You write each solution inside a strict-mode `app.ts` file whose signature is already declared, and the runner transpiles it before testing. The set covers boolean comparisons, string length, arithmetic and geometry formulas, one array average, and one `void` procedure. Every exercise ships instructions in English and Spanish.

<!-- hide -->

## 📋 About this tutorial

- **Difficulty:** easy (beginner to lower-intermediate)
- **Exercises:** 42 graded exercises plus a `00-Welcome` introduction, 43 folders in total
- **Test cases:** 225 Jest test cases, between 3 and 9 per exercise
- **Technologies:** TypeScript 5.9 with `strict: true`, Node.js 22, Jest 29, LearnPack
- **Grading:** isolated — each exercise is compiled and tested on its own
- **Languages:** instructions in English and Spanish in every exercise folder

<!-- endhide -->

## 🎯 What will you learn?

This package is deliberately narrow: it drills the mechanics of writing a function until they become automatic. Across the 42 exercises you practice:

- **Declaring a function with typed parameters.** Across the 65 parameters in the starter files there are 47 typed `number`, 17 typed `string` and one `number[]`, so you get used to reading a signature before writing a body.
- **Choosing and honouring a return type.** The 42 starter signatures declare `boolean` 21 times, `number` 19 times, `string` once and `void` once — and in `005-checkAge` the tests expect a string even though the starter annotation says `boolean`, so you also learn to trust the test over the annotation.
- **Boolean expressions and comparison operators.** `>`, `<`, `===`, modulo for parity, and combinations with `&&` and `||`.
- **`void` procedures.** The difference between a function that returns a value and one that only performs an action.
- **Working around built-ins.** One exercise blocks `.length` on purpose so you have to reason with `substring()` or `slice()`.
- **Reading a test as a specification.** Every exercise tells you exactly which values will be passed in and what must come back.

## 👀 What will you build?

Forty-two small functions, each in its own folder, each with its own test file. Grouped by what they train:

- **`001`–`005` age rules.** `isOldEnoughToDrink`, `isOldEnoughToDrive`, `isOldEnoughToVote`, `isOldEnoughToDrinkAndDrive` and `checkAge`, which returns `"Welcome, Adrian!"` or `"Go home, Adrian!"` depending on the age.
- **`006`–`010` strings.** `getFullName` joins a first and last name with a single space; `getLengthOfWord`, `getLengthOfTwoWords` and `getLengthOfThreeWords` add up lengths; `isSameLength` compares two words.
- **`011`–`024` booleans.** `isGreaterThanTen`, `isLessThan30`, `equalsTen`, `isLessThan`, `isGreaterThan`, `isEqualTo`, `isEven`, `isOdd`, `areBothOdd`, `isEitherEven`, `isOddLength`, `isEvenLength`, `computeAverageLengthOfWords` and `isEvenAndGreaterThanTen`.
- **`025`–`037` arithmetic and geometry.** `average`, `cube`, `square`, `computePower`, `computeSquareRoot`, `doubleSquareRootOf`, plus areas and perimeters of triangles, rectangles and circles — including `computeTripledAreaOfARectangle`, where `(2, 4)` must return `24`.
- **`038`–`039` compound logic.** `isEitherEvenOrAreBoth7` and `isEitherEvenAndLessThan9` combine two conditions over two parameters.
- **`040`–`042` the finish line.** `computeAverageOfNumbers` takes a `number[]` and must return `0` for an empty array; `getStringLength` must work without `.length`; `printUserBadge` is the only `void` procedure, printing `[Level 2] Ana` to the console.

## 🎓 What do you need before starting?

- **Basic JavaScript.** Variables, `if/else`, arithmetic and comparison operators, and template literals. That is enough — the exercises never ask for classes, async code or any data structure beyond a single array of numbers.
- **No previous TypeScript.** Every `app.ts` already declares the signature, for example `function isEven(num: number): boolean`. Your job is the body, so you learn type annotations by reading them.
- **Node.js.** The continuous integration workflow of this repository runs on Node 22, and the dev container image is `javascript-node:22`.
- **A code editor.** The repository ships a `.devcontainer` and a `.gitpod.yml`, so a browser tab is also a valid setup.

## ✅ How does the automatic grading work?

Grading is `isolated`: each exercise is compiled and tested by itself, and nothing you write in one folder can break another.

- **You edit `app.ts`.** The LearnPack TypeScript plugin included in this repository calls `ts.transpileModule` on that file and **overwrites `app.js`** with the result before every run and every test.
- **A compile error stops the run.** If TypeScript reports an error, the plugin raises a `CompilationError` with the file, line and column instead of running the tests.
- **`test.js` loads `app.js` with `rewire`.** That is how the grader reaches a function you never exported, with lines such as `rewire("./app.js").__get__("isEven")`.
- **The assertions are explicit.** Most exercises check three things: the function exists, it returns the right type, and it returns the exact expected value — for example `expect(computeAreaOfATriangle(102, 93)).toBe(4743)`.
- **Two exercises also read your source code.** `041-getStringLength` fails if the file contains `.length`, and `042-printUserBadgeVoid` requires the string `console.log` to be present.

## 💡 What mistakes should you avoid?

- **Return, do not print.** 41 of the 42 exercises assert on the returned value. `console.log` is only there to help you look at the output; it never satisfies a test — except in `042-printUserBadgeVoid`, which is the exact opposite: it must print and it must return nothing at all.
- **Do not edit `app.js`.** It is regenerated from `app.ts` on every run, so your changes disappear silently.
- **Use `Math`, not rounded constants.** `computeAreaOfACircle(4)` must return exactly `50.26548245743669` and `computeSquareRoot(21)` must return `4.58257569495584`, so `Math.PI` and `Math.sqrt` are required; `3.14` fails.
- **Read the argument order literally.** In `014-isLessThan` the rule is "`num2` is less than `num1`", which means `isLessThan(9, 3)` must return `true`.
- **The function name is not always the folder name.** The folder `012-isLessThanThirty` expects a function called `isLessThan30`, and `042-printUserBadgeVoid` expects `printUserBadge`.
- **`040-computeAverageOfNumbers` has an edge case.** An empty array must return `0`, not `NaN`.
- **The test file is the contract.** When the wording in an exercise README and the assertions in its `test.js` seem to disagree, the assertions win — open `test.js` and read the expected values.

## ❓ Frequently asked questions

### Do I need to know JavaScript before starting?

A little. You should be comfortable with variables, `if/else` and arithmetic operators. Everything else — annotating a parameter as `number`, declaring a return type, understanding `void` — is introduced by the starter files themselves.

### Can I run the exercises without installing anything?

Yes. The repository includes a dev container configuration, so opening it in GitHub Codespaces or in Gitpod installs LearnPack, Jest and the TypeScript plugin for you. Locally it is three commands: `npm i @learnpack/learnpack -g`, then `learnpack plugins:install file:$(pwd)/learnpack-typescript-plugin`, then `learnpack start`.

### What is LearnPack and why does this tutorial need it?

[LearnPack](https://learnpack.co) is the exercise runner: it serves the instructions, gives you the **Run** and **Test** buttons, and reports which assertions passed. This repository also ships its own plugin, `learnpack-typescript-plugin`, which adds the TypeScript compilation step that plain LearnPack does not have.

### Why does each exercise have both `app.ts` and `app.js`?

`app.ts` is your file. `app.js` is the compiled output that Node executes and that the tests import through `rewire`. It is committed so the runtime always has an entry point, but it is rewritten from your TypeScript on every run.

### What happens if I get stuck on an exercise?

Open the `test.js` file in the exercise folder. It lists the exact inputs the grader uses and the exact values it expects, which usually makes the requirement obvious. Each exercise README also has an example block and, in many cases, a hint.

### Are the instructions available in Spanish?

Yes. All 43 exercise folders contain both `README.md` and `README.es.md`, and LearnPack switches language for the whole tutorial.

<!-- hide -->

## 📚 Related tutorials

- [Master TypeScript: Arrays](https://github.com/4GeeksAcademy/master-typescript-arrays-exercises) — the natural next package in this series.
- [Master TypeScript: Objects](https://github.com/4GeeksAcademy/master-typescript-objects-exercises) — object shapes, interfaces and typed properties.
- [Fundamentals of TypeScript with Practice for JavaScript Developers](https://4geeks.com/en/interactive-exercise/fundamentals-of-typescript-with-practice-for-javas) — the concept-first companion to these drills.
- [Practice Javascript Functions Tutorial](https://4geeks.com/en/interactive-exercise/javascript-functions-exercises-tutorial) — the same ideas without static types.
- [Master Javascript Practicing](https://4geeks.com/en/interactive-exercise/master-javascript-exercises) — a broader JavaScript exercise set.

## 🚀 How to start

Open the repository in a preconfigured environment and start solving:

- [Open in GitHub Codespaces](https://codespaces.new/?repo=4GeeksAcademy/master-typescript-functions-exercises)
- [Open in Gitpod](https://gitpod.io#https://github.com/4GeeksAcademy/master-typescript-functions-exercises)

Both environments install LearnPack, Jest and the TypeScript plugin automatically. Once the terminal is ready, run `learnpack start`.

## 💻 Local installation

1. Install LearnPack globally:

    ```bash
    npm i @learnpack/learnpack -g
    ```

2. Install the TypeScript plugin bundled in this repository:

    ```bash
    learnpack plugins:install file:$(pwd)/learnpack-typescript-plugin
    ```

3. Start the tutorial:

    ```bash
    learnpack start
    ```

You can also type-check every exercise at once from the repository root with `npm run typecheck`, which runs `tsc --noEmit` over `exercises/**/*.ts`.

## 📝 How the exercises are organized

Everything lives in [`exercises/`](https://github.com/4GeeksAcademy/master-typescript-functions-exercises/tree/HEAD/exercises), one folder per exercise, sorted by number. The `00-Welcome` folder is the introduction and contains only instructions. Each of the 42 graded folders contains:

- `README.md` and `README.es.md` — the instructions, an example block and often a hint.
- `app.ts` — the file you edit, with the signature already declared and a `// your code here` comment.
- `app.js` — the compiled entry point, regenerated from `app.ts` by the plugin.
- `test.js` — the Jest assertions that grade your solution.
- A hidden reference solution that LearnPack does not display as an editable file.

The build configuration lives in `tsconfig.json` (`target: ES2019`, `module: CommonJS`, `strict: true`) and the package metadata in `learn.json`. A GitHub Actions workflow runs `learnpack audit` on every push and pull request to `main`.

## 🤝 Contributors

Built by [@alesanchezr](https://twitter.com/alesanchezr) and [other contributors](https://github.com/4GeeksAcademy/master-typescript-functions-exercises/graphs/contributors) at [4Geeks Academy](https://4geeksacademy.com/).

Found a typo, a confusing instruction or a test that feels wrong? Open an issue or a pull request — exercise packages get better mostly through student feedback.

<!-- endhide -->
