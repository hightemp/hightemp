# Что нового в Node.js 26: Temporal, новые методы Map и обновление HTTP-клиента

Node.js 26 вышел 5 мая 2026 года и стал LTS под именем Lithium 28 октября. В 26.0.0 включили `Temporal` по умолчанию, обновили V8 до 14.6 и встроенный HTTP-клиент Undici до 8. На 3 декабря 2026 года 26.x находится в Active LTS, а поддержка ветки запланирована до апреля 2029 года. [Релиз 26.0.0](https://nodejs.org/en/blog/release/v26.0.0) · [Релиз 26.13.0 LTS](https://nodejs.org/en/blog/release/v26.13.0)

## `Temporal` различает календарную дату и момент времени

Старый `Date` представляет момент времени и даёт методы для его отображения в UTC или локальной зоне. В `Temporal` эти задачи выражены разными типами.

| Тип | Что представляет | Пример задачи |
| --- | --- | --- |
| `Temporal.PlainDate` | Календарная дата без времени и часового пояса | День доставки или дата рождения |
| `Temporal.Instant` | Конкретный момент на шкале времени | Время записи события в журнал |
| `Temporal.ZonedDateTime` | Дата и время в заданном часовом поясе | Встреча по местному времени Берлина |
| `Temporal.Duration` | Продолжительность из календарных и часовых единиц | Один календарный день или два часа |

Например, для ежедневной задачи, которая должна повторяться в 12:00 по местному времени, добавляйте календарный день. В день перехода на летнее время он может содержать 23 часа.

```js
// calendar.mjs
const start = Temporal.ZonedDateTime.from(
    '2026-03-28T12:00:00+01:00[Europe/Berlin]'
);

const tomorrow = start.add({ days: 1 });
const in24Hours = start.add({ hours: 24 });

console.log(tomorrow.toString());
// 2026-03-29T12:00:00+02:00[Europe/Berlin]
console.log(in24Hours.toString());
// 2026-03-29T13:00:00+02:00[Europe/Berlin]
```

Для задач по расписанию храните идентификатор часового пояса вместе с правилом расписания. `tomorrow.toInstant()` преобразует результат в точный момент, когда задачу нужно запустить. Для уже произошедшего события достаточно самого момента. [Анонс Node.js 26](https://nodejs.org/en/blog/release/v26.0.0) · [Спецификация Temporal](https://tc39.es/proposal-temporal/)

## Новые методы Map и итераторов в V8 14.6

`getOrInsert(key, value)` возвращает значение по ключу, а при его отсутствии записывает переданное значение. `getOrInsertComputed(key, callback)` вычисляет значение только для отсутствующего ключа. Эти методы есть и у `WeakMap`. Например, можно сгруппировать элементы, создавая массив только при появлении новой группы.

```js
// grouping.mjs
const groups = new Map();
const items = [
    { status: 'new', id: 1 },
    { status: 'done', id: 2 },
    { status: 'new', id: 3 },
];

for (const item of items) {
    groups.getOrInsertComputed(item.status, () => []).push(item.id);
}

console.log(groups.get('new')); // [1, 3]
console.log([...Iterator.concat(groups.keys(), ['archived'])]);
// ['new', 'done', 'archived']
```

`Iterator.concat(...iterables)` последовательно обходит переданные источники. В примере оператор `...` собирает значения в массив только на последней строке. [Релиз 26.0.0](https://nodejs.org/en/blog/release/v26.0.0) · [Спецификация методов Map](https://tc39.es/proposal-upsert/) · [Спецификация объединения итераторов](https://tc39.es/proposal-iterator-sequencing/)

## Встроенный HTTP-клиент использует Undici 8

Встроенный `fetch()` работает на Undici. В 26.0.0 проект обновил эту зависимость с 7-й до 8-й ветки. Узнать версию встроенной копии можно без сторонних пакетов.

```bash
node -p 'process.versions.undici'
```

При обновлении проверьте реальные запросы сервиса через прокси, обработку отмены, потоковое чтение ответа и работу с нестандартными настройками TLS. Если приложение импортирует `undici` из npm, его версию задаёт lock-файл проекта. [Релиз 26.0.0](https://nodejs.org/en/blog/release/v26.0.0) · [Документация `fetch()`](https://nodejs.org/api/globals.html#fetch)

## Что появилось в поздних 26.x

С **26.2.0** объект `fs.Stats` предоставляет даты как `Temporal.Instant`, например `mtimeInstant` для времени последнего изменения. В **26.14.0** появился `fsPromises.mkstemp(prefix)`. Он создаёт временный файл с уникальным именем и возвращает его путь вместе с открытым `FileHandle`. Задавать имя и затем открывать его отдельной операцией не требуется. [Документация `fs.Stats`](https://nodejs.org/api/fs.html#class-fsstats) · [Документация `mkstemp()`](https://nodejs.org/api/fs.html#fspromisesmkstempprefix-options)

```js
// temporary.mjs
import { mkstemp, unlink } from 'node:fs/promises';
import { tmpdir } from 'node:os';
import { join } from 'node:path';

const { path, handle } = await mkstemp(join(tmpdir(), 'node-report-'));

try {
    await using file = handle;
    await file.writeFile('report\n');
    const stats = await file.stat();
    console.log(stats.mtimeInstant instanceof Temporal.Instant); // true
} finally {
    await unlink(path);
}
```

На выходе из блока `try` файловый дескриптор закрывается, а блок `finally` удаляет сам файл. Для этого примера нужен **26.14.0+**.

В **26.14.0** тестовый раннер также получил методы `mockReturnValue()`, `mockResolvedValue()` и `mockRejectedValue()`. У дочерних процессов появилось свойство `timedOut`. Оно показывает, что заданный срок истёк и процессу отправлен сигнал. Фактическое завершение по-прежнему определяется по событиям дочернего процесса. [Релиз 26.14.0](https://nodejs.org/en/blog/release/v26.14.0) · [Свойство `timedOut`](https://nodejs.org/api/child_process.html#subprocesstimedout)

```js
// repository.test.mjs
import assert from 'node:assert/strict';
import test from 'node:test';

test('репозиторий возвращает заготовленные записи', async (t) => {
    const list = t.mock.fn();
    list.mock.mockResolvedValue([{ id: 42 }]);

    assert.deepEqual(await list(), [{ id: 42 }]);
    assert.equal(list.mock.calls.length, 1);
});
```

## Что проверить при обновлении

- Удалите `--experimental-transform-types` из скриптов запуска и CI. Стирание типов остаётся доступным. Для `enum` и других конструкций, которые надо преобразовывать в JavaScript, используйте отдельное преобразование. [TypeScript в Node.js](https://nodejs.org/api/typescript.html)
- Обращение к глобальному `localStorage` без `--localstorage-file` теперь выбрасывает `DOMException`. Проверьте библиотеки, которые рассчитаны на браузер и пытаются обратиться к этому объекту на сервере. [Глобальное свойство `localStorage`](https://nodejs.org/api/globals.html#localstorage)
- Замените `res.writeHeader()` на `res.writeHead()`. Для внутренних модулей `_stream_*` используйте публичные классы из `node:stream`. `module.register()` теперь выдаёт предупреждение об устаревании, поэтому также проверьте конфигурацию ESM-загрузчиков. [Релиз 26.0.0](https://nodejs.org/en/blog/release/v26.0.0) · [Устаревшие API](https://nodejs.org/api/deprecations.html)

## Что дальше с графиком выпуска

26.x — последняя ветка по старому графику. Начиная с 27.x планируется один новый мажорный релиз в год с последовательностью Alpha → Current → LTS. На 3 декабря 2026 года Node.js 27 доступен в Alpha. Первый стабильный 27.0.0 запланирован на апрель 2027 года. [Новый график релизов](https://nodejs.org/en/blog/announcements/evolving-the-nodejs-release-schedule) · [Статусы веток](https://nodejs.org/en/about/previous-releases)

## Официальные источники

- [Релиз 26.0.0](https://nodejs.org/en/blog/release/v26.0.0)
- [Релиз 26.13.0 LTS](https://nodejs.org/en/blog/release/v26.13.0)
- [Релиз 26.14.0 LTS](https://nodejs.org/en/blog/release/v26.14.0)
- [История ветки 26.x](https://github.com/nodejs/node/blob/main/doc/changelogs/CHANGELOG_V26.md)
