# Что нового в Node.js 25: Base64 для Uint8Array, Web Storage и сетевые разрешения

Node.js 25 вышел 15 октября 2025 года. В 25.0.0 обновили V8 до 14.1, включили Web Storage по умолчанию и добавили сетевую настройку в модель разрешений. Также из поставки убрали Corepack. Ветка 25.x выпускалась как Current и завершила поддержку в 2026 году. [Релиз 25.0.0](https://nodejs.org/en/blog/release/v25.0.0) · [Версии Node.js](https://nodejs.org/en/about/previous-releases)

## Base64 и hex прямо в `Uint8Array`

Часто закодированная строка приходит из JSON или конфигурации, а приложению нужны байты. Теперь `Uint8Array.fromBase64()` декодирует строку в массив байтов, `toBase64()` выполняет обратное преобразование. Для шестнадцатеричного формата служат `fromHex()` и `toHex()`. Такой код подходит и для сред JavaScript без Node.js-специфичного `Buffer`, если они поддерживают эти методы.

```js
// bytes.mjs
const bytes = Uint8Array.fromBase64('aGVsbG8=');
console.log(new TextDecoder().decode(bytes)); // hello
console.log(bytes.toHex());                    // 68656c6c6f

const signature = Uint8Array.fromHex('fbff');
console.log(signature.toBase64({ alphabet: 'base64url', omitPadding: true })); // -_8
```

`alphabet: 'base64url'` выбирает URL-совместимый алфавит, а `omitPadding: true` убирает завершающие символы `=`. Для входных данных учитывайте правила декодирования. Например, `fromHex()` отклоняет строку нечётной длины или с недопустимыми символами. Для записи в уже выделенный массив есть `setFromBase64()` и `setFromHex()`. [Релиз 25.0.0](https://nodejs.org/en/blog/release/v25.0.0) · [Спецификация методов Uint8Array](https://tc39.es/proposal-arraybuffer-base64/spec/)

## Веб-совместимое хранилище

Глобальные `localStorage` и `sessionStorage` включены по умолчанию. В 25.x методы файлового `localStorage` доступны, когда задан `--localstorage-file`. Без параметра при обращении к этому глобальному объекту получается пустой объект.

```js
// visits.mjs
const visits = Number(localStorage.getItem('visits') ?? '0') + 1;
localStorage.setItem('visits', String(visits));
console.log(visits);
```

```bash
node --localstorage-file=visits.data visits.mjs
node --localstorage-file=visits.data visits.mjs
```

При запуске с новым файлом команды печатают `1` и `2`. `sessionStorage` хранит значения в памяти процесса. На сервере такое хранилище не создаёт отдельную область для каждого HTTP-запроса или пользователя. Для пользовательских сессий нужна явная привязка данных к сессии. Кроме хранилищ появился глобальный класс `ErrorEvent`. [Глобальные объекты Node.js 25](https://nodejs.org/download/release/v25.9.0/docs/api/globals.html)

## Сеть под контролем модели разрешений

В режиме `--permission` доступ к сети ограничен, пока его явно не разрешит экспериментальный флаг `--allow-net`. Для диагностики можно прочитать состояние разрешения без сетевого запроса.

```bash
node --permission -p 'process.permission.has("net")'
# false
node --permission --allow-net -p 'process.permission.has("net")'
# true
```

`--allow-net` включает сетевой доступ целиком. Политику по отдельным хостам и портам задают вне процесса, например правилами сети контейнеров. При переносе сервиса с предыдущей версии проверьте HTTP, подключения к БД и брокерам, если запуск идёт с `--permission`. [Документация `--allow-net` в 25.x](https://nodejs.org/download/release/v25.9.0/docs/api/cli.html#--allow-net)

## Переносимый кеш компиляции

Node.js кэширует результат компиляции модулей V8, чтобы повторные запуски могли меньше времени тратить на подготовку JavaScript. Кеш появился в 22.x. В **25.0.0** добавили опцию `portable`. При сохранении взаимного расположения каталога кеша и исходников она позволяет переиспользовать кеш после перемещения проекта. В **25.4.0** API перестал считаться экспериментальным.

```js
// start.mjs
import { enableCompileCache } from 'node:module';

const cache = enableCompileCache({
    directory: './.node-compile-cache',
    portable: true,
});
console.log(cache.status);
await import('./work.mjs');
```

```js
// work.mjs
console.log('Задача запущена');
```

Сохраните файлы рядом и запустите `node start.mjs` дважды. Кеш относится к компиляции, поэтому `work.mjs` выполняется при каждом запуске. Выигрыш зависит от количества модулей и частоты старта процессов. V8 14.1 также ускорил некоторые сценарии `JSON.stringify()` без изменения способа вызова. [Кеш компиляции в 25.x](https://nodejs.org/download/release/v25.9.0/docs/api/module.html#module-compile-cache) · [Релиз 25.0.0](https://nodejs.org/en/blog/release/v25.0.0)

## Другие изменения в ветке

- **25.2.0.** Стирание типов TypeScript стало стабильным. [Документация TypeScript](https://nodejs.org/api/typescript.html)
- **25.4.0.** Загрузка синхронных ESM через `require()` потеряла экспериментальный статус. [Документация CommonJS](https://nodejs.org/api/modules.html#loading-ecmascript-modules-using-require)
- **25.7.0.** `node:sqlite` получил статус release candidate. [Документация SQLite](https://nodejs.org/api/sqlite.html)

## Что проверить при обновлении

- Если сборка запускала встроенный `corepack`, явно установите необходимую версию Corepack или менеджера пакетов. В 25.x Corepack больше не поставляется с Node.js. [Документация Corepack](https://nodejs.org/download/release/v25.9.0/docs/api/corepack.html)
- Для рекурсивного удаления каталогов используйте `fs.rm(path, { recursive: true })`. Рекурсивный режим `fs.rmdir()` удалён. Константы доступа вроде `F_OK` берите из `fs.constants`. [Релиз 25.0.0](https://nodejs.org/en/blog/release/v25.0.0)
- Проверьте устаревшие `SlowBuffer`, `assert.CallTracker` и вызовы `assert.fail()` с несколькими аргументами. Для подсчёта вызовов в тестах можно использовать моки `node:test`. [Устаревшие API Node.js](https://nodejs.org/api/deprecations.html)

## Официальные источники

- [Релиз 25.0.0](https://nodejs.org/en/blog/release/v25.0.0)
- [История ветки 25.x](https://github.com/nodejs/node/blob/main/doc/changelogs/CHANGELOG_V25.md)
- [Документация Node.js 25.9.0](https://nodejs.org/download/release/v25.9.0/docs/api/)
