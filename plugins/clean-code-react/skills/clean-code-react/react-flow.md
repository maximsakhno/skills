# Графы на React Flow 13

Читать перед работой с `@xyflow/react`: редактором или просмотром графа, кастомными узлами и рёбрами, раскладкой, тестами графа. Главное: React Flow — управляемый компонент вроде `<input>`. Узлы и рёбра — неизменяемые объекты в вашем состоянии, серверные данные остаются в кэше Query, а компоненты подписываются только на нужный срез стора.

## 1. Где держать nodes и edges

- **По умолчанию делать поток контролируемым.** Передавать `nodes`, `edges`, `onNodesChange`, `onEdgesChange` и `onConnect`. Сама библиотека хранит только viewport, а массив без `onNodesChange` даёт граф, который нельзя перетаскивать («Trying to drag a node that is not initialized»).
- **Для простого графа брать `useNodesState` и `useEdgesState`.** Они возвращают `[nodes, setNodes, onNodesChange]` и избавляют от ручного обработчика. Свой обработчик писать, только если он делает что-то сверх применения изменений, например отправляет удаления на сервер (раздел 2).
- **Применять изменения через `changes.applyTo()` в функциональном обновлении.** Так обработчик не зависит от замыкания. `applyNodeChanges` и `applyEdgeChanges` в v13 не экспортируются. Плохо: `setNodes((nds) => applyNodeChanges(changes, nds))` → хорошо: `setNodes((nds) => changes.applyTo(nds))`.
- **Выносить nodes, edges и действия в стор на Zustand, когда узлам нужно менять общее состояние.** Это лучше, чем класть функции в `node.data`. Стор держит `nodes`, `edges`, `onNodesChange: (changes) => set({ nodes: changes.applyTo(get().nodes) })`, `onConnect` и доменные действия вроде `setStepRetries`. Компонент читает их через `usePipelineStore(useShallow(selector))`.
- **Хранить производное, которое нужно многим компонентам, отдельным полем стора.** Фильтр по всем узлам в рендере перерисует компонент на каждом кадре перетаскивания. Плохо: `useNodesStore((s) => s.nodeLookup)` и `filter((n) => n.selected)` в рендере → хорошо: `usePipelineStore((s) => s.selectedNodeIds)`.
- **Обновлять узел только новым объектом, и узел, и его `data`.** Мутацию React Flow не заметит. Плохо: `node.hidden = true; return node` → хорошо: `({ ...node, hidden: true })`, для data — `({ ...node, data: { ...node.data, retries } })`.
- **Неконтролируемый поток (`defaultNodes`, `defaultEdges`) брать, только если данные графа не нужны снаружи.** Менять его через `useReactFlow()` внутри `ReactFlowProvider`, а не через `onInit`.

## 2. Данные графа с сервера

- **Считать nodes и edges рабочей копией серверных данных, как значения формы.** Копия в state не получает фоновых обновлений, но React Flow требует локальный массив: позиции меняются на каждом кадре drag. Поэтому копию делать осознанно и в одном месте: дочерний компонент рендерится, когда `data` уже есть, и берёт её как начальное значение.
  ```tsx
  function PipelinePage({ pipelineId }: { pipelineId: string }) {
    const graphQuery = useQuery({ ...pipelineQueries.graph(pipelineId), staleTime: Infinity });
    if (graphQuery.data) return <PipelineEditor key={pipelineId} graph={graphQuery.data} />;
    if (graphQuery.error) return <GraphError error={graphQuery.error} />;
    return <GraphSkeleton />;
  }

  function PipelineEditor({ graph }: { graph: PipelineGraph }) {
    const [nodes, setNodes, onNodesChange] = useNodesState<AppNode>(toFlowNodes(graph));
    const [edges, setEdges, onEdgesChange] = useEdgesState<AppEdge>(toFlowEdges(graph));
    // ...
  }
  ```
