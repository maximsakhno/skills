# Сборка, окружение и деплой SPA на Vite 8

Читать при правке `vite.config.ts`, `.env*`, `tsconfig*.json`, `eslint.config.js`, конфига nginx и CI, при добавлении маршрута, ассета или тяжёлой зависимости. Главное: Vite только транспилирует и собирает, поэтому типы и линтер проверяются отдельно; всё из `import.meta.env` вшивается в бандл и видно любому пользователю; один `index.html` без кэша и fallback на него — условие рабочего деплоя.

## 1. Переменные окружения и режимы

- **Класть в `VITE_*` только то, что не жалко показать любому пользователю.** Значения вшиваются в JS-бандл при сборке и читаются в DevTools, а префикс защищает лишь от случайной утечки. Токены, ключи и пароли живут на бэкенде; токен пользователя приходит в рантайме после логина. Плохо: `VITE_RPC_TOKEN=...` → хорошо: `VITE_RPC_URL=wss://api.example.com/rpc`. `envPrefix` не делать пустым или общим: он не пускает в клиент переменные вроде `DB_PASSWORD`.
- **Читать `import.meta.env` в одном модуле конфигурации и там же приводить типы.** Все значения — строки: `VITE_ENABLE_GRAPH_EDITOR=false` даёт `"false"`, и `if (import.meta.env.VITE_ENABLE_GRAPH_EDITOR)` истинно. Компоненты импортируют готовый `config.enableGraphEditor: boolean`. Плохо: `if (import.meta.env.VITE_ENABLE_GRAPH_EDITOR)` → хорошо: `enableGraphEditor: import.meta.env.VITE_ENABLE_GRAPH_EDITOR === 'true'`.
- **Объявлять свои переменные в `vite-env.d.ts` и включать `strictImportMetaEnv`.** Тогда опечатка в имени — ошибка типов, а не `undefined` в проде. В файле не должно быть `import`: он станет модулем, и расширение интерфейсов молча перестанет работать.
  ```ts
  interface ViteTypeOptions { strictImportMetaEnv: unknown }
  interface ImportMetaEnv { readonly VITE_RPC_URL: string }
  interface ImportMeta { readonly env: ImportMetaEnv }
  ```
- **Обращаться к переменным только литерально.** Замена при сборке статическая: `import.meta.env.VITE_RPC_URL` подставится, а `import.meta.env['VITE_RPC_URL']` — нет.
- **Ветвить отладочный код через `import.meta.env.DEV` или `PROD`, а не через `MODE`.** Блок `if (import.meta.env.DEV)` вырезается из production-сборки. `MODE` — имя режима (`staging`) и выбор `.env.[mode]`, а `DEV`/`PROD` зависят от `NODE_ENV`: `vite build --mode staging` даёт `MODE="staging"` и `PROD=true`.
- **Заводить стенды режимами, а не флагами в коде.** `vite build --mode staging` читает `.env.staging` поверх `.env`. Приоритет: переменные процесса > `.env.[mode].local` > `.env.[mode]` > `.env.local` > `.env`. `*.local` — в `.gitignore`. После правки `.env` перезапускать dev-сервер. `$` в значениях экранировать как `\$`: Vite раскрывает `$VAR`, и `pa$word` превратится в `pa`.
- **Грузить конфиг в рантайме, если один `dist` должен работать на нескольких стендах.** Env фиксируется при сборке, сменой переменных на сервере собранный бандл не перенастроить. Такой конфиг кладут в `public/config.json` и читают до монтирования приложения.

## 2. TypeScript, алиасы и проверка типов

- **Проверять типы отдельной командой: `tsc --noEmit && vite build`.** Vite транспилирует `.ts`/`.tsx` через Oxc без проверки типов, и сборка с ошибками типов пройдёт. В dev — `tsc --noEmit --watch` в соседнем процессе или vite-plugin-checker. ESLint тоже держать вне конвейера Vite.
- **Ставить `"isolatedModules": true` и не писать `const enum` и декораторы.** Oxc транспилирует каждый файл отдельно, без информации о типах: `const enum` он не понижает, декораторы требуют Babel- или SWC-плагина. Флаг заставляет `tsc` ругаться на такие конструкции до сборки.
- **Подключать `vite/client` через `compilerOptions.types`, а не `/// <reference>`.** Он даёт типы импортов ассетов, `import.meta.env` и `import.meta.hot`. Хорошо: `"types": ["vite/client"]`, а в конфиге тестов ещё и типы Vitest.
- **Не настраивать целевые браузеры через `target` в `tsconfig.json`.** Vite его игнорирует. Браузеры для сборки задаёт `build.target`, по умолчанию в Vite 8 это Chrome/Edge 111, Firefox 114, Safari 16.4. Полифилы Vite не добавляет, только понижает синтаксис: новый API стандартной библиотеки должен быть в этих браузерах.
- **Держать один алиас `@/*` → `./src/*`, объявленный и для TypeScript, и для Vite.** shadcn CLI генерирует импорты вида `@/components/ui/button` и читает алиас из `tsconfig.json`, а Vite сам `paths` не видит. Писать `paths` без устаревшего `baseUrl` и дублировать в `resolve.alias`: чтение `paths` через `resolve.tsconfigPaths: true` стоит производительности. Набор `@components`, `@hooks` не заводить. Плохо: `'../../../components/ui/dialog'` → хорошо: `'@/components/ui/dialog'`.
  ```ts
  resolve: { alias: { '@': fileURLToPath(new URL('./src', import.meta.url)) } }
  ```
