# Серверные данные: TanStack Query поверх JSON-RPC

Читать перед кодом, который загружает, меняет или показывает данные сервера: клиент JSON-RPC, функции запросов, `queryOptions`, `useQuery`, `useMutation`, обработку уведомлений сервера и ошибок запросов. Главное: серверные данные живут только в кэше Query, ключ запроса работает как массив зависимостей, а свежесть держится инвалидацией по уведомлениям сервера, а не ручной синхронизацией.

## 1. Где живут серверные данные

- **Держать серверные данные только в кэше Query.** Копия в `useState`, контексте или сторе перестаёт получать фоновые обновления и push-уведомления. Плохо: `const [pipelines, setPipelines] = useState(pipelinesQuery.data)` → хорошо: вызывать `useQuery(pipelineQueries.list(filters))` в каждом компоненте, которому нужны данные: Query сам объединит одинаковые запросы. Глобальный стор — только для чисто клиентских данных.
- **Не писать загрузку на `useEffect` и трёх `useState`.** Такой код повторяется на каждом методе, теряет данные при уходе со страницы и не защищён от гонок. Плохо: `useEffect(() => { getRun(id).then(setRun).catch(setError).finally(() => setLoading(false)) }, [id])` → хорошо: `useQuery(runQueries.detail(id))`.
- **Хранить в URL то, что задаёт запрос и чем хочется поделиться: фильтры, страницу, сортировку, вкладку.** Из URL значения попадают в ключ запроса, и экран открывается по ссылке в том же виде. Фильтровать и пагинировать на сервере, а не грузить весь список ради клиентского `filter`.
- **Держать текущего пользователя в кэше Query и очищать весь кэш при выходе.** Пользователь — серверное состояние: `useQuery(sessionQueries.me())`, а не отдельный стор. После входа ответ кладётся через `setQueryData`, при выходе — `queryClient.clear()`, чтобы следующий пользователь не увидел чужие данные. Права из ответа только прячут кнопки; решает сервер.
- **Не превращать `setQueryData` в локальный стейт-менеджер.** Следующий запрос затрёт записанное. `setQueryData` — для ответов мутаций, оптимистичных обновлений и данных из уведомлений; черновик пользователя живёт в `useState` или в форме.
- **Копировать данные в форму осознанно: рендерить форму, когда `data` уже есть, и передавать её как начальное значение.** `defaultValues` (RHF) и `formData` (rjsf) применяются при монтировании, поэтому не синхронизировать их эффектом, а при смене сущности ставить `key={pipeline.id}`. Если сущность одновременно правят другие, хранить в форме только изменённые поля и показывать `field.value ?? data.name`: фоновые обновления не потеряются.

## 2. Клиент JSON-RPC и слой API

- **Вести все вызовы через один клиент JSON-RPC, который возвращает промис.** Query не знает о транспорте: ему нужна функция, которая резолвит данные или отклоняется. Клиент `rpc` (`call`, `onNotification`, `subscribe`) создаётся один раз в модуле клиента, и функции запросов импортируют его напрямую, без контекста; тесты подменяют этот модуль (`testing.md`). Клиент кладёт `id` в таблицу ожидания, резолвит промис по ответу с тем же `id`, превращает поле `error` в `throw new RpcError(code, message, data)`, а при закрытии сокета отклоняет все ожидающие промисы ошибкой `ConnectionError`. Это единственное место, где нормализуются ответы и ошибки транспорта.
- **Принимать `AbortSignal` и при `abort` удалять `id` из таблицы и отклонять промис.** Query передаёт `signal` в `queryFn`; без него запрос не отменится при размонтировании и смене ключа, и устаревший ответ всё равно ляжет в кэш.
  ```ts
  function call(method: string, params: unknown, signal?: AbortSignal): Promise<unknown> {
    signal?.throwIfAborted();
    const id = nextId++;
    const { promise, resolve, reject } = Promise.withResolvers<unknown>();
    pending.set(id, { resolve, reject });
    signal?.addEventListener("abort", () => {
      pending.delete(id);
      reject(signal.reason);
    }, { once: true });
    socket.send(JSON.stringify({ jsonrpc: "2.0", id, method, params }));
    return promise;
  }
  ```
  `abort` отменяет только ожидание на клиенте: сервер узнает об отмене, лишь если протокол предусматривает отдельное сообщение. Мутации, которые нельзя прерывать на середине, не отменять.
