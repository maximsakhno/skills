<p align="center">
  <img src="assets/logo.png" alt="Логотип clean-code-typescript" width="256">
</p>

# clean-code-typescript

Плагин для Claude Code: агент пишет, правит и ревьюит TypeScript со строгими типами — без `any`, приведений через `as` и `!`, с внешними данными, разобранными схемой на границе, и типами, в которых недопустимое состояние нельзя записать. Код он пишет под версии TypeScript, `lib` и Node, которые стоят в проекте, включая значения по умолчанию TypeScript 6.0 и 7.0. Это дополнение к языконезависимому плагину clean-code: общие правила об именах, функциях и ответственности берутся оттуда, здесь — их TypeScript-форма и то, чего нет в других языках.

## Пример

Задача: «Добавь эндпоинт, который принимает заказ и шлёт письмо клиенту» в проекте на TypeScript 6 и Node 24.

Без плагина агент часто пишет так, как учат старые туториалы: `const body = req.body as Order`, `enum OrderStatus`, класс сервиса с `constructor(private mailer: Mailer)`, `catch (e: any) { res.status(500).send(e.message) }`, `fetch` без проверки `response.ok`. В тесте мок собирается через `{ send: vi.fn() } as unknown as Mailer`.

С плагином агент сначала смотрит версии и `tsconfig.json`. Тело запроса он разбирает схемой Zod и выводит из неё тип `Order`, статус пишет union литералов, а ожидаемый отказ возвращает значением. Ошибку в `catch` он сужает как `unknown`, а статус ответа выбирает по коду ошибки. Mailer передаётся параметром, и тест подставляет фейк, проверенный через `satisfies Mailer`, без единого `as`.

## Установка

Подключить маркетплейс и установить плагин вместе с clean-code — правила рассчитаны на работу в паре:

```
/plugin marketplace add maximsakhno/skills
/plugin install clean-code@maximsakhno
/plugin install clean-code-typescript@maximsakhno
```

С Claude Code 2.1.275 и новее хватит одной команды на плагин:

```
/plugin install clean-code-typescript --marketplace maximsakhno/skills
```

## Как правила попадают к агенту

Агент загружает скилл сам, когда задача касается TypeScript-кода или `tsconfig.json`: написать, изменить, отрефакторить, поревьюить, убрать `any`, добавить типы или тесты. Вызвать вручную: `/clean-code-typescript:clean-code-typescript`.

Скилл разбит на файлы, чтобы в контекст попадало только нужное:

- `skills/clean-code-typescript/SKILL.md` — основной свод: версия проекта, модель языка, вывод и сужение типов, `any` и утверждения, проектирование типов, функции, дженерики, классы и модули, ошибки, асинхронность, внешние данные. Загружается всегда.
- `tsconfig.md` — базовый конфиг, формат модулей и способ запуска (`tsc`, бандлер, Node без сборки), переход на TypeScript 6.0 и 7.0, новое в языке с 5.0 и стандартная библиотека по версиям `lib`.
- `node.md` — код сервиса на Node: ошибки на уровне приложения, event loop, структура проекта, конфиг и секреты, безопасность, логирование.
- `testing.md` — тесты на Vitest и `node:test`: что проверять, данные, фейки без `as`, компонентные тесты, асинхронность.

## Ограничения

- Правила — инструкция агенту, а не проверка. Они не заменяют `tsc`, линтер, тесты и ревью человеком.
- Конвенции проекта, его линтер и `CLAUDE.md` важнее этого свода: например, если проект построен на DI-фреймворке с parameter properties и `experimentalDecorators`, агент следует проекту.
- Изменения языка доведены до TypeScript 7.0 (июль 2026). О более новых версиях агент из скилла не узнает.
- Не покрыты фронтенд и фреймворки (React, Angular, Vue), публикация пакетов в npm сверх основ, настройка ESLint и бандлеров, миграция кодовой базы с JavaScript.
- Свежих книг об асинхронности и тестах на TypeScript в наборе не было: эти правила опираются на книгу 2019 года, своды практик Node.js и примеры, переписанные на современные инструменты.

## Как изменить правила

Править файлы в `skills/clean-code-typescript/`. Правило записывается пунктом: действие глаголом в неопределённой форме, причина в 1–3 предложениях, пример «плохо → хорошо». Если правило расходится с clean-code, закончить его пометкой «Переопределяет правило clean-code «…»» с заголовком правила clean-code. Если добавляете файл, укажите в таблице «Какие файлы читать» в `SKILL.md`, когда его открывать. После правки проверить плагин:

```
claude plugin validate /path/to/clean-code-typescript
```

и попробовать на задаче через `claude --plugin-dir /path/to/clean-code-typescript`.

## Откуда правила

- Dan Vanderkam, «Effective TypeScript: 83 Specific Ways to Improve Your TypeScript» (2nd ed., 2024)
- Stefan Baumgartner, «TypeScript Cookbook: Real World Type-Level Programming» (2023)
- Boris Cherny, «Programming TypeScript» (2019)
- Microsoft, «TypeScript Release Notes» 5.0–6.0 и анонс TypeScript 7.0
- Yoni Goldberg et al., «Node.js Best Practices» (GitHub, редакция 2026)
- Yoni Goldberg, «JavaScript & Node.js Testing Best Practices» (GitHub, 2023)

Где авторы расходились, в своде выбран один вариант — тот, что лучше служит строгой типизации без `any` и приведений и простоте изменения кода.

## Лицензия

MIT, см. [LICENSE](LICENSE).