- **Писать регистр в путях импорта точно как у файла.** На macOS и Windows `./NodeCard` найдёт `node-card.tsx`, а сборка в CI на Linux упадёт с `ENOENT`; в dev неверный регистр ломает HMR.

## 3. Ассеты и импорты

- **Импортировать ассеты из кода, а не класть их в `public/`.** Импорт даёт хэш в имени и вечный кэш, проверку существования при сборке, учёт `base` и инлайн мелких файлов. Плохо: `<img src="/empty-graph.svg">` из `public/` → хорошо: `import emptyGraphUrl from './empty-graph.svg'` и `<img src={emptyGraphUrl} alt="" />`. В `public/` — только то, что нигде не импортируется или должно сохранить имя: `favicon.ico`, `robots.txt`, рантайм-конфиг.
- **Выбирать суффикс импорта по задаче.** `?url` — URL файла не из списка ассетов (worklet, wasm), `?raw` — содержимое строкой, `?worker` — веб-воркер, `?inline` — CSS строкой без вставки в страницу. Default-импорт CSS как строки убран ещё в Vite 5.
- **Не превращать свои SVG в компоненты без нужды.** Импорт SVG как URL дешевле: трансформация в компонент замедляет dev-сервер. Компонент оправдан, когда иконке нужен `currentColor`; тогда тип `declare module '*.svg'` — в отдельном `.d.ts`, подключённом до `vite/client`. Иконки lucide-react из shadcn/ui — уже компоненты, к ним правило не относится.
- **Строить динамические пути литеральным шаблоном.** Vite анализирует только шаблон в самом выражении. Плохо: `new URL(iconPath, import.meta.url)` → хорошо: ``new URL(`./node-icons/${kind}.svg`, import.meta.url)``. Для `import()` с переменной путь начинается с `./` или `../`, кончается расширением, а переменная — одно имя файла: ``import(`./locales/${lang}.json`)``. Для набора модулей вместо ручного списка — `import.meta.glob('./node-types/*.tsx')` с литеральными аргументами.
- **Импортировать из файла напрямую, а не через barrel `index.ts` с `export *`.** Barrel заставляет dev-сервер загрузить и преобразовать все реэкспортируемые файлы и мешает tree shaking. Плохо: `import { formatDuration } from '@/lib'` → хорошо: `import { formatDuration } from '@/lib/format-duration'`.
- **Не тянуть Node-модули в клиентский код.** Vite не полифилит `fs`, `path`, `crypto` из Node, а выносит их с предупреждением `Module "fs" has been externalized`, и код падает в браузере. Если так делает библиотека для браузера — искать другую версию или замену.

## 4. Ленивые маршруты и чанки

- **Делить бандл по маршрутам и не дробить мельче без причины.** Ленивый маршрут грузит только свой код, а слишком мелкие чанки добавляют запросы. Отдельный `import()` внутри маршрута — для тяжёлой редкой части: редактора графа на React Flow, диалога экспорта. Общие чанки Vite подгружает параллельно сам, каскада не будет.
- **Объявлять `lazy` на верхнем уровне модуля и ставить рядом Suspense и Error Boundary.** `lazy` внутри компонента сбрасывает state на каждом рендере, а ошибка загрузки модуля уходит в ближайшую границу ошибок.
  ```tsx
  const GraphEditorPage = lazy(() => import('./graph-editor-page'));
  ```
- **Перезагружать страницу на `vite:preloadError`.** После деплоя старые чанки удаляются, и у пользователя с открытой вкладкой падает `Failed to fetch dynamically imported module`. Хорошо: `window.addEventListener('vite:preloadError', () => window.location.reload())` в точке входа. Надёжнее ещё и держать чанки прошлого деплоя какое-то время.
- **Настраивать ручное разбиение через `build.rolldownOptions.output.codeSplitting`, а не `manualChunks`.** В Vite 8 объектная форма `manualChunks` удалена, функциональная устарела. Ручные группы заводить только по замеру размера чанков.

## 5. Деплой статики за nginx

