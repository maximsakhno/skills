# Компоненты shadcn/ui и стили на Tailwind CSS 4

Читать перед тем, как добавлять или править компонент shadcn/ui, писать классы Tailwind, менять тему или CSS проекта. Главное: компоненты shadcn — свой код, который правят на месте; цвета берутся из семантических токенов; имена классов пишутся целиком, а состояния выражаются вариантами Tailwind, а не условиями в JSX. Рукописные формы на компонентах shadcn описаны в rjsf.md. Общие правила CSS — каскад, раскладка, шкалы, цвет, типографика, тёмная тема — лежат в скилле clean-code-html-css (`SKILL.md`, `layout.md`, `visual.md`); здесь — их форма в Tailwind и shadcn.

## 1. Компоненты shadcn как свой код

- **Добавлять компоненты через CLI и импортировать их из своего ui-слоя, а не из примитива.** `npx shadcn@latest add dialog` кладёт исходник в `components/ui`. Импорт оттуда одинаков для Base UI и Radix, поэтому страницы не зависят от выбора примитивов. Плохо: `import { Dialog } from "@base-ui/react"` на странице → хорошо: `import { Dialog, DialogContent, DialogTrigger } from "@/components/ui/dialog"`.
- **Менять вид и поведение правкой файла в `components/ui`, а не обёрткой и не перебиванием стилей.** Новый вариант кнопки добавляют прямо в `button.tsx`. Обёртка ради стиля и `!important` поверх компонента — та проблема, от которой shadcn уходит. Компонент shadcn уже и есть обёртка над примитивом, второй слой поверх него не нужен.
- **Перед композицией незнакомого компонента получать его документацию для базы проекта.** `npx shadcn@latest docs card` показывает API, примеры и дерево вложенности, `npx shadcn@latest info` — базу, CSS-переменные и установленные компоненты. Чаще всего ошибаются в пропущенной обёртке и неверной вложенности: `Card` → `CardHeader` (`CardTitle`, `CardDescription`, `CardAction`), `CardContent`, `CardFooter`.
- **Смотреть дифф перед перезаписью и возвращать свои правки.** `add button --diff` или `--dry-run` показывают, что запишет CLI. `--overwrite`, `add --all --overwrite` и `apply --preset` затирают локальные изменения, поэтому порядок такой: коммит, перезапись, ревью диффа, возврат своих правок. Сменить только тему и шрифты, не трогая компоненты: `apply --preset X --only theme,font`.
- **Не менять в `components.json` поля `style`, `tailwind.baseColor` и `tailwind.cssVariables` после `init`.** Их смена означает переустановку всех компонентов. Для Tailwind 4 `tailwind.config` остаётся пустым, а `aliases` совпадают с `paths` в `tsconfig`.
- **Настраивать Vite под shadcn в четыре шага.** Поставить `tailwindcss` и `@tailwindcss/vite` и добавить плагин `tailwindcss()`. Свести `src/index.css` к `@import "tailwindcss";`. Прописать алиас `@/*` → `./src/*` в `tsconfig.json`, `tsconfig.app.json` и в `resolve.alias` конфига Vite. Затем выполнить `npx shadcn@latest init`.
- **Брать готовые компоненты вместо самописных flex-обёрток.** Пустое состояние — `Empty` (`EmptyMedia`, `EmptyTitle`, `EmptyDescription`, `EmptyContent`). Строки списка — `Item` и `ItemGroup`. Иконка или кнопка в поле — `InputGroup` с `InputGroupAddon`. Split-кнопка — `ButtonGroup`. Загрузка — `Spinner`, сочетание клавиш — `Kbd`. Плохо: `<div className="flex flex-col items-center py-12 text-sm text-gray-500">Нет запусков</div>` → хорошо: `<Empty><EmptyTitle>Нет запусков</EmptyTitle><EmptyDescription>Запустите пайплайн, и он появится здесь</EmptyDescription></Empty>`.
- **Показывать уведомления через `sonner`, а не через устаревший компонент `toast` с `useToast`.** В проекте один `<Toaster />` у корня и вызовы `toast.error(…)`, без своего стора уведомлений.

## 2. Выбор примитивов: Base UI, Radix, React Aria

