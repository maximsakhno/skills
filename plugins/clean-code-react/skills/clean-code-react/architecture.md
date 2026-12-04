# Архитектура SPA: где лежит код и куда он может импортировать

Читать перед созданием файла, фичи или общего модуля, при импорте из соседней фичи, при работе со слоем API, аутентификацией, правами и обработкой ошибок на уровне приложения. Главное: код течёт в одну сторону — shared → entities → features → app; новый код начинается в фиче и спускается ниже только при втором потребителе; компоненты видят типы приложения, а не ответ сервера.

```text
src/
  app/                    # сборка приложения: импортирует всё, его не импортирует никто
    routes/               # экраны: берут параметры из URL, собирают фичи и сущности
    app.tsx               # корень: провайдер + роутер
    provider.tsx          # все глобальные провайдеры: QueryClient, корневой ErrorBoundary, Toaster
    router.tsx            # дерево маршрутов, ленивые экраны, layout-маршруты с защитой
  features/               # фичи — разделы и действия продукта; друг друга не импортируют
    workflow-editor/      # в фиче только нужные подпапки из набора ниже
      api/                # запросы и мутации фичи: схема, функция запроса, queryOptions или хук
      components/         # компоненты фичи
      hooks/              # хуки состояния и эффектов фичи
      stores/             # клиентский стор фичи (Zustand)
      types/              # типы, нужные только этой фиче
      utils/              # чистые функции модели фичи
  entities/               # доменный код, нужный нескольким фичам; импортирует только shared
    run/                  # подпапки — тот же набор по виду кода
      api/                # схема и адаптер ответа, функции запросов, фабрика queryOptions
      components/         # мелкие представления сущности: RunStatusBadge
      types/              # тип сущности, который видит UI
      utils/              # чистые функции над сущностью: isRunActive, canRerun
  components/             # общие компоненты без домена: ConfirmationDialog, PageLayout
    ui/                   # компоненты shadcn/ui: код проекта, правится как свой
  hooks/                  # общие хуки без домена: useDebouncedValue
  lib/                    # преднастроенные библиотеки: api-client, react-query, auth, authorization
  types/                  # сквозные типы без домена: коды ошибок JSON-RPC, Paginated<T>
  utils/                  # общие чистые функции без домена: formatDuration
  config/                 # env.ts — разобранный import.meta.env, paths.ts — пути маршрутов
  testing/                # утилиты тестов и моки; может импортировать app, код приложения его — нет
```

Слова «shared» и «общий слой» ниже означают папки `components`, `hooks`, `lib`, `types`, `utils`, `config`.

## 1. Куда класть новый код

