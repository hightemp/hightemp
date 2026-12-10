# Что нового в Node.js 23: require(esm) по умолчанию, node --run и покрытие тестами

Node.js 23 вышел 16 октября 2024 года. В 23.0.0 включили `require(esm)` без флага, стабилизировали `node --run`, добавили glob для фильтров покрытия и прекратили выпуск 32-битных сборок для Windows. Ветка 23.x выпускалась как Current и завершила поддержку в 2025 году. Многие её изменения стали доступны в 22.x или 24.x LTS. [Релиз 23.0.0](https://nodejs.org/en/blog/release/v23.0.0) · [Версии Node.js](https://nodejs.org/en/about/previous-releases)

## `require(esm)` работает без флага

В Node.js 22.0.0 для синхронной загрузки ES-модулей через `require()` требовался флаг. В **23.0.0** возможность включили по умолчанию, тогда ещё с экспериментальным предупреждением. В **23.5.0** предупреждение убрали из обычного запуска. Если импорт загружает граф с `await` на верхнем уровне, используйте асинхронный `import()`.

По умолчанию `require()` возвращает объект с экспортами. Специальный экспорт `'module.exports'` позволяет автору пакета задать конкретное возвращаемое значение. В примере CommonJS сразу получает функцию, а ESM-код может импортировать её как `default`.

```js
// format.mjs
function format(id) {
    return `task-${id}`;
}

export default format;
export { format as 'module.exports' };
```

```js
// main.cjs
const format = require('./format.mjs');
console.log(format(Number(process.argv[2] ?? 42))); // task-42
```

```bash
node main.cjs
```

При таком экспорте CommonJS получает только указанное значение. Дополнительные именованные экспорты модуля не появятся у этого значения автоматически. Если библиотека предоставляет несколько функций, продумайте форму API для обоих форматов. В `package.json` для распределения экспортов по возможностям Node.js также предусмотрено условие `"module-sync"`. [Загрузка ESM через require](https://nodejs.org/api/modules.html#loading-ecmascript-modules-using-require) · [Релиз 23.0.0](https://nodejs.org/en/blog/release/v23.0.0)

## `node --run` стал стабильным

`node --run имя` запускает запись из `scripts` в `package.json`. Для предыдущего примера создайте такой файл в том же каталоге.

```json
{
    "scripts": {
        "demo": "node main.cjs"
    }
}
```

```bash
node --run demo -- 7
# task-7
```

Аргументы после `--` передаются команде. Сам Node.js добавляет локальные каталоги `node_modules/.bin` в `PATH` запускаемого скрипта. Если проект полагается на `predemo`, `postdemo` или переменные окружения, которые создаёт npm, используйте `npm run demo` либо сделайте эти шаги явными. [Документация `--run` в 23.x](https://nodejs.org/download/release/v23.11.1/docs/api/cli.html#--run)

## Фильтры отчёта о покрытии принимают glob

Флаги `--test-coverage-include` и `--test-coverage-exclude` управляют тем, какие файлы входят в отчёт. Фильтры отчёта работают отдельно от выбора тестовых файлов. Например, можно запустить все тесты и посчитать покрытие только исходников из `src/`.

```bash
node --test --experimental-test-coverage \
    --test-coverage-include='src/**/*.mjs' \
    --test-coverage-exclude='src/**/*.generated.mjs'
```

В примере включаются файлы `.mjs` под `src/`, а сгенерированные файлы исключаются. Само покрытие запускается экспериментальным флагом. [Релиз 23.0.0](https://nodejs.org/en/blog/release/v23.0.0) · [Покрытие в документации 23.x](https://nodejs.org/download/release/v23.11.1/docs/api/test.html#collecting-code-coverage)

## Что добавилось после 23.0.0

- **23.4.0.** Встроенный `node:sqlite` стал доступен без экспериментального флага. Сам модуль на тот момент оставался экспериментальным. Аналогичное изменение вошло в 22.13.0. [История `node:sqlite`](https://nodejs.org/api/sqlite.html)
- **23.5.0.** Модель разрешений получила стабильный статус. Это изменение также вошло в 22.13.0. [Документация модели разрешений](https://nodejs.org/download/release/v24.0.0/docs/api/permissions.html#permission-model)
- **23.6.0.** Стирание типов TypeScript включили по умолчанию. Например, приведённый ниже скрипт запускается командой `node discount.ts`. Проверку типов при этом выполняют отдельно. [Релиз 23.6.0](https://nodejs.org/en/blog/release/v23.6.0)

```ts
// discount.ts
const price: number = 1200;
const discount: number = 0.25;
console.log(price * (1 - discount)); // 900
```

## Что проверить при обновлении

- Проверьте тесты CommonJS и ESM отдельно, если пакет поддерживает оба формата. Особенно важны импорты зависимостей с `await` на верхнем уровне и места, которые раньше ловили `ERR_REQUIRE_ESM`.
- Удалите обращения к старым функциям `util.isString()`, `util.isArray()` и аналогам, дошедшим до конца жизненного цикла. Для этих двух случаев подходят `typeof value === 'string'` и `Array.isArray(value)`. [Устаревшие API Node.js](https://nodejs.org/api/deprecations.html)
- Проверьте Windows-агенты сборки. Начиная с 23.0.0 32-битная Windows не поддерживается. [Релиз 23.0.0](https://nodejs.org/en/blog/release/v23.0.0)

## Официальные источники

- [Релиз 23.0.0](https://nodejs.org/en/blog/release/v23.0.0)
- [Релиз 23.6.0](https://nodejs.org/en/blog/release/v23.6.0)
- [История ветки 23.x](https://github.com/nodejs/node/blob/main/doc/changelogs/CHANGELOG_V23.md)