- **Задавать `base`, если дашборд живёт не в корне домена.** Для `https://host/dashboard/` — `base: '/dashboard/'`: Vite перепишет пути к ассетам в JS, CSS и HTML. В своём коде URL склеивать через `import.meta.env.BASE_URL` и передавать его роутеру как basename.
- **Отдавать `index.html` на все пути маршрутов и с `Cache-Control: no-cache`, а хэшированные ассеты — с вечным кэшем.** SPA-роутер обрабатывает `/graphs/42` на клиенте, файла с таким путём на сервере нет. HTML из кэша ссылается на удалённые чанки, и тогда не помогает даже перезагрузка. Отсутствующий файл в `/assets/` должен давать 404, а не `index.html`: иначе вместо понятной ошибки будет «неверный MIME-тип».
  ```nginx
  location /assets/ {
    add_header Cache-Control "public, max-age=31536000, immutable";
    try_files $uri =404;
  }
  location / {
    add_header Cache-Control "no-cache";
    try_files $uri $uri/ /index.html;
  }
  ```
- **Разрешать `data:` в CSP для `img-src` и `font-src` или выключить инлайн через `build.assetsInlineLimit: 0`.** Vite встраивает мелкие ассеты как data URI. В `script-src` `data:` не разрешать никогда.
- **Проверять сборку через `vite build && vite preview`, но не раздавать прод через `vite preview`.** `dist/index.html`, открытый по `file://`, ломается на CORS. На этой же сборке, а не в dev, мерить производительность: без DevTools-расширений и с CPU throttling.

## 6. Dev-сервер и переход на Vite 8

- **Держать список плагинов коротким.** Многое, ради чего ставят Rollup-плагины, Vite умеет сам. Медленный `transform`-хук создаёт водопад запросов; искать его через `vite --debug plugin-transform`, vite-plugin-inspect или `vite --profile`. Плагин только для сборки — с `apply: 'build'`. Тяжёлые частые модули прогревать через `server.warmup.clientFiles`.
- **Предпочитать CSS препроцессорам.** Tailwind 4 и вложенность в CSS дают меньше работы на файл; если Sass неизбежен — `sass-embedded`.
- **Разрывать циклические импорты, если HMR перезагружает страницу целиком.** Путь цикла показывает `vite --debug hmr`.
- **Сбрасывать кэш предбандлинга через `vite --force` после `npm link` и ручных правок в `node_modules`.** Кэш следит за lock-файлом, патчами и конфигом, но не за `link`. Галочку «Disable cache» в DevTools при работе с dev-сервером не включать: перезагрузки сильно замедляются.
- **Писать конфиг сразу с именами Vite 8.** Сборку и предбандлинг делает Rolldown, транспиляцию и минификацию — Oxc, CSS минифицирует Lightning CSS; esbuild больше не зависимость. Старые имена пока работают, но устарели.

  | Устаревшее | Vite 8 |
  |---|---|
  | `build.rollupOptions` | `build.rolldownOptions` |
  | `esbuild` | `oxc` |
  | `optimizeDeps.esbuildOptions` | `optimizeDeps.rolldownOptions` |
  | `output.manualChunks` | `output.codeSplitting` |

- **Проверять default-импорты CommonJS-пакетов после обновления.** Интероп стал единым, и default-импорт может вернуть весь `module.exports` вместо `.default`. Симптом — `Element type is invalid... got: object` или `x is not a function`. `legacy.inconsistentCjsInterop: true` — только временный откат.

## 7. Линтеры, форматирование, компилятор и CI

- **Подключать `eslint-plugin-react-hooks@latest` с пресетом `recommended` в flat config, а не `eslint-plugin-react-compiler`.** С v6 он содержит правила на основе компилятора (`set-state-in-render`, `set-state-in-effect`, `refs`), а отдельный плагин компилятора удалён. Конфиг — `eslint.config.js` с `reactHooks.configs.flat.recommended`, а не `.eslintrc.*`. Правила react-hooks не подавлять, включая `exhaustive-deps`: нарушение чинить в коде.
- **Закреплять соглашения проекта правилами линтера, а не договорённостью.** Направление импортов между слоями — `import/no-restricted-paths`, именование файлов — `eslint-plugin-check-file`. shadcn/ui создаёт файлы в kebab-case (`dropdown-menu.tsx`), компоненты внутри — PascalCase.
- **Фиксировать точную версию `babel-plugin-react-compiler`, если нет хороших e2e-тестов.** Новая версия может мемоизировать иначе, и эффект, зависящий от мемоизированного значения, сработает чаще или реже. Плохо: `"^1.0.0"` → хорошо: `"1.0.0"`.
- **Оставлять `panicThreshold: 'none'` в production.** Компонент с ошибкой компиляции тогда собирается без оптимизаций, а не роняет сборку. `'critical_errors'` и `logger` включать временно в dev, чтобы найти пропущенные компоненты; скомпилированный компонент в React DevTools помечен бейджем Memo ✨.
- **Гонять в CI тесты, линтер, `prettier --check` и `tsc --noEmit`, а деплоить только после них.** Pre-commit с lint-staged ускоряет обратную связь, но обходится, поэтому CI обязателен. Деплой — из пайплайна, с `needs` на задачи проверок; токены деплоя — в секретах CI.
