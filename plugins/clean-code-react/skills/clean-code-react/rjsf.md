# Формы по JSON Schema: react-jsonschema-form 6 с темой shadcn

Читать перед тем, как писать, править или ревьюить форму на `@rjsf/*`, и перед выбором между формой по схеме и рукописной формой. Главное: RJSF — для схем, которые приходят с сервера; данные формы живут в форме, а не в копиях; ошибки сервера идут в `extraErrors`; всё, что уходит в `<Form>` (схема, uiSchema, виджеты, валидатор), держит стабильную ссылку.

## 1. Когда RJSF, а когда рукописная форма

- **Брать RJSF, только если структуру формы задаёт сервер.** RJSF строит форму «вслепую» по чужой схеме: настройки узла графа, параметры плагина, конфиг, описанный бэкендом. Если поля известны при компиляции, писать рукописную форму на React Hook Form + Zod: она типобезопасна, без uiSchema и без ловушек слияния default. Плохо: JSON Schema в коде фронтенда ради формы логина → хорошо: `z.object({ email: z.email(), password: z.string().min(8) })` и `useForm`.
- **Рукописную форму собирать из компонентов Field shadcn и валидировать схемой Zod.** `Field` > `FieldLabel htmlFor={id}` + контрол с тем же `id` + `FieldDescription` + `FieldError`, группы — `FieldSet` > `FieldLegend` + `FieldGroup`. `useForm<z.infer<typeof schema>>({ resolver: zodResolver(schema), defaultValues })` с `defaultValues` для каждого поля, контролы shadcn — через `<Controller render={({ field, fieldState }) => …} />`. Ошибку помечать дважды: `data-invalid` на `Field`, `aria-invalid` на контроле; `FieldError` рендерить только при `fieldState.invalid`.
- **Подключать контрол к полю по его API, а не разворачивать `field` во всё подряд.** `Input`/`Textarea` — `{...field}`; `Select`/`RadioGroup` — `value` + `onValueChange={field.onChange}`; `Checkbox`/`Switch` — `checked` + `onCheckedChange`. Плохо: `<Select {...field}>` → хорошо: `<Select name={field.name} value={field.value} onValueChange={field.onChange}>`. В `useFieldArray` ключ — `field.id`, а не индекс.
- **Отправлять любую форму через `onSubmit` и мутацию TanStack Query, а не через `<form action>` и `useActionState`.** Серверные мутации проекта идут через Query: он даёт `isPending`, инвалидацию и единую обработку ошибок. RJSF сам вызывает `preventDefault`, а у RHF есть `form.handleSubmit(onSubmit)`. Оба вида форм рендерить, когда данные уже загружены (раздел 3).
- **Ставить `type="button"` всем кнопкам формы, кроме отправки.** «Сбросить», «Добавить», «Удалить» без `type` отправят форму. Это касается и кнопок в своих шаблонах RJSF.

## 2. Подключение и типизация

- **Импортировать `Form` из пакета темы, а не из `@rjsf/core`.** `import Form from '@rjsf/shadcn'` — это готовый `withTheme(Theme)`. `@rjsf/core` нужен как зависимость и для `withTheme`, когда тему расширяют.
- **Подключать классы темы в Tailwind явно.** У `@rjsf/shadcn` нет своих стилей, а Tailwind не сканирует `node_modules`. Без `@source` на пакет (или stylesheet из README пакета) форма рендерится без оформления, и ошибки нет. Хорошо: `@source "../node_modules/@rjsf/shadcn";` в главном CSS.
- **Собирать одну форму приложения на уровне модуля и использовать её везде.** Валидатор, расширенная тема, словари `widgets`, `fields` и `templates` создаются один раз, рядом с импортами. Тогда ссылки стабильны без мемоизации, а экраны не повторяют настройки. Приоритет: пропы экземпляра > тема > дефолты.
  ```tsx
  // schema-form.tsx
  import { withTheme } from '@rjsf/core';
  import { Theme } from '@rjsf/shadcn';
  import { customizeValidator } from '@rjsf/validator-ajv8';
  import localizer from 'ajv-i18n';

  const validator = customizeValidator({ customFormats: { cron: CRON_RE } }, localizer.ru);
  const SchemaFormBase = withTheme({ ...Theme, widgets: { ...Theme.widgets, ...appWidgets } });

  export function SchemaForm(props: Omit<FormProps, 'validator'>) {
    return (
      <SchemaFormBase
        validator={validator}
        noHtml5Validate
        focusOnFirstError
        liveValidate="onBlur"
        omitExtraData
        translateString={translateRu}
        {...props}
      />
    );
  }
  ```