- **Начинать код в фиче, которая его использует, и выносить ниже только при втором потребителе.** Компонент, запрос, хук и стор для одного экрана живут в папке его фичи, даже если «кажутся общими». Преждевременно вынесенная абстракция не учитывает различий второго случая, и её потом ломают флагами. Плохо: сразу `components/run-table.tsx` ради одной истории запусков → хорошо: `features/run-history/components/run-table.tsx`; перенос — когда таблица понадобится второй фиче.
- **Заводить в фиче только те подпапки, в которых есть файлы.** Пустые `stores/` и `hooks/` «на вырост» не создавать: маленькой фиче хватает `api/` и `components/`.
- **Выделять фичу по разделу или действию пользователя, а не по месту в интерфейсе.** По списку фич должно быть видно, что умеет приложение. Плохо: `features/header`, `features/right-panel` → хорошо: `features/workflow-editor`, `features/run-history`, `features/node-settings`.
- **Выносить в `entities/<сущность>` доменный код, который понадобился второй фиче, а не в безликий shared.** Туда идут тип сущности, схема и адаптер ответа, `queryOptions` и фабрика ключей, мелкие представления (`RunStatusBadge`, `WorkflowLink`) и чистые функции над сущностью. Действие пользователя с UI и мутацией остаётся фичей; сценарий, где участвуют несколько сущностей, — фича или экран в `app`. Плохо: `components/run-status-badge.tsx` или `utils/run-status.ts` в общих папках → хорошо: `entities/run/components/run-status-badge.tsx`, `entities/run/utils/run-status.ts`.
- **Строить сущность вокруг связного куска домена и не дробить его.** Сущности не импортируют друг друга, поэтому тесно связанное держать вместе. Плохо: `entities/workflow`, `entities/workflow-node`, `entities/workflow-edge`, которым нужны типы друг друга → хорошо: одна `entities/workflow` с узлами и рёбрами. Если связь простая, параметризовать тип: `type Run<TWorkflow extends { id: string }> = { workflow: TWorkflow; … }`, а конкретный тип подставить в фиче.
- **Класть в shared только код без домена.** Общий компонент не знает о запусках и графах: доменные данные он получает пропсами и слотами. Доменный код, который оказался в shared, переносить в `entities`. Плохо: `components/workflow-card.tsx` читает `useQuery(workflowQueries.detail(id))` → хорошо: `entities/workflow/components/workflow-card.tsx` или общий `Card`, которому фича передаёт содержимое.
- **Держать в `components/ui` только компоненты shadcn/ui, а свои общие компоненты — уровнем выше.** shadcn CLI копирует код в `components/ui`, и его правят как свой код (как — в `styling.md`). Составные компоненты проекта из этих деталей — `components/confirmation-dialog.tsx`, `components/page-layout.tsx`.
- **Оборачивать сторонний компонент, которым пользуются многие места.** При смене или обновлении библиотеки правится одна обёртка, а не все вызовы. Пример: `components/link.tsx` вокруг `Link` из роутера.
- **Класть тип рядом с потребителем; `src/types` — только для сквозных типов без домена.** Тип пропсов — в файле компонента, тип сущности — в `entities/<сущность>/types`, тип одной фичи — в её `types/`. Плохо: `src/types/workflow.ts`, который импортирует полприложения → хорошо: `entities/workflow/types/workflow.ts`; в `src/types` остаются `JsonRpcErrorCode` и `Paginated<T>`.
- **Настраивать библиотеку один раз в `lib/` и импортировать готовый экземпляр.** Фичи не создают `new QueryClient()`, не открывают свой WebSocket и не настраивают `toast`: они берут `rpc` из `lib/api-client.ts` и `queryClient` из `lib/react-query.ts`. Чтение `import.meta.env` — тоже в одном модуле (`config/env.ts`, подробности — в `vite.md`).

## 2. Импорты и имена файлов

- **Импортировать только вниз по слоям и проверять это линтером.** shared не импортирует `entities`, `features` и `app`; `entities` — `features` и `app`; `features` — `app`. Внутри shared папки импортируют друг друга свободно: `lib/auth.ts` может взять `components/ui/button`. Зону на каждую фичу и сущность генерировать по списку папок, чтобы новая фича не осталась без правила:

  ```js
  // eslint.config.js
  import { readdirSync } from 'node:fs';

  const shared = ['./src/components', './src/hooks', './src/lib', './src/types', './src/utils', './src/config'];
  const isolate = (layer) =>
    readdirSync(`./src/${layer}`).map((name) => ({
      target: `./src/${layer}/${name}`,
      from: `./src/${layer}`,
      except: [`./${name}`],
    }));

  // в rules:
  'import/no-restricted-paths': ['error', {
    zones: [
      { target: shared, from: ['./src/entities', './src/features', './src/app'] },
      { target: './src/entities', from: ['./src/features', './src/app'] },
      { target: './src/features', from: './src/app' },
      ...isolate('features'),
      ...isolate('entities'),
    ],
  }],
  ```

  Плагину нужен резолвер TypeScript (`eslint-import-resolver-typescript`), иначе пути с `@/` он не распознаёт и молча пропускает.
