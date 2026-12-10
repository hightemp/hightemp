# Что нового в Node.js 21: стабильные fetch и Web Streams, клиент WebSocket

Node.js 21 вышел 17 октября 2023 года. В этой ветке стабилизировали `fetch()` и Web Streams, добавили экспериментальный клиент WebSocket и расширили возможности тестового раннера. Ветка 21.x выпускалась как Current и завершила поддержку в 2024 году. Эти изменения можно использовать в более новых ветках LTS. [Анонс Node.js 21](https://nodejs.org/en/blog/announcements/v21-release-announce) · [Версии Node.js](https://nodejs.org/en/about/previous-releases)

## `fetch()` и Web Streams стали стабильными

Встроенный `fetch()` уже был доступен в Node.js 18. В 21.0.0 стабильный статус получили он и Web Streams. `fetch()` возвращает объект `Response`, а его `body` позволяет читать данные частями через `ReadableStream`. Это полезно, например, при чтении больших выгрузок, где целый ответ в памяти не нужен.

Этот скрипт поднимает локальный сервер, читает ответ по частям и закрывает сервер. `TextDecoderStream` собирает текст из байтов, даже если символ UTF-8 попал на границу двух фрагментов.

```js
// fetch-stream.mjs
import { once } from 'node:events';
import { createServer } from 'node:http';

const server = createServer((req, res) => {
    res.setHeader('content-type', 'text/plain; charset=utf-8');
    res.end('Привет из Node.js\n');
});
server.listen(0, '127.0.0.1');
await once(server, 'listening');

try {
    const response = await fetch(`http://127.0.0.1:${server.address().port}`);
    if (!response.ok) {
        throw new Error(`HTTP ${response.status}`);
    }

    for await (const chunk of response.body.pipeThrough(new TextDecoderStream())) {
        process.stdout.write(chunk);
    }
} finally {
    server.close();
}
```

```bash
node fetch-stream.mjs
```

`fetch()` возвращает обычный `Response` и при HTTP 404 или 500. Проверяйте `response.ok` либо конкретный статус, если в этом месте ошибка HTTP должна останавливать обработку. [Глобальные API в 21.x](https://nodejs.org/download/release/v21.7.3/docs/api/globals.html) · [Web Streams в 21.x](https://nodejs.org/download/release/v21.7.3/docs/api/webstreams.html)

## Встроенный клиент WebSocket

В **21.0.0** появилась реализация браузерного API `WebSocket`. В этой ветке её нужно включать флагом `--experimental-websocket`.

```bash
node --experimental-websocket -p 'typeof WebSocket'
# function
```

Для подключения к существующему WebSocket-серверу создают `new WebSocket(url)`, ждут события `open` и обрабатывают `message`, `error` и `close`. Это клиентский API. Для приёма соединений приложению нужна серверная реализация протокола. В **22.0.0** глобальный клиент включили по умолчанию. [Анонс 21.0](https://nodejs.org/en/blog/announcements/v21-release-announce) · [Релиз 22.0.0](https://nodejs.org/en/blog/release/v22.0.0)

## Выбор тестовых файлов по шаблону

В `node --test` можно передать glob. Двойные кавычки передают исходный шаблон самому Node.js и избавляют от различий в обработке `**` разными оболочками.

```bash
node --test "test/**/*.test.mjs"
```

Команда запускает файлы `*.test.mjs` в дереве `test/`. В отличие от выбора файла, `--test-name-pattern` фильтрует уже объявленные тесты по их именам. [Анонс Node.js 21](https://nodejs.org/en/blog/announcements/v21-release-announce) · [Тестовый раннер в 21.x](https://nodejs.org/download/release/v21.7.3/docs/api/test.html)

## Запись файла с `flush: true`

У `writeFile()` появился параметр `flush`. После успешной записи Node.js просит ОС синхронизировать данные файла. Например, это может быть полезно для небольшого файла состояния, от чтения которого зависит следующий запуск задачи.

```js
// checkpoint.mjs
import { writeFile } from 'node:fs/promises';

await writeFile('checkpoint.json', '{"lastId":42}\n', {
    encoding: 'utf8',
    flush: true,
});
```

Синхронизация может увеличивать задержку записи. Для атомарной замены файла нужен отдельный приём с записью во временный файл и переименованием. [Файловые API в 21.x](https://nodejs.org/download/release/v21.7.3/docs/api/fs.html)

## V8 11.8 и новые возможности JavaScript

В Node.js **21.0.0** обновление V8 с 11.3 до 11.8 добавило группировку коллекций, передачу содержимого `ArrayBuffer` и доступ к исходному тексту значений при разборе JSON. [Анонс Node.js 21](https://nodejs.org/en/blog/announcements/v21-release-announce) · [Обновления движка V8](https://v8.dev/blog/holiday-season-2023)

### `Object.groupBy()` и `Map.groupBy()`

Оба метода принимают итерируемую коллекцию и функцию выбора ключа. Функции передаются элемент и его индекс. `Object.groupBy(items, keyFn)` возвращает объект без прототипа, а ключами его свойств становятся строки или символы. В примере заказы с одинаковым статусом попадают в один массив.

```js
// group-orders.mjs
const orders = [
    { id: 1, status: 'paid' },
    { id: 2, status: 'pending' },
    { id: 3, status: 'paid' },
];