- **Не синхронизировать `data` с nodes через эффект.** Начальное значение state применяется только при монтировании, а эффект даёт лишний рендер и затирает правки пользователя. Чтобы сбросить копию при смене графа, ставить `key={pipelineId}` на компонент с `useNodesState`. Плохо: `useEffect(() => setNodes(toFlowNodes(data)), [data])` → хорошо: `<PipelineEditor key={pipelineId} graph={data} />`.
- **Копировать в узлы только структуру и раскладку, а часто меняющиеся поля читать из кэша внутри узла.** Статус шага или счётчики, которые сервер обновляет уведомлениями, в `node.data` устареют. Узел сам вызывает `useQuery` с `select` по своему id и перерисовывается только при смене своего поля. Пример: `const status = useQuery({ ...pipelineQueries.runStatus(data.pipelineId), select: (run) => run.steps[id]?.status }).data`.
- **Сохранять на сервер только durable-поля.** У узла это `id`, `type`, `data`, `position`, у ребра — `source`, `target`, `sourceHandle`, `targetHandle`. `width`/`height` хранить только у узлов фиксированного размера: они задают размер inline-стилем. `selected`, `measured`, `dragging` и `resizing` — локальное состояние.
- **Отправлять изменения мутацией по событию, а не на каждый кадр.** Позицию сохранять в `onNodeDragStop`, удаления — выбрав их из changeset через `getByType('remove')`.
  ```tsx
  const onNodesChange: OnNodesChange<AppNode> = (changes) => {
    setNodes((nds) => changes.applyTo(nds));
    const removedIds = changes.getByType('remove').map((change) => change.id);
    if (removedIds.length > 0) deleteSteps.mutate({ stepIds: removedIds });
  };
  const onNodeDragStop: OnNodeDrag<AppNode> = (_event, node) => {
    moveStep.mutate({ stepId: node.id, position: node.position });
  };
  ```
- **Брать id узла из id сущности, а не из индекса массива.** React Flow использует `node.id` как ключ и для связи рёбер с узлами. С индексом после удаления или сортировки узлы обмениваются состоянием, а рёбра цепляются не к тем узлам. Плохо: `id: String(index)` → хорошо: `id: String(step.id)`.

## 3. Типы узлов и их регистрация

- **Описывать каждый тип узла как `Node<Data, 'typeName'>` и собирать union `AppNode`.** `typeName` совпадает с `node.type` и ключом `nodeTypes`. Рёбра — `Edge<Data, 'name'>` и `AppEdge`. Компонент типизировать `NodeProps<StepNode>` и `EdgeProps<DataFlowEdge>`.
- **Объявлять `data` узла через `type`, а не `interface`.** Data должна быть совместима с `Record<string, unknown>`, а у interface нет неявной index signature.
- **Объявлять `nodeTypes` и `edgeTypes` вне компонента и проверять через `satisfies`.** Объект из рендера новый на каждом рендере: React Flow предупреждает и перерисовывает граф. `satisfies NodeTypes` проверит компоненты и сохранит точный тип. `useMemo` нужен, только если набор типов правда меняется во время работы.
  ```tsx
  const nodeTypes = { step: StepNode, trigger: TriggerNode } satisfies NodeTypes;
  const edgeTypes = { data: DataEdge } satisfies EdgeTypes;
  ```
- **Писать `node.type` точно как ключ `nodeTypes`, с учётом регистра.** Иначе React Flow молча подставит `default` с предупреждением «Node type not found». Плохо: `type: 'Step'` при `{ step: StepNode }`.
- **Держать константами модуля и остальные объекты в props `<ReactFlow>`.** Это `defaultEdgeOptions`, `fitViewOptions`, `snapGrid`, `panOnDrag={[1, 2]}`, `ariaLabelConfig`.
- **Передавать union в generics хуков и обработчиков.** `useReactFlow<AppNode, AppEdge>()`, `useNodesData<AppNode>(ids)`, `OnNodesChange<AppNode>`, `OnNodeDrag<AppNode>`. TypeScript не сверяет generics с реальным графом, поэтому union обновлять при каждом новом типе узла.
- **Сужать узел по `node.type`, а если в union есть `BuiltInNode` — type guard'ом.** Встроенные узлы принимают любую строку как `type`, и проверка `node.type === 'step'` перестаёт сужать `data`. Пример: `function isStepNode(node: AppNode): node is StepNode`, затем `nodes.filter(isStepNode)`.

## 4. Кастомные узлы, handles и рёбра