- **Когда фиче нужен код соседней фичи, не импортировать его, а выбрать по порядку:** слить фичи, которые всегда меняются вместе; спустить общий доменный код в `entities`; собрать фичи на экране в `app`, передав одну в другую через `children` или render prop. Плохо: `run-history/components/run-table.tsx` импортирует `OpenInEditorButton` из `features/workflow-editor` → хорошо: `RunTable` принимает `renderActions?: (run: Run) => ReactNode`, а экран передаёт `renderActions={(run) => <OpenInEditorButton workflowId={run.workflowId} />}`.
- **Не заводить `index.ts` у фич и сущностей, импортировать файл напрямую.** Границу фичи держит линтер, а не реэкспорт; barrel к тому же замедляет dev-сервер и мешает tree shaking (`vite.md`). Плохо: `import { RunTable } from '@/features/run-history'` → хорошо: `import { RunTable } from '@/features/run-history/components/run-table'`.
- **Писать импорты через алиас `@/`, а не через `../`.** Абсолютный путь не меняется при переносе файла и сразу показывает слой. `./` — только для соседа в той же папке. Плохо: `import { isRunActive } from '../../../entities/run/utils/run-status'` → хорошо: `from '@/entities/run/utils/run-status'`. Настройка алиаса — в `vite.md`.
- **Называть файлы и папки в `src` в kebab-case и проверять это линтером.** Имя внутри файла остаётся по правилам языка: `run-status-badge.tsx` экспортирует `RunStatusBadge`, `use-run-logs.ts` — `useRunLogs`. Правила `eslint-plugin-check-file`:

  ```js
  'check-file/filename-naming-convention': ['error', { 'src/**/*.{ts,tsx}': 'KEBAB_CASE' }, { ignoreMiddleExtensions: true }],
  'check-file/folder-naming-convention': ['error', { 'src/**/!(__tests__)': 'KEBAB_CASE' }],
  ```

  `ignoreMiddleExtensions` пропускает `run-table.test.tsx`.
- **Называть файл по домену или действию, а не `utils.ts`, `types.ts`, `helpers.ts`.** Файл-свалка мешает искать код и не даёт перенести один домен в `entities`, не разрезая файл. В `api/` — файл на запрос: `get-workflow.ts`, `update-node-settings.ts`; в `utils/` — `graph-layout.ts`, `run-duration.ts`. Плохо: `utils/utils.ts` с `formatRunDuration` и `getUserInitials` → хорошо: два файла по доменам.

## 3. Слой API и антикоррупционный слой

- **Держать одно соединение и один клиент JSON-RPC в `lib/api-client.ts`.** Клиент открывает WebSocket, сопоставляет ответы с запросами по `id`, раздаёт уведомления сервера подписчикам и превращает объект `error` ответа в `RpcError` с `code`, `message` и `data`. Сквозную обработку — истёкшую сессию, общие поля запроса — делает он, и компоненты её не повторяют. Плохо: `new WebSocket(config.rpcUrl)` в хуке фичи → хорошо: `rpc.call('workflow.get', { workflow_id: workflowId })`. Тесты подменяют этот модуль фейком (`testing.md`), поэтому клиент не передают через контекст и параметры.
- **Описывать запрос в одном файле слоя API: схема ответа, функция запроса, `queryOptions` или хук мутации.** Функция не зависит от React: её вызывают `queryFn`, префетч и тесты. Параметры — объектом, чтобы сигнатуру было легко расширить.

  ```ts
  // entities/workflow/api/get-workflow.ts
  export async function getWorkflow({ workflowId, signal }: { workflowId: string; signal?: AbortSignal }): Promise<Workflow> {
    const result = await rpc.call('workflow.get', { workflow_id: workflowId }, signal);
    return toWorkflow(workflowDtoSchema.parse(result));
  }

  export const workflowQueries = {
    all: () => ['workflows'] as const,
    detail: (workflowId: string) =>
      queryOptions({
        queryKey: [...workflowQueries.all(), 'detail', workflowId],
        queryFn: ({ signal }) => getWorkflow({ workflowId, signal }),
      }),
  };
  ```
