# Что нового в Node.js 24: URLPattern, async-контекст и автоматическое освобождение ресурсов

Node.js 24 вышел 6 мая 2025 года и 28 октября стал LTS под именем Krypton. В 24.0.0 обновили V8 до 13.6, добавили глобальный `URLPattern` и поменяли внутреннюю реализацию `AsyncLocalStorage`. В последующих 24.x стабилизировали стирание типов TypeScript и добавили использование прокси из окружения. На 3 декабря 2026 года ветка находится на стадии Maintenance LTS. [Релиз 24.0.0](https://nodejs.org/en/blog/release/v24.0.0) · [Переход в LTS](https://nodejs.org/en/blog/release/v24.11.0) · [График поддержки](https://github.com/nodejs/Release/blob/main/schedule.json)

## `URLPattern` для сопоставления адресов

`URLPattern` доступен глобально с 24.0.0. Конструктор принимает шаблон URL или шаблоны для его компонентов. `test()` отвечает, подошёл ли адрес, а `exec()` возвращает совпадение с группами по компонентам либо `null`.

```js
// route.mjs
const route = new URLPattern({ pathname: '/api/orders/:id' });

const match = route.exec('https://example.test/api/orders/42?detail=1');
console.log(match?.pathname.groups.id); // 42
console.log(route.test('https://example.test/api/customers/42')); // false
```

Это можно использовать в небольшом HTTP-сервере, чтобы извлечь параметр пути. Шаблон выше проверяет только `pathname`. Метод `GET` или `POST`, хост и права доступа проверяются в зависимости от правил приложения. В документации API помечен как экспериментальный. [Релиз 24.0.0](https://nodejs.org/en/blog/release/v24.0.0) · [Документация `URLPattern`](https://nodejs.org/api/globals.html#class-urlpattern)

## `AsyncLocalStorage` для идентификатора запроса

`AsyncLocalStorage` хранит значение в пределах асинхронной цепочки. Например, логгер может получить идентификатор HTTP-запроса после нескольких `await`, даже если одновременно обрабатываются другие запросы. В 24.0.0 по умолчанию используется новая внутренняя реализация `AsyncContextFrame`. У конструктора появились опции `defaultValue` и `name`.

```js
// context.mjs
import { AsyncLocalStorage } from 'node:async_hooks';

const requestId = new AsyncLocalStorage({
    name: 'requestId',
    defaultValue: 'background',
});

const ids = await Promise.all(['req-1', 'req-2'].map((id) =>
    requestId.run(id, async () => {
        await Promise.resolve();
        return requestId.getStore();
    })
));

console.log(ids);                  // ['req-1', 'req-2']
console.log(requestId.getStore()); // background
```

`run(store, callback)` задаёт значение для вызова и созданных в нём асинхронных операций. Вне этого контекста `getStore()` возвращает `defaultValue`, если он задан. Для приложения это подходящее место для метаданных запроса, например идентификатора трассировки. [Документация `AsyncLocalStorage`](https://nodejs.org/api/async_context.html#class-asynclocalstorage)

## `await using` закрывает ресурс при выходе из блока

V8 13.6 поддерживает явное управление ресурсами. Объявление `using` вызывает метод `Symbol.dispose`, а `await using` дожидается асинхронного освобождения ресурса. У файлового дескриптора Node.js метод `Symbol.asyncDispose` стабилизировали в **24.2.0**.

```js
// read-note.mjs
import { open } from 'node:fs/promises';

{
    await using file = await open(new URL('./note.txt', import.meta.url), 'r');
    const text = await file.readFile({ encoding: 'utf8' });
    console.log(text.trim());
} // здесь файловый дескриптор уже закрыт
```

```bash
printf 'Node.js 24\n' > note.txt
node read-note.mjs
```

Освобождение происходит и при исключении внутри блока. Для API без методов освобождения по символу по-прежнему пригодится `try/finally`. Та же версия V8 принесла `RegExp.escape(text)` для включения произвольной строки в регулярное выражение как литерала, `Error.isError()` и `Float16Array`. [Релиз 24.0.0](https://nodejs.org/en/blog/release/v24.0.0) · [Освобождение `FileHandle`](https://nodejs.org/api/fs.html#filehandlesymbolasyncdispose)

## Тестовый раннер дожидается под-тестов

Встроенный раннер в 24.0.0 стал автоматически ожидать созданные под-тесты. Если последующая строка в родительском тесте зависит от результата конкретного под-теста, оставьте явный `await`.

```js
// nested.test.mjs
import assert from 'node:assert/strict';
import test from 'node:test';
import { setTimeout } from 'node:timers/promises';

test('выгрузка', (t) => {
    t.test('формирует результат после асинхронной операции', async () => {
        await setTimeout(5);
        assert.equal(JSON.stringify({ ok: true }), '{"ok":true}');
    });
});
```

Команда `node --test nested.test.mjs` дожидается завершения этого сценария. [Изменения тестового раннера в 24.0.0](https://nodejs.org/en/blog/release/v24.0.0#test-runner-enhancements)

## Инструменты и изменения в поздних 24.x

- **Разрешения и файловый glob.** Для модели разрешений используйте стабильный флаг `--permission`. Саму модель стабилизировали ещё в 22.13.0 и 23.5.0. В 24.0.0 стабильными стали файловые `glob()` и `globSync()`. [Разрешения](https://nodejs.org/download/release/v24.0.0/docs/api/permissions.html) · [История `glob()`](https://nodejs.org/api/fs.html#fspromisesglobpattern-options)
- **HTTP-клиент.** В первом релизе обновили встроенный Undici до 7. В **24.5.0** появился `--use-env-proxy`, который включает обработку `HTTP_PROXY`, `HTTPS_PROXY` и `NO_PROXY` встроенными клиентами с учётом их версии. [Релиз 24.0.0](https://nodejs.org/en/blog/release/v24.0.0) · [`--use-env-proxy`](https://nodejs.org/api/cli.html#--use-env-proxy)
- **TypeScript.** В **24.12.0** стирание типов стало стабильным. Node.js запускает поддерживаемый TypeScript напрямую, а проверку типов и преобразование синтаксиса, меняющего исполняемый код, по-прежнему выполняют инструментами сборки. [История поддержки TypeScript](https://nodejs.org/api/typescript.html)

## Что проверить при обновлении

- Замените устаревшие вызовы `url.parse()` на `new URL()` там, где нужны правила WHATWG URL. При передаче относительного адреса конструктору нужен базовый URL. С 24.0.0 вызов `url.parse()` выдаёт предупреждение во время выполнения.
- Старый `tls.createSecurePair()` удалён, `SlowBuffer` выдаёт предупреждение. Проверьте устаревшие сетевые зависимости и код, работающий с буферами.
- Node.js 24 поставляется с npm 11. Проверьте используемые параметры npm в CI. Для сборки самого Node.js под Windows вместо MSVC требуется ClangCL. [Релиз 24.0.0](https://nodejs.org/en/blog/release/v24.0.0)

## Официальные источники

- [Релиз 24.0.0](https://nodejs.org/en/blog/release/v24.0.0)
- [Релиз 24.11.0 LTS](https://nodejs.org/en/blog/release/v24.11.0)
- [История ветки 24.x](https://github.com/nodejs/node/blob/main/doc/changelogs/CHANGELOG_V24.md)
