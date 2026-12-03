# Что нового в PHP 8.6 — частичное применение функций, Duration и работа с потоками

PHP 8.6.0 вышел **19 ноября 2026 года**. В этой версии можно создавать замыкания с заранее заданными аргументами, выражать тайм-ауты через `Time\Duration`, ждать событий на потоках через `Io\Poll` и получать структурированные ошибки ввода-вывода. При обновлении особенно важно проверить сессии, обработку ошибок и код, который полагается на неявные преобразования. [Анонс PHP 8.6](https://www.php.net/releases/8.6/ru.php) · [Поддерживаемые версии PHP](https://www.php.net/supported-versions.php)

Примеры ниже рассчитаны на PHP 8.6. Каждый блок PHP можно читать как отдельный фрагмент. Для примеров с ZIP и форматированием Unicode понадобятся расширения `zip` и `intl` соответственно. Полный список изменений разбит по разделам в [руководстве по переходу с PHP 8.5 на 8.6](https://www.php.net/manual/en/migration86.php).

## Частичное применение функций

Иногда нужно передать функцию как callback, но выставить часть её аргументов заранее. PHP 8.6 позволяет записать это прямо на месте вызова. Символ `?` оставляет один аргумент для будущего вызова, а всё выражение создаёт `Closure`. Тело исходной функции запускается, когда вызывается это замыкание.

```php
$rows = ['info: started', 'error: timeout', 'error: write failed'];

$isError = str_starts_with(?, 'error:');
$errors = array_values(array_filter($rows, $isError));

print_r($errors); // ['error: timeout', 'error: write failed']
```

Здесь `?` занимает место строки, которую будет передавать `array_filter()`. Префикс `error:` уже задан. Аналог в PHP 8.5 — `static fn (string $row): bool => str_starts_with($row, 'error:')`.

### `?`, `...` и порядок аргументов

| Запись | Какой callback получается |
| --- | --- |
| `f(?, $value)` | Один обязательный параметр на первой позиции. `?` делает его обязательным даже при наличии значения по умолчанию в `f()` |
| `f($value, ...)` | Все параметры, которые ещё предстоит передать. Их значения по умолчанию и вариативность сохраняются. `...` ставится один раз в конце |
| `f(third: ?, first: ?, second: $value)` | Два параметра в порядке `third`, затем `first`. Именованный плейсхолдер записывается как `имя: ?` |

Замыкание наследует имена и типы параметров, способ передачи по ссылке и тип возвращаемого результата. Уже переданные выражения вычисляются при создании `Closure`. Например, в `formatLog(?, time())` значение `time()` зафиксируется один раз. Если время нужно вычислять заново при каждом вызове, поместите `time()` в тело стрелочной функции. Синтаксис применяется и к методам. [Частичное применение в руководстве PHP](https://www.php.net/manual/en/functions.partial-application.php) · [RFC Partial Function Application](https://wiki.php.net/rfc/partial_function_application_v2)

### Пример с pipe-оператором

PHP 8.5 добавил `|>`, который передаёт значение в callback с одним параметром. Частичное применение позволяет подготовить такой callback для функции с несколькими аргументами. В этом примере `explode(', ', ?)` оставляет место для строки, пришедшей слева.

```php
$tags = '  php, symfony  '
    |> trim(...)
    |> explode(', ', ?);

print_r($tags); // ['php', 'symfony']
```

Подробнее о том, как `|>` передаёт значения, есть в [обзоре PHP 8.5](whats-new-in-php-8.5.md#pipe-оператор-читать-преобразования-по-порядку).

## `Time\Duration` — тайм-аут как значение

`Time\Duration` описывает измеримый промежуток времени с точностью до наносекунд. В сигнатуре `Duration $timeout` виден смысл значения, а единица измерения задаётся при создании объекта. Для календарных интервалов вроде одного месяца PHP предоставляет `DateInterval` и `DateTimeImmutable`. [Руководство Time\Duration](https://www.php.net/manual/en/class.time-duration.php) · [RFC Duration](https://wiki.php.net/rfc/duration_class)

```php
use Time\Duration;

$readTimeout = Duration::fromMilliseconds(1250);
$reserve = Duration::fromMilliseconds(250);
$budget = $readTimeout->add($reserve);

printf("%d.%09d s\n", $budget->seconds, $budget->nanoseconds);
// 1.500000000 s

var_dump($budget > $readTimeout); // bool(true)
```

Объект неизменяемый. Вызов `add()` оставляет `$readTimeout` прежним и возвращает отдельное значение. Для создания используются `fromHours()`, `fromMinutes()`, `fromMilliseconds()`, `fromMicroseconds()`, `fromNanoseconds()`, `fromSeconds(int $seconds, int $nanoseconds = 0)` и `fromIso8601DurationString()`, например с аргументом `PT1H30M`. Для арифметики есть `add()`, `sub()`, `multiplyBy(int $factor)` и `divideBy(int $divisor)`. Отрицательный знак хранится в свойстве `negative`, а `seconds` и `nanoseconds` содержат абсолютные части. Два объекта можно сравнивать операторами, например через `<=>`. [Методы и свойства Time\Duration](https://www.php.net/manual/en/class.time-duration.php)

## Polling API — ожидание готовности нескольких потоков

В сетевом воркере может быть много незаконченных соединений. Polling API позволяет зарегистрировать интерес к событиям и получить список готовых потоков. PHP выбирает механизм операционной системы, например `epoll` в Linux или `kqueue` в BSD и macOS. Это основа для циклов событий в долгоживущих CLI-процессах. [RFC Polling API](https://wiki.php.net/rfc/poll_api) · [Сигнатуры в PHP 8.6.0](https://github.com/php/php-src/blob/php-8.6.0/ext/standard/io_poll.stub.php)

В примере один конец локальной пары сокетов передаёт строку, а второй ждёт готовности к чтению.

```php
use Io\Poll\Context;
use Io\Poll\Event;
use Time\Duration;

$pair = stream_socket_pair(STREAM_PF_UNIX, STREAM_SOCK_STREAM, STREAM_IPPROTO_IP);
if ($pair === false) {
    throw new RuntimeException('Не удалось создать пару сокетов');
}

[$incoming, $outgoing] = $pair;
stream_set_blocking($incoming, false);

$poll = new Context();
$watcher = $poll->add(new StreamPollHandle($incoming), [Event::Read]);

fwrite($outgoing, "ready\n");

foreach ($poll->wait(Duration::fromMilliseconds(100)) as $ready) {
    if ($ready->hasTriggered(Event::Read)) {
        echo fread($ready->getHandle()->getStream(), 4096);
    }
}

$watcher->remove();
fclose($incoming);
fclose($outgoing);
// ready
```

- `Context::add(Handle $handle, array $events, mixed $data = null)` возвращает `Watcher`. Через `$data` можно связать поток с состоянием соединения.
- `Context::wait(?Time\Duration $timeout = null, ?int $maxEvents = null)` возвращает массив сработавших `Watcher`. `null` в `$timeout` означает ожидание без заданного срока, а нулевая длительность позволяет сразу проверить готовность. `$maxEvents` ограничивает число событий за один вызов.
- `Event::Read` означает готовность к чтению. После него чтение может, например, обнаружить конец потока. Сам цикл отвечает за обработку событий, остановку ожидания и закрытие ресурсов.

В раннем RFC тайм-аут описан отдельными секундами и микросекундами. В релизе используется `Time\Duration`, поэтому при переносе ранних примеров сверяйте вызов `wait()` с релизным кодом. [Сигнатура Context::wait() в PHP 8.6.0](https://github.com/php/php-src/blob/php-8.6.0/ext/standard/io_poll.stub.php#L89)

## Ошибки потоков можно обработать как данные

Для операций, принимающих `stream context`, PHP 8.6 позволяет выбрать `error_mode`. У приложения появился структурированный `StreamError` с кодом, сообщением, именем обёртки и признаком того, что операция завершилась ошибкой. Например, локальные файлы и HTTPS-ресурсы обслуживаются разными потоковыми обёртками. [Настройка обработки ошибок потоков](https://www.php.net/manual/en/stream.errors.handling.php) · [Класс StreamError](https://www.php.net/manual/en/class.streamerror.php)

```php
$context = stream_context_create([
    'stream' => [
        'error_mode' => StreamErrorMode::Exception,
    ],
]);

try {
    $config = file_get_contents(__DIR__ . '/missing-settings.json', context: $context);
    echo $config;
} catch (StreamException $e) {
    foreach ($e->getErrors() as $error) {
        printf("%s (%s): %s\n", $error->code->name, $error->wrapperName, $error->message);
    }
}
```

| `StreamErrorMode` | Как сообщает об ошибке | Что сохраняется при `StreamErrorStore::Auto` |
| --- | --- | --- |
| `Error` | По умолчанию. PHP выдаёт обычное предупреждение или другое сообщение диагностики | Ошибки не сохраняются |
| `Exception` | При сбое, который завершил операцию, PHP выбрасывает `StreamException`. Вызов `getErrors()` возвращает ошибки этой операции | Ошибки, после которых операция продолжилась |
| `Silent` | Операция сообщает о сбое своим возвращаемым значением. Диагностику можно запросить программно | Все ошибки операции |

`error_store` определяет, что попадёт в `stream_last_errors()`. Например, `StreamErrorStore::All` сохраняет все ошибки операции, а `StreamErrorStore::None` отключает сохранение. `stream_last_errors()` возвращает записи **последней операции, которая что-либо сохранила**. Если чтение ошибок привязано к конкретной операции, проверяйте её результат и при необходимости вызывайте `stream_clear_errors()` перед ней. Callback `error_handler` получает список `StreamError` за операцию, если PHP не выбросил `StreamException`. [StreamErrorStore](https://www.php.net/manual/en/enum.streamerrorstore.php) · [stream_last_errors()](https://www.php.net/manual/en/function.stream-last-errors.php)

## `clamp()` и `SortDirection`

### Ограничение диапазона через `clamp()`

Сигнатура функции — `clamp(mixed $value, mixed $min, mixed $max): mixed`. Она возвращает `$value`, если он в пределах диапазона, либо соответствующую границу. Например, ограничим количество элементов на странице.

```php
$requestedPageSize = 240;
$pageSize = clamp($requestedPageSize, min: 1, max: 100);

var_dump($pageSize); // int(100)
```

Параметры сравниваются по обычным правилам PHP. На выходе сохраняется тип выбранного аргумента, поэтому для числового ввода удобно заранее привести значения к ожидаемому типу. `ValueError` выбрасывается при `min > max` или если одна из границ равна `NAN`. Можно передавать и сравнимые объекты, например три значения `Time\Duration`. [Руководство clamp()](https://www.php.net/manual/en/function.clamp.php)

### Тип для направления сортировки

Встроенный `SortDirection` содержит два варианта — `Ascending` и `Descending`. Он полезен в сигнатуре функции или библиотеки, где параметр должен принимать только направление, даже если сама сортировка выполняется другими средствами.

```php
function orderScores(array $scores, SortDirection $direction): array
{
    match ($direction) {
        SortDirection::Ascending => sort($scores, SORT_NUMERIC),
        SortDirection::Descending => rsort($scores, SORT_NUMERIC),
    };

    return $scores;
}

print_r(orderScores([12, 9, 25], SortDirection::Descending));
// [25, 12, 9]
```

Флаг `SORT_NUMERIC` здесь по-прежнему описывает способ сравнения. Если в проекте уже есть класс или enum `SortDirection` в глобальном пространстве имён, перенесите его в пространство имён приложения или переименуйте перед обновлением. [Руководство SortDirection](https://www.php.net/manual/en/enum.sortdirection.php) · [RFC SortDirection](https://wiki.php.net/rfc/sort_direction_enum)

## Свойства, константы, перечисления и WeakMap

### Значения по умолчанию у `readonly`-свойств

В PHP 8.6 `readonly`-свойство экземпляра можно инициализировать прямо в объявлении. Это также работает в `readonly class` и удобно для фиксированной конфигурации экземпляра.

```php
final readonly class ImportLimits
{
    public int $rowsPerBatch = 500;
    public int $maxAttempts = 3;
}

echo (new ImportLimits())->rowsPerBatch; // 500
```

Значение по умолчанию считается инициализацией. Если значение должен задавать конструктор, оставьте свойство без значения в объявлении либо используйте promoted-параметр конструктора. Правило однократной переинициализации в `__clone()` сохраняется. [RFC Readonly Property Defaults](https://wiki.php.net/rfc/readonly_property_defaults)

### `#[\Override]` у констант и `__debugInfo()` у enum

Атрибут `#[\Override]` в PHP 8.6 проверяет также константы классов и варианты перечислений. Так можно явно потребовать, чтобы одноимённая константа существовала в наследуемом контракте.

```php
class ExportFormat
{
    public const string EXTENSION = 'txt';
}

final class CsvFormat extends ExportFormat
{
    #[\Override]
    public const string EXTENSION = 'csv';
}
```

Если родительская константа будет удалена или переименована, PHP сообщит об ошибке. Перечисления также могут определять `__debugInfo(): array`, чтобы управлять тем, какие данные показывает `var_dump()` для варианта перечисления. [RFC Override Constants](https://wiki.php.net/rfc/override_constants) · [Новая функциональность ядра](https://www.php.net/manual/en/migration86.new-features.php)

### Запись в объект из константы и ссылка в `WeakMap`

PHP 8.6 позволяет напрямую изменять свойство объекта, полученного из константы. Константа по-прежнему указывает на тот же объект, а меняются его свойства.

```php
final class RetryOptions
{
    public function __construct(public int $attempts) {}
}

const DEFAULT_RETRY = new RetryOptions(2);

DEFAULT_RETRY->attempts = 4;
echo DEFAULT_RETRY->attempts; // 4
```

Для `WeakMap` теперь можно добавить новый элемент сразу как ссылку на переменную. Тогда изменение переменной видно и через карту. Ключом `WeakMap` остаётся объект, а сама карта по-прежнему не продлевает жизнь ключа. [RFC Const Object Property Write](https://wiki.php.net/rfc/const_object_property_write) · [Изменение WeakMap в руководстве по миграции](https://www.php.net/manual/en/migration86.new-features.php)

```php
$job = new stdClass();
$attempts = 1;
$attemptsByJob = new WeakMap();

$attemptsByJob[$job] =& $attempts;
$attempts++;

var_dump($attemptsByJob[$job]); // int(2)
```

## Reflection — документация параметров и доступ к свойствам

### PHPDoc рядом с параметром

У параметра функции или метода теперь может быть собственный комментарий `/** ... */`. Его возвращает `ReflectionParameter::getDocComment(): string|false`. Это упрощает инструменты, собирающие справку или схему из сигнатур.

```php
function bookSeats(
    /** Идентификатор рейса */
    string $flightId,
    /** Количество мест в брони */
    int $count = 1,
): void {
}

$parameter = new ReflectionParameter('bookSeats', 'count');
echo $parameter->getDocComment(); // /** Количество мест в брони */
```

Проверить поддержку такого формата в проекте стоит отдельно, если описание параметров читает генератор документации или анализатор PHPDoc. [RFC Parameter DocComments](https://wiki.php.net/rfc/parameter-doccomments)

### Можно ли читать или менять свойство

`ReflectionProperty::isReadable(?string $scope, ?object $object = null): bool` и `isWritable()` с теми же параметрами учитывают область видимости, хуки, магические методы и состояние конкретного экземпляра. `null` в `$scope` означает вызов из кода вне класса. Имя класса позволяет проверить доступ из его области видимости.

```php
final class Report
{
    public private(set) string $slug = 'weekly';
}

$report = new Report();
$property = new ReflectionProperty(Report::class, 'slug');

var_dump($property->isReadable(null, $report));          // bool(true)
var_dump($property->isWritable(null, $report));          // bool(false)
var_dump($property->isWritable(Report::class, $report)); // bool(true)
```

Например, сериализатор сможет проверить возможность чтения свойства снаружи, а код внутри `Report` увидит своё право на запись. При чтении Reflection может обращаться к `__isset()` в предусмотренных руководством случаях. Положительный результат проверки видимости оставляет в силе тип свойства и код хуков, которые всё ещё могут отклонить конкретное значение. [isReadable()](https://www.php.net/manual/en/reflectionproperty.isreadable.php) · [isWritable()](https://www.php.net/manual/en/reflectionproperty.iswritable.php)

## Что добавили в стандартной библиотеке и расширениях

### Сборка URI по компонентам

В PHP 8.5 появился встроенный разбор URI и URL. PHP 8.6 добавляет `Uri\Rfc3986\UriBuilder` и `Uri\WhatWg\UrlBuilder`, которые собирают адрес из схемы, хоста, пути и других частей. RFC 3986 задаёт общий синтаксис URI, включая относительные ссылки. WHATWG URL описывает разбор и нормализацию веб-адресов по правилам браузеров. [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986.html) · [WHATWG URL Standard](https://url.spec.whatwg.org/) · [RFC URI Followup](https://wiki.php.net/rfc/uri_followup)

```php
use Uri\Rfc3986\UriBuilder;

$query = http_build_query(['project' => 'PHP 8.6'], '', '&', PHP_QUERY_RFC3986);
$uri = (new UriBuilder())
    ->setScheme('https')
    ->setHost('example.org')
    ->setPath('/reports')
    ->setQuery($query)
    ->build();

echo $uri->toString(); // https://example.org/reports?project=PHP%208.6
```

Классы разбора получили `getHostType()`. У RFC 3986 URI появился `getUriType()`, у WHATWG URL — `isSpecialScheme()`. Функция `Uri\WhatWg\url_percent_encode()` кодирует строку по выбранному режиму WHATWG. [Изменения URI в PHP 8.6](https://www.php.net/manual/en/migration86.new-features.php#migration86.new-features.uri) · [Сигнатуры URI в php-src](https://github.com/php/php-src/blob/php-8.6.0/ext/uri/php_uri.stub.php)

### Форматирование диапазона чисел и разворот Unicode-строки

`IntlNumberRangeFormatter` оформляет два числа как диапазон в выбранной локали. Метод `createFromSkeleton()` принимает шаблон ICU, локаль, режим объединения повторяющихся частей и правило для совпавших границ. Ниже шаблон задаёт метры, а `COLLAPSE_UNIT` позволяет указать единицу один раз для всего диапазона. `IDENTITY_FALLBACK_SINGLE_VALUE` разрешает показать одно число, если границы совпали. Для класса требуется ICU 63 или новее.

```php
$formatter = IntlNumberRangeFormatter::createFromSkeleton(
    'measure-unit/length-meter',
    'ru_RU',
    IntlNumberRangeFormatter::COLLAPSE_UNIT,
    IntlNumberRangeFormatter::IDENTITY_FALLBACK_SINGLE_VALUE,
);

echo $formatter->format(18, 22), PHP_EOL;
```

`grapheme_strrev()` меняет порядок видимых символов, учитывая графемные кластеры. Например, `grapheme_strrev("Ae\u{0301}")` оставит знак ударения вместе с `e` и вернёт `éA`. Это важно для строк с комбинируемыми знаками. [Сигнатуры IntlNumberRangeFormatter](https://github.com/php/php-src/blob/php-8.6.0/ext/intl/rangeformatter/rangeformatter.stub.php) · [RFC grapheme_strrev](https://wiki.php.net/rfc/grapheme_strrev)

### ZIP-архив можно собрать в памяти

`ZipArchive::openString(string $data = '', int $flags = 0): bool|int` открывает архив из строки, а при пустом `$data` создаёт новый. Успех обозначается `true`, ошибка — кодом, поэтому результат удобно проверять через `!== true`. `closeString(): string|false` закрывает архив и возвращает ZIP-байты или `false` при ошибке.

```php
$archive = new ZipArchive();

if ($archive->openString() !== true || !$archive->addFromString('summary.txt', "Ready\n")) {
    throw new RuntimeException('Не удалось собрать ZIP');
}

$bytes = $archive->closeString();
if ($bytes === false) {
    throw new RuntimeException('Не удалось получить ZIP');
}

echo strlen($bytes), PHP_EOL;
```

Полученная строка уже содержит архив, который можно передать в HTTP-ответе или сохранить. Память, используемую таким способом для крупных архивов, стоит учитывать при выборе между строкой и временным файлом. [ZipArchive::openString()](https://www.php.net/manual/en/ziparchive.openstring.php) · [ZipArchive::closeString()](https://www.php.net/manual/en/ziparchive.closestring.php)

### Остальные заметные изменения

| Область | Что изменилось |
| --- | --- |
| JSON | `JsonException::getMessage()` и `json_last_error_msg()` добавляют сведения о месте ошибки во входной строке. Тестам полезнее проверять код ошибки и поведение программы, поскольку текст сообщения изменился |
| Бинарные форматы | `pack()` и `unpack()` принимают `<` и `>` для выбора порядка байт у целых чисел и чисел с плавающей точкой. Например, `bin2hex(pack('s>', -2))` даёт `fffe` |
| cURL | `CURLINFO_SIZE_DELIVERED` показывает количество байт, переданных callback записи. Требуется libcurl ≥ 8.20. `CURLOPT_SEEKFUNCTION` позволяет перемотать исходный поток, если cURL нужно повторить отправку |
| PDO PostgreSQL | `Pdo\Pgsql::ATTR_CHUNK_SIZE` задаёт количество строк, которое драйвер получает за один пакет. Требуется libpq ≥ 17 |
| MySQLi | `mysqli::quote_string()` экранирует строку и добавляет кавычки. Для передачи значений в запросе подходят параметры подготовленных выражений |
| Потоки TLS | OpenSSL получил возобновление TLS-сессий, внешние предварительно согласованные ключи и поддержку ранних данных TLS 1.3 |
| Sodium | Добавлены X-Wing и ML-KEM-768 для инкапсуляции ключей, IP-защита через IPcrypt и функции SHAKE и TurboSHAKE с настраиваемой длиной вывода |
| SOAP | При импорте WSDL с другого хоста управляющие доступом заголовки по умолчанию убираются. Передачу конкретных заголовков можно задать параметром `keep_headers` |
| Fileinfo, GMP, SNMP, Phar | Fileinfo может читать удалённые потоки. GMP добавил `gmp_prevprime()` и `gmp_powm_sec()`. SNMP получил новые варианты форматов и алгоритмов. Phar учитывает переопределённые `SplFileInfo::getMTime()` и `getPathname()` при сборке |

В `array_filter()` появился именованный режим `ARRAY_FILTER_USE_VALUE`. С ним callback получает значение элемента, как и при вызове без третьего аргумента. Директива `error_include_args` позволяет включить фактические аргументы вызова в сообщения об ошибках. По умолчанию она выключена. Параметры с `#[\SensitiveParameter]` обрабатываются так же, как в трассировке стека. [Новые возможности расширений](https://www.php.net/manual/en/migration86.new-features.php) · [Новые функции и методы](https://www.php.net/manual/en/migration86.new-functions.php) · [Другие изменения](https://www.php.net/manual/en/migration86.other-changes.php)

Компилятор умеет преобразовывать некоторые вызовы `array_map()` с first-class callable или частично применённой функцией в цикл. Также оптимизированы простые вызовы `printf()` с форматами `%s` и `%d` и работа с замыканиями, которые не захватывают состояние. Влияние на время обработки запроса зависит от того, где приложение проводит основную часть времени. [Изменения производительности в руководстве](https://www.php.net/manual/en/migration86.other-changes.php)

## Что проверить при переходе с PHP 8.5

### Новые настройки сессий по умолчанию

| Директива | Значение в PHP 8.6 | Что проверить |
| --- | --- | --- |
| `session.use_strict_mode` | `1` | PHP отклоняет идентификаторы сессий, которых нет в хранилище. Проверьте собственный обработчик сессий, в частности `create_sid()` и `validateId()` |
| `session.cookie_httponly` | `1` | Сессионная cookie недоступна JavaScript. Проверьте клиентский код, который читал её через `document.cookie` |
| `session.cookie_samesite` | `Lax` | Браузер ограничивает отправку cookie при переходах между сайтами. Проверьте вход через внешнего провайдера, возврат с оплаты и встраивание приложения на другом сайте |

Передача собственного обработчика в `session_set_save_handler()` без обеих операций `create_sid()` и `validateId()` теперь устарела. Для пустых сессий поменялись возврат `session_encode()` и сценарий вызова `updateTimestamp()` при включённом `session.lazy_write`. Если приложение хранит сессии в собственной таблице или кеше, тестируйте эти сценарии вместе с обычным входом и выходом. [Несовместимые изменения сессий](https://www.php.net/manual/en/migration86.incompatible.php#migration86.incompatible.session) · [RFC Session Security Defaults](https://wiki.php.net/rfc/session_security_defaults)

### Изменения поведения существующего кода

| Изменение | Что именно проверить |
| --- | --- |
| `trim()`, `ltrim()`, `rtrim()` | По умолчанию удаляется ещё `\f`, символ перевода страницы. Вызов `trim("\fready\f")` теперь возвращает `ready`. С явным набором символов работает переданный набор |
| Проверка аргументов | Некоторые недопустимые флаги `array_filter()`, `array_change_key_case()`, `pathinfo()` и `scandir()`, а также `NUL`-байты в аргументах ряда функций теперь приводят к `ValueError`. Проверьте валидацию значений, прочитанных из конфигурации |
| Магические свойства | Если `__isset()` сам записал свойство, `??` и `empty()` используют новое значение без дополнительного вызова `__get()`. Проверьте прокси и модели с ленивой загрузкой, если они используют этот приём |
| Массивы | `foreach` по ссылке после уплотнения массива теперь может посетить элементы, которые раньше пропускались. В `array_intersect()` может измениться число или порядок вызовов `__toString()` |
| Ошибка при записи | `fclose()`, `file_put_contents()` и `copy()` возвращают `false`, если не удалось сбросить буфер или закрыть поток. Проверьте обработку результата у кода записи экспортов, файлов и резервных копий |
| `preg_grep()` | При ошибке исполнения PCRE теперь возвращается `false`. Проверьте код, который использовал частичный массив совпадений |
| `SplFileObject` | Изменилось взаимодействие `next()`, `current()` и `fgets()`, а также движение после конца файла. Проверьте обёртки, которые смешивают итерацию и ручное чтение |
| Внешние библиотеки | Для своих сборок сверьте версии зависимостей. Например, новые возможности PDO PostgreSQL требуют libpq 17, а официальные Windows-сборки используют Visual Studio 2026 и OpenSSL 4 |

В исходниках приложения также проверьте конфликты имён с новыми глобальными функциями и типами, в частности `clamp` и `SortDirection`. Точные условия, типы ошибок и изменения отдельных расширений перечислены в [руководстве по несовместимым изменениям](https://www.php.net/manual/en/migration86.incompatible.php), [других изменениях](https://www.php.net/manual/en/migration86.other-changes.php) и [заметках для Windows](https://www.php.net/manual/en/migration86.windows-support.php).

### Что объявили устаревшим

- **`return` внутри `finally`.** Такой возврат может подменить результат `try` или `catch` либо подавить исключение. Оставляйте в `finally` завершение операции, например закрытие ресурса, а возвращайте значение из `try`, `catch` или после блока.
- **Специальные методы.** Устарели возврат значения из `__construct()` и `__destruct()`, использование этих методов как генераторов и nullable-тип результата у `__debugInfo()`.
- **Некоторые имена.** Для классов, функций и констант устарели имена `let` и `is`. Изменение также затрагивает константу `_`, константу класса `namespace` и функцию `readonly`.
- **Старые псевдонимы.** `is_double()` заменяется на `is_float()`, `is_long()` и `is_integer()` — на `is_int()`, а `doubleval()` — на `floatval()`. В `define()` уберите третий аргумент.
- **Объект вместо массива.** Устарела передача объекта в `array_walk()`, `array_walk_recursive()`, `http_build_query()` и отдельные функции других расширений. Если нужны доступные свойства объекта, явно передайте `get_object_vars($object)` в подходящей области видимости.
- **Регулярные выражения mbstring.** Устарели `mb_ereg*()`, `mb_split()` и связанные функции. Для Unicode-паттернов можно перенести правила на PCRE с модификатором `u`. Перед переносом сравните результаты для своих строк и паттернов.
- **Сравнение по локали.** Вместо `strcoll()` и `SORT_LOCALE_STRING` для локализованных сравнений и сортировки можно использовать `Collator` из `intl`.
- **SPL и MySQLi.** Устарели `spl_object_hash()` и `spl_classes()`, методы CSV у `SplFileObject`, часть методов сортировки, флагов и сериализации `ArrayIterator`, а также `mysqli_get_charset()` и `mysqli_stmt_init()`. Для CSV на потоках подходят `fgetcsv()` и `fputcsv()`, для создания подготовленного запроса — `mysqli::prepare()`.

Отдельно проверьте обработчики сессий и использование `php://filter` с длинной цепочкой. PHP 8.6 считает устаревшим применение более 16 фильтров в одном URL без настройки `filter.max_filter_count` в контексте. [Полный список устаревших возможностей](https://www.php.net/manual/en/migration86.deprecated.php)

### Короткий чек-лист обновления

1. Проверьте `php -v`, `php -m` и требования зависимостей в окружении с PHP 8.6. Для проекта на Composer пригодится `composer check-platform-reqs`.
2. Сравните настройки CLI и PHP-FPM. `php --ini=diff` показывает отличия от настроек по умолчанию для запущенного CLI.
3. Запустите тесты с `error_reporting=E_ALL`. Особое внимание уделите сессиям, работе с файлами, JSON, потокам, ошибкам валидации и сторонним пакетам.
4. Перед использованием нового синтаксиса внутри публикуемого пакета поднимите минимальную версию PHP в его требованиях и проверьте матрицу CI. PHP разбирает файл до исполнения. Если пакет ещё поддерживает 8.5, код с `?` в позиции аргумента можно вынести в отдельный файл, который загружается только в подходящей версии.

## Официальные источники

- [Анонс PHP 8.6](https://www.php.net/releases/8.6/ru.php)
- [Полное руководство по переходу с PHP 8.5 на 8.6](https://www.php.net/manual/en/migration86.php)
- [Новые классы и интерфейсы](https://www.php.net/manual/en/migration86.new-classes.php) · [Новые глобальные константы](https://www.php.net/manual/en/migration86.constants.php)
- [UPGRADING для тега PHP 8.6.0](https://github.com/php/php-src/blob/php-8.6.0/UPGRADING)