const byStatus = Object.groupBy(orders, (order) => order.status);
console.log(byStatus.paid.map((order) => order.id)); // [1, 3]
```

`Map.groupBy(items, keyFn)` возвращает `Map` и сохраняет тип ключей. Это позволяет, например, группировать задачи по объекту команды. Две разные команды могут называться одинаково, но у каждой будет своя группа.

```js
// group-tasks.mjs
const firstTeam = { name: 'Поддержка' };
const secondTeam = { name: 'Поддержка' };
const tasks = [
    { id: 1, team: firstTeam },
    { id: 2, team: secondTeam },
    { id: 3, team: firstTeam },
];

const byTeam = Map.groupBy(tasks, (task) => task.team);
console.log(byTeam.get(firstTeam).map((task) => task.id));  // [1, 3]
console.log(byTeam.get(secondTeam).map((task) => task.id)); // [2]
```

Оба метода хранят в группах исходные элементы. Если элемент был объектом, изменение его свойства через группу будет видно и в исходной коллекции. [Спецификация `Object.groupBy()`](https://tc39.es/ecma262/2024/multipage/fundamental-objects.html#sec-object.groupby) · [Спецификация `Map.groupBy()`](https://tc39.es/ecma262/2024/multipage/keyed-collections.html#sec-map.groupby)

### `ArrayBuffer.transfer()` передаёт содержимое новому буферу

`buffer.transfer([newLength])` возвращает новый буфер и отсоединяет старый. При увеличении длины новые байты заполняются нулями, при уменьшении остаётся начало исходных данных. Без аргумента длина сохраняется.

```js
// transfer-buffer.mjs
const buffer = new ArrayBuffer(3);
new Uint8Array(buffer).set([10, 20, 30]);

const next = buffer.transfer(5);
console.log([...new Uint8Array(next)]); // [10, 20, 30, 0, 0]
console.log(buffer.detached);           // true
console.log(buffer.byteLength);         // 0
```

Подход полезен, когда код передаёт буфер следующему этапу обработки и может отказаться от старой ссылки. Представления `Uint8Array` или `DataView` поверх старого буфера теряют доступ к данным, поэтому после передачи создавайте их поверх результата. `transferToFixedLength([newLength])` выполняет похожую операцию, но возвращает буфер фиксированной длины даже при передаче из изменяемого буфера. [Спецификация `ArrayBuffer`](https://tc39.es/ecma262/2024/multipage/structured-data.html#sec-arraybuffer-objects)

### JSON с точными значениями больших целых чисел

Функция преобразования в `JSON.parse(text, reviver)` получает исходный текст примитивного значения в третьем аргументе, `context.source`. Это нужно, если JSON содержит целое число, которое уже потеряло точность при преобразовании в `Number`. В примере числовой идентификатор преобразуется в `BigInt` прямо из текста.

```js
// json-source.mjs
const input = '{"id":9007199254740993}';
console.log(JSON.parse(input).id); // 9007199254740992

const record = JSON.parse(input, (key, value, context) =>
    key === 'id' ? BigInt(context.source) : value
);
console.log(record.id); // 9007199254740993n

const output = JSON.stringify(record, (_key, value) =>
    typeof value === 'bigint' ? JSON.rawJSON(value.toString()) : value
);
console.log(output); // {"id":9007199254740993}
```

`JSON.rawJSON(text)` проверяет, что текст представляет корректное примитивное значение JSON, и позволяет `JSON.stringify()` вставить его как литерал. `JSON.isRawJSON(value)` проверяет, создано ли значение этим методом. Получатель тоже должен уметь читать большие целые без потери точности. Если интерфейс позволяет передавать идентификатор строкой, это упрощает обмен с потребителями, которые читают числа в `Number`. [Спецификация JSON](https://tc39.es/ecma262/2026/multipage/structured-data.html#sec-json-object)

## Формат модулей и загрузчики

Для неоднозначных файлов `.js` появился экспериментальный `--experimental-default-type=module`. Это способ проверить проект с новым значением по умолчанию. Для явного контракта пакета укажите `"type": "module"` или `"type": "commonjs"` в `package.json`, либо используйте расширения `.mjs` и `.cjs`. У ESM-загрузчиков удалили хук `globalPreload` после появления `initialize`. [Релиз 21.0.0](https://nodejs.org/en/blog/release/v21.0.0) · [Флаги командной строки 21.x](https://nodejs.org/download/release/v21.7.3/docs/api/cli.html)

## Что проверить при обновлении

- Если заменяете HTTP-клиент на `fetch()`, перенесите проверку HTTP-статусов, отмену запроса и нужные настройки сетевого клиента.
- Для потоков проверьте, какой API ожидает потребитель. Web Streams и классические потоки Node.js можно преобразовать через `Readable.fromWeb()` и `Readable.toWeb()`.
- Если у проекта есть кастомный ESM-загрузчик, проверьте хуки и явное объявление формата файлов.

## Официальные источники

- [Анонс Node.js 21](https://nodejs.org/en/blog/announcements/v21-release-announce)
- [Релиз 21.0.0](https://nodejs.org/en/blog/release/v21.0.0)
- [История ветки 21.x](https://github.com/nodejs/node/blob/main/doc/changelogs/CHANGELOG_V21.md)
