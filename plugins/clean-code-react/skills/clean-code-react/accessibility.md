# Доступный интерфейс дашборда на React

Читать, когда пишешь или ревьюишь разметку экрана, интерактивный элемент, форму, таблицу, диалог или уведомление. Общие правила доступности лежат в скилле clean-code-html-css: семантика — в его `SKILL.md`, фокус, ARIA, виджеты, движение и контраст — в `accessibility.md`, поля и ошибки — в `forms.md`. Здесь — их форма в React, shadcn/ui, Tailwind, React Hook Form, rjsf и React Flow. Главное: примитивы shadcn дают клавиатуру и фокус, а имена, заголовки и объявления остаются на тебе.

## 1. Маршрут: заголовок, `<title>` и фокус

- **Рендерить `<title>` прямо в компоненте маршрута.** React 19 поднимает его в `<head>`, эффект с `document.title` не нужен. Порядок — от частного к общему: `Прогон #42 – Запуски – Панель`, `2 ошибки – Новый пайплайн – Панель`.
- **После клиентской навигации переводить фокус на `h1` маршрута.** Без этого скринридер остаётся на ссылке, которая уже исчезла. Цель — `h1` с `tabIndex={-1}`, не пустой `div`. Live-регион вместе с переносом фокуса даёт двойное объявление, поэтому выбирать одно — фокус. Перенос фокуса — синхронизация с DOM, для неё эффект уместен:

  ```tsx
  function PageHeading({ children }: { children: string }) {
    const { pathname } = useLocation();
    const headingRef = useRef<HTMLHeadingElement>(null);
    useEffect(() => headingRef.current?.focus(), [pathname]);
    return <h1 ref={headingRef} tabIndex={-1}>{children}</h1>;
  }
  ```

- **Ставить настоящий заголовок в карточку-раздел.** `CardTitle` в shadcn рендерит `div`: если карточка — раздел страницы, внутри нужен `h2`. Плитки и панели дашборда — `h2` под `h1` маршрута.
- **Проверять `aria-current="page"` у `NavLink`, а не дублировать его.** Роутер обычно ставит атрибут сам. Стиль вешать на атрибут: `aria-[current=page]:font-semibold`, и не только цветом.
- **Возвращать роль списку, у которого Preflight снял маркеры.** Preflight Tailwind обнуляет `list-style`, и VoiceOver перестаёт объявлять `ul` списком. Вне `nav` добавлять `role="list"`.

## 2. Ссылки, кнопки и имена в JSX

- **Делать переход `<Link to>` роутера, а ссылку в виде кнопки — ссылкой со стилем кнопки.** `<Link to="/runs/new" className={buttonVariants()}>Новый запуск</Link>`, а не `<Button onClick={() => navigate("/runs/new")}>`. Подстановку через `asChild` и `render` — `styling.md`, раздел 2.
- **Называть иконочную кнопку и прятать иконку.** `<Button size="icon" aria-label="Удалить узел"><Trash2 aria-hidden /></Button>`. `Tooltip` имени не даёт и на таче не открывается, поэтому `aria-label` нужен и с ним.
- **Делать имя обязательным пропом своего компонента.** У иконочной кнопки, канваса графа, диаграммы — `label: string` без `?`, тогда тайпчекер не пропустит безымянный элемент.
- **Передавать состояние явным булевым с первого рендера.** `aria-expanded={isOpen}` на кнопке, а не `aria-expanded={isOpen || undefined}`: без атрибута кнопка считается ничего не раскрывающей. Шеврон поворачивать вариантом по атрибуту, `aria-expanded:rotate-180`, а не отдельным стейтом. Настройка вкл/выкл — `Switch`, флаг в форме с отправкой — `Checkbox`.
- **Делать имена кнопок в строках уникальными через `useId`.** `<Button id={buttonId} aria-labelledby={`${buttonId} ${nameId}`}>Открыть</Button>` звучит «Открыть ingest-daily». Или видимое «Открыть» плюс `<span className="sr-only"> ingest-daily</span>`.

## 3. Фокус, скрытие и hover в Tailwind