- **Писать свои узлы вместо встроенных `input`/`default`/`output`.** React Flow оборачивает компонент в интерактивный контейнер и передаёт `id`, `data`, `selected`, `dragging`, `positionAbsoluteX`/`Y` через `NodeProps`. Стили кастомный узел задаёт сам.
- **Ставить `nodrag` на интерактивные элементы внутри узла.** Поля ввода, кнопки, слайдеры и триггеры меню иначе начинают перетаскивать узел. Элементу, по которому не должен панорамироваться холст, — `nopan`, прокручиваемому содержимому — `nowheel`.
- **Держать значение поля ввода в узле в локальном state, а в `data` писать параллельно.** Обновление `node.data` приходит с задержкой, и курсор прыгает. Это осознанное исключение из единого источника истины. Если полей ввода нет, читать и писать `data` напрямую через `updateNodeData`.
- **Показывать выделение по prop `selected` или по классу `selected` обёртки.** В Tailwind 4: `in-[.selected]:ring-2`. Узлы-подписи и фоновые группы делать неинтерактивными: `draggable: false`, `selectable: false`.
- **Удалять элементы через `deleteElements`, а не фильтром `setNodes`.** Фильтр оставляет висеть рёбра удалённого узла. Плохо: `setNodes((nds) => nds.filter((n) => n.id !== id))` → хорошо: `deleteElements({ nodes: [{ id }] })` — удалит и связанные рёбра и вернёт удалённое.
- **Давать уникальный `id` каждому handle, если на узле несколько handles одного типа.** Ребро ссылается на них через `sourceHandle` и `targetHandle`; без id рёбра цепляются не к тому handle или не создаются.
- **Вызывать `useUpdateNodeInternals()(nodeId)` после изменения числа или позиции handles.** В том числе когда handles строятся по портам шага, пришедшим с сервера. Иначе рёбра не появятся или встанут криво.
- **Скрывать handle через `visibility: hidden` или `opacity: 0`, а не `display: none`.** React Flow измеряет handle, а `display: none` даёт ему размер 0.
- **Ограничивать соединения одной функцией `isValidConnection`.** По умолчанию к handle можно подключить сколько угодно рёбер. Функция вызывается и для рёбер, добавленных программно. Handle, который и вход, и выход, требует `connectionMode={ConnectionMode.Loose}`.
- **Строить путь ребра через `BaseEdge` и `getBezierPath`, `getSmoothStepPath` или `getStraightPath`.** Передавать в них и `sourcePosition`/`targetPosition`: без них ребро входит в handle под странным углом. Step-ребро — `getSmoothStepPath` с `borderRadius: 0`.
- **Метки и кнопки ребра рендерить в `<EdgeLabelRenderer>`.** Это портал вне SVG. Позиция — `transform: translate(-50%, -50%) translate(${labelX}px, ${labelY}px)` с `position: absolute`, у интерактивной метки — `pointer-events: all` и классы `nodrag nopan`.
- **Задавать тип и data нового ребра в `onConnect`, общие опции — в `defaultEdgeOptions`.** Пример: `setEdges((eds) => addEdge({ ...connection, type: 'data', data: { key: 'rowCount' } }, eds))`. Поднять рёбра над узлами — `defaultEdgeOptions = { zIndex: 1 }`.
- **Передавать данные между узлами через `useNodeConnections` и `useNodesData`, а производное вычислять при рендере.** `updateNodeData(id, partial)` сливает поля с `data`, `{ replace: true }` заменяет data целиком. Сумму или статус по входам считать прямо в рендере узла-получателя, а не копировать эффектом в свой `data`. Плохо: `useEffect(() => updateNodeData(id, { total }), [inputs])` → хорошо: `const total = inputsData.reduce((sum, n) => sum + n.data.value, 0)`.

## 5. Хуки, провайдер и производительность

- **Оборачивать в `ReactFlowProvider` компонент, который вызывает хуки React Flow, снаружи этого компонента.** Провайдер нужен, если хуки работают вне `<ReactFlow>` (боковая панель, тулбар) или на странице несколько графов. Плохо: `function Flow() { useReactFlow(); return <ReactFlowProvider><ReactFlow /></ReactFlowProvider> }` → хорошо: `function FlowPage() { return <ReactFlowProvider><Flow /></ReactFlowProvider> }`.
- **Для действий брать `useReactFlow()`.** `updateNodeData`, `deleteElements`, `fitView`, `screenToFlowPosition`, `changeParent`. Хук не подписывает компонент на изменения узлов.
- **Читать состояние в обработчике императивно, без подписки.** `getNodes()`, `getEdges()` или `useReactFlowStoreApi().nodesStore.getState().nodeLookup`. Так компонент не перерисовывается на каждом кадре drag.
- **Подписываться на минимальный срез специализированными хуками.** `useNodesStore`, `useEdgesStore`, `useViewportStore`, `useOptionsStore`, `useConnectionStore`, `useSelectionStore`, а для одного элемента — `useNode(id)` и `useEdge(id)`. Селектор возвращает примитив или стабильную ссылку: `useNodesStore((s) => s.nodeLookup.get(source)?.data)`.
- **Селектор, который собирает объект, оборачивать в `useShallow` или `useEqualSelector`.** Хуки `use…Store` в v13 не принимают функцию сравнения, а новый объект на каждый вызов перерисовывает компонент. Плохо: `useOptionsStore((s) => ({ minZoom: s.minZoom, maxZoom: s.maxZoom }))` → хорошо: `useOptionsStore(useShallow((s) => ({ minZoom: s.minZoom, maxZoom: s.maxZoom })))`.
- **Не использовать `useNodes()` и `useViewport()` в продуктовых компонентах.** `useNodes()` перерисовывает компонент при любом изменении любого узла, `useViewport()` — на каждом кадре pan и zoom. Это инструменты отладки.
- **Выносить подписку из компонента, который рендерит `<ReactFlow>`, в маленький компонент.** Хук перерисовывает весь компонент, который его вызвал, вместе с графом. Плохо: счётчик выделенных шагов прямо в `PipelineEditor` → хорошо: `<Panel><SelectionSummary /></Panel>`, где подписка живёт внутри. Для состояния соединения — узкий селектор: `useConnection((c) => c.inProgress)`.
- **Не мемоизировать вручную узлы, рёбра и колбэки.** React Compiler делает это в приложении, а с v13 им скомпилирована и сама библиотека. Это касается и колбэка для `useOnSelectionChange`. `memo` и `useCallback` из примеров документации — для проектов без компилятора.
- **Сворачивать большие деревья через `node.hidden`.** Показывать ограниченное число узлов и раскрывать детей по клику новым объектом `{ ...node, hidden: !node.hidden }`.

