# Что нового в Node.js 22: require(esm), TypeScript без сборки и SQLite

Node.js 22 вышел 24 апреля 2024 года и стал LTS под именем Jod 29 октября. В первом релизе появились экспериментальная загрузка синхронных ES-модулей через `require()`, файловый glob и `node --run`. По мере развития ветки добавили `node:sqlite` и запуск TypeScript со стиранием типов. На 3 декабря 2026 года 22.x находится на стадии Maintenance LTS. [Релиз 22.0.0](https://nodejs.org/en/blog/release/v22.0.0) · [Переход в LTS](https://nodejs.org/en/blog/release/v22.11.0) · [Версии Node.js](https://nodejs.org/en/about/previous-releases)

## CommonJS может загрузить синхронный ES-модуль

Раньше CommonJS-код загружал ESM через асинхронный `import()`. В **22.0.0** появился синхронный путь через `require()` с флагом `--experimental-require-module`. В **22.12.0** его включили по умолчанию, а в **22.13.0** убрали предупреждение по умолчанию.

```js
// format.mjs
export function label(id) {
    return `task-${id}`;
}
```

```js
// main.cjs
const { label } = require('./format.mjs');
console.log(label(42)); // task-42
```

```bash
node main.cjs
```

Для этой команды нужен Node.js **22.12.0+**. По умолчанию `require()` возвращает объект пространства имён модуля с его экспортами. Если в модуле или его зависимостях есть `await` на верхнем уровне, синхронная загрузка завершается с `ERR_REQUIRE_ASYNC_MODULE`. В таком случае используйте `await import('./format.mjs')` внутри асинхронной функции. [Релиз 22.12.0](https://nodejs.org/en/blog/release/v22.12.0) · [Загрузка ESM через require](https://nodejs.org/api/modules.html#loading-ecmascript-modules-using-require)

С **22.7.0** для неоднозначных файлов `.js` по умолчанию включено определение формата по синтаксису. Это влияет на файл без явного формата, в котором Node.js видит, например, `import` или `export`. Поле `type` в `package.json` и расширения `.mjs` и `.cjs` по-прежнему позволяют задать формат явно. [Релиз 22.7.0](https://nodejs.org/en/blog/release/v22.7.0)

## TypeScript без отдельного запуска компилятора

В **22.6.0** добавили экспериментальный `--experimental-strip-types`. В **22.18.0** стирание типов включили по умолчанию. Node.js убирает аннотации, интерфейсы и другие конструкции, которые можно удалить без изменения исполняемого JavaScript.

```ts
// task.ts
type Task = { id: number; done: boolean };

function isDone(task: Task): boolean {
    return task.done;
}

console.log(isDone({ id: 1, done: true })); // true
```

```bash
node task.ts
```

Этот запуск требует **22.18.0+**. Для проверки типов оставьте `tsc --noEmit` в CI. Node.js не применяет настройки `tsconfig.json` и не разрешает его псевдонимы путей. Встроенный запуск удобен для скриптов с удаляемыми типами. `enum` и свойства, объявленные через модификатор параметра конструктора, требуют преобразования кода. [Релиз 22.6.0](https://nodejs.org/en/blog/release/v22.6.0) · [Релиз 22.18.0](https://nodejs.org/en/blog/release/v22.18.0/) · [TypeScript в Node.js](https://nodejs.org/api/typescript.html)

## `node:sqlite` для локальной базы

`node:sqlite` появился в **22.5.0** с экспериментальным флагом, а в **22.13.0** стал доступен без флага, оставаясь экспериментальным в этой ветке. `DatabaseSync` открывает базу в файле либо в памяти. Методы `prepare()` и `run()` позволяют передавать значения отдельно от SQL.

```js
// sqlite-demo.mjs
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync(':memory:');
try {
    db.exec('CREATE TABLE tasks (id INTEGER PRIMARY KEY, title TEXT NOT NULL)');
    db.prepare('INSERT INTO tasks (title) VALUES (?)').run('Разобрать Node.js 22');

    const task = db.prepare('SELECT title FROM tasks WHERE id = ?').get(1);
    console.log(task.title);
} finally {
    db.close();
}
```

Запустите `node sqlite-demo.mjs` на **22.13.0+**. База в памяти исчезает после закрытия соединения. Синхронные запросы занимают текущий поток JavaScript, поэтому тяжёлый запрос в HTTP-обработчике может задержать остальные запросы. [Релиз 22.5.0](https://nodejs.org/en/blog/release/v22.5.0) · [Документация SQLite с историей статусов](https://nodejs.org/api/sqlite.html)

## Поиск файлов и другие дополнения

`glob()` и `globSync()` появились в 22.0.0 и стали стабильными в **22.17.0**. Асинхронный вариант позволяет перечислять совпадения через `for await`.

```js
// list-tests.mjs
import { glob } from 'node:fs/promises';

for await (const path of glob('test/**/*.test.mjs')) {
    console.log(path);
}
```

В 22.0.0 также включили глобальный клиент `WebSocket` без флага, стабилизировали `--watch` и добавили `node --run` для запуска скрипта из `package.json`. [Анонс Node.js 22](https://nodejs.org/en/blog/announcements/v22-release-announce) · [Документация `glob()`](https://nodejs.org/api/fs.html#fspromisesglobpattern-options)

## V8 12.4 и новые возможности JavaScript

Node.js 21 использовал V8 11.8. При переходе на V8 12.4 в Node.js **22.0.0** стали доступны семь методов `Set`, методы для последовательной обработки итераторов, `Array.fromAsync()` и `Promise.withResolvers()`. Некоторые возможности появились в промежуточных версиях V8 и вошли в Node.js вместе с обновлением движка. [Релиз Node.js 21.0.0](https://nodejs.org/en/blog/release/v21.0.0) · [Анонс Node.js 22](https://nodejs.org/en/blog/announcements/v22-release-announce) · [Обновления движка V8](https://v8.dev/blog/holiday-season-2023)

### Все семь методов `Set`

Четыре метода возвращают новые множества, остальные три возвращают `true` или `false`.

```js
// set-methods.mjs
const a = new Set(['read', 'write']);
const b = new Set(['write', 'delete']);
const required = new Set(['write']);

console.log([...a.union(b)]);               // ['read', 'write', 'delete']
console.log([...a.intersection(b)]);        // ['write']
console.log([...a.difference(b)]);          // ['read']
console.log([...a.symmetricDifference(b)]); // ['read', 'delete']

console.log(required.isSubsetOf(a));    // true
console.log(a.isSupersetOf(required));  // true
console.log(a.isDisjointFrom(b));       // false
```

| Метод | Что возвращает |
| --- | --- |
| `a.union(b)` | Объединение. Все элементы из `a` и `b`, без повторов. |
| `a.intersection(b)` | Пересечение. Элементы, которые есть в обоих множествах. |
| `a.difference(b)` | Разность. Элементы из `a`, которых нет в `b`. Порядок аргументов важен. |
| `a.symmetricDifference(b)` | Симметрическая разность. Элементы, которые есть ровно в одном из двух множеств. |
| `a.isSubsetOf(b)` | `true`, если каждый элемент `a` есть в `b`. |
| `a.isSupersetOf(b)` | `true`, если `a` содержит все элементы `b`. |
| `a.isDisjointFrom(b)` | `true`, если у `a` и `b` нет общих элементов. |

Например, для проверки набора прав используйте `required.isSubsetOf(granted)`, а чтобы вывести список недостающих прав, вызовите `required.difference(granted)`.

Слева должен стоять `Set`. Аргумент может быть и другим объектом со свойством `size` и методами `has(value)` и `keys()`. Например, при вызове `permissions.intersection(roleMap)` множество сравнивается с **ключами** `Map`. Массив прав сначала оберните в `new Set(array)`. Если порядок результата важен, учитывайте, что `intersection()` перебирает меньшее из множеств, а при равном размере берёт порядок первого. [Спецификация методов `Set`](https://tc39.es/ecma262/2025/multipage/keyed-collections.html#sec-set-objects)

### Методы итераторов для ленивой обработки

`Iterator.from(source)` позволяет применять к синхронному источнику методы `map()`, `filter()`, `flatMap()`, `take()` и `drop()`. Они строят цепочку, которая обрабатывает данные по мере запроса элементов. В примере источник бесконечный, а `take(3)` ограничивает результат тремя подходящими элементами. `toArray()` запускает обход и собирает результат в массив.

```js
// iterator-helpers.mjs
function* ids() {
    for (let id = 1; ; id++) {
        yield id;
    }
}

const evenLabels = Iterator.from(ids())
    .filter((id) => id % 2 === 0)
    .map((id) => `task-${id}`)
    .take(3)
    .toArray();

console.log(evenLabels); // ['task-2', 'task-4', 'task-6']
```

У итераторов также есть операции, которые сразу начинают обход. Например, `find()` ищет первое совпадение, `some()` и `every()` проверяют условие, `reduce()` сводит элементы в одно значение, а `forEach()` вызывает функцию для каждого элемента. [Руководство V8 по методам итераторов](https://v8.dev/features/iterator-helpers)

### `Array.fromAsync()` собирает асинхронный источник в массив

Метод возвращает промис с массивом. Он может читать асинхронный итератор, обычную итерируемую коллекцию или массивоподобный объект. Необязательная функция `mapFn(value, index)` может вернуть значение или промис. Третий аргумент `thisArg` задаёт для неё `this`.

```js
// from-async.mjs
async function* readNames() {
    yield '  Ada  ';
    yield '  Grace  ';
}

const names = await Array.fromAsync(readNames(), (name) => name.trim());
console.log(names); // ['Ada', 'Grace']
```

Источник читается последовательно, а все полученные значения накапливаются в памяти. Для большого потока, элементы которого можно обрабатывать по одному, используйте `for await...of`. [Спецификация `Array.fromAsync()`](https://tc39.es/ecma262/2026/multipage/indexed-collections.html#sec-array.fromasync)

### `Promise.withResolvers()` даёт доступ к `resolve` и `reject`

Вызов возвращает объект `{ promise, resolve, reject }`. Это удобно, когда результат появится в другом обработчике. Например, передайте `resolve()` обработчику готовности, а `reject()` — обработчику ошибки. [Спецификация `Promise.withResolvers()`](https://tc39.es/ecma262/2024/multipage/control-abstraction-objects.html#sec-promise.withresolvers)

```js
// promise-resolvers.mjs
const { promise, resolve } = Promise.withResolvers();

setTimeout(() => resolve('готово'), 10);
console.log(await promise); // готово
```

### WebAssembly GC и компилятор Maglev

- **WebAssembly GC.** Node.js 22.0.0 поддерживает модули Wasm с управляемыми структурами и массивами. Компиляторы языков со сборкой мусора могут опираться на сборщик V8 для этих объектов. Это важно при выборе целевого формата сборки Wasm. [Анонс Node.js 22](https://nodejs.org/en/blog/announcements/v22-release-announce) · [Разбор WasmGC от команды V8](https://v8.dev/blog/wasm-gc-porting)
- **Maglev.** В V8 это промежуточный оптимизирующий JIT-компилятор между Sparkplug и TurboFan. Node.js **22.0.0** включил его на поддерживаемых архитектурах. В **22.9.0** его отключили в конфигурации стандартных сборок ветки 22.x из-за сбоев и ошибок генерации кода. [Как работает Maglev, с примером трассировки](how-v8-maglev-works.md) · [Релиз 22.9.0](https://nodejs.org/en/blog/release/v22.9.0#disable-v8-maglev) · [Изменение сборки](https://github.com/nodejs/node/pull/54384/files)

## Что проверить при обновлении

- Для статического импорта JSON используйте `with { type: 'json' }`. Синтаксис import assertions с `assert { ... }` удалён в 22.0.0. [Релиз 22.0.0](https://nodejs.org/en/blog/release/v22.0.0)
- У обычных байтовых потоков вырос стандартный `highWaterMark` с 16 до 64 КиБ на платформах, где применяется новое значение. Это порог буферизации, поэтому при большом числе параллельных потоков полезно замерить память. При необходимости задайте `highWaterMark` явно для конкретного потока. [Анонс Node.js 22](https://nodejs.org/en/blog/announcements/v22-release-announce)
- Для TypeScript, SQLite и `require(esm)` проверяйте минимальную минорную версию. Возможности поздних 22.x могут потребовать флаг или отсутствовать в 22.0.0.

## Официальные источники

- [Анонс Node.js 22](https://nodejs.org/en/blog/announcements/v22-release-announce)
- [Релиз 22.0.0](https://nodejs.org/en/blog/release/v22.0.0)
- [История ветки 22.x](https://github.com/nodejs/node/blob/main/doc/changelogs/CHANGELOG_V22.md)