- **Разбирать ответ схемой в функции запроса, а не в `select` и не в компоненте.** Ошибка разбора должна отклонить промис, и запрос перейдёт в `error`; ошибка внутри `select` даёт `data === undefined` при `isSuccess`. Здесь `parse`, а не `safeParse`: исключение и есть нужный исход. Плохо: `return (await rpc.call("pipeline.get", { id }, signal)) as Pipeline` → хорошо: `return PipelineSchema.parse(await rpc.call("pipeline.get", { id }, signal))`.
- **Приводить ответ к модели экрана в слое API, а не в JSX.** Переименование полей, значения по умолчанию и перевод кодов — в `.transform` схемы или в функции-трансформере рядом с запросом, с отдельным unit-тестом. Компонент не знает формы ответа, и смена API правится в одном месте. Плохо: `{run.owner?.full_name ?? "—"}` и `run.started_ts * 1000` в компоненте → хорошо: `.transform((r) => ({ ownerName: r.owner?.full_name ?? null, startedAt: r.started_ts * 1000 }))`. Результат — обычные объекты и массивы, а не экземпляры классов и `Map`: structural sharing Query работает только с JSON-подобными данными.
- **Описывать метод API функцией запроса и `queryOptions`, без своего хука на каждый запрос.** Функция `getPipeline(id, signal)` не зависит от React и годится для префетча и тестов; фабрика `queryOptions` (раздел 4) отдаёт ключ и `queryFn` вместе. Свой хук писать, только если он добавляет логику: мутацию с работой кэша, сборку нескольких запросов. Возвращать из него результат Query целиком, а не `{ data, isLoading }`: потребителю понадобятся `error` и `refetch`.
- **Показывать состояние соединения через `useSyncExternalStore`, а не через эффект и `useState`.** Сокет — внешняя система. Хорошо: `useSyncExternalStore(rpc.subscribeStatus, rpc.getStatus)`, где `getStatus` возвращает строку `"open" | "connecting" | "closed"`, а не новый объект: новый объект на каждый вызов даёт бесконечный цикл. Функции подписки объявлять в модуле клиента, а не в компоненте.

## 3. QueryClient и умолчания

- **Создавать `QueryClient` один раз вне компонентов и получать его через `useQueryClient()`.** Клиент в теле рендера — новый пустой кэш на каждом рендере. Импорт синглтона в хуки мешает подменить клиент в тестах.
- **Задавать свежесть через `staleTime`, а не отключать `refetchOn*`.** Если сервер присылает уведомления об изменении всех сущностей, ставить глобально `staleTime: Infinity`: данные обновляет только инвалидация (раздел 8). Не ставить `'static'`: он игнорирует даже `invalidateQueries`; `'static'` — для того, что не меняется за сессию, например справочника типов шагов. Сущностям без уведомлений давать конечный `staleTime` по префиксу ключа. Плохо: `refetchOnWindowFocus: false` в каждом `useQuery` → хорошо:
  ```ts
  export const queryClient = new QueryClient({
    defaultOptions: { queries: { staleTime: Infinity, retry: shouldRetry, throwOnError: isUnexpectedError } },
  });
  queryClient.setQueryDefaults(metricQueries.all(), { staleTime: 30_000 });
  ```
  `setQueryDefaults` регистрировать от общего префикса к частному: в v5 настройки сливаются.
- **Настраивать `staleTime`, а не `gcTime`.** `staleTime` решает, когда данные устарели и нужен запрос; `gcTime` (5 минут) — когда удалить запрос без наблюдателей. `cacheTime` — устаревшее имя `gcTime`.
- **Задавать `retry` в умолчаниях функцией, которая повторяет только сбои транспорта.** По умолчанию запрос повторяется 3 раза с задержкой от 1 до 30 с, и всё это время пользователь видит спиннер. Ответ сервера с `error` — и прикладной («не найдено», «конфликт»), и протокольный (−32602 invalid params) — сам не исправится. Хорошо: `const shouldRetry = (count: number, error: ApiError) => error instanceof ConnectionError && count < 3`. Не задавать `retry` в отдельном `useQuery`: он перебьёт `retry: false` тестового клиента. До последней попытки ошибка лежит в `failureReason`, а `error` пуст.

