# Тесты React-кода

Читать перед тем, как писать или править тесты компонентов, хуков и экранов. Главное: тест работает с приложением так, как пользователь, — ищет элементы по роли и доступному имени, действует через user-event и ждёт результата через `findBy`, а сервер подменяет фейковым RPC-клиентом, не трогая хуки и компоненты. Общие правила тестов на Vitest (AAA, фабрики данных, фейки через `satisfies`, таймеры) — в `testing.md` скилла clean-code-typescript; тесты графа — в `react-flow.md`, форм по схеме — в `rjsf.md`.

## 1. Что тестировать и на каком уровне

- **Основным уровнем делать интеграционный тест экрана или фичи.** Рендерить экран со всеми провайдерами и фейковым сервером, действовать как пользователь и проверять то, что он видит. Тест на каждый компонент дерева ломается при рефакторинге и не проверяет, как части работают вместе. Плохо: отдельные тесты на `GraphToolbar`, `GraphTitle` и `GraphCanvas` с пропсами-заглушками → хорошо: тест экрана графа «переименовать граф → новое имя видно в заголовке».
- **Отдельно тестировать только переиспользуемое и чистую логику.** Общие компоненты (свои обёртки над shadcn/ui) тестировать по отдельности: их пользователь — разработчик. Преобразование ответа сервера в модель экрана, редьюсеры и сторы проверять юнит-тестами без рендера.
- **Формулировать ответственность компонента словами и тестировать только её.** Вход — пропсы и действия пользователя, выход — DOM и вызовы колбэков. Например: «показывает статус сервиса; кнопка „Перезапустить“ неактивна, пока сервис перезапускается». Тест должен пережить новую иконку и смену классов Tailwind.
- **Не проверять состояние, экземпляры, классы и то, какой дочерний компонент отрендерен.** Пользователь не видит ни state, ни `className`. Плохо: `expect(row).toHaveClass('bg-destructive')` или проверка, что отрендерен `<ErrorBanner>` → хорошо: `expect(within(row).getByText(/недоступен/i)).toBeInTheDocument()`. Снимки разметки не делать.
- **Проверять колбэк-проп мок-функцией через настоящее действие.** Плохо: достать проп и вызвать `props.onDelete()` → хорошо: `const onDelete = vi.fn<NodeCardProps['onDelete']>()`, клик по кнопке, `expect(onDelete).toHaveBeenCalledWith('node-7')`.
- **Менять пропсы через родителя, который их меняет, а не через `rerender`.** Так проверяется связка целиком. `rerender` — запасной путь, когда родителя нет, например у общего компонента.
- **Тестировать форму сценарием.** Начальные значения (`toHaveValue`), ввод, отправка, результат: вызов `onSubmit` с вычисленным значением или видимый итог. Действия и проверки внутри сценария могут чередоваться. Ошибки валидации React Hook Form появляются асинхронно: ждать их через `findBy`.

## 2. Тестовое окружение: render, провайдеры, настройка

- **Рендерить через свою функцию из тестовых утилит с теми же провайдерами, что у приложения.** Она сбрасывает фейковый RPC-клиент, создаёт свежий `QueryClient` и `user` и оборачивает компонент в общий провайдер приложения, включая `<Toaster />`. Тест импортирует её вместо `render` из `@testing-library/react`.
  ```tsx
  export function renderApp(ui: ReactElement, { handlers = {} }: { handlers?: FakeRpcHandlers } = {}) {
    const server = resetFakeRpc(handlers);
    const queryClient = createQueryClient({ queries: { retry: false } });
    const user = userEvent.setup();
    const view = render(ui, {
      wrapper: ({ children }) => <AppProviders queryClient={queryClient}>{children}</AppProviders>,
    });
    return { ...view, user, server, queryClient };
  }
  ```
