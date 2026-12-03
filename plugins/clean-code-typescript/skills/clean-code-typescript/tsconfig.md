# tsconfig, модули и версии TypeScript

Читать при создании или правке `tsconfig.json` и `package.json`, при выборе формата модулей и способа запуска, при обновлении TypeScript до 6.0 и 7.0 и чтобы проверить, с какой версии `lib` доступен API. Основные правила — в `SKILL.md`.

## 1. Базовый конфиг

- **Начинать Node-проект с набора опций, который генерирует `tsc --init` (5.9+).** Это рекомендация команды TypeScript: `module: nodenext`, `target: esnext`, `lib: ["esnext"]`, `types: ["node"]`, `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `verbatimModuleSyntax`, `isolatedModules`, `noUncheckedSideEffectImports`, `moduleDetection: force`, `skipLibCheck`. Стилевые флаги включать по решению проекта: `noImplicitReturns`, `noImplicitOverride`, `noFallthroughCasesInSwitch`, `noPropertyAccessFromIndexSignature`, `noUnusedLocals`, `noUnusedParameters`. Готовая база — `@tsconfig/strictest` через `extends`.
- **Знать цену `noUncheckedIndexedAccess`.** Флаг ловит `arr[3].toUpperCase()` за границей массива, но требует проверки и для заведомо валидного `arr[0]`. Если флаг выключен, точечная замена — `| undefined` в типе значения словаря: `Record<string, Price | undefined>`.
- **Включать `exactOptionalPropertyTypes` в старом проекте вместе с миграцией.** Флаг ломает код, который явно передаёт `undefined` в опциональные поля: `{ theme: undefined }` перестанет присваиваться `{ theme?: Theme }`. Если `undefined` — осмысленное значение, писать `theme?: Theme | undefined`.
- **Задавать `target` и `lib` явно по версии рантайма в проде.** В TS 6.0 `target` по умолчанию плавающий (`es2025`), и без явного значения пройдёт проверку API, которого нет в проде. `module: node20` подразумевает `target: es2023`, `nodenext` — `esnext`.
- **Перечислять глобальные типы в `types` явно.** `types` ограничивает только глобальные декларации: импортированный модуль всё равно берёт типы из `@types`. В TS 6.0 по умолчанию `types: []`, поэтому ошибка «Cannot find name 'process'» или «'describe'» лечится `"types": ["node"]` и типами тест-раннера, а не `["*"]`: явный список ускоряет сборку на 20–50%. При своём `typeRoots` включать `./node_modules/@types`, в монорепо — и корневой.
- **Отделять конфиг сборки от конфига тестов и редактора.** `tsconfig.json` с `types: ["node", "vitest/globals"]` для редактора и тестов и `tsconfig.build.json` с `types: ["node"]` и `exclude: ["**/*.test.ts"]`: тогда `describe` в прод-коде — ошибка сборки. Проще — раннер с явными импортами (`node:test`, Vitest без `globals`). Для кода под разные рантаймы (сервер и браузер) — отдельные конфиги и project references (`composite: true`, `references`).
- **В общих базовых конфигах писать `${configDir}` (5.5+).** Пути в базовом `tsconfig` считаются от его файла, а `"outDir": "${configDir}/dist"` — от наследника. Несколько баз — массивом, последняя побеждает: `"extends": ["@tsconfig/strictest/tsconfig.json", "./tsconfig.base.json"]`.
- **Держать `typescript` и `@types/*` в `devDependencies` и запускать `tsc` через `npx` или скрипт.** Версия `@types/node` должна соответствовать версии Node в проде, major.minor `@types/foo` — версии `foo`. Дубли типов искать через `npm ls @types/foo`.
- **Проверять типы в CI отдельной командой.** `tsc --noEmit` или `tsc -p tsconfig.build.json`, без списка файлов. С `tsc --build` добавлять `--stopOnBuildErrors`: с 5.6 сборка продолжается при ошибках в зависимых проектах. Эмит без проверки (`--noCheck`, transpile-only в бандлере) допустим только в паре с отдельным `tsc --noEmit`.

## 2. Модули и способ запуска

- **Выбирать `module` по способу запуска.** Node 22+ — `nodenext`: он учитывает `"type"` в `package.json`, `.mts`/`.cts` и разрешает `require()` ESM-модуля без top-level await. Зафиксированная версия Node — стабильные `node18`/`node20`. Бандлер или Bun — `module: preserve`: он сам включает `moduleResolution: bundler`, `esModuleInterop` и `resolveJsonModule`. `module` и `moduleResolution` должны совпадать: `esnext` с `node16` — ошибка.
- **Не брать `moduleResolution: bundler` для библиотеки, которую публикуют в npm.** Он скрывает проблемы у потребителей без бандлера; библиотеке — `node16`/`nodenext`.
- **Включать `verbatimModuleSyntax`.** Импорт без `type` остаётся в JS как написан, импорт с `type` стирается. Флаг заменил удалённые в 5.5 `importsNotUsedAsValues` и `preserveValueImports`. ESM-синтаксис не переписывается в `require`, поэтому формат модуля задавать явно — `"type": "module"` в `package.json` или расширением `.mts`/`.cts`.
- **Писать расширения в относительных импортах по способу запуска.** Компиляция `tsc` с `nodenext` — `import { f } from "./foo.js"`, хотя файл `foo.ts`. Запуск в Node без сборки — `import { f } from "./foo.ts"` с `allowImportingTsExtensions` (только вместе с `noEmit` или `emitDeclarationOnly`). Нужен и запуск без сборки, и JS на выходе — `.ts` с `rewriteRelativeImportExtensions` (5.7+): `tsc` перепишет их в `.js`. Бандлер — без расширения.
- **Для запуска в Node без сборки включать `erasableSyntaxOnly` (5.8+) вместе с `verbatimModuleSyntax`.** Type stripping в Node не поддерживает `enum`, `namespace` с кодом, parameter properties, `import x = require()`, `import A = ns.A`, `export =`. Флаг делает их ошибкой компиляции, а не падением при запуске.
- **Вместо алиасов `paths` брать subpath imports.** Node алиасы из `paths` не понимает, а `rewriteRelativeImportExtensions` их не переписывает. Хорошо: `"imports": { "#/*": "./src/*" }` в `package.json` и `import { x } from "#/utils.ts"` — работает с `moduleResolution` `nodenext` и `bundler`. Если нужен эмит JS, развести `src` и `dist` условиями внутри `imports`.
- **В монорепо без сборки отдавать исходники пакета своим условием экспорта.** `"exports": { ".": { "@my-pkg/source": "./src/index.ts", "import": "./dist/index.js" } }` и `node --conditions=@my-pkg/source`. Имя условия — с префиксом пакета, чтобы не задеть чужие `development`.
- **Импортировать JSON с атрибутом и только по умолчанию.** `import config from "./config.json" with { type: "json" }`. Под `nodenext` без атрибута — ошибка, а `import * as config` даёт поля только через `config.default`. `assert { type: "json" }` в TS 6.0 — ошибка, Node 22 его не принимает.
- **Импорт ради побочного эффекта объявлять.** В TS 6.0 `noUncheckedSideEffectImports` включён: `import "./polyfill.ts"` проверяется на существование, а `import "./x.css"` без декларации — ошибка (лечится `declare module "*.css" {}`).

## 3. Переход на TypeScript 6.0 и 7.0

- **Проверять конфиг на значения по умолчанию из 6.0, а не полагаться на старые.** Теперь `strict: true`, `module: esnext`, `target` плавающий, `types: []`, `rootDir` — папка с `tsconfig.json`, `noUncheckedSideEffectImports: true`. Симптомы и лечение: «Cannot find name 'process'» → `"types": ["node"]`; выход в `dist/src/index.js` вместо `dist/index.js` → `"rootDir": "./src"`; новые ошибки строгости в старом коде → чинить код, а не выключать `strict`.
- **Убирать опции, устаревшие в 6.0, а не глушить их `ignoreDeprecations`.** В 7.0 это ошибки.

| Устаревшее | Замена |
|---|---|
| `moduleResolution: node` / `node10` / `classic` | `nodenext` или `bundler` |
| `baseUrl` | префикс прямо в `paths`: `"@app/*": ["./src/app/*"]`, а лучше subpath imports |
| `esModuleInterop: false`, `allowSyntheticDefaultImports: false` | удалить; `import express from "express"` вместо `import * as express` |
| `outFile`, `module: amd` / `umd` / `systemjs` / `none` | бандлер; `module: esnext` или `preserve` |
| `target: es5`, `downlevelIteration` | удалить; `target` по рантайму |
| `alwaysStrict: false` | удалить; переименовать идентификаторы `await`, `static`, `private` |
| `module Foo {}` | `namespace Foo {}`, а лучше ES-модуль |
| `importsNotUsedAsValues`, `preserveValueImports` (удалены в 5.5) | `verbatimModuleSyntax` |
| `keyofStringsOnly`, `prepend` (удалены в 5.5) | удалить |
| `assert { type: "json" }` | `with { type: "json" }` |

  Конвертер для `baseUrl` и `rootDir` — экспериментальный `ts5to6`.
- **Готовиться к 7.0 на 6.0: без `ignoreDeprecations` и с флагом `stableTypeOrdering`.** Код, который так компилируется в 6.0, в 7.0 даст тот же результат. Флаг замедляет проверку до 25%, поэтому держать его только на время миграции. Если вывод типа поменялся из-за порядка типов, задать тип явно: `call<Explicit>(…)` или аннотация аргумента.
- **Если инструменту нужен API компилятора, ставить TS 6 рядом с 7.** В 7.0 программного API нет (обещан в 7.1), а type-aware правила typescript-eslint импортируют `typescript`. Хорошо: `"typescript": "npm:@typescript/typescript6@^6.0.2"` и `"@typescript/native": "npm:typescript@^7.0.2"` — тогда `npx tsc` запускает 7.0, а `tsc6` — 6.0.
- **Фиксировать `--checkers` одинаковым во всех окружениях.** Разное число параллельных проверяющих в редких случаях даёт разные ошибки. На слабом CI — `--checkers 1` или `--singleThreaded`; `--checkers` × `--builders` умножаются по памяти.
- **Строковые утилиты на типах считать по кодовым точкам.** В 7.0 `` `${infer Head}${infer Tail}` `` на `"😀abc"` даёт `"😀"` и `"abc"`, а не половинки суррогатной пары: самописный `Length` по UTF-16 сломается.

## 4. Новое в языке и проверках

- **Не сравнивать `number | string` через `<` и `>` без сужения.** С 5.0 это ошибка. Сузить `typeof` или преобразовать явно: `Number(ns) > 4`.
- **Не писать условий, которые всегда истинны или всегда nullish.** С 5.6 ошибки: `if (/0x[0-9a-f]/)` вместо `.test(x)`, `if (x => 0)` вместо `>=`, `value < max ?? 100` (это `(value < max) ?? 100`). Рядом с `??` ставить скобки.
- **Статичный шаблон писать литералом регулярного выражения, а не `new RegExp("…")`.** Литерал проверяется (5.5+): лишняя скобка, несуществующая группа, флаги новее `target`. Пользовательский ввод в шаблон — только через `RegExp.escape(word)`.
- **Читать `value` итератора только после проверки `done`.** `strictBuiltinIteratorReturn` (5.6+, входит в `strict`) делает возвращаемое значение встроенных итераторов `undefined`, а не `any`. В своих сигнатурах указывать `TReturn`: `Iterator<string, undefined>`.
- **Для бинарных данных указывать тип буфера.** С 5.7 TypedArray параметризованы буфером, с 5.9 `ArrayBuffer` не супертип `Buffer`. Ошибка «Buffer is not assignable to Uint8Array<ArrayBufferLike>» → обновить `@types/node`, писать `Uint8Array<ArrayBuffer>`, передавать `data.buffer`.
- **Не приводить union массивов ради вызова метода.** С 5.2 `(string[] | number[]).filter(…)` вызывается напрямую.
- **Сужать `obj[key]` напрямую, если `obj` и `key` — `const` или не переприсваиваются.** С 5.5 `if (typeof obj[key] === "string") obj[key].toUpperCase()` компилируется без копии в переменную.
- **Разные типы чтения и записи свойства задавать раздельно.** С 5.1 `set value(v: string)` и `get value(): string | undefined` могут не совпадать.
- **Метки кортежа ставить всем элементам или выборочно, как удобнее.** С 5.2 `[first: T, second: T, ...T[]]` допустимо.
- **Хранить метаданные стандартных декораторов в `WeakMap` по `context.metadata`.** Читать по `Class[Symbol.metadata]`; нужен полифил `Symbol.metadata` и `lib: esnext.decorators`. Декоратор ставится до или после `export`, но не с обеих сторон.
- **`import defer` брать только с `module: preserve` или `esnext`.** `import defer * as m from "./m.js"` (5.9) откладывает выполнение модуля до первого обращения, но не транспилируется и работает только с namespace-импортом.
- **`isolatedDeclarations` включать, только если нужна параллельная генерация `.d.ts`.** Флаг требует явных типов у всех экспортов, кроме тривиальных.

## 5. Стандартная библиотека по версиям `lib`

Каждая строка требует и `lib` не ниже указанного, и поддержки в рантайме.

| Задача | Вместо | Писать | `lib` |
|---|---|---|---|
| Группировка | `_.groupBy`, `reduce` в объект | `Object.groupBy(xs, f)` — все ключи результата опциональны; нестроковый ключ — `Map.groupBy` | `es2024` |
| Сортировка без мутации | `[...xs].sort()` | `xs.toSorted()`, `toReversed()`, `with(i, v)` | `es2023` |
| Операции над множествами | циклы с `has` | `a.union(b)`, `intersection`, `difference`, `isSubsetOf`, `isDisjointFrom` — не мутируют исходные | `es2025` |
| Преобразование итератора | `[...it].map(f)` | `it.map(f).filter(g).take(5)`, `Iterator.from(iterable)`; тип — `IteratorObject`, а не `Iterator` | `es2025` |
| Экранирование для `RegExp` | ручной `replace` | `RegExp.escape(s)` | `es2025` |
| Значение по умолчанию в `Map` | `has` + `get` + `set` | `map.getOrInsert(k, v)`, `getOrInsertComputed(k, f)` | `esnext` |
| Даты и время | `Date` с ручной арифметикой | `Temporal` | `esnext` |
| Освобождение ресурсов | `try/finally` | `using`, `DisposableStack` | `esnext.disposable` |
| Причина ошибки | поле `originalError` | `new Error(msg, { cause })` | `es2022` |