- **Новый проект начинать на Base UI, работающий оставлять на его базе.** `init` по умолчанию выбирает Base UI. Radix не устарел и получает обновления, поэтому мигрировать рабочий проект ради смены базы не нужно. React Aria подключается флагом `--base aria`. В скриптах и CI базу указывать явно (`-b base`, `-b radix`): неинтерактивный `init` молча выберет Base UI.
- **Подставлять свой элемент в компонент тем способом, который даёт база.** В Radix — `asChild`, в Base UI — проп `render`. Ссылка, которая выглядит как кнопка, должна остаться элементом `<a>`. Плохо: `<Button onClick={() => navigate("/runs")}>Запуски</Button>` → хорошо: `<Button asChild><Link to="/runs">Запуски</Link></Button>` в Radix или `<Button render={<Link to="/runs" />} nativeButton={false}>Запуски</Button>` в Base UI.
- **Мигрировать с Radix на Base UI по одному компоненту вместе с его использованиями.** Механические замены (`asChild` → `render`) делать везде, а различия в поведении помечать для ручной проверки, не исправляя молча. Обе библиотеки уживаются в одном проекте. Кодмод не годится: он ломает компоненты, которые правили.
- **В Radix-проекте импортировать примитивы из единого пакета `radix-ui`.** Плохо: `import * as DialogPrimitive from "@radix-ui/react-dialog"` → хорошо: `import { Dialog as DialogPrimitive } from "radix-ui"`. `npx shadcn@latest migrate radix` переписывает импорты; запускать его снова после добавления компонентов и с путём для своих компонентов вне `ui`.
- **Стилизовать открытое и закрытое состояние вариантами `data-open:` и `data-closed:`, а не `data-[state=open]:`.** Эти варианты из `shadcn/tailwind.css` срабатывают и на атрибут Radix `data-state="open"`, и на атрибут Base UI `data-open`, поэтому класс переживает смену базы. Плохо: `data-[state=open]:rotate-180` → хорошо: `data-open:rotate-180`.

## 3. Свои компоненты, варианты и композиция

- **Писать свои ui-компоненты по образцу shadcn для React 19.** Пропсы — `React.ComponentProps<typeof Primitive.X>` или `React.ComponentProps<"div">`, без `forwardRef` и `displayName`: `ref` приходит обычным пропом. На корень ставится `data-slot`, классы объединяются через `cn(base, className)`.
  ```tsx
  function MetricTile({ className, ...props }: React.ComponentProps<"section">) {
    return (
      <section
        data-slot="metric-tile"
        className={cn("bg-card text-card-foreground rounded-lg border p-4", className)}
        {...props}
      />
    );
  }
  ```
- **В ui-компонентах принимать `className`, в доменных — осмысленные пропсы.** Примитив ui-слоя открыт для `className`, конфликты снимает `cn`. Доменный компонент дашборда (`RunStatusBadge`, `NodeCard`) принимает `status` или `variant`, а не произвольные классы с места вызова: так интерфейс не расходится. Плохо: `<RunStatusBadge className="bg-red-100 text-red-700" />` в пяти местах → хорошо: `<RunStatusBadge status="failed" />`.
- **Варианты задавать через `cva` в файле компонента или исчерпывающей картой `Record` по union-типу.** Новое значение union без стиля станет ошибкой типов, а не пустым классом. Стиль `disabled` задавать вариантом `disabled:`, а не пропом.
  ```tsx
  const statusClasses = {
    running: "bg-primary/10 text-primary",
    failed: "bg-destructive/10 text-destructive",
    done: "bg-muted text-muted-foreground",
  } satisfies Record<RunStatus, string>;
  ```
- **Выносить повтор классов в компонент, а не в CSS-класс с `@apply`.** Разметка внутри `map` пишется один раз, повтор в пределах одного файла абстракции не требует. Повтор между файлами — повод для React-компонента. Общий компонент заводить, когда повтор уже виден, а не заранее. Плохо: `.panel { @apply rounded-lg border p-4; }` → хорошо: компонент `Panel`.
- **Писать стили без рантайма: Tailwind-классы и CSS-переменные, без CSS-in-JS.** styled-components и Emotion вычисляют стили на каждом рендере, а часто обновляемый дашборд это чувствует. Стилизованные библиотеки (MUI, AntD) не подключать: подогнать их под тему труднее, чем стилизовать headless-примитив.

## 4. Тема, токены и тёмная тема

