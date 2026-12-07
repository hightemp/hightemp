### Стандарты

- ISUP
    - ITU-T Q.763 (12/1999) — полный текст рекомендации по форматам и кодам сообщений ISUP в SS7. В разделе 3 определены поля Nature of Address Indicator и Calling Party's Category. https://www.itu.int/rec/dologin_pub.asp?lang=e&id=T-REC-Q.763-199912-I!!PDF-E&type=items
    - ITU-T Q.763 (12/1999), раздел 3 «Параметры ISUP» — HTML-копия раздела о двоичном формате полей ISUP в SS7. Есть схемы кодирования номеров вызывающего и вызываемого абонентов, индикаторов вызова и поля Cause Indicators. https://www.qsl.net/g7cnp/ISUP/Parameters/parameters.htm
- MAP
    - ETSI TS 129 002 V10.6.0 (3GPP TS 29.002, Release 10, апрель 2012) — спецификация Mobile Application Part для GSM и UMTS. Описывает процедуры обновления местоположения, маршрутизации вызовов и SMS, запросов сведений и обновления данных абонента. Определения операций и параметров MAP в ASN.1 собраны в разделе 17. https://www.etsi.org/deliver/etsi_ts/129000_129099/129002/10.06.00_60/ts_129002v100600p.pdf