- **Не создавать валидатор в теле компонента.** Так пересоздаётся ajv и теряется кэш скомпилированных схем. Без своих настроек хватает `import validator from '@rjsf/validator-ajv8'`; свои форматы — в `customFormats`, сам RJSF знает только `color` и `data-url`.
- **Русифицировать обоими механизмами.** Сообщения ajv — локализатором `ajv-i18n` вторым аргументом `customizeValidator`. Строки самого RJSF (кнопки, подписи) — пропом `translateString` с фолбэком на `englishStringTranslator`.
- **Задавать `idPrefix`, если на странице больше одной формы.** По умолчанию все id начинаются с `root_…`, и в дашборде с панелью настроек узла и диалогом они совпадут: `htmlFor` укажет на чужое поле. Писать `idPrefix`, а не устаревший `ui:rootFieldId`.
- **Типизировать данные формы, только если схема статична.** Для схемы с сервера тип данных при компиляции неизвестен: оставлять `T` по умолчанию и разбирать `formData` на границе, а не объявлять интерфейс и делать вид, что он верен. Если схема своя и неизменная, передавать одинаковые `<T, S, F>` форме, валидатору и шаблонам: `customizeValidator<NodeSettings>()` с `<Form<NodeSettings>>`.
- **Для темы со своими generic-параметрами брать `generateForm<T, S, F>()` или `generateTheme<T, S, F>()`.** `Form` и `Theme` из пакета темы созданы с параметрами по умолчанию и чужих не принимают.

## 3. Данные формы и отправка через мутацию

- **По умолчанию делать форму неконтролируемой: `initialFormData` из кэша запроса.** С v6 проп `formData` делает форму контролируемой, `initialFormData` задаёт начальные значения и цель `reset()`. Форму выносить в отдельный компонент и рендерить, когда схема и данные уже есть; при смене сущности сбрасывать через `key`. Это осознанная копия серверных данных, поэтому запросу формы ставить `staleTime: Infinity`, чтобы фоновое обновление не дёргало пользователя.
  ```tsx
  if (!settingsQuery.data || !schemaQuery.data) return <Spinner />;
  return <NodeSettingsForm key={node.id} schema={schemaQuery.data} initialFormData={settingsQuery.data} />;
  ```
- **Делать форму контролируемой, только если данные нужны снаружи на каждый ввод, и тогда обновлять `formData` в каждом `onChange`.** Превью, зависимая панель, кнопка «Сохранить» в шапке страницы. Если родитель перерисуется, а `formData` останется старым, ввод потеряется. Плохо: `formData={node.data.settings}` без `onChange` → хорошо: `onChange={(e) => setDraft(e.formData)}`. Не синхронизировать `formData` с данными запроса эффектом.
- **Ожидать `onChange` без участия пользователя.** При монтировании форма вливает `default` из схемы, а обязательный boolean без `default` заполняет `false`: `{ enabled: false }` придёт в `onChange` сразу. Поэтому «форма изменена» не выводить из факта вызова `onChange`. Нужно состояние «не отвечено» — `experimental_defaultFormStateBehavior={{ requiredBooleanDefault: 'skip' }}`.
- **Помнить, что пустое поле — `undefined`, а не `''`.** Очищенное поле пропадает из `formData`, пустая опция `select` и даже `''` из `enum` дают `null`. Другое значение задаётся `ui:emptyValue`. С v6 необязательный массив не инициализируется `[]`: `formData.targets.length` упадёт, писать `formData.targets?.length`.
- **Включать `omitExtraData` для данных, которые уходят на сервер.** Без него поля, которых нет в схеме, остаются в `formData` и уходят в `onSubmit` — например, поля прошлой версии схемы. С v6 он же убирает пустые необязательные объекты; `removeEmptyOptionalObjects` ничего не делает.
- **Отправлять данные в `onSubmit({ formData })` через `mutate`.** `onSubmit` вызывается только для валидных данных. Работа с кэшем — в колбэках `useMutation` в хуке слоя API, реакция интерфейса (тост sonner, закрытие диалога, ошибки в форме) — в колбэках `mutate`. Проп `action` не отправляет ничего: RJSF вызывает `preventDefault`.
- **Блокировать форму на время мутации и не закрывать диалог до ответа.** `disabled={updateSettings.isPending}` на `<Form>` блокирует все поля и кнопку. Оптимистично форму не сохранять: ошибка валидации на сервере обычна.
- **Оставлять в форме кнопку `type="submit"`.** Без неё не запустятся ни отправка, ни валидация; свой `SubmitButton` в `ButtonTemplates` тоже обязан быть submit. Форме только для просмотра — `readonly` и `ui:submitButtonOptions: { norender: true }`.
- **Отправлять форму снаружи через `ref.submit()`, проверять — через `ref.validateForm()`.** Кнопка «Сохранить» в футере диалога вне `<form>`: `formRef.current?.submit()`. Ref создаётся `useRef`, а не `createRef` из примеров документации. Одно поле программно менять через `ref.setFieldValue('retry.maxAttempts', 3)`, а не пересобирать `formData`.