- **Красить семантическими токенами, а не цветами палитры.** Токены идут парами: поверхность `x` и текст на ней `x-foreground`. Тёмная тема переопределяет те же токены в `.dark`, и компонент получает её без `dark:`-классов. Плохо: `bg-white text-zinc-900 dark:bg-zinc-950 dark:text-zinc-50` → хорошо: `bg-card text-card-foreground`.
- **Выбирать токен по роли элемента.** `card` — панели и плитки дашборда, `popover` — меню и оверлеи, `muted-foreground` — описания и подписи, `accent` — наведённые и выбранные строки, `destructive` — ошибки и опасные действия, `border`, `input`, `ring` — границы, поля и фокус, `chart-1…5` — серии графиков, `sidebar-*` — всё внутри сайдбара.
- **Добавлять токен парой с foreground и в трёх местах: `:root`, `.dark` и `@theme inline`.** Без `@theme inline` утилиты `bg-warning` не будет.
  ```css
  :root { --warning: oklch(0.84 0.16 84); --warning-foreground: oklch(0.28 0.07 46); }
  .dark { --warning: oklch(0.41 0.11 46); --warning-foreground: oklch(0.99 0.02 95); }
  @theme inline {
    --color-warning: var(--warning);
    --color-warning-foreground: var(--warning-foreground);
  }
  ```
- **Менять скругление только через `--radius`, а плотность — не через `--spacing`.** Шкала `radius-sm … radius-4xl` вычисляется из `--radius`, разовый `rounded-[7px]` её ломает. `--spacing` — множитель для всех `p-*`, `w-*`, `m-*`: после его смены `p-2` перестаёт значить привычный размер. Плотность меняют стилем компонентов.
- **Передавать цвета темы в JS как `var(--…)`.** В Tailwind 4 значение переменной уже содержит функцию цвета. Плохо: `color: "hsl(var(--chart-1))"` → хорошо: `color: "var(--chart-1)"` в конфиге графика. Вычисленное значение читать через `getComputedStyle(document.documentElement).getPropertyValue("--chart-1")`, а хексы темы в JS не дублировать.
- **Делать тёмную тему в Vite классом `dark` на `<html>` и ставить его до первого рендера.** Вариант в CSS: `@custom-variant dark (&:where(.dark, .dark *));` — он срабатывает и на самом `<html>`, и не повышает специфичность. Inline-скрипт в `<head>` файла `index.html` ставит класс до загрузки бандла, иначе светлая тема мигнёт. Ключ `localStorage` в скрипте и в провайдере один и тот же.
  ```html
  <script>
    const theme = localStorage.getItem("ui-theme") ?? "system";
    document.documentElement.classList.toggle("dark", theme === "dark" ||
      (theme === "system" && matchMedia("(prefers-color-scheme: dark)").matches));
  </script>
  ```
- **В `ThemeProvider` подписываться на смену системной темы и создавать контекст с `undefined`.** Шаблон из документации — отправная точка: в режиме `system` он не слушает `change` у `matchMedia`, а его проверка `context === undefined` мертва, потому что контекст создан со значением по умолчанию. Эффект здесь уместен: он синхронизирует DOM с внешней настройкой.
  ```tsx
  useEffect(() => {
    const media = matchMedia("(prefers-color-scheme: dark)");
    const apply = () =>
      document.documentElement.classList.toggle("dark", theme === "dark" || (theme === "system" && media.matches));
    apply();
    if (theme !== "system") return;
    media.addEventListener("change", apply);
    return () => media.removeEventListener("change", apply);
  }, [theme]);
  ```

## 5. Имена классов и cn

- **Склеивать классы через `cn` из пакета `cn`.** `lib/utils.ts` сводится к `export { cn } from "cn"`. `npx shadcn@latest migrate cn` переписывает импорты `clsx` и `tailwind-merge` и удаляет эти пакеты.
- **Ставить внешний `className` последним аргументом `cn` и не писать в атрибут два конфликтующих класса.** Из двух классов одного свойства побеждает тот, что позже в сгенерированном CSS, а не в атрибуте: `class="grid flex"` даст `grid`. Плохо: `` className={`flex ${isGrid ? "grid" : ""}`} `` → хорошо: `className={isGrid ? "grid" : "flex"}` или `cn("flex", isGrid && "grid", className)`.
- **Писать имена классов целиком, не собирать их из кусков.** Tailwind читает исходники как текст и находит только полные имена; собранный класс в CSS не попадёт. Плохо: `` className={`bg-${color}-600 hover:bg-${color}-500`} `` → хорошо: `const colorClasses = { blue: "bg-blue-600 hover:bg-blue-500", red: "bg-red-600 hover:bg-red-500" }` и `className={colorClasses[color]}`.
- **Регистрировать классы, которых нет в исходниках проекта.** Классы из данных перечислять через `@source inline("{hover:,}bg-red-{50,{100..900..100},950}")`. Пакет на Tailwind из `node_modules` подключать через `@source "../node_modules/@rjsf/shadcn"`, лишние каталоги исключать через `@source not "../src/legacy"`. Файлы из `.gitignore` и `node_modules` сами не сканируются.
- **Значение из API передавать CSS-переменной в `style` и утилитой, которая на неё ссылается.** Так сохраняются `hover:` и брейкпоинты. Голый `style` годится для значения без вариантов: ширины из пропа, позиции. Плохо: `style={{ background: disabled ? "#ccc" : color }}` → хорошо: `style={{ "--tag": tag.color }}` и `className="bg-(--tag) disabled:opacity-50"`. Чтобы `style` принимал свои переменные без `as`, один раз расширить тип: `` declare module "react" { interface CSSProperties { [name: `--${string}`]: string | number } } ``.
- **Писать `size-4` вместо `w-4 h-4` и `flex flex-col gap-4` вместо `space-y-4`.** `space-*` и `divide-*` в v4 работают через `> :not(:last-child)` и ломаются со строчными элементами и отступами у детей.