- CAP
    - ETSI TS 129 078 V17.0.0 (3GPP TS 29.078, Release 17, апрель 2022) — спецификация CAMEL Application Part для GSM и UMTS. Определяет операции управления вызовами и тарификацией, контексты диалогов и параметры операций CAP, включая `InitialDP`, в ASN.1. https://www.etsi.org/deliver/etsi_TS/129000_129099/129078/17.00.00_60/ts_129078v170000p.pdf
    - Архив 3GPP TS 29.078 — официальный каталог ZIP-файлов с редакциями спецификации CAMEL Application Part (CAP) для разных выпусков 3GPP. https://www.3gpp.org/ftp/Specs/archive/29_series/29.078/
    - ETSI TS 101 046 (GSM 09.78) — ранние редакции спецификации CAMEL Application Part для сетей GSM. [CAMEL Phase 2, V6.5.0 (июль 2000, PDF)](https://www.etsi.org/deliver/etsi_ts/101000_101099/101046/06.05.00_60/ts_101046v060500p.pdf) · [CAMEL Phase 1, V5.3.0 (январь 1998, PDF)](https://www.etsi.org/deliver/etsi_ts/101000_101099/101046/05.03.00_60/ts_101046v050300p.pdf)
- CAMEL
    - ETSI TS 123 078 V5.9.0 (3GPP TS 23.078, Release 5, декабрь 2004) — функциональное описание CAMEL Phase 4 (Stage 2). Разбирает логику обработки вызова, точки срабатывания триггеров, данные подписки O-CSI и T-CSI и назначение ServiceKey. https://www.etsi.org/deliver/etsi_ts/123000_123099/123078/05.09.00_60/ts_123078v050900p.pdf
- SCCP
    - ITU-T Q.711 (03/2001) — функциональное описание SCCP в SS7. Описывает услуги, классы протокола и роль трансляции глобальных заголовков (Global Title Translation). https://www.itu.int/rec/dologin_pub.asp?lang=e&id=T-REC-Q.711-200103-I!!PDF-E&type=items
- TCAP
    - ITU-T Q.771 (06/1997) — функциональное описание возможностей транзакций в SS7. Определяет назначение диалогов и компонентов TCAP для прикладной сигнализации. https://www.itu.int/rec/dologin_pub.asp?id=T-REC-Q.771-199706-I!!PDF-E&lang=e&type=items
- Нумерация
    - 3GPP TS 23.003 V19.8.0 (Release 19, сентябрь 2026) — спецификация нумерации, адресации и идентификации в мобильных сетях. Описывает состав IMSI и MSISDN и применение MSISDN в качестве глобального заголовка SCCP. https://www.3gpp.org/ftp/specs/PDF/2026-09/Rel-19/23_series/23003-j80.pdf
- Радиоинтерфейс
    - ETSI TS 124 008 V18.7.0 (3GPP TS 24.008, Release 18, октябрь 2024) — спецификация мобильного радиоинтерфейса уровня 3 и протоколов ядра. В разделе 10.5.4.7 «Called party BCD number» приведены поля типа номера (TON) и плана нумерации (NPI). https://www.etsi.org/deliver/etsi_ts/124000_124099/124008/18.07.00_60/ts_124008v180700p.pdf
- Архивы
    - Архив спецификаций 3GPP серии 29 — каталог редакций спецификаций сигнализации и интерфейсов ядра мобильной сети, включая TS 29.002 (MAP) и TS 29.078 (CAP). https://www.3gpp.org/ftp/Specs/archive/29_series/

### Мануалы

- PROTEI SCP
    - Узел PROTEI SCP. Руководство администратора — архитектура узла управления услугами, конфигурация и эксплуатация. На страницах 17–19 показан обмен между SCP и Service Broker по HTTP/JSON, включая диаграмму запроса `IDP`. https://protei.ru/sites/default/files/2020-10/RP_PROTEI_SCP_2020.pdf
    - CAMEL_GateWay (2017) — руководство по платформе CAMEL из состава ИП «ПРОТЕЙ». Описывает конфигурацию SIGTRAN, маршрутизацию SCCP и журналирование. https://protei.ru/sites/default/files/2020-09/CAMEL_GW.user_guides.pdf
- PROTEI Service Builder
    - Protei Service Builder Web — руководство по созданию сценариев услуг. На страницах 75–79 разобрана работа с HTTP-запросами в сценариях, а на странице 199 описаны `HttpRequestBody` и `HttpSessionID`. https://protei.ru/sites/default/files/2024-10/Protei_SB_webuser_guide_2024.pdf

### Технические описания

- ИП «ПРОТЕЙ»
    - ИП «ПРОТЕЙ». Описание функциональных характеристик — состав платформы и возможности её подсистем. В § 3.1 описаны функции PROTEI SCP, включая обработку вызовов, тарификацию и формирование CDR. https://protei.ru/sites/default/files/2023-10/Functions_PROTEI_IP_2023.pdf

### Примеры трафика

- CAMEL
    - `camel.pcap` — учебный дамп сигнализации одного вызова по стеку CAMEL/TCAP/SCCP/MTP3/M2UA/SCTP/IP. Собран из трассы MTP3 через `text2pcap`. Подходит для сопоставления полей пакета со спецификацией CAP. [Каталог примеров Wireshark](https://wiki.wireshark.org/SampleCaptures#sigtran-protocol-family) · [CAMEL в Wireshark](https://wiki.wireshark.org/CAMEL)

### Репозитории

- SS7
    - RestComm jSS7 — Java-стек SS7 под AGPL-3.0. Содержит реализации CAP, MAP, TCAP, SCCP, ISUP и M3UA, включая кодирование и декодирование полей сообщений. https://github.com/RestComm/jss7
- HLR
    - OsmoHLR — открытая реализация Home Location Register от Osmocom. Хранит данные абонентов в SQLite и использует GSUP для взаимодействия с OsmoMSC и OsmoSGSN. [Страница проекта](https://osmocom.org/projects/osmo-hlr/wiki/OsmoHLR) · [Зеркало исходников](https://github.com/osmocom/osmo-hlr) · [Руководство Osmocom](https://ftp.osmocom.org/docs/osmo-hlr/master/osmohlr-usermanual.pdf)











### Справочник по InitialDP для CAPv2

#### Какую спецификацию открыть

Для запроса с `Version: "CAPv2"` основной документ — **ETSI TS 101 046 V6.5.0 (GSM 09.78, CAMEL Phase 2)**. Операцию `InitialDP` отправляет gsmSSF при срабатывании триггера, чтобы запросить решение логики услуги у gsmSCF. На странице 37 стандарт описывает структуру её аргументов `InitialDPArg` в ASN.1, а в § 9.19.1.1 объясняет назначение параметров. В ASN.1 параметр `serviceKey` обязателен. Остальные перечисленные ниже параметры CAP помечены как `OPTIONAL`. Условия, при которых они передаются, описаны в процедуре. [ASN.1 на стр. 37](https://www.etsi.org/deliver/etsi_ts/101000_101099/101046/06.05.00_60/ts_101046v060500p.pdf#page=37) · [Описание параметров с § 9.19](https://www.etsi.org/deliver/etsi_ts/101000_101099/101046/06.05.00_60/ts_101046v060500p.pdf#page=82)

| Что посмотреть | Документ |
| --- | --- |
| Как срабатывает триггер вызова, что такое BCSM, O-CSI и T-CSI | [ETSI TS 101 441 V6.5.0 (GSM 03.78, CAMEL Phase 2, Stage 2)](https://www.etsi.org/deliver/etsi_ts/101400_101499/101441/06.05.00_60/ts_101441v060500p.pdf). |
| Кодирование `calledPartyNumber`, `callingPartyNumber`, `locationNumber` и категории вызывающей стороны | CAP Phase 2 ссылается на [ETS 300 356-1](https://www.etsi.org/deliver/etsi_i_ets/300300_300399/30035601/01_60/ets_30035601e01p.pdf). Таблицы базового ISUP для расшифровки находятся в [ITU-T Q.763, § 3.9–3.11 и § 3.30](https://www.itu.int/rec/T-REC-Q.763-199912-I/en). |
| Формат `calledPartyBCDNumber` | [GSM 04.08, § 10.5.4.7](https://www.etsi.org/deliver/etsi_ts/100900_100999/100940/06.13.00_60/ts_100940v061300p.pdf), в более современной нумерации [3GPP TS 24.008, § 10.5.4.7](https://www.etsi.org/deliver/etsi_ts/124000_124099/124008/18.07.00_60/ts_124008v180700p.pdf). |
| Типы `IMSI`, `ISDN-AddressString` и `LocationInformation`, которые CAP импортирует из MAP | [GSM 09.02 Release 1997](https://www.etsi.org/deliver/etsi_ts/100900_100999/100974/06.07.00_60/ts_100974v060700p.pdf). В поздней TS 29.002 определения MAP собраны в разделе 17. |
| Состав IMSI, LAI и CGI | [3GPP TS 23.003, § 2.2, § 4.1 и § 4.3.1](https://www.3gpp.org/ftp/specs/PDF/2026-09/Rel-19/23_series/23003-j80.pdf). |
| Адреса SCCP и Global Title | [ITU-T Q.713, § 3.4](https://www.itu.int/rec/T-REC-Q.713-200103-I/en). |

#### Соответствие полей JSON

Внешний объект `InitialDP` и имена вроде `CdPN` относятся к интерфейсу шлюза. Стандарт задаёт типы и имена ASN.1. Чтобы точно определить, как трактовать сокращения и числовые поля на входе шлюза, нужна его схема или сопоставление с декодированным сообщением.

| Поле JSON | Что означает и какие значения бывают |
| --- | --- |
| `Version` | Метка версии в шлюзе. Для `CAPv2` подходит CAMEL Phase 2. Поле находится вне нормативного `InitialDPArg`, а список строк, принимаемых шлюзом, задаёт его API. |
| `ServiceKey` | Идентификатор услуги внутри gsmSCF. В CAP Phase 2 имеет тип `Integer4` с диапазоном **0–2 147 483 647**. Смысл конкретного ключа, например `35`, задаёт конфигурация услуг. [ETS 300 374-1, `ServiceKey` и `Integer4`](https://www.etsi.org/deliver/etsi_i_ets/300300_300399/30037401/01_60/ets_30037401e01p.pdf) |
| `EventTypeBCSM` | Тип события в модели состояний вызова. В CAPv2 `2` означает `collectedInfo`, то есть информация о набранном номере собрана. Остальные коды см. ниже. |
| `CallingPartysCategory` | Категория вызывающей стороны. Десятичное `10` означает обычного вызывающего абонента. Другие категории перечислены ниже. |
| `BearerCap.ITC` | *Information Transfer Capability*, вид передаваемой информации. В CAP `bearerCapability` содержит `bearerCap` из ISUP User Service Information. При прямом соответствии полю ITC в ISUP `0` означает речь. См. таблицу кодов ниже. |
| `CdPN.Number`, `CdPN.TON`, `CdPN.NPI` | Цифры, тип и план нумерации **вызываемого** номера. Возможны `calledPartyBCDNumber` и `calledPartyNumber`, у которых разные таблицы типов номера. Какой из них заполняет `CdPN`, определяется преобразованием шлюза. |
| `CgPN.Number`, `CgPN.TON`, `CgPN.NPI`, `CgPN.PI` | Цифры, тип, план нумерации и разрешение показа **вызывающего** номера. Если это `callingPartyNumber` по ISUP, `TON = 2` означает неизвестный тип номера для национального применения, а `PI = 0` разрешает показ. |
| `LocationNumber.Number`, `LocationNumber.TON`, `LocationNumber.NPI`, `LocationNumber.PI` | Адрес зоны, который может использоваться для услуг, зависящих от местоположения вызывающей стороны. У `locationNumber` отдельная таблица ISUP. При прямом соответствии кодам Q.763 `PI = 1` ограничивает показ, а `TON = 1` зарезервирован для абонентского номера в национальном применении. |
| `MSC.Number`, `MSC.TON`, `MSC.NPI` | Адрес коммутатора MSC. Вероятное соответствие — `mscAddress` типа `ISDN-AddressString`. В этом типе `TON = 1` означает международный номер, а `NPI = 1` — план ISDN/телефонии E.164. |
| `VLR.Number`, `VLR.TON`, `VLR.NPI` | Адрес регистра посетителей VLR. В `InitialDPArg` возможное соответствие — вложенное `locationInformation.vlr-number`. Оно имеет тот же тип `ISDN-AddressString`, что и `mscAddress`. |
| `CdPA_GT`, `CgPA_GT` | Глобальные заголовки адресов получателя и отправителя на уровне **SCCP**. Строка представляет адресную часть GT. Её формат зависит от признака Global Title Indicator и выбранного плана нумерации. Эти поля относятся к внешнему уровню сигнализации, а `CdPN` и `CgPN` — к данным вызова внутри CAP. [ITU-T Q.713, § 3.4](https://www.itu.int/rec/T-REC-Q.713-200103-I/en) |
| `IMSI` | Международный идентификатор мобильной подписки длиной до 15 десятичных цифр. Состоит из MCC (три цифры), MNC (две или три цифры) и MSIN. В JSON строка сохраняет ведущие нули. [3GPP TS 23.003, § 2.2](https://www.3gpp.org/ftp/specs/PDF/2026-09/Rel-19/23_series/23003-j80.pdf) |
| `LocationInfo.MCC`, `LocationInfo.MNC` | Трёхзначный код страны и код мобильной сети, к которой относится ячейка. Возможное соответствие группы полей `LocationInfo` — `locationInformation.cellIdOrLAI` из MAP. В GSM 09.02 Release 1997 для MNC в этом типе предусмотрены две цифры. TS 23.003 в общем случае описывает MNC длиной две или три цифры. Точное правило для JSON определяется профилем шлюза. [GSM 09.02, `CellIdOrLAI`](https://www.etsi.org/deliver/etsi_ts/100900_100999/100974/06.07.00_60/ts_100974v060700p.pdf) · [3GPP TS 23.003, § 4.1](https://www.3gpp.org/ftp/specs/PDF/2026-09/Rel-19/23_series/23003-j80.pdf) |
| `LocationInfo.LAC` | Код зоны местоположения. Два октета, диапазон представления **0–65535**. Для действительной LAI значения `0x0000` и `0xFFFE` зарезервированы. [3GPP TS 23.003, § 4.1](https://www.3gpp.org/ftp/specs/PDF/2026-09/Rel-19/23_series/23003-j80.pdf) |
| `LocationInfo.CellID` | Идентификатор ячейки внутри зоны. Для GSM CI это два октета, **0–65535**. Вместе с MCC, MNC и LAC образует CGI. [3GPP TS 23.003, § 4.3.1](https://www.3gpp.org/ftp/specs/PDF/2026-09/Rel-19/23_series/23003-j80.pdf) |
| `TimeAndTimeZone.Time`, `TimeAndTimeZone.Zone` | Вероятное соответствие — `timeAndTimezone`, время срабатывания триггера и смещение зоны gsmSSF. CAP передаёт их в восьми октетах BCD. Правила CAP указывают единицу смещения в 15 минут. В JSON `Zone = 12` будет означать UTC+03:00 **только если шлюз принимает знаковое число четвертей часа**. Формат строки `Time` задаёт API. [CAP Phase 2, `TimeAndTimezone`](https://www.etsi.org/deliver/etsi_ts/101000_101099/101046/06.05.00_60/ts_101046v060500p.pdf#page=44) · [GSM 03.40, § 9.2.3.11](https://www.etsi.org/deliver/etsi_ts/100900_100999/100901/06.02.00_60/ts_100901v060200p.pdf#page=53) |
| `LocalTimeAndTimeZone.Time`, `LocalTimeAndTimeZone.Zone` | Дополнительные поля JSON. Второго параметра времени с таким именем в ASN.1 CAPv2 нет. Их назначение, формат и единицы смещения определяет шлюз. |
| `SCP_ID` | По имени это локальный идентификатор точки управления услугами (SCP). Значение `15`, допустимый диапазон и назначение определяет конфигурация или схема шлюза. |
| `SessionID` | Идентификатор сессии интерфейса шлюза. Шаблон `randomUUID` предполагает подстановку UUID клиентом. Допустимые значения, обязательность и связь с внутренней корреляцией определяет API. |

`Number` хранит цифры номера. Международный номер E.164 содержит не более 15 цифр, а в `calledPartyBCDNumber` GSM могут также присутствовать символы `*` и `#`, например для выбора услуги. Допустимый вид строки в JSON, включая ведущий `+`, зависит от шлюза. [ITU-T E.164, приложение A](https://www.itu.int/rec/T-REC-E.164-202602-I) · [Описание `calledPartyBCDNumber`](https://www.etsi.org/deliver/etsi_ts/101000_101099/101046/06.05.00_60/ts_101046v060500p.pdf#page=84)

#### Значения TON, NPI и PI

**TON** (*Type of Number*) — тип номера. Поле `TON` в JSON может обозначать либо TON в GSM BCD, либо **NAI** (*Nature of Address Indicator*) в ISUP. Таблица показывает, как различаются коды при прямом соответствии полям стандарта.

| Тип данных на протокольном уровне | Значения типа номера, десятичные коды |
| --- | --- |
| ISUP `calledPartyNumber`, Q.763 § 3.9 | `1` абонентский, `2` неизвестный, `3` национальный значащий, `4` международный, `5` сетевой. `6–8` используются для форматов маршрутного номера в национальной сети. |
| ISUP `callingPartyNumber`, Q.763 § 3.10 | `1` абонентский, `2` неизвестный, `3` национальный значащий, `4` международный. У `1–3` в этой таблице есть пометка о национальном применении. |
| ISUP `locationNumber`, Q.763 § 3.30 | `1` зарезервирован для абонентского номера, `2` зарезервирован для неизвестного типа, `3` национальный значащий, `4` международный. |
| GSM `calledPartyBCDNumber`, GSM 04.08 / TS 24.008 § 10.5.4.7 | `0` неизвестный, `1` международный, `2` национальный, `3` сетевой, `4` короткий код или специальный доступ. `5–7` зарезервированы. |
| MAP `ISDN-AddressString`, GSM 09.02 | `0` неизвестный, `1` международный, `2` национальный значащий, `3` сетевой, `4` абонентский, `6` сокращённый. `5` и `7` зарезервированы. |

В CAP Phase 2 § 9.19.1.1 адрес назначения для исходящего от мобильного абонента вызова (MO) передаётся как `calledPartyBCDNumber`, а для завершения на мобильном абоненте или переадресации (MT/MF) применяется `calledPartyNumber`. В представленном JSON `EventTypeBCSM = 2` указывает на `collectedInfo` в исходящей модели. Поэтому `CdPN.TON = 1` читается как международный **если** шлюз отображает поле в `calledPartyBCDNumber`. [Процедура InitialDP, § 9.19.1.1](https://www.etsi.org/deliver/etsi_ts/101000_101099/101046/06.05.00_60/ts_101046v060500p.pdf#page=82)

**NPI** (*Numbering Plan Identification/Indicator*) — план нумерации. `1` означает ISDN/телефонию E.164 во всех перечисленных профилях. `3` — X.121, `4` — F.69, с оговорками для национальных вариантов ISUP. Дополнительные значения зависят от типа:

- ISUP `locationNumber` определяет `5` как частный план. У `calledPartyNumber` и `callingPartyNumber` по Q.763 коды `5` и `6` зарезервированы для национального применения. [ITU-T Q.763, § 3.9, § 3.10 и § 3.30](https://www.itu.int/rec/T-REC-Q.763-199912-I/en)
- GSM `calledPartyBCDNumber` и MAP `AddressString` используют `0` для неизвестного плана, `8` для национального, `9` для частного. MAP дополнительно определяет `6` как план наземной подвижной связи E.212. [3GPP TS 24.008, § 10.5.4.7](https://www.etsi.org/deliver/etsi_ts/124000_124099/124008/18.07.00_60/ts_124008v180700p.pdf) · [GSM 09.02, `AddressString`](https://www.etsi.org/deliver/etsi_ts/100900_100999/100974/06.07.00_60/ts_100974v060700p.pdf)

**PI** (*Address Presentation Restricted Indicator*) — признак показа номера. Для `callingPartyNumber` и `locationNumber` коды `0`, `1` и `2` означают соответственно «показ разрешён», «показ ограничен» и «адрес недоступен» (национальное применение). Код `3` в `callingPartyNumber` зарезервирован для ограничений со стороны сети, а в `locationNumber` является запасным. [ITU-T Q.763, § 3.10 и § 3.30](https://www.itu.int/rec/T-REC-Q.763-199912-I/en)

#### Коды ITC, категории абонента и событий BCSM

| Поле | Определённые значения |
| --- | --- |
| `BearerCap.ITC` для ISUP User Service Information | `0` речь, `8` цифровая передача без ограничений, `9` цифровая передача с ограничениями, `16` звук 3,1 кГц, `17` цифровая передача с тонами или объявлениями, `24` видео. Остальные значения зарезервированы в таблице ITU-T. [Q.931, § 4.5.5](https://www.itu.int/rec/T-REC-Q.931-199805-I/en) |
| `CallingPartysCategory` | `0` категория неизвестна (национальное применение). `1–5` — операторы с французским, английским, немецким, русским и испанским соответственно. `6–8` — языки по соглашению администраций. `10` обычный абонент, `11` приоритетный абонент, `12` передача данных в голосовом канале, `13` тестовый вызов, `15` таксофон. `9` и `224–254` зарезервированы для национального применения, а `14`, `16–223` и `255` являются запасными. [Q.763, § 3.11](https://www.itu.int/rec/T-REC-Q.763-199912-I/en) |

| Событие | Исходящая модель (O-BCSM) | Входящая модель (T-BCSM) |
| --- | --- | --- |
| Собрана информация о набранном номере | `2` `collectedInfo` | — |
| Ошибка выбора маршрута | `4` `routeSelectFailure` | — |
| Разрешена попытка завершения вызова на вызываемой стороне | — | `12` `termAttemptAuthorized` |
| Вызываемая сторона занята | `5` `oCalledPartyBusy` | `13` `tBusy` |
| Вызываемая сторона не ответила | `6` `oNoAnswer` | `14` `tNoAnswer` |
| Получен ответ | `7` `oAnswer` | `15` `tAnswer` |
| Вызов завершён после ответа | `9` `oDisconnect` | `17` `tDisconnect` |
| Попытка вызова прервана до ответа | `10` `oAbandon` | `18` `tAbandon` |

`EventTypeBCSM` используется в нескольких операциях CAP. Таблица перечисляет значения самого типа CAPv2. Для `InitialDP` событие должно соответствовать точке срабатывания триггера. В ASN.1 отдельно указано, что `collectedInfo` и `termAttemptAuthorized` используются только для TDP (*Trigger Detection Point*). [CAP Phase 2, `EventTypeBCSM`](https://www.etsi.org/deliver/etsi_ts/101000_101099/101046/06.05.00_60/ts_101046v060500p.pdf#page=41)