## 4. Ключи и queryOptions

- **Держать ключ и `queryFn` вместе в фабрике `queryOptions` на сущность.** Раздельные фабрики ключей и функций расходятся. `queryOptions` ловит опечатки вроде `stallTime` и помечает ключ типом данных, поэтому `getQueryData(pipelineQueries.detail(id).queryKey)` типизирован. Одни и те же опции идут в `useQuery`, `useSuspenseQuery`, `useQueries` и префетч.
  ```ts
  export const pipelineQueries = {
    all: () => ["pipelines"] as const,
    lists: () => [...pipelineQueries.all(), "list"] as const,
    list: (filters: PipelineFilters) =>
      queryOptions({
        queryKey: [...pipelineQueries.lists(), filters],
        queryFn: ({ signal }) => listPipelines(filters, signal),
      }),
    detail: (id: PipelineId) =>
      queryOptions({
        queryKey: [...pipelineQueries.all(), "detail", id],
        queryFn: ({ signal }) => getPipeline(id, signal),
      }),
  };
  ```
- **Класть в ключ каждую переменную, от которой зависит `queryFn`.** При смене значения запрос выполнится сам и закэшируется отдельно. Плохо: `queryKey: ["runs"], queryFn: () => listRuns(status)` — смена `status` не вызовет запрос → хорошо: `queryKey: ["runs", "list", { status }]`. Включить `@tanstack/eslint-plugin-query`, правило `exhaustive-deps`.
- **Строить ключ от общего к частному.** Тогда `invalidateQueries({ queryKey: pipelineQueries.all() })` накроет списки и детали, а `pipelineQueries.lists()` — только списки. Порядок полей в объекте ключа не важен, порядок элементов массива — важен.
- **Приводить параметры ключа к одному типу.** `"42"` из параметров маршрута и `42` из ответа дают разные ключи, и обновление «не видно». Разбирать параметр маршрута один раз и принимать в фабрике брендированный `PipelineId`.
- **Не делать фабрику настраиваемой и не передавать дженерики в `useQuery`.** Параметр `Partial<UseQueryOptions>` ломает вывод `data`, а `useQuery<Pipeline>` — скрытый `as`, который к тому же ломает тип `select`. Тип выводится из `queryFn`, лишние опции добавляются на месте вызова: `useQuery({ ...pipelineQueries.detail(id), select: selectStepCount })`.
- **Менять параметры запроса через state или URL, а не через `refetch` и эффект.** `refetch` повторяет тот же ключ. Плохо: `refetch({ page: 2 })` или `useEffect(() => { refetch() }, [page])` → хорошо: `const [page, setPage] = useState(1)` и `page` в ключе.
- **Откладывать зависимый запрос через `enabled` или `skipToken`, но не выключать запрос насовсем.** `enabled: false` игнорирует инвалидацию, и уведомления сервера перестанут обновлять экран. `queryFn: runId ? ({ signal }) => getRun(runId, signal) : skipToken` сужает тип `runId`, но ломает `refetch()`; `enabled: runId !== undefined` типы не сужает.

## 5. Данные в компоненте

- **Проверять сначала данные, потом ошибку, потом загрузку.** Иначе ошибка фонового обновления заменит уже показанную таблицу экраном ошибки; о ней сообщит глобальный тост (раздел 6). Ожидаемые прикладные ошибки разбирать здесь же.
  ```tsx
  const runsQuery = useQuery(runQueries.list(filters));
  if (runsQuery.data) return <RunsTable runs={runsQuery.data} />;
  if (runsQuery.error) return <RunsError error={runsQuery.error} onRetry={() => runsQuery.refetch()} />;
  return <TableSkeleton />;
  ```