- **Рисовать фокус вариантом `focus-visible:`, а убирать контур — `outline-hidden`.** В Tailwind 4 `outline-none` убирает контур и в режиме forced colors, где кольцо из `box-shadow` не видно.
- **Не переставлять интерактивное классами раскладки.** `order-*`, `flex-row-reverse`, `grid-flow-dense`, явные позиции в grid меняют вид, а Tab идёт по DOM. Нужен другой порядок — менять его в JSX.
- **Скрывать классом, который подходит адресату.** `sr-only` прячет от глаз, `hidden` и `invisible` — от всех. `opacity-0` и `translate-*` оставляют элемент в обходе по Tab: свёрнутую панель прятать `invisible` или `hidden`. Skip link — `<a href="#main" className="sr-only focus:not-sr-only">К содержимому</a>`.
- **Не прятать действия за `group-hover:`.** `invisible group-hover:visible` недоступен с клавиатуры, а в Tailwind 4 `hover:` не срабатывает на таче. Хорошо: показывать всегда или добавить `group-focus-within:visible pointer-coarse:visible`.
- **Определять выход фокуса из поддерева через `relatedTarget`.** В React `onFocus` и `onBlur` всплывают: `onBlur={(e) => { if (!e.currentTarget.contains(e.relatedTarget)) close(); }}`. Клавиши слушать в `onKeyDown`, а не в устаревшем `onKeyPress`.
- **Ставить `inert` булевым пропом.** В React 19 `inert` — обычный булев атрибут: `<main inert={isOverlayOpen}>`, без строки `""` и без ловушки Tab.

## 4. Что делают примитивы shadcn и чего не делают

- **Брать примитив, а не писать виджет с нуля.** Меню, комбобокс, диалог, вкладки, поповер требуют ролей, клавиатуры и управления фокусом. Если своего виджета не избежать, логику и клавиатуру держать в headless-хуке, а разметку — в тонком компоненте; поведение сверять с карточками в `accessibility.md` скилла clean-code-html-css, раздел 9.
- **Не дублировать то, что примитив уже делает.** Base UI и Radix сами ставят роли, `aria-expanded` и `aria-controls` на триггер, обрабатывают стрелки и Escape, переводят фокус в открытый диалог и возвращают на триггер, выключают фон. Плохо: свой `onKeyDown` для Escape, ручная ловушка Tab, `aria-expanded` на `DialogTrigger`.
- **Давать имена, которые примитив не придумает.** У каждого `DialogContent` — `DialogTitle`, даже если визуально заголовок не нужен (тогда `className="sr-only"`), и `DialogDescription`, если есть пояснение. `RadioGroup` получает `aria-labelledby` на подпись группы, `SelectTrigger` — `id` для `FieldLabel htmlFor`, иконочный триггер меню — `aria-label`. Аккордеон shadcn кладёт кнопку внутрь заголовка — уровень заголовка выбирать по outline страницы.
- **Возвращать фокус вручную, если триггер исчез.** Диалог удаления, открытый из меню строки, возвращает фокус на триггер, но строки уже нет, и фокус падает на `body`. Указывать цель: в Base UI — `finalFocus={tableHeadingRef}` на попапе, в Radix — `onCloseAutoFocus={(e) => { e.preventDefault(); tableHeadingRef.current?.focus(); }}`. Начальную цель меняют так же (`initialFocus`, `onOpenAutoFocus`).
- **Не путать `DropdownMenu` с навигацией.** `DropdownMenu` — роль `menu`, список действий над объектом: «Переименовать», «Удалить». Разделы сайдбара — ссылки в `nav` + `ul`, без `role="menu"`.

## 5. Формы на React Hook Form, shadcn и rjsf

Что писать в подписях, подсказках и ошибках и как их показывать — `forms.md` скилла clean-code-html-css. Здесь — как это собрать.

- **Связывать метку с полем через `htmlFor` и `id` от одного `useId()` на компонент.** Связь явная, а не вложением; `id` не строить от индекса.
- **Ставить `aria-invalid` и `aria-describedby` на контрол самому.** `Field` из shadcn отвечает за раскладку и стиль (`data-invalid`), но не за атрибуты:

  ```tsx
  const id = useId();
  const errorId = `${id}-error`;
  <Field data-invalid={fieldState.invalid}>
    <FieldLabel htmlFor={id}>Имя пайплайна</FieldLabel>
    <Input
      {...field}
      id={id}
      aria-invalid={fieldState.invalid}
      aria-describedby={fieldState.invalid ? `${id}-hint ${errorId}` : `${id}-hint`}
    />
    <FieldDescription id={`${id}-hint`}>Латиница и дефис, до 40 символов</FieldDescription>
    {fieldState.invalid && <FieldError id={errorId} errors={[fieldState.error]} />}
  </Field>
  ```