- **Создавать `QueryClient` заново в каждом тесте и отключать повторы.** Общий клиент переносит кэш из теста в тест, а с тремя повторами по умолчанию тест ошибки упирается в таймаут. Брать фабрику клиента из приложения и переопределять только `retry: false`: тогда в тесте работает тот же глобальный обработчик ошибок с тостом.
- **Не задавать `retry` в `useQuery` и `queryOptions`.** Явный `retry` в запросе перебьёт `retry: false` тестового клиента. Повторы настраивать в `defaultOptions` или `setQueryDefaults`.
- **Готовить тест функцией, которую тест вызывает сам, а не в `beforeEach`.** `const { user, server } = renderApp(<GraphPage graphId="g1" />, { handlers })` в начале теста видно сразу, а `beforeEach` с `render` прячет подготовку и мешает передать тесту свои данные. `userEvent.setup()` вызывать до `render`.
- **Запрашивать через `screen`, а не деструктурировать запросы из результата `render`.** Плохо: `const { getByRole } = render(…)` → хорошо: `screen.getByRole(…)`. Из результата брать только `unmount`, `rerender` и то, что вернул свой хелпер; общий результат называть `view`, а не `wrapper`.
- **Не передавать в `render` опции `container` и `baseElement` ради порталов.** Диалоги, поповеры Base UI и тосты sonner рендерятся в `document.body`, а `screen` ищет по всему `body`. Исключение — компонент, которому нужен особый родитель, например строка таблицы внутри `<tbody>`.
- **Настроить setup-файл Vitest один раз.** Подключить матчеры `import '@testing-library/jest-dom/vitest'` и автоочистку: без `globals: true` в конфиге Vitest `cleanup` сам не вызовется, нужен `afterEach(() => { cleanup() })`. В тестах `cleanup` руками не вызывать. Если приложение рендерится в `StrictMode`, включить его и в тестах: `configure({ reactStrictMode: true })`.
- **Подключить `eslint-plugin-testing-library` и `eslint-plugin-jest-dom`.** Они ловят забытый `await`, `queryBy` в проверке наличия, лишний `act`.

## 3. Поиск элементов: роль, доступное имя, within

- **Выбирать запрос по приоритету: `getByRole` → `getByLabelText` → `getByPlaceholderText` → `getByText` → `getByDisplayValue` → `getByAltText` → `getByTitle` → `getByTestId`.** Первые запросы находят элемент так, как его находит пользователь, в том числе со скринридером; test id он не видит вовсе.
- **Искать почти всё через `getByRole` с опцией `name` — регулярным выражением с флагом `i`.** Доступное имя — текст кнопки, связанная метка, `aria-label`; оно собирается и из текста, разбитого на несколько элементов. Плохо: `getByText(/запустить/i)` на `<button><PlayIcon /><span>Запустить</span> пайплайн</button>` → хорошо: `getByRole('button', { name: /запустить пайплайн/i })`.
- **Если элемент не находится по роли, чинить разметку, а не тест.** Кнопке-иконке давать имя: `<Button size="icon" aria-label="Удалить узел ingest"><TrashIcon aria-hidden /></Button>` → `getByRole('button', { name: /удалить узел ingest/i })`. У `input` задавать `type`, каждое поле связывать с видимой меткой; `placeholder` метку не заменяет. Не добавлять `role`, дублирующий HTML: `<button role="button">` лишний.
- **Поле формы искать по роли с именем, поле пароля — через `getByLabelText`.** `getByRole('textbox', { name: /имя графа/i })` переживает переход с `<label>` на `aria-labelledby`. У `input type="password"` нет роли, поэтому для него `getByLabelText(/пароль/i)`.
- **Проверять состояние элемента опциями `*ByRole`.** `getByRole('tab', { selected: true })`, `getByRole('checkbox', { checked: true })`, `getByRole('button', { expanded: false })`, `getByRole('heading', { level: 2 })`, `getByRole('link', { current: 'page' })`. Роли сравниваются строкой: `checkbox` не найдёт `switch` из shadcn.
- **Сужать поиск через `within`, когда одинаковые элементы есть в разных местах.** Строка таблицы сервисов: `const row = screen.getByRole('row', { name: /payments-api/i })`, затем `within(row).getByRole('button', { name: /перезапустить/i })`. Два списка на экране различать доступным именем (`<ul aria-label="Входы">`, `getByRole('list', { name: /входы/i })`), а не `data-testid`. Элемент из списка брать через `getAllByRole('listitem')[2]`, а не `:nth-child`.
- **Не искать через `container.querySelector` по классам и id.** Если без несемантического поиска не обойтись, ставить `data-testid`: он явно обозначает отказ от семантики. `getByTestId` — для контейнера без роли или текста, который не удаётся предсказать.
- **Учитывать, что при открытом модальном диалоге элементы фона не находятся по роли.** Фон помечен `aria-hidden` или `inert`, и тест видит то же, что скринридер. Искать внутри диалога: `within(screen.getByRole('dialog', { name: /удалить граф/i }))`.
- **Подбирая запрос, читать вывод упавшего `getBy`.** `*ByRole` печатает DOM и список доступных ролей с именами. `screen.debug()` и `logRoles(container)` из готового теста убирать.