## 6. Tailwind 4: конфигурация в CSS

- **Настраивать Tailwind в CSS, а не в `tailwind.config.js`.** Подключение — `@import "tailwindcss";`, токены — в `@theme`. JS-конфиг сам не подхватывается, `@config` оставлен только для совместимости, `safelist`, `corePlugins` и `separator` не поддерживаются. `postcss-import` и `autoprefixer` с `@tailwindcss/vite` не нужны.
- **В `@theme` объявлять переменные, которым нужны утилиты, остальные — в `:root`.** `--color-mint-500` в `@theme` создаёт `bg-mint-500`, `text-mint-500`, `fill-mint-500` и заодно `var(--color-mint-500)`. `@theme` пишется только на верхнем уровне файла. Пространства: `--color-*`, `--font-*`, `--text-*`, `--spacing`, `--radius-*`, `--shadow-*`, `--breakpoint-*`, `--container-*`, `--animate-*`.
- **Писать `@theme inline`, когда переменная темы ссылается на другую переменную.** Без `inline` `var()` вычисляется на `:root` и не видит переопределений в `.dark`. Поэтому shadcn пишет `@theme inline { --color-background: var(--background); }`.
- **Расширять тему точечно, сбрасывать пространство имён явно.** Добавить — `--font-mono: "JetBrains Mono", monospace;`, переопределить — `--breakpoint-sm: 30rem;`. `--color-*: initial;` перед своими цветами убирает стандартную палитру. `@keyframes` класть в `@theme` рядом с `--animate-*`: тогда кадры попадут в сборку, только если анимацию используют.
- **Объявлять свою утилиту через `@utility`, свой вариант — через `@custom-variant`.** `@layer utilities { .x {} }` в v4 утилиту не создаёт: она не работает с `hover:` и `lg:`. Хорошо: `@utility content-auto { content-visibility: auto; }`, утилита с параметром — `@utility tab-* { tab-size: --value(integer); }`, вариант — `@custom-variant aria-asc (&[aria-sort="ascending"]);`.
- **В своём CSS брать значения темы через переменные и функции v4.** `var(--color-gray-700)`, `--spacing(4)`, `--alpha(var(--color-primary) / 50%)`, в классе — `py-[calc(--spacing(4)-1px)]`. Плохо: `theme(colors.red.500)` → хорошо: `var(--color-red-500)`. В медиазапросе — `theme(--breakpoint-xl)`.
- **Не смешивать Tailwind с CSS-модулями, Sass и Less.** Каждый модуль собирается отдельно и не видит тему без `@reference "../index.css"`; Sass, Less и Stylus v4 не поддерживает. Если модуль неизбежен, писать в нём `var(--color-primary)`, а не `@apply`.
- **Помнить, что Preflight обнуляет стили браузера.** Заголовкам размер и вес задают явно. Списку без маркеров нужен `role="list"`, иначе VoiceOver не объявит его списком. `img` и `svg` получают `display: block`, атрибут `hidden` побеждает `flex`. Сторонний виджет, сломанный обнулением бордеров, чинят точечно: `@layer base { .map-widget * { border-style: none; } }`.

## 7. Состояния, варианты и адаптивность