## 4. Схемы с сервера и стабильные ссылки

- **Получать схему через `queryOptions` и передавать в форму `data` как есть.** Structural sharing Query возвращает прежнюю ссылку, пока ответ глубоко равен прежнему, поэтому повторный ответ или инвалидация по уведомлению не перерисуют форму. Плохо: `schema={{ ...schemaQuery.data, title: node.label }}` в рендере → хорошо: `schema={schemaQuery.data}`, а заголовок — через uiSchema или `ui:title`. Если схему всё же собирают на клиенте из частей, пропускать результат через `useDeepCompareMemo` из `@rjsf/utils`.
- **Менять `$id` схемы при любом изменении содержимого.** ajv8 кэширует скомпилированные схемы по `$id`: новая версия со старым `$id` будет проверяться по старой. Если бэкенд не версионирует `$id`, проставлять его в `queryFn` слоя API, чтобы в кэше лежал готовый объект: `return { ...raw, $id: \`node-settings-${hashObject(raw)}\` }`.
- **Ссылаться на виджеты и поля из серверной uiSchema строковыми именами.** JSON не несёт функций: сервер пишет `'ui:widget': 'cronExpression'`, а компонент регистрируется в `widgets` формы приложения. Для `LayoutGridField` компоненты и классы берутся по имени из `formContext[LOOKUP_MAP_NAME]`.
- **Требовать от бэкенда локальные `$ref` и согласованный диалект.** Разрешаются только `#/definitions/...` и `#/$defs/...`, внешние URI бэкенд встраивает сам. По умолчанию — draft-07; для 2019-09 и 2020-12 нужен `customizeValidator({ AjvClass: Ajv2019 })`, а 2020-12 с RJSF толком не проверен.
- **Проверять схемы бэкенда на конструкции, которые RJSF ломают или молча отбрасывает.** `additionalProperties: false` вместе с `dependencies` валит валидацию; несовместимый `allOf` выбрасывается без ошибки; свойства внутри `anyOf`/`oneOf` не должны пересекаться с внешними; `additionalItems: true` не поддерживается. Такая схема — повод для задачи бэкенду, а не для обхода на клиенте.
- **Не загружать прекомпилированный валидатор через `useEffect` и `setState`.** Пример документации с `compileSchemaValidatorsCode` нужен только при CSP без `unsafe-eval`. Статике дашборда хватает обычного ajv8.

## 5. Валидация и ошибки сервера