- **Класть запрос рядом с его потребителем.** Запрос одной фичи — в её `api/`; `queryOptions`, которые читают несколько фич, — в `api/` сущности; хук мутации — в фиче, которая выполняет действие. Общую папку `src/api` для всех запросов не заводить. Ключи живут в той же фабрике `queryOptions` сущности или фичи, а не в `lib/react-query.ts`: так их видят и меняют вместе с запросами. Как строить ключи, инвалидировать и подписываться на уведомления — в `data.md`.
- **Пропускать ответ сервера через адаптер, чтобы компоненты не знали его формы.** Схема и тип DTO не выходят из `api/`; адаптер `toRun(dto): Run` переводит `snake_case`, строки дат, коды статусов и `null` в тип приложения, а компоненты и функции модели работают только с `Run`. Смена API правится в одном файле. Плохо: `run.finished_at ? new Date(run.finished_at) : null` в компоненте → хорошо: `finishedAt: dto.finished_at === null ? null : new Date(dto.finished_at)` в адаптере. Схемой ответ проверяется по правилам clean-code-typescript.
- **Подставлять значения по умолчанию в адаптере, а не в разметке.** Плохо: `{node.label ? node.label : node.type}` в трёх компонентах → хорошо: `label: dto.label ?? dto.type` в `toWorkflowNode`. Идентификаторы не подменять заглушками вроде `'N/A'`: отсутствующий `id` — ошибка разбора, а не значение.
- **Пропускать через тот же адаптер уведомления сервера.** Уведомление `run.status_changed` приходит в форме DTO так же, как ответ на запрос: перед записью в кэш его разбирают той же схемой и `toRun`, иначе в кэше окажутся объекты двух форм.
- **Описывать модель plain-объектами и функциями, а не классами.** Экземпляры классов не сериализуются, ломают structural sharing кэша запросов, а изменение через сеттер React не видит. Плохо: `class Run { get isActive() { … } }` → хорошо: `type Run = Readonly<{ id: RunId; status: RunStatus; … }>` и `isRunActive(run)` в `utils/run-status.ts`.

## 4. Бизнес-логика вне компонентов

- **Раскладывать код фичи на три вида:** компонент рендерит, хук держит состояние и эффекты, чистые функции в `utils/` держат правила и вычисления. Функции модели фичи лежат в её `utils/`, функции над сущностью — в `utils/` сущности; их покрывают unit-тестами без рендера (`testing.md`). Проверка границы: сколько кода останется полезным, если тот же сценарий понадобится в CLI-утилите. Как выносить условия из JSX — в `SKILL.md`, раздел 2.
- **Выносить из хука вычисления, которым не нужен React.** Плохо: `useGraphLayout` сам считает координаты узлов на 60 строк → хорошо: хук вызывает `layoutGraph(nodes, edges)` из `utils/graph-layout.ts`, а сам только хранит результат и реагирует на изменения.
- **Собирать ветвления по одному признаку в одну таблицу, а не разбрасывать по компонентам.** Если `node.type === 'http'` проверяют панель настроек, иконка и валидация, новый тип узла требует правок в трёх местах. Хорошо: `nodeTypes: Record<NodeType, { label: string; icon: LucideIcon; settingsSchema: RJSFSchema }>` в модуле модели; новый тип — одна запись. Различающееся поведение передавать функцией в записи таблицы, а не подклассом.
- **Проверять границы фичей следующей задачей.** Если поддержка нового типа узла или нового статуса запуска требует правок во многих фичах, граница проведена неверно: знание о типе надо собрать в одной сущности или таблице.

## 5. Сборка экрана в app

- **Делать экран тонким: он берёт параметры из URL, собирает фичи и сущности и связывает их пропсами.** Экран не содержит запросов и правил — только раскладку, границы ошибок и связи между фичами.

  ```tsx
  // app/routes/workflows/workflow.tsx
  export function WorkflowRoute() {
    const { workflowId } = useParams<'workflowId'>();
    if (workflowId === undefined) return <NotFound />;

    return (
      <WorkflowLayout>
        <ErrorBoundary FallbackComponent={PanelError} resetKeys={[workflowId]}>
          <WorkflowEditor workflowId={workflowId} />
        </ErrorBoundary>
        <ErrorBoundary FallbackComponent={PanelError} resetKeys={[workflowId]}>
          <RunHistory workflowId={workflowId} renderActions={(run) => <RerunButton runId={run.id} />} />
        </ErrorBoundary>
      </WorkflowLayout>
    );
  }
  ```