## 6. Раскладка, вложенность, стили и React Flow UI

- **Считать раскладку по событию, а не на каждом рендере.** Функция `getLayoutedElements(nodes, edges, options)` чистая и лежит вне компонента. Вызывать её по кнопке или после загрузки, затем `fitView()`. Внутри хуков раскладки брать `getNodes()`/`getEdges()`, а не подписку на nodes.
- **Брать размеры для раскладки из `node.measured` после `useNodesInitialized()`.** Не читать их из DOM через `querySelector`. Dagre возвращает центр узла, а React Flow ставит узел за левый верхний угол, поэтому позицию сдвигать на половину размера.
- **Выбирать библиотеку раскладки по форме графа.** Dagre — деревья и DAG (кроме подпотоков со связями наружу), elkjs — сложные случаи ценой асинхронности, d3-flextree — дерево с узлами разного размера.
- **Задавать вложенность через `parentId` и `extent: 'parent'`.** Ребёнок позиционируется относительно родителя, но в DOM в него не вложен. `extent: 'parent'` без `parentId` даёт предупреждение. Перенос в другой родитель — `changeParent(id, parentId)`, он сохраняет экранную позицию.
- **Объявлять порядок слоёв в главном CSS до импортов.** Тогда preflight Tailwind 4 не ломает React Flow, а утилиты его перекрывают. Не импортировать стили React Flow в `App.tsx`. Без стилей рёбер нет вовсе.
  ```css
  @layer theme, base, xyflow, components, utilities;
  @import 'tailwindcss';
  @import '@xyflow/react/style.css';
  ```
- **Тёмную тему отдавать сайту.** React Flow 13 сам следует классу `dark` у предка, который ставит тема shadcn, иначе — настройке ОС. `forceColorMode` — только чтобы зафиксировать режим; в своём CSS использовать `light-dark()`.
- **Переопределять CSS-переменные на `.react-flow`, без суффикса `-default`.** Пример: `.react-flow { --xy-node-background-color: var(--card) }`. Внутренние классы из исходников не трогать: часть из них нужна для работы.
- **Давать обёртке графа высоту.** Фиксированную или через flex и `h-full`, иначе «The React Flow parent container needs a width and a height».
- **Добавлять компоненты React Flow UI через shadcn CLI и править их как свой код.** `npx shadcn@latest add https://ui.reactflow.dev/base-node` копирует код в `components` и ставит зависимости. Свои узлы строить из `BaseNode`, `BaseNodeHeader`, `BaseNodeContent`, `BaseNodeFooter`, handles — из `BaseHandle` и `LabeledHandle`. Состояние узла выражать классами: `cn('…', { 'border-destructive': status === 'failed' })`.
- **Брать готовые рёбра React Flow UI, когда они подходят:** `DataEdge` показывает поле `data` источника, `ButtonEdge` — кнопку действия.

## 7. Доступность и тесты