- **Различать `status` и `fetchStatus` и писать имена v5.** `isPending` — данных ещё нет, `isFetching` — идёт запрос, `isLoading` — `isPending && isFetching`, для ленивых запросов. `pending` вместе с `fetchStatus: 'paused'` значит «нет соединения»: показывать это, а не вечный спиннер. Устаревшее: `status: 'loading'` → `'pending'`, `isInitialLoading` → `isLoading`, `keepPreviousData: true` → `placeholderData: keepPreviousData`, `useErrorBoundary` → `throwOnError`, `onSuccess` и `onError` у `useQuery` удалены.
- **Держать результат запроса объектом и не деструктурировать его через rest.** Query подписывает компонент только на прочитанные поля, а rest читает все и перерисовывает на любое изменение. Плохо: `const { data, ...rest } = useQuery(...)` → хорошо: `const runsQuery = useQuery(...)`. Объект `runsQuery.data` к тому же не путается со вторым запросом. Правило линтера — `no-rest-destructuring`.
- **Брать производные данные через `select`, а не копировать их и не пересчитывать в эффекте.** Компонент перерисуется, только когда изменится результат `select`, даже если сервер обновил другие поля. Хорошо: `const selectFailedSteps = (run: Run) => run.steps.filter(isFailed)` в модуле и `useQuery({ ...runQueries.detail(runId), select: selectFailedSteps })`. Функцию без пропсов объявлять в модуле; стрелку с пропсами React Compiler стабилизирует сам, `useCallback` не нужен. Трансформацию, нужную всем потребителям, делать в функции запроса: `select` выполняется для каждого наблюдателя отдельно.
- **Для заглушек брать `placeholderData`, а не `initialData`.** `initialData` пишется в кэш как настоящие данные, и при `staleTime: Infinity` запрос не уйдёт. Плохо: `initialData: []` → хорошо: `placeholderData: []`. При смене фильтра или страницы сохранять прежние данные через `placeholderData: keepPreviousData`, а кнопку «Далее» блокировать по `isPlaceholderData`. `initialData` из кэша списка задавать только вместе с `initialDataUpdatedAt: () => queryClient.getQueryState(listKey)?.dataUpdatedAt`.
- **Не строить водопад запросов.** Независимые запросы ставить рядом в одном компоненте или в `useQueries`; запрос дочернего компонента, не зависящий от родителя, запускать раньше: `usePrefetchQuery(options)` перед `Suspense` или `queryClient.query(options)` по наведению. `prefetchQuery`, `ensureQueryData` и `fetchQuery` устарели. Префетч и компонент берут одни и те же `queryOptions`, иначе ключи разойдутся. Запрос внутри `lazy`-компонента ждёт сначала код, потом данные.
- **Не запускать запросы на уровне модуля и не передавать в `use` промис из рендера.** Запрос модуля стартует, даже если экран не откроется. `use(getPipeline(id))` создаёт новый промис после каждой приостановки, и fallback крутится вечно. Suspense видит `useSuspenseQuery`, но не `useQuery`.
- **Брать `useSuspenseQuery`, когда экрану нужна граница `Suspense`, и не писать `data!` в потомках.** Его `data` всегда определена; потомок читает тот же запрос по тем же опциям, и Query не повторит запрос. Несколько suspense-запросов одного компонента — через `useSuspenseQueries`: подряд идущие `useSuspenseQuery` выполняются последовательно. Смену ключа оборачивать в `startTransition`, иначе показанный экран спрячется за fallback; границы ставить по задуманному порядку появления, а не вокруг каждого компонента.

## 6. Ошибки запросов

- **Отправлять в Error Boundary только неожиданные ошибки.** Протокольные ошибки JSON-RPC (коды от −32700 до −32600) и ответ, не прошедший схему, — баги: их ловит граница через `throwOnError`. Прикладные коды сервера («не найдено», «нет прав», ошибки валидации) экран обрабатывает сам и показывает на месте. Хорошо: `throwOnError: isUnexpectedError` в умолчаниях (раздел 3), где `isUnexpectedError` смотрит на класс и `code`. Не заводить свой флаг `hasError` в компонентах. `throwOnError` работает и для мутаций.
- **Ставить Error Boundary вокруг независимых частей экрана и сбрасывать вместе с ним ошибку запроса.** Ошибка в панели логов не должна гасить граф пайплайна; корневая граница — запасная. Без `reset` кнопка «Повторить» снова покажет закэшированную ошибку.
  ```tsx
  const { reset } = useQueryErrorResetBoundary();
  return (
    <ErrorBoundary onReset={reset} fallbackRender={({ resetErrorBoundary }) => <PanelError onRetry={resetErrorBoundary} />}>
      <RunLogs runId={runId} />
    </ErrorBoundary>
  );
  ```