## 4. Действия и ожидание: user-event, findBy, waitFor, act

- **Действовать через `user` из `userEvent.setup()` и ждать каждый вызов.** user-event воспроизводит всё взаимодействие: фокус, нажатия клавиш, ввод — и не кликнет по скрытому или отключённому элементу. В v14 все методы асинхронные. Плохо: `fireEvent.change(input, { target: { value: 'etl' } })` или `userEvent.type(input, 'etl')` без `await` в стиле v13 → хорошо: `await user.type(input, 'etl')`.
- **Выбирать метод user-event по действию.** `type` — ввод в поле (сначала кликает по нему), `clear` — очистить, `keyboard('{Escape}')` — только клавиши, `selectOptions` — нативный `<select>` и `listbox`, `upload` — файлы, `tab()` с `toHaveFocus()` — клавиатурная навигация, `hover` — тултипы. Select из shadcn — не нативный: `await user.click(screen.getByRole('combobox', { name: /окружение/i }))`, затем `await user.click(await screen.findByRole('option', { name: 'prod' }))`.
- **Брать `fireEvent` только для того, что user-event не умеет.** Например, drag-and-drop с `dataTransfer`. Раскладку и перекрытия jsdom не считает: их проверять в браузере.
- **Брать `getBy` для того, что есть сейчас, `findBy` — для того, что появится, `queryBy` — только для проверки отсутствия.** Плохо: `expect(screen.queryByRole('alert')).toBeInTheDocument()` — при неудаче сообщение «null isn't in the document» → хорошо: `getByRole` для наличия и `expect(screen.queryByRole('alert')).not.toBeInTheDocument()` для отсутствия.
- **Ждать появления через `findBy`, а не через `waitFor` с `getBy`.** Плохо: `await waitFor(() => screen.getByRole('cell', { name: 'ingest' }))` → хорошо: `await screen.findByRole('cell', { name: 'ingest' })`. Ждать то, чего ждёт пользователь, — данные, а не исчезновение спиннера.
- **Класть в `waitFor` одно бросающее утверждение, без действий.** `waitFor` повторяет колбэк, пока тот бросает, поэтому клик внутри выполнится несколько раз, а второе утверждение упадёт только по таймауту. Пустой `waitFor(() => {})` ждёт лишь один тик. Хорошо: `await waitFor(() => expect(onSave).toHaveBeenCalledTimes(1))`, остальные проверки — после.
- **Ждать исчезновения через `waitForElementToBeRemoved(() => screen.queryByRole('dialog'))`.** Элемент должен быть в DOM в момент вызова, иначе функция бросит «already removed». Подходит для проверки «диалог закрылся после сохранения».
- **Проверять матчерами jest-dom, а не свойствами DOM.** Плохо: `expect(button.disabled).toBe(true)` → хорошо: `expect(button).toBeDisabled()`; также `toHaveValue`, `toBeChecked`, `toHaveFocus`, `toHaveTextContent`.
- **Не оборачивать в `act` `render`, `fireEvent` и действия user-event.** Они уже обёрнуты. `act` нужен, когда тест сам вызывает обновление вне Testing Library: сдвигает фейковые таймеры или вызывает функцию из `result.current` у `renderHook`. Импортировать его из `@testing-library/react`.
- **Чинить предупреждение «not wrapped in act(...)», а не глушить его.** Обычно это обновление состояния после конца теста: запрос ещё летит, а проверки уже кончились. Сначала дождаться итогового состояния через `findBy`; если оно неважно для теста — сделать так, чтобы операция не завершалась (обработчик фейка возвращает вечный промис).

## 5. Фейковые таймеры

- **Включать фейковые таймеры в `beforeEach`, а в `afterEach` прогонять отложенные и возвращать настоящие.** Без `runOnlyPendingTimers` не выполнятся задачи, запланированные компонентами и библиотеками, а без `useRealTimers` фейковое время утечёт в следующий тест.
- **Передавать user-event функцию сдвига времени.** user-event делает паузы через `setTimeout`, и без неё тест зависнет. `delay: null` не использовать.
- **Сдвигать время внутри `act` и проверять после этого через `getBy`.** Сдвиг запускает обновления состояния вне Testing Library. `findBy` и `waitFor` сами опрашивают DOM по таймерам и с фейковыми таймерами Vitest могут не дождаться.
  ```tsx
  beforeEach(() => { vi.useFakeTimers(); });
  afterEach(() => { vi.runOnlyPendingTimers(); vi.useRealTimers(); });

  it('searches nodes after the user stops typing', async () => {
    const user = userEvent.setup({ advanceTimers: vi.advanceTimersByTime });
    const onSearch = vi.fn<(query: string) => void>();
    render(<NodeSearch onSearch={onSearch} />);

    await user.type(screen.getByRole('searchbox', { name: /поиск узлов/i }), 'ingest');
    expect(onSearch).not.toHaveBeenCalled();
    await act(() => vi.advanceTimersByTimeAsync(300));

    expect(onSearch).toHaveBeenCalledExactlyOnceWith('ingest');
  });
  ```