- **Оставлять клавиатурную доступность включённой.** `nodesFocusable` и `edgesFocusable` по умолчанию `true`: Tab, Enter/Space — выбрать, Escape — снять выбор, стрелки — сдвинуть. `disableKeyboardA11y` отключает только перемещение стрелками.
- **Не ставить узлу `ariaRole: 'button'`, если внутри есть интерактивные элементы.** `ariaRole` применяется к обёртке; роль давать самому интерактивному элементу. Прочие атрибуты (`aria-roledescription`, `data-*`) передавать через `domAttributes`.
- **Переводить тексты для экранных читалок через `ariaLabelConfig`.** Ключи вроде `node.a11yDescription.default` и `controls.zoomIn.ariaLabel`.
- **Давать подписи кнопкам-иконкам в узлах и уникальные id полям.** Пример: `aria-label="Действия шага"` у триггера меню, `` id={`retries-${id}`} `` у поля. Одинаковый `id="name"` во всех узлах дублирует id в DOM.
- **Сквозное поведение графа — перетаскивание, рёбра, раскладку — проверять в Playwright.** React Flow измеряет DOM, чтобы рисовать рёбра, а jsdom ничего не измеряет.
- **В Vitest с jsdom вызывать в setup-файле `mockReactFlow()` из документации.** Функция подменяет `ResizeObserver`, `DOMMatrixReadOnly`, `offsetWidth`/`offsetHeight` и `SVGElement.getBBox`. Граф рендерить в контейнере с явными `width` и `height`.
- **Рёбра ждать через `findBy…` или `waitFor`.** Они появляются только после измерения узлов. Для мышиных событий в jsdom отключать d3-drag: `nodesDraggable={false} panOnDrag={false}`.
- **Искать узлы по роли и подписи, `data-testid` — только если доступного имени нет.** Атрибуты на обёртку узла ставятся через `domAttributes: { 'data-testid': … }`; внутри своего узла `getByRole('button', { name: 'Действия шага' })` надёжнее.

## 8. Переход с 12 на 13 и типичные ошибки

- **Писать API v13, а не v11–12 из старых примеров.**

  | Устарело | Писать |
  | --- | --- |
  | пакет `reactflow`, импорт по умолчанию | `import { ReactFlow } from '@xyflow/react'` |
  | `applyNodeChanges`, `applyEdgeChanges`, `NodeChange[]` | `changes.applyTo()`, `NodeChangeset`, `getByType`, `getForNode` |
  | `NodePositionChange`, `NodeSelectionChange` | `PositionChange`, `SelectionChange`, `RemoveChange` и т. д. |
  | `useStore(selector, shallow)`, `useStoreApi()` | `useNodesStore` и другие хуки сторов с `useShallow`; `useReactFlowStoreApi()` |
  | `useHandleConnections`, `getHandleConnections` | `useNodeConnections`, `getNodeConnections({ nodeId, type, handleId })` |
  | `colorMode="dark"` | класс `dark` или `data-theme` у предка; `forceColorMode` |
  | `@xyflow/react/dist/style.css` | `@xyflow/react/style.css` в слое `xyflow` |
  | `node.width` как измеренный размер, `parentNode` | `node.measured`, `parentId` |
  | `onEdgeUpdate`, `project`, `xPos`/`yPos`, `nodeInternals` | `onReconnect`, `screenToFlowPosition`, `positionAbsoluteX`/`Y`, `nodeLookup` |
- **Задавать `fitViewOptions.padding` в пикселях или строкой с процентами.** В v13 число без единиц — пиксели, а не доля. Плохо: `padding: 0.1` → хорошо: `padding: '10%'` или `padding: 24`.
- **Проверять результат анимации viewport.** Прерванная анимация резолвит промис значением `false`: `const reached = await fitView({ duration: 300 })`. Сразу после `setNodes` `fitView()` может сработать до рендера новых позиций: вызывать его после рендера, например в `requestAnimationFrame`.
- **Чинить типичные ошибки по сообщению.**
  - «Seems like you have not used zustand provider as an ancestor» — две версии `@xyflow/react` в зависимостях или хук вне `<ReactFlow>` и `<ReactFlowProvider>`. Оставить одну версию, переустановив зависимости с чистым lock-файлом.
  - «It looks like you have created a new nodeTypes or edgeTypes object» — вынести типы из компонента.
  - «Couldn't create edge for source/target handle id» — handle с таким `id` нет в узле или не вызван `updateNodeInternals` после смены handles.
  - «Handle: No node id found», «useNodeConnections: No node ID found» — `<Handle>` и хук вызваны вне кастомного узла; хуку передать id узла явно.
  - Неверные координаты мыши в `<canvas>` внутри узла — делить на `getZoom()`: узлы масштабируются CSS-трансформом.
