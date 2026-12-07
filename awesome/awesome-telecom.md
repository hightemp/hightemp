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

### Примеры трафика

- CAMEL
    - `camel.pcap` — учебный дамп сигнализации одного вызова по стеку CAMEL/TCAP/SCCP/MTP3/M2UA/SCTP/IP. Собран из трассы MTP3 через `text2pcap`. Подходит для сопоставления полей пакета со спецификацией CAP. [Каталог примеров Wireshark](https://wiki.wireshark.org/SampleCaptures#sigtran-protocol-family) · [CAMEL в Wireshark](https://wiki.wireshark.org/CAMEL)

### Репозитории

- SS7
    - RestComm jSS7 — Java-стек SS7 под AGPL-3.0. Содержит реализации CAP, MAP, TCAP, SCCP, ISUP и M3UA, включая кодирование и декодирование полей сообщений. https://github.com/RestComm/jss7
- HLR
    - OsmoHLR — открытая реализация Home Location Register от Osmocom. Хранит данные абонентов в SQLite и использует GSUP для взаимодействия с OsmoMSC и OsmoSGSN. [Страница проекта](https://osmocom.org/projects/osmo-hlr/wiki/OsmoHLR) · [Зеркало исходников](https://github.com/osmocom/osmo-hlr) · [Руководство Osmocom](https://ftp.osmocom.org/docs/osmo-hlr/master/osmohlr-usermanual.pdf)