- **Валидировать вживую режимом `liveValidate="onBlur"`, а не `"onChange"`.** По умолчанию проверка идёт при отправке; `"onChange"` прогоняет всю схему на каждый символ, и в большой форме это заметно. Булевы `liveValidate` и `liveOmit` устарели. С v6 живая валидация не срабатывает на данных первого рендера: показать ошибки загруженных данных сразу — `formRef.current?.validateForm()` после монтирования.
- **Ставить `noHtml5Validate`.** Схема и так проверяет `required`, `minLength` и форматы, а браузер показал бы свои всплывающие ошибки до отправки: другого вида, без локализатора и мимо `focusOnFirstError`.
- **Межполевые правила писать в `customValidate`, а не в виджетах.** Функция идёт после проверки по схеме и всегда возвращает полученный `errors`: `if (d.retry.maxDelay < d.retry.minDelay) errors.retry?.maxDelay?.addError('Больше минимальной задержки'); return errors;`. Не сообщать ошибки из виджета через третий аргумент `onChange`: они переживают повторные валидации, и снимать их надо вручную.
- **Держать `customValidate` и `transformErrors` чистыми.** Без логов и `setState`: за одно изменение они вызываются несколько раз. `transformErrors` переписывает сообщения по `error.name`, `property` и `params`, а не по тексту ajv, и всегда возвращает массив.
- **Показывать ошибки валидации с сервера через `extraErrors`, а не тостом.** Ответ JSON-RPC `−32602 invalid params` перекладывать в `ErrorSchema` по путям полей, прочие ошибки — в корневой `__errors`. Мутации ставить `meta`, отключающую глобальный тост.
  ```tsx
  // слой API
  export function toErrorSchema(error: RpcError): ErrorSchema {
    const builder = new ErrorSchemaBuilder();
    if (error.code !== INVALID_PARAMS) return builder.addErrors(error.message).ErrorSchema;
    for (const { path, message } of parseFieldErrors(error.data)) builder.addErrors(message, path);
    return builder.ErrorSchema;
  }

  // компонент формы
  const [serverErrors, setServerErrors] = useState<ErrorSchema>();
  <SchemaForm
    schema={schema}
    initialFormData={settings}
    extraErrors={serverErrors}
    disabled={updateSettings.isPending}
    onChange={() => setServerErrors(undefined)}
    onSubmit={({ formData }) =>
      updateSettings.mutate(
        { nodeId, settings: formData },
        { onSuccess: () => toast.success('Настройки сохранены'), onError: (e) => setServerErrors(toErrorSchema(e)) },
      )
    }
  />;
  ```
- **Сбрасывать `extraErrors` при правке и не блокировать ими повторную отправку.** Ошибки держатся, пока передан проп, поэтому хранить их в state рядом с мутацией и очищать в `onChange`. По умолчанию они не мешают отправить форму снова: сервер проверит заново. `extraErrorsBlockSubmit` не включать.

## 6. uiSchema и кастомизация

- **Писать uiSchema деревом, повторяющим схему, и менять в ней только вид.** Массивы — ключ `items`, `$ref`-определения — `ui:definitions` с точным путём `'#/definitions/address'`. Порядок — `ui:order: ['name', '*']`, скрытие примитива — `'ui:widget': 'hidden'`, общее — один раз в `ui:globalOptions`. Схему ради раскладки не править.
- **Подписи `enum` задавать через `oneOf` с `const` и `title` или через `ui:enumNames`.** Свойство схемы `enumNames` удалено в v6. В `ui:enumOrder` без `'*'` неупомянутые значения выпадают.
- **Отключать ненужные действия массива явно.** `orderable`, `addable`, `removable`, `copyable` в `ui:options`; `expandable: false` для `additionalProperties`. `required`-массив валиден пустым: «хотя бы один» — это `minItems: 1`.
- **Различать `ui:readonly` и `ui:disabled`.** Текст readonly-поля можно выделить и скопировать, disabled — нельзя. Для просмотра конфигурации брать `readonly`.
- **Не создавать функцию-виджет внутри компонента.** `'ui:widget': (props) => <Input … />` в uiSchema, собранной в рендере, даёт новый тип компонента на каждый рендер: React перемонтирует поле, фокус и каретка теряются. Регистрировать виджет по имени в `widgets` формы приложения; статичную uiSchema держать константой модуля.
- **Держать функцию `items` в динамической uiSchema лёгкой.** Она вызывается на каждом рендере для каждого элемента, а для только что добавленного `itemData` равен `undefined`: писать `itemData?.type`. Тяжёлое считать заранее и класть в `formContext`.
- **Выбирать самый узкий уровень кастомизации: виджет, затем шаблон, затем поле.** Виджет меняет только элемент ввода, шаблон — раскладку, поле — всё поведение. Заменить все текстовые инпуты — свой `BaseInputTemplate`, а не каждый виджет. Готовый виджет темы дополнять обёрткой: `<SelectWidget {...props} options={{ ...options, enumOptions }} />`.
- **В виджете вызывать `onChange` со значением, а `onBlur` и `onFocus` — с `(id, value)`.** Плохо: `onChange(event)` → хорошо:
  ```tsx
  function CronWidget({ id, value, required, disabled, readonly, rawErrors, options, onChange, onBlur, onFocus }: WidgetProps) {
    const { placeholder = '*/5 * * * *' } = options;
    return (
      <Input
        id={id}
        value={value ?? ''}
        placeholder={placeholder}
        required={required}
        disabled={disabled || readonly}
        aria-invalid={rawErrors !== undefined && rawErrors.length > 0}
        onChange={(e) => onChange(e.target.value === '' ? options.emptyValue : e.target.value)}
        onBlur={(e) => onBlur(id, e.target.value)}
        onFocus={(e) => onFocus(id, e.target.value)}
      />
    );
  }
  ```
  Дефолты `options` — в деструктуризации: `defaultProps` из примеров документации в React 19 не работает. Значения `enum` брать из `options.enumOptions`.