## 6. Серверные данные: фейковый JSON-RPC и TanStack Query

- **Подменять сервер фейковым RPC-клиентом, а не хуки, `queryOptions` и `useQuery`.** Функции запросов импортируют единственный клиент `rpc` из модуля клиента, поэтому фейк подменяет этот модуль один раз в setup-файле Vitest: `vi.mock('@/lib/api-client', async () => ({ rpc: (await import('./fake-rpc')).fakeRpc }))`. Всё выше транспорта остаётся настоящим: `queryFn`, разбор ответа схемой, превращение ошибки в `RpcError`, кэш, инвалидация. Плохо: `vi.mock('./use-graph', () => ({ useGraph: () => ({ data: graph }) }))` — тест не заметит неверный ключ или сломанную схему → хорошо: обработчик `'graph.get': () => buildGraph({ name: 'billing-etl' })`.
- **Строить фейк на обработчиках по методам и бросать на неизвестный метод.** Без обработчика тест упадёт с понятным сообщением, а не зависнет на ожидании ответа. Обработчики возвращают сырой JSON, как сервер, поэтому неверные тестовые данные упадут на той же схеме, что и настоящий ответ. Фейк реализует тот же интерфейс `RpcClient`, а `renderApp` сбрасывает его перед каждым тестом.
  ```tsx
  type Listener = (params: unknown) => void;
  let handlers: FakeRpcHandlers = {};
  const listeners = new Map<string, Set<Listener>>();

  export const fakeRpc = {
    call: async (method: string, params: unknown) => {
      const handler = handlers[method];
      if (!handler) throw new Error(`No fake handler for ${method}`);
      return handler(params);
    },
    onNotification: (method: string, listener: Listener) => {
      const methodListeners = listeners.get(method) ?? new Set<Listener>();
      listeners.set(method, methodListeners.add(listener));
      return () => { methodListeners.delete(listener); };
    },
    // subscribe, subscribeStatus, getStatus, onReconnect — по тому же образцу
  } satisfies RpcClient;

  export function resetFakeRpc(next: FakeRpcHandlers) {
    handlers = next;
    listeners.clear();
    return {
      notify: (method: string, params: unknown) => {
        for (const listener of listeners.get(method) ?? []) listener(params);
      },
      listenerCount: (method: string) => listeners.get(method)?.size ?? 0,
    };
  }
  ```
- **Держать данные фейка в изменяемом хранилище, а не в захардкоженных ответах.** Тогда мутация `graph.rename` меняет хранилище, инвалидация перезапрашивает `graph.get`, и тест проверяет видимый результат — новое имя в заголовке, — как с настоящим сервером. Проверять сам вызов метода стоит, только когда вызов и есть требуемый эффект, например запуск пайплайна. Обработчики группировать по фичам рядом с их слоем API.
- **Проверять загрузку, ошибку и пустой ответ отдельными тестами с нужным обработчиком.** Загрузка — обработчик возвращает промис, который не разрешается: `'graph.get': () => new Promise(() => {})`. Ошибка — обработчик бросает `new RpcError(-32004, 'Graph not found')`. Пустой список — `() => []`.
- **Проверять, что ожидаемая ошибка показана на месте и не дублируется глобальным тостом.** Тестовый провайдер рендерит тот же `<Toaster />` и тот же обработчик ошибок, что приложение, поэтому видно оба канала.
  ```tsx
  it('shows "not found" without a global toast', async () => {
    renderApp(<GraphPage graphId="g404" />, {
      handlers: { 'graph.get': () => { throw new RpcError(-32004, 'Graph not found'); } },
    });

    expect(await screen.findByRole('heading', { name: /граф не найден/i })).toBeInTheDocument();
    expect(screen.queryByText(/graph not found/i)).not.toBeInTheDocument();
  });
  ```
  Серверный сбой, который запрос отправляет в Error Boundary, проверять по тексту fallback. React 19 пишет перехваченную ошибку в консоль; шум убирает `render(ui, { onCaughtError: () => {} })`.