- **Показывать тост об ошибке из `QueryCache` и `MutationCache`, а не из компонентов и не из клиента JSON-RPC.** Эффект с тостом в хуке срабатывает у каждого наблюдателя, и тосты дублируются; клиент не знает, обработает ли ошибку экран. Для запроса тост нужен, только если данные уже на экране: первую ошибку показывает сам экран. Запросы и мутации, ошибку которых экран обрабатывает сам, помечать `meta: { errorToast: false }`.
  ```ts
  queryCache: new QueryCache({
    onError: (error, query) => {
      if (query.meta?.errorToast === false || query.state.data === undefined) return;
      toast.error(errorMessage(error));
    },
  }),
  mutationCache: new MutationCache({
    onError: (error, _variables, _result, mutation) => {
      if (mutation.meta?.errorToast !== false) toast.error(errorMessage(error));
    },
  }),
  ```
- **Типизировать ошибку и `meta` один раз через `Register`.** Тогда `error` в каждом запросе имеет тип корневого класса ошибок API, а опечатка в `meta` не скомпилируется. Конкретную ошибку сужать через `instanceof`.
  ```ts
  declare module "@tanstack/react-query" {
    interface Register {
      defaultError: ApiError;
      queryMeta: { errorToast?: false };
      mutationMeta: { errorToast?: false };
    }
  }
  ```

## 7. Мутации, инвалидация и оптимистичные обновления

- **Писать мутацию хуком в слое API: работу с кэшем — в `useMutation`, реакцию интерфейса — в колбэках `mutate`.** Колбэки `mutate` не вызываются после размонтирования и срабатывают только для последнего вызова, поэтому тост, закрытие диалога, редирект и `form.reset()` — там. Переменные передавать одним объектом.
  ```ts
  export function useRenamePipeline() {
    return useMutation({
      mutationFn: (input: RenamePipelineInput) => renamePipeline(input),
      onSuccess: (pipeline, _input, _result, { client }) => {
        client.setQueryData(pipelineQueries.detail(pipeline.id).queryKey, pipeline);
        return client.invalidateQueries({ queryKey: pipelineQueries.lists() });
      },
    });
  }
  // в компоненте
  renamePipeline.mutate({ id, name }, { onSuccess: () => closeDialog() });
  ```
- **Возвращать промис инвалидации из `onSuccess` или `onSettled`.** Тогда мутация остаётся в `pending`, пока данные не обновятся, и кнопка не разблокируется раньше. Несколько инвалидаций — через `Promise.all`.
- **Предпочитать инвалидацию ручной правке кэша.** Вставка в список на клиенте повторяет сортировку и фильтры сервера. Если мутация вернула объект целиком, записать его в детали через `setQueryData`, а списки инвалидировать. Правки кэша — только иммутабельные. Плохо: `(old) => { old.name = name; return old }` → хорошо: `(old) => old && { ...old, name }`.
- **Вызывать `mutate`, а не `mutateAsync`.** `mutateAsync` требует `catch`, иначе ошибка уйдёт в необработанные. Он нужен, только чтобы выстроить мутации в цепочку или запустить вместе.
- **Блокировать отправку на время мутации и не закрывать диалог до ответа.** `disabled={renamePipeline.isPending}` защищает от двойной отправки. У мутаций `isLoading` устарел — писать `isPending`.
- **Выстраивать мутации одной сущности в очередь через `scope: { id }`.** Иначе ранний запрос может завершиться позже и затереть поздний: сохранение позиций шагов после каждого перетаскивания — `` scope: { id: `pipeline-layout-${pipelineId}` } ``.
- **Делать оптимистичные обновления только для действий, которые почти не падают и требуют мгновенного отклика.** Переключатель «расписание включено» — да; создание пайплайна — нет, там `disabled` и спиннер. Оптимистичное обновление повторяет логику сервера на клиенте и плохо переносит одновременные изменения.
- **Если результат виден в одном месте, рисовать его из `variables`, не трогая кэш.** `{addStep.isPending && <StepRow step={addStep.variables} pending />}`. После ошибки `variables` сохраняются, и строку можно показать с кнопкой «Повторить» (`addStep.mutate(addStep.variables)`). В другом компоненте те же данные читать через `useMutationState({ filters: { mutationKey, status: "pending" }, select: (m) => m.state.variables })`.
- **Правя кэш оптимистично, сначала отменять текущие запросы.** Иначе запрос, который уже идёт, затрёт оптимистичные данные.
  ```ts
  onMutate: async ({ id, enabled }, { client }) => {
    const { queryKey } = scheduleQueries.detail(id);
    await client.cancelQueries({ queryKey });
    const previous = client.getQueryData(queryKey);
    client.setQueryData(queryKey, (old) => old && { ...old, enabled });
    return { previous };
  },
  onError: (_error, { id }, result, { client }) =>
    client.setQueryData(scheduleQueries.detail(id).queryKey, result?.previous),
  onSettled: (_data, _error, { id }, _result, { client }) =>
    client.invalidateQueries({ queryKey: scheduleQueries.detail(id).queryKey }),
  ```
  При нескольких параллельных оптимистичных мутациях инвалидировать только после последней: `if (client.isMutating({ mutationKey: ["schedules"] }) === 1)`. Проверять императивно, а не через `useIsMutating`, — иначе устаревшее замыкание.
