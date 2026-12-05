<p align="center">
  <img src="assets/logo.png" alt="Логотип clean-code-react" width="256">
</p>

# clean-code-react

Плагин для Claude Code: агент пишет, правит и ревьюит React-код так, чтобы приложение получалось качественным. Экран показывает актуальные данные и не тормозит, интерфейсом можно пользоваться с клавиатуры и скринридера, а код легко менять. В таком коде нет лишних эффектов и копий состояния, серверные данные живут в кэше TanStack Query, компоненты понятны, а тесты проверяют то, что видит пользователь. Правила рассчитаны на SPA на Vite без SSR: React 19 с TypeScript и React Compiler, TanStack Query поверх WebSocket с JSON-RPC, shadcn/ui с Tailwind CSS 4, react-jsonschema-form и React Flow. Это дополнение к плагинам clean-code, clean-code-typescript и clean-code-html-css: общие правила кода, типов, разметки, CSS и доступности берутся оттуда, здесь — их React-форма.

## Пример

Задача: «Добавь экран пайплайна: граф шагов и панель с настройками выбранного шага».

Без плагина агент часто пишет так, как учат старые туториалы. Он загружает граф в `useEffect` с тремя `useState` для данных, загрузки и ошибки. Выбранный узел хранит копией объекта. Форму настроек синхронизирует с узлом эффектом `setValues(node.data)`. Объявляет `nodeTypes` внутри компонента и оборачивает всё подряд в `useCallback`. Тест ищет элементы по `data-testid` и кликает через `fireEvent`.

С плагином агент берёт граф из `useQuery` с ключом из фабрики ключей, а уведомления JSON-RPC об изменении статуса шага кладёт в кэш через `setQueryData`. Выбор он хранит как ID и вычисляет узел при рендере. Форма настроек получает `key={node.id}` и сбрасывается без эффекта. `nodeTypes` объявлены константой модуля. Ручной мемоизации нет, её делает React Compiler. Тест ищет элементы по роли и доступному имени, кликает через `user-event`, а клиент JSON-RPC подменяет фейком.

## Установка

Подключить маркетплейс и установить плагин вместе с clean-code, clean-code-typescript и clean-code-html-css — правила рассчитаны на работу вчетвером:

```
/plugin marketplace add maximsakhno/skills
/plugin install clean-code@maximsakhno
/plugin install clean-code-typescript@maximsakhno
/plugin install clean-code-html-css@maximsakhno
/plugin install clean-code-react@maximsakhno
```

## Как правила попадают к агенту

Агент загружает скилл сам, когда задача касается React-кода: написать или изменить компонент или хук, поревьюить, написать тесты, сверстать форму или граф. Вызвать вручную: `/clean-code-react:clean-code-react`.

Скилл разбит на файлы, чтобы в контекст попадало только нужное:

- `skills/clean-code-react/SKILL.md` — основной свод: версия и инструменты, компоненты и пропсы, состояние, эффекты, свои хуки, контекст и клиентский стор, рефы и DOM, рендеринг и React Compiler, ошибки, поля форм, TypeScript в React. Загружается всегда.
- `architecture.md` — структура проекта по фичам, границы модулей и направление импортов, слой API, бизнес-логика вне компонентов, ошибки и права на уровне приложения.
- `data.md` — TanStack Query поверх WebSocket JSON-RPC: ключи, запросы, мутации, push-обновления кэша, оптимистичные обновления, загрузка и ошибки.
- `testing.md` — тесты компонентов и хуков на Vitest, React Testing Library и user-event.
- `accessibility.md` — доступность в React, shadcn, Tailwind, React Hook Form и rjsf: фокус при смене маршрута, имена в JSX, примитивы shadcn, поля форм, таблицы и live-регионы. Общие правила — в clean-code-html-css.
- `styling.md` — shadcn/ui как свой код, темы, Tailwind CSS 4.
- `rjsf.md` — формы по JSON Schema и выбор между ними и рукописными формами на React Hook Form + Zod.
- `react-flow.md` — графы на React Flow 13.
- `vite.md` — env-переменные, алиасы, ESLint, ленивые маршруты, сборка и деплой статики.

## Ограничения

- Правила — инструкция агенту, а не проверка. Они не заменяют `tsc`, ESLint с `eslint-plugin-react-hooks`, тесты и ревью человеком.
- Конвенции проекта, его линтер и `CLAUDE.md` важнее этого свода.
- Правила написаны под конкретный стек: SPA без SSR, TanStack Query, shadcn/ui, React Flow, react-jsonschema-form. Для Next.js, Remix, серверных компонентов, Redux и других UI-библиотек они не подходят или подходят частично.
- Версии доведены до React 19.3, React Compiler 1.0, TanStack Query 5, React Flow 13, react-jsonschema-form 6.11, Tailwind CSS 4.3 и Vite 8 (декабрь 2026). О более новых версиях агент из скилла не узнает.
- Книги о React вышли до React 19 и React Compiler: их советы о ручной мемоизации и `forwardRef` заменены правилами из документации React.

## Как изменить правила

Править файлы в `skills/clean-code-react/`. Правило записывается пунктом: действие глаголом в неопределённой форме, причина в 1–3 предложениях, пример «плохо → хорошо». Если правило расходится с clean-code, clean-code-typescript или clean-code-html-css, закончить его пометкой «Переопределяет правило …» с заголовком исходного правила. Если добавляете файл, укажите в таблице «Какие файлы читать» в `SKILL.md`, когда его открывать. После правки проверить плагин:

```
claude plugin validate /path/to/clean-code-react
```

и попробовать на задаче через `claude --plugin-dir /path/to/clean-code-react`.

## Откуда правила

- Nadia Makarevich, «Advanced React: Deep dives, investigations, performance patterns and techniques» (2023)
- Juntao Qiu, «React Anti-Patterns» (2024; по рукописям глав из репозитория книги)
- Morten Barklund, «React in Depth» (2024)
- Alan Alickovic, «React Application Architecture for Production» (2023)
- Manuel Matuzović, «Web Accessibility Cookbook» (2024)
- React team, документация react.dev: Learn, Reference, React Compiler и блог 2024–2026 (React 19.3)
- Alan Alickovic, Bulletproof React (GitHub, редакция 2026)
- Feature-Sliced Design, документация v2 (2026)
- Dominik Dorfmeister (TkDodo), серия «Practical React Query» и документация TanStack Query v5
- Testing Library: документация и Kent C. Dodds, «Common mistakes with React Testing Library»
- Документация React Flow 13, react-jsonschema-form 6.11, shadcn/ui, Tailwind CSS 4.3 и Vite 8

Где авторы расходились, в своде выбран один вариант — тот, что лучше служит понятному коду без лишних эффектов и состояния и стеку плагина.

## Лицензия

MIT, см. [LICENSE](LICENSE).