- **Выражать вариантом состояние, которое знает DOM, а не стейтом и условным классом.** Позиция — `first:`, `last:`, `odd:`. Валидность — `user-invalid:` (только после взаимодействия). Потомок — `has-checked:`, родитель — `group` и `group-hover:`, сосед — `peer` и `peer-invalid:`, атрибут — `aria-expanded:`, `aria-[sort=ascending]:`, `data-active:`. Плохо: `className={i === 0 ? "pt-0" : "py-4"}` → хорошо: `className="py-4 first:pt-0 last:pb-0"`.
- **Ставить `peer` на предыдущего соседа и давать имена вложенным группам.** `peer-*` видит только элементы перед собой: сначала `<input className="peer">`, потом `<p className="invisible peer-invalid:visible">`. Строка таблицы внутри карточки — `group/row` и `group-hover/row:visible`.
- **Стилизовать по атрибутам, которые уже выставил примитив.** Base UI, Radix и React Flow сами ставят `aria-*` и `data-*`; дублировать их своим стейтом ради класса не нужно. Атрибут, по которому стилизуют часто, оформлять вариантом через `@custom-variant`.
- **Не прятать действие за hover.** В v4 `hover:` компилируется в `@media (hover: hover)` и не срабатывает на тач-экранах, а с клавиатуры наведения нет. Плохо: `invisible group-hover:visible` у кнопки «Удалить» → хорошо: `invisible group-hover:visible group-focus-within:visible pointer-coarse:visible`.
- **Учитывать настройки пользователя.** Анимацию включать через `motion-safe:` (`motion-safe:transition motion-safe:hover:-translate-y-0.5`), а не перечислять отмены в `motion-reduce:`. Кольцо фокуса — `focus-visible:`, увеличенные цели для тача — `pointer-coarse:p-4`.
- **Для декора брать `<span aria-hidden="true">`, а не `before:` и `after:`.** Так короче и читается легче; псевдоэлементы — для содержимого, которого не должно быть в DOM. Детей, которых не контролируешь, стилизовать через `*:`.
- **Верстать от узкого экрана: класс без префикса действует везде, `sm:` — от 40rem.** Плохо: `sm:text-center` ради телефона → хорошо: `text-center sm:text-left`. Диапазон — `md:max-xl:flex`, свой брейкпоинт — в `@theme` в rem (`--breakpoint-3xl: 120rem`): смесь единиц ломает порядок правил.
- **Подстраивать виджеты дашборда под ширину ячейки через container queries, а не под вьюпорт.** `@container` на ячейке сетки и `@md:flex-row` внутри: плитка одинаково выглядит в сайдбаре и в основной колонке. Вложенные контейнеры различать именами: `@container/main` и `@sm/main:`.

## 8. Миграция с Tailwind 3 и устаревшие имена

- **Обновлять через `npx @tailwindcss/upgrade` в отдельной ветке, затем читать дифф и проверять в браузере.** Нужен Node 20+. v4 работает в Safari 16.4+, Chrome 111+ и Firefox 128+; если целевые браузеры старше, проект остаётся на 3.4. `@tailwind base; @tailwind components; @tailwind utilities;` заменяется на `@import "tailwindcss";`.
- **Проверять переименованные утилиты: старое имя осталось, но значит другое.** `shadow-sm` → `shadow-xs`, `shadow` → `shadow-sm`, `rounded` → `rounded-sm`, `blur` → `blur-sm`, `ring` → `ring-3`, `outline-none` → `outline-hidden` (новый `outline-none` убирает контур и в режиме forced colors). Также `bg-opacity-50` → `bg-black/50`, `bg-[--x]` → `bg-(--x)`, `bg-gradient-to-r` → `bg-linear-to-r`, `!flex` → `flex!`, `first:*:pt-0` → `*:first:pt-0`: варианты теперь применяются слева направо.
- **Указывать цвет у `border`, `divide` и `ring`.** По умолчанию они теперь `currentColor`. В shadcn это решает `@layer base { * { @apply border-border outline-ring/50; } }`.
- **Задавать цвет `outline` без условия и сбрасывать трансформации по отдельности.** `transition` теперь анимирует и `outline-color`. Плохо: `transition hover:outline-2 hover:outline-cyan-500` → хорошо: `outline-cyan-500 transition hover:outline-2`. `transform-none` не сбрасывает `scale-*`, нужен `scale-none`; вместо `transition-[opacity,transform]` — `transition-[opacity,scale]`.
- **Переводя тему shadcn на v4, вынести переменные из `@layer base` и перенести функцию цвета в их значения.** `:root` и `.dark` выходят из `@layer base`, значения записываются целиком (`oklch(…)` или `hsl(…)`), `@theme` становится `@theme inline` без `hsl()` внутри. `tailwindcss-animate` заменяется на `@import "tw-animate-css";`.