- **Не смешивать `useOptimistic` и `useActionState` с мутациями Query.** Серверные мутации идут через `useMutation`: он даёт `isPending`, инвалидацию и общую обработку ошибок. Хуки React оставлять для локальных Actions без сервера.

## 8. Уведомления сервера и гонки

- **Подписываться на уведомления сервера одним эффектом на уровне приложения и отписываться в cleanup.** Подписки из каждого компонента дублируют обработку и текут при размонтировании.
  ```ts
  function useServerNotifications() {
    const queryClient = useQueryClient();
    useEffect(
      () => rpc.onNotification("entity.changed", ({ entity }) =>
        queryClient.invalidateQueries({ queryKey: [entity] }),
      ),
      [queryClient],
    );
  }
  ```
  Если обработчик читает пропсы или состояние, выносить эту часть в `useEffectEvent`, чтобы подписка не пересоздавалась на каждое изменение.
- **Отвечать на уведомление «что изменилось» инвалидацией, а не ждать в нём данных.** Сервер присылает сущность и `id`; инвалидация по корню ключа сущности обновит и списки, и детали, поэтому корень фабрики (`"pipelines"`) совпадает с именем сущности в уведомлении. Активные запросы перезапросятся, неактивные только пометятся устаревшими, поэтому лишних запросов нет.
- **Патчить кэш данными из уведомления только для частых мелких изменений больших наборов.** Пример — статусы шагов запущенного прогона, которые приходят несколько раз в секунду: инвалидация на каждое дала бы поток запросов. Сливать по `id` иммутабельно: `queryClient.setQueryData(runQueries.detail(runId).queryKey, (run) => run && { ...run, steps: run.steps.map((s) => (s.id === p.stepId ? { ...s, status: p.status } : s)) })`. Патч не учитывает добавление, удаление и сортировку; `setQueriesData` требует явный дженерик, поэтому по возможности патчить один ключ из `queryOptions`.
- **Связывать `onlineManager` с состоянием сокета.** Режим `networkMode: 'online'` следит только за `online`/`offline` браузера и не видит разрыв WebSocket: запросы падают и уходят в повторы. Хорошо: `onlineManager.setOnline(true)` в `open` клиента и `setOnline(false)` в `close` — запросы встанут в `paused` и продолжатся после переподключения.
- **После переподключения сокета инвалидировать весь кэш.** Уведомления за время разрыва потеряны, а при `staleTime: Infinity` `refetchOnReconnect` ничего не запросит: данные считаются свежими. Хорошо: `rpc.onReconnect(() => queryClient.invalidateQueries())`.
- **Защищать от гонки каждый асинхронный вызов в эффекте, который идёт мимо Query.** Query сам отбрасывает ответы для старого ключа, а ручной вызов — нет: при быстрой смене `stepId` старый ответ затрёт новый, и `async`/`await` этого не исправит. Сначала спросить, нельзя ли перенести вызов в `useQuery`; если нельзя, игнорировать результат после cleanup или отменять через `AbortController`.
  ```ts
  useEffect(() => {
    let active = true;
    const unsubscribe = rpc.subscribe("run.logs", { runId }, (line) => {
      if (active) appendLine(line);
    });
    return () => {
      active = false;
      unsubscribe();
    };
  }, [runId]);
  ```
  Не лечить гонку перемонтированием через `key={stepId}`: это прячет ошибку, сбрасывает фокус и перезапускает все эффекты поддерева.