- **Выключать нативные пузыри валидации.** На рукописной форме — `<form noValidate>`, в rjsf — `noHtml5Validate`. Правила и так в схеме Zod или JSON Schema.
- **После неудачной отправки вести пользователя к ошибке средствами формы.** React Hook Form сам фокусирует первое ошибочное поле, если контрол получил `ref={field.ref}`: для `Select`, `Checkbox` и других не-`Input` контролов в `Controller` передавать его явно. В rjsf включать `focusOnFirstError`. Ошибки сервера из JSON-RPC раскладывать по полям через `setError(name, { message }, { shouldFocus: true })`, а запрос помечать `meta`, которая отключает глобальный тост. Сводку перед формой с переносом фокуса на неё делать в длинной форме с несколькими ошибками. Переопределяет правило «Ставить сводку в начало `<main>`, над `<h1>`, и переносить на неё фокус после неудачной отправки» из `forms.md` скилла clean-code-html-css: в коротких формах и диалогах дашборда фокус идёт на первое ошибочное поле.
- **Не отключать кнопку отправки по невалидности.** Плохо: `<Button type="submit" disabled={!formState.isValid}>` → хорошо: кнопка активна всегда, проверка по отправке.
- **Группировать радио и чекбоксы в `FieldSet` > `FieldLegend` + `FieldGroup`.** Это `fieldset` и `legend` в обёртке shadcn.
- **Давать кнопкам массивов `type="button"` и имя с номером.** В своих шаблонах массивов rjsf «Добавить» и «Удалить» не отправляют форму; кнопке удаления — `aria-label={`Удалить адрес ${index + 1}`}`.
- **В шаблонах rjsf сохранять связи, которые строит rjsf.** В `FieldTemplate` писать `<label htmlFor={id}>`, а id подсказок брать из `descriptionId(fieldPathId)`, `helpId`, `titleId`, чтобы `aria-describedby` темы не ломался. Объекты и массивы rjsf рендерит через `fieldset`/`legend` — свой шаблон их сохраняет. `label: false` в uiSchema убирает видимую метку, и тогда виджет обязан дать `aria-label`.

## 6. Таблицы, фильтры и объявления

- **Оборачивать широкую таблицу в фокусируемый регион в `table.tsx`.** Контейнер прокрутки shadcn — твой код: `<div role="region" aria-labelledby={captionId} tabIndex={0} className="overflow-x-auto">`. Имя таблицы — `TableCaption` или `aria-labelledby` на заголовок над ней.
- **Вести из строки ссылкой в ячейке-заголовке, а не `onClick` на `<tr>`.** `<TableHead scope="row"><Link to={`/runs/${run.id}`}>{run.name}</Link></TableHead>`. Карточку-ссылку растягивать псевдоэлементом ссылки: `after:absolute after:inset-0` у ссылки и `relative` у карточки, а не оборачивать её в `<a>` целиком.
- **Сортировать столбец кнопкой внутри `th` и стилизовать по `aria-sort`.** `aria-sort` ставить на `th` отсортированного столбца, стрелку прятать `aria-hidden` и поворачивать вариантом `group-aria-[sort=descending]:rotate-180`. Смену `aria-sort` скринридер не объявляет: писать «Сортировка по дате, по убыванию» в live-регион.
- **Держать live-регион смонтированным с первого рендера и менять только текст.** `<p role="status" className="sr-only">{announcement}</p>` — в JSX всегда, даже когда `announcement` пуст. Число результатов после фильтра — туда же: «Показано 12 из 340».
- **Не дублировать объявления тостом.** `Toaster` из sonner сам является live-регионом. Тост — для результата фоновых действий: мутация завершилась, соединение упало. Ошибку поля, уже показанную под ним и получившую фокус, тостом не повторять.

## 7. Граф и движение

- **Анимировать через `motion-safe:`, а в JS проверять `matchMedia`.** `motion-safe:transition motion-safe:hover:-translate-y-0.5`. В JS читать `matchMedia('(prefers-reduced-motion: reduce)')` и при `matches` передавать `fitView({ duration: 0 })` и зуму графа.
- **Оставлять граф React Flow доступным с клавиатуры.** Не выключать `nodesFocusable` и `edgesFocusable`, тексты для скринридера переводить через `ariaLabelConfig`, перед канвасом ставить skip link «Пропустить граф», `ariaRole: 'button'` не давать узлу с кнопками и полями внутри. Подробности — в `react-flow.md`.

## 8. Проверка

- **Гонять axe-core в компонентных тестах через `vitest-axe`.** Он ловит пустые имена, битые id-связи и неверные роли. «0 нарушений» — нижняя планка, а не доказательство доступности. axe не тянуть в прод-бандл.
- **Читать провал `getByRole` как барьер, а не как неудобный тест.** Если кнопку не находит `getByRole('button', { name: 'Удалить узел' })`, её не найдёт и скринридер: чинить разметку, а не переходить на `getByTestId`.
- **При ревью искать в диффе подозрительные паттерны.** `onClick` на `div`, `span`, `tr`, `li`; `role="button"` и `role="menuitem"` вне меню; `<a>` без `href`; `tabIndex` больше нуля; `outline-none` без замены; `aria-hidden` на фокусируемом; `disabled={!isValid}`; `CardTitle` вместо заголовка раздела.