- **Проверять реакцию на уведомление сервера через `notify` фейка.** Изменить данные в хранилище фейка, вызвать `server.notify('entity.changed', { entity: 'nodes', id: 'n1' })` и дождаться нового значения через `findBy`. Так проверяется вся цепочка: подписка, инвалидация по ключу, перезапрос.
- **Тестировать кастомный хук через компонент; `renderHook` — только для общего хука или хука без UI.** `renderHook` уместен для общего `useDebouncedValue` или для подписки на уведомления, у которой нет своей разметки: отрендерить хук с обёрткой из тех же провайдеров, вызвать `notify` и проверить `queryClient.getQueryState(graphQueries.detail('g1').queryKey)?.isInvalidated`. После `unmount()` проверять `expect(server.listenerCount()).toBe(0)`: подписка снята.
- **Помнить три особенности `renderHook`.** `result.current` — последнее закоммиченное значение, поэтому не сохранять его в переменную до действия. Функции из `result.current`, меняющие состояние, вызывать внутри `act`. `initialProps` не попадают в `wrapper`, а `rerender()` без аргументов передаёт хуку `undefined`, а не прежние пропсы.
- **Сам RPC-клиент тестировать отдельно, подменив сокет.** Через фейковый сокет проверить, что ответ находит промис по `id`, поле `error` превращается в `RpcError`, `abort` отклоняет промис, а сообщение без `id` уходит подписчикам. Компонентные тесты это не повторяют.

## 7. Моки: что подменять и что нет

- **Подменять только границы, которые тест не может пройти по-настоящему.** Сервер — фейковым RPC-клиентом; API браузера, которых нет в jsdom, — в setup-файле или в функции подготовки теста (`vi.stubGlobal('matchMedia', …)`). Свои компоненты, хуки, React Hook Form, Zod и компоненты shadcn/ui не мокать: тест должен проверять, что они работают вместе.
- **Мокать дочерний компонент, только если он мешает тесту.** Например, библиотека анимаций заставляет ждать конца перехода. Мок должен достаточно близко повторять поведение настоящего модуля: сразу рендерить детей, а не возвращать `null`.
- **Отдавать контекст через провайдер с тестовым значением, а не мокать хук контекста.** Текущего пользователя и его права — через фейковый ответ сервера; роутер — через memory-роутер с начальным адресом, а не `vi.mock` модуля роутера. Права в UI — только удобство: тест скрытой кнопки проверяет интерфейс, а не доступ, доступ проверяют тесты сервера.

## 8. Цикл разработки и e2e

- **Вести компонент циклом red-green-refactor сверху вниз.** Начинать с теста экрана с позиции пользователя: «открыть граф → увидеть узлы → переименовать». Писать минимальный код, даже захардкоженный список, чтобы тест позеленел, затем выделять компоненты и хуки на зелёных тестах. Компонент можно сначала объявить прямо в файле теста и перенести, когда он устоится.
- **Перед кодом разбивать фичу на маленькие задачи и упорядочивать их: основной сценарий → граничные случаи → ошибки.** Каждой задаче сопоставить тест: «показывает узлы», «показывает пустое состояние», «показывает „не найдено“», «сохраняет новое имя».
- **Покрывать e2e-тестами на Playwright только основной сценарий критичных путей.** Вход, открытие дашборда, создание и сохранение графа. Всё, что проверяется интеграционным тестом, туда не переносить. Поведение, которому нужна раскладка, — перетаскивание узлов, рёбра графа, видимость за прокруткой — проверять здесь, а не в jsdom.
- **Гонять e2e против настоящего бэкенда в тестовом окружении.** Иначе e2e повторяет интеграционные тесты и не заметит, что контракт JSON-RPC разошёлся с сервером. Собирать продакшен-сборку (`vite build` и `vite preview`), локально запускать с окном браузера, в CI — headless.
- **Писать e2e теми же локаторами по роли и без фиксированных пауз.** `page.getByRole('button', { name: /сохранить/i })` и `await expect(page.getByRole('heading', { name: 'billing-etl' })).toBeVisible()` вместо `page.waitForTimeout(500)`. Каждый тест создаёт свои данные и не зависит от того, что оставил предыдущий.