- **Сообщать о результате фичи колбэком, а навигацию и тосты оставлять экрану.** Фича не знает маршрутов: `<CreateWorkflowForm onSuccess={(workflow) => navigate(paths.workflow(workflow.id))} />`. Хук мутации сам обновляет кэш, а побочные действия интерфейса передаёт потребитель.
- **Задавать общий макет и защиту раздела layout-маршрутом с `<Outlet />` в `router.tsx`.** Тогда макет сохраняет состояние и прокрутку при переходах, а проверка входа пишется один раз. Плохо: каждый экран сам оборачивает разметку в `<DashboardLayout>` → хорошо: `{ element: <ProtectedLayout />, children: [{ path: 'workflows/:workflowId', lazy: … }] }`.
- **Собирать все глобальные провайдеры в `app/provider.tsx`.** `QueryClientProvider`, корневой `ErrorBoundary`, `Suspense`, `Toaster` из sonner, провайдер темы — в одном компоненте, который оборачивает роутер. Тот же провайдер оборачивает интеграционные тесты (`testing.md`).
- **Держать стор в `stores/` фичи, которая им владеет; общего `src/stores` не заводить.** Другая фича получает значение из стора пропсом от экрана, а не импортом чужого стора. Где хранить каждый вид состояния — в `SKILL.md`, разделы 3 и 6.

## 6. Ошибки на уровне приложения

- **Ставить границы ошибок по слоям: корневую — в `app/provider.tsx`, на маршрут — в `router.tsx`, на независимую часть экрана — в экране.** Корневая — последний рубеж с кнопкой перезагрузки; граница маршрута оставляет живыми навигацию и макет; граница части экрана не даёт упавшему графу погасить историю запусков. Как писать fallback и сброс — в `SKILL.md`, раздел 9.
- **Показывать неожиданные ошибки запросов одним глобальным обработчиком в `lib/react-query.ts`, а не тостом из каждого компонента.** `onError` у `QueryCache` и `MutationCache` вызывает `toast.error` с текстом из `RpcError`. Запросы, ошибку которых экран показывает сам (ошибка валидации формы, ожидаемое «не найдено»), помечают `meta`, отключающей тост, и обработчик их пропускает. Плохо: `onError: (e) => toast.error(e.message)` в каждом `useMutation` → хорошо: один обработчик и `meta` у исключений.
- **Переводить ошибки транспорта в ошибки приложения в одном месте — в клиенте.** Код JSON-RPC превращается в `RpcError` с понятным `code`, а человекочитаемый текст достаёт одна функция `getErrorMessage(error)`. Компонент не разбирает сырой объект ответа и не сравнивает строки сообщений.

## 7. Аутентификация и права в UI

- **Хранить текущего пользователя как серверное состояние в кэше запросов, без отдельного стора.** В `lib/auth.ts` — `userQueryOptions` с ключом `['auth-user']` и хук `useUser()`; пользователь вошёл, если в кэше есть объект пользователя. После входа класть ответ в кэш через `queryClient.setQueryData(['auth-user'], user)`, а не запрашивать заново.
- **Не хранить токен в JS: сессию держит cookie `HttpOnly`, которую ставит сервер.** Токен в `localStorage` крадётся через XSS, токен в памяти теряется при перезагрузке. Схему согласовать с бэкендом; код сессии живёт в `lib/`, а не в фиче входа, потому что он нужен каждому запросу.
- **Защищать раздел один раз в layout-маршруте и уводить на вход рендером `<Navigate replace />`, а не эффектом.**

  ```tsx
  export function ProtectedLayout() {
    const user = useUser();
    const location = useLocation();
    if (user.isPending) return <FullPageSpinner />;
    if (!user.data) return <Navigate to={paths.login(location.pathname)} replace />;
    return <Outlet />;
  }
  ```
- **При выходе очищать весь кэш и клиентские сторы, даже если запрос выхода упал.** `queryClient.clear()`, сброс сторов, переход на вход. Иначе следующий пользователь увидит чужие данные, а интерфейс будет выглядеть вошедшим при падающих запросах.
- **Проверять права в UI одним компонентом `Authorization` из `lib/authorization.tsx`: по ролям или по политике.** Роли — `<Authorization allowedRoles={[ROLES.ADMIN]}>` вокруг кнопки удаления. Право, которое зависит от данных, — чистая функция-политика в `utils/` сущности: `<Authorization policyCheck={canEditWorkflow(user, workflow)}>`. Сервер — единственный источник прав: проверка в UI только прячет недоступное, а отказ сервера всё равно обрабатывается как ошибка запроса.