- **Писать своё поле функциональным и сообщать только изменённый лист.** `onChange(lat, [...fieldPathId.path, 'lat'])`, без копии `formData` в state, как в классовом примере документации. Если поле само выбирает ветку `anyOf`/`oneOf`, ставить `ui:fieldReplacesAnyOrOneOf: true`, иначе переключатель появится дважды.
- **Менять разметку контейнеров по правилам v6.** Для полной замены массива или объекта переопределять и `FieldTemplate`, и `ArrayFieldTemplate`/`ObjectFieldTemplate`: контейнер всегда рендерится внутри `FieldTemplate`. В `ArrayFieldTemplate` выводить `{items}` как есть, кнопки элемента — в `ArrayFieldItemTemplate` через `buttonsProps`. Кнопки Add/Remove/Submit меняются только глобально через `templates.ButtonTemplates`.
- **Брать `formContext` и глобальные опции из `registry`.** С v6 их нет в пропсах полей, виджетов и шаблонов: `props.registry.formContext`, `registry.globalFormOptions`.

## 7. Доступность и производительность

- **Связывать подписи и подсказки с инпутом через id, которые выдаёт RJSF.** В своём `FieldTemplate` — `<label htmlFor={id}>`, в шаблонах — `descriptionId`, `helpId`, `titleId` и `buttonId` из `@rjsf/utils`. Иначе ломаются `aria-describedby` и связи, которые ставит тема.
- **Включать `focusOnFirstError`.** При отправке с ошибками фокус уходит на первое ошибочное поле; в модалке со своей прокруткой передать колбэк вместо `true`.
- **Не убирать подпись без замены.** `label: false` прячет видимый label; тогда виджет обязан дать имя через `aria-label`, иначе скринридер прочитает безымянное поле.
- **Держать пропсы `<Form>` стабильными даже при глубоком сравнении.** По умолчанию форма сравнивает пропсы глубоко, так что новая ссылка стоит обхода всего дерева; при `experimental_componentUpdateStrategy: 'shallow'` каждая новая ссылка на schema, uiSchema, widgets или formContext — полный рендер. React Compiler кэширует объекты, собранные в компоненте, но не спасает от данных, которые каждый раз приходят новыми: их стабилизирует кэш Query (раздел 4).
- **Не хранить файлы в `formData` как data-url.** Большая строка замедляет каждый рендер и валидацию. Загружать файл отдельной мутацией и класть в форму ссылку или id.
- **Для тяжёлых `allOf` пробовать `experimental_customMergeAllOf` и пинить точные версии `@rjsf/*`.** Любой `experimental_*` проп может сломаться в minor и patch релизе.

## 8. Ловушки v6 и тесты

- **Не копировать примеры v5 из интернета.** В v6 поменялись сигнатуры: у полей `onChange(newValue, path, errorSchema?, id?)` вместо `onChange(newFormData, es?, id?)`; `idSchema` → `fieldPathId: { $id, path }`, `toIdSchema` → `toFieldPathId`; `onKeyChange` → `onKeyRename`/`onKeyRenameBlur`, `onDropPropertyClick` → `onRemoveProperty`, `onAddClick` → `onAddProperty`, `ArrayFieldTemplateItemType` → `ArrayFieldItemTemplateProps`, `key` → `itemKey`; `getMatchingOption` → `getFirstMatchingOption`. Местами и сама документация пишет `idSchema`.
- **Стилизовать по маркерным классам `rjsf-*`.** `rjsf-field`, `rjsf-array-item`, `rjsf-field-error`; классы `form-group`, `has-error`, `panel` из тем убраны.
- **Брать из примеров документации API, а не стиль.** В них есть `createRef` в функциональных компонентах, `map` без `key` и uiSchema, собранная в рендере.
- **Тестировать виджет с registry из `getTestRegistry()` из `@rjsf/core`.** С v6 у `Registry` обязательное поле `globalFormOptions`, и самодельный объект не компилируется. Форму целиком тестировать через роли и user-event: ввести значение, нажать «Сохранить», проверить переданные в мутацию данные и текст ошибки из `extraErrors`.
