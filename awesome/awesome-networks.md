
### Коллекции

- https://github.com/anderspitman/awesome-tunneling

### Сетевые лаборатории

- GNS3 — бесплатная open-source платформа для эмуляции и симуляции сетей: строит локальные, серверные и облачные топологии из реальных образов сетевых ОС, виртуальных устройств, Linux-машин и Docker-контейнеров и может подключать их к физической сети. https://www.gns3.com/
- EVE-NG — multivendor-платформа для сетевых, security- и DevOps-лабораторий с HTML5-интерфейсом, KVM-ускорением, Docker-контейнерами и подключением виртуальной топологии к реальной сети; доступна в Community и Professional редакциях. https://www.eve-ng.net/
- Containerlab — CLI для описываемых кодом сетевых лабораторий: разворачивает из topology-файла контейнерные сетевые ОС, Linux-контейнеры и поддерживаемые виртуальные роутеры, соединяет узлы и подходит для тестирования сетей и CI. https://containerlab.dev/
- Cisco Modeling Labs — локальная платформа Cisco для моделирования сетей на реальных образах Cisco и сторонних виртуальных устройствах; поддерживает KVM-машины, Docker-контейнеры, API и автоматизацию через pyATS, Ansible и Terraform. https://developer.cisco.com/modeling-labs/
- Cisco Packet Tracer — учебный симулятор Cisco для построения сетевых топологий и отработки базовой настройки; реализует только часть функций и команд реальных устройств. https://www.netacad.com/cisco-packet-tracer

### Виртуальные роутеры

- Cisco ASAv https://software.cisco.com/download/home/286119613/type/280775065/release/9.18.4%20Interim
- Cisco CSR1000v https://software.cisco.com/download/home/284364978/type/282046477/release/3.15.0S

### CDN

- veilx — платформа доставки контента и защиты веб-приложений: CDN-кеширование на пограничных узлах, WAF, перенаправление TCP/UDP-портов и ретрансляция потокового аудио и видео. Поддерживает автоматическую выдачу и продление TLS-сертификатов. https://veilx.io/

### Сервисы проверки доступности

- https://check-host.net/
- Ping-Admin — бесплатная проверка доступности сайта из разных городов и стран с разбивкой времени на DNS, соединение, SSL и ожидание ответа, а также показателями скорости загрузки и размера страницы. https://ping-admin.com/free_test/

### Сервисы проверки блокировок

- Cheburcheck — сервис проверки доменов и IP-адресов по реестру блокировок Роскомнадзора и спискам подсетей CDN-провайдеров. https://cheburcheck.ru/

### Диагностические эндпоинты

- GoogleVideo report mapping - показывает сопоставление клиентского IP с узлом/маршрутом GoogleVideo CDN. https://redirector.googlevideo.com/report_mapping
- Cloudflare trace для ChatGPT - выводит параметры текущего соединения: IP, colo, TLS, HTTP, WARP/gateway. https://chatgpt.com/cdn-cgi/trace

### Сетевые диагностические сервисы

- CleanIP Claude AI IP Risk Check — проверяет сетевое окружение с точки зрения Claude: регион IP, тип и репутацию адреса, согласованность выходов Anthropic-доменов, WebRTC, DNS, IPv4/IPv6 и часовой пояс; итоговая оценка сторонняя и не является решением Anthropic. https://cleanip.io/en/claude
- Net.Coffee Claude AI IP Risk Check — показывает параметры текущего подключения к Claude, включая внешний IP, регион, провайдера, ASN, тип сети, доступность доменов, DNS- и WebRTC-утечки. Формирует собственную оценку репутации IP (Trust Score). https://ip.net.coffee/claude/

### Полезные утилиты

- Self-hosted ngrok alternative https://docs.ssi.sh/
- tcp/http self-hosted tunnel https://telebit.cloud/
- NETworkManager — open-source инструмент для управления сетями и диагностики сетевых проблем (Windows): профили подключений, ping, port scan, поиск устройств, WiFi-сканер, traceroute, DNS-запросы, IP-калькулятор, WHOIS и др. https://github.com/BornToBeRoot/NETworkManager
- freeze-check — CLI на Bash и curl для диагностики «заморозки» TCP-соединений из России: скачивает тестовые файлы хостинг-провайдеров, отличает остановку передачи от медленной загрузки и группирует результаты по сетям/ASN. Есть быстрый режим, проверки CDN и отдельного URL; в репозитории опубликованы методика и исходные замеры. Результаты относятся к конкретному подключению, оператору и региону. MIT. https://github.com/MarkSinD/freeze-check

### Репозитории

- Сетевая разведка
    - Этот проект представляет собой инструмент на Python 3.8.10, который позволяет извлекать домены из диапазона IP-адресов, используя исторические данные из VirusTotal (с помощью API-ключа), поддерживает входной файл и выходной CSV-файл, и может быть полезен для извлечения субдоменов в программах по поиску ошибок. https://github.com/jevalenciap/iptodomain
- VPN
    - WireGuard Easy — веб-приложение "всё-в-одном" для простой установки и управления VPN-сервером WireGuard на любом Linux-хосте с графическим интерфейсом для создания, редактирования и мониторинга клиентов, включая генерацию QR-кодов и статистику подключений. https://github.com/wg-easy/wg-easy
    - Karadul — self-hosted mesh VPN на Go в одном бинарнике без внешних зависимостей: WireGuard-compatible протокол, coordination server, node, DERP relay, NAT traversal через STUN/hole punching, MagicDNS, ACL, exit nodes и встроенный Web UI для мониторинга топологии, узлов, peers и настроек. Позиционируется как «Tailscale + Headscale в одном бинарнике», без SaaS-control-plane. https://github.com/karadul/karadul
- Прокси и обход блокировок
    - sing-box-lx — тонкий downstream-форк `sing-box` с клиентскими XHTTP, AmneziaWG 2.0 и MASQUE, расширениями CommandClient и round-robin-балансировкой; дополнительные возможности изолированы build-тегами, а изменения регулярно ребейзятся на upstream-теги. https://github.com/Leadaxe/sing-box-lx
    - RealiTLScanner — утилита на Go для проверки параметров TLS-серверов на совместимость с REALITY. Показывает версию TLS, согласованный протокол ALPN и сведения о сертификате. Сохраняет результаты в CSV. Лицензия MPL-2.0. https://github.com/XTLS/RealiTLScanner

### DNS; SmartDNS

- Сервисы DNS
    - https://info.dns.malw.link/setup
- Списки
    - Список публичных DNS серверов https://atmark.ru/spisok-publichny-h-dns-serverov/

### Список публичных DNS серверов

```
Google Public DNS
8.8.8.8
8.8.4.4
The Google Public DNS IPv6 addresses:
2001:4860:4860::8888
2001:4860:4860::8844

Cloudflare DNS
Основной:
1.1.1.1
Дополнительный:
1.0.0.1
IPv6:
2606:4700:4700::1111

SmartViper Public DNS
208.76.50.50
208.76.51.51

Level 3 Communications (Broomfield, CO, US)
4.2.2.1
4.2.2.2
4.2.2.3
4.2.2.4
4.2.2.5
4.2.2.6

Verizon (Reston, VA, US)
151.197.0.38
151.197.0.39
151.202.0.84
151.202.0.85
151.202.0.85
151.203.0.84
151.203.0.85
199.45.32.37
199.45.32.38
199.45.32.40
199.45.32.43

GTE (Irving, TX, US)
192.76.85.133
206.124.64.1

One Connect IP (Albuquerque, NM, US)
67.138.54.100

OpenDNS (San Francisco, CA, US)
208.67.222.222
208.67.220.220

Exetel (Sydney, AU)
220.233.167.31

VRx Network Services (New York, NY, US)
199.166.31.3

SpeakEasy (Seattle, WA, US)
66.93.87.2
216.231.41.2
216.254.95.2
64.81.45.2
64.81.111.2
64.81.127.2
64.81.79.2
64.81.159.2
66.92.64.2
66.92.224.2
66.92.159.2
64.81.79.2
64.81.159.2
64.81.127.2
64.81.45.2
216.27.175.2
66.92.159.2
66.93.87.2

Sprintlink (Overland Park, KS, US)
199.2.252.10
204.97.212.10
204.117.214.10

Cisco (San Jose, CA, US)
64.102.255.44
128.107.241.185

OpenNIC
202.83.95.227 (au)
119.31.230.42(au)
178.63.26.173 (de)
217.79.186.148 (de)
27.110.120.30(nz)
89.16.173.11 (uk)
69.164.208.50 (us)
216.87.84.211(us)
2001:470:8388:10:0:100:53:20 (us)
2001:470:1f10:c6::2 (us)

ClearCloud
74.118.212.1
74.118.212.2

Dnsadvantage
156.154.70.1
156.154.71.1

Norton
198.153.192.1
198.153.194.1
```

### Списки публичных прокси

- Proxy Pulse — автоматически обновляемые списки проверенных публичных HTTP, HTTPS (CONNECT), SOCKS4 и SOCKS5-прокси с данными о стране, ASN, задержке и доступности; результаты публикуются также в машиночитаемом JSON. https://github.com/BlacKSnowDot0/Proxy-Pulse

### Прокси-сервисы

- Bestproxy — residential proxy service с dedicated one-IP-per-account подходом и fingerprint isolation для снижения риска связки аккаунтов по сетевому окружению. https://bestproxy.com/
- Kitsune — панель управления частным proxy-сервером на Linux VPS из браузера (Go, GPL-3.0): настройка подключений, выдаёт подписки (subscriptions) клиентам, показывает состояние сервера; 14 сетевых протоколов (SOCKS5, HTTP/HTTPS, VLESS/V2Ray и др.). Установка — bash-скрипт на VPS с systemd (x86_64/arm64, от 1 ГБ RAM). Русскоязычный проект. https://github.com/itsnotkubrick/Kitsune

### VPN

- vless
    - GUI клиенты
        - v2rayA https://github.com/v2rayA/v2rayA
        - nekoray https://github.com/MatsuriDayo/nekoray
    - Android клиенты
        - Nekobox https://github.com/MatsuriDayo/NekoBoxForAndroid
    - Остальное
        - Бесплатные ключи протокола VLESS | V2RAY https://vpnkeys.org/vless
- Детекторы VPN
    - https://github.com/cherepavel/VPN-Detector
    - https://github.com/xtclovver/RKNHardering
- Остальное
    - Anubis — Android-менеджер приложений с интеграцией VPN: замораживает и размораживает группы приложений по состоянию VPN через Shizuku. https://github.com/sogonov/anubis
    - https://www.vpnbook.com/

### Как получить список Российских адресов

- `curl https://stat.ripe.net/data/country-resource-list/data.json?resource=RU | jq -r '.data.resources.ipv4 | .[]' > ru.txt`

### Полезные ссылки

- Содержит диапазоны ip по странам. Так же много разных инструментов. https://suip.biz/
- Форум про сетевые технологии https://ntc.party/
- GoodbyeDPI — это утилита для обхода систем глубокой проверки пакетов (DPI), которая позволяет пользователям Windows получить доступ к заблокированным веб-сайтам, обходя блокировки, установленные интернет-провайдерами. https://github.com/ValdikSS/GoodbyeDPI
- Global Ping Statistics https://wondernetwork.com/pings
- IPFS (InterPlanetary File System) - это децентрализованная пиринговая сеть для хранения и обмена данными, которая работает без центральных серверов, используя уникальные "отпечатки" контента вместо традиционных URL-адресов для более эффективного и устойчивого распространения информации в интернете https://ipfs.tech/
- https://badssl.com
- https://warp-generator.vercel.app/

### Учебники

- An Introduction to Computer Networks.  Peter L Dordal https://intronetworks.cs.luc.edu/current/html/
- Protocol Explorer — интерактивный учебник по устройству интернета: наглядно разбирает работу 14+ сетевых протоколов (TCP, DNS и др.) на живых примерах — как TCP устанавливает соединение, каким образом DNS находит нужный сайт, как работает маршрутизация пакетов и т.д. Подходит и новичку, и для быстрого повторения основ перед собеседованием. https://protocol-explorer-alpha.vercel.app/

### Книги

- Defensive Security Handbook
    - Авторы:
        - Lee Brotherston
        - Amanda Berlin
    - Описание:
        - Эта книга — практическое руководство по построению и улучшению защитной ИБ-инфраструктуры в компаниях, особенно там, где нет большого бюджета и безопасность приходится выстраивать «по ходу дела». В ней собраны пошаговые рекомендации по базовым и прикладным темам: политики и процедуры, реагирование на инциденты, disaster recovery, комплаенс, защита Windows и Unix-систем, управление паролями, сегментация сети, управление уязвимостями, безопасная разработка, IDS/IPS и мониторинг.
- Linux® Firewalls: Enhancing Security with nftables and Beyond, Fourth Edition
    - Авторы:
        - Steve Suehring
    - Описание:
        - это практическое руководство по созданию, настройке и сопровождению файрволов в Linux для системных и сетевых администраторов. Книга охватывает работу с iptables и nftables, объясняет переход на nftables, помогает разбираться со сложными правилами фильтрации и показывает, как повышать безопасность Linux-систем с помощью современных инструментов контроля и обнаружения вторжений. Издание остается нейтральным к дистрибутивам и содержит актуальные примеры для Red Hat/Fedora, Ubuntu и Debian, поэтому подходит как для небольших инфраструктур, так и для корпоративных сетей.
- Компьютерные сети. Принципы, технологии, протоколы: Юбилейное издание
    - Авторы:
        - В. Г. Олифер
        - Н. А. Олифер
    - Ссылки:
        - https://www.piter.com/product/kompyuternye-seti-printsipy-tehnologii-protokoly-yubileynoe-izdanie

### Статьи

- Основное
    - Сети для самых маленьких. Часть нулевая. Планирование https://linkmeup.ru/blog/1188/
    - How to eliminate the default route for greater security https://www.networkworld.com/article/965122/how-to-eliminate-the-default-route-for-greater-security.html
- Электронная почта
    - Как работает электронная почта. База — разбор DNS/MX, SMTP, SPF, DKIM, DMARC, типовой схемы почтового сервера и распространённых ошибок конфигурации. https://habr.com/ru/articles/909760/
- Ethernet
    - Layer 2 Network Operations: How Ethernet Frames and Smart Switches Power Gigabit Networks https://chessman7.substack.com/p/layer-2-network-operations-how-ethernet
- TCP/IP
    - Планировщики пакетов
        - Основное
            - Packet Pacing on Linux: fq vs tbf https://osg-htc.org/networking/perfsonar/packet-pacing/
            - Queuing and Scheduling https://intronetworks.cs.luc.edu/current/html/fairqueuing.html
        - fq
            - FQ - Fair Queuing https://linkmeup.gitbook.io/sdsm/15.-qos/6.-upravlenie-peregruzkami-congestion-management/2-fq-fair-queuing
    - Алгоритмы управления перегрузками
        - BBR
            - Increase Linux Internet speed with TCP BBR congestion control https://www.cyberciti.biz/cloud-computing/increase-your-linux-server-internet-speed-with-tcp-bbr-congestion-control/
            - Система BBR: регулирование заторов непосредственно по заторам — перевод статьи разработчиков алгоритма: оценки пропускной способности узкого места и минимального RTT, BDP, pacing и состояния Startup, Drain, ProbeBW и ProbeRTT. Есть псевдокод, графики сравнения с CUBIC и результаты внедрения в Google; материал 2017 года. https://habr.com/ru/articles/322430/
            - BBR TCP: Улучшение производительности сети https://sys.uz/archives/453
            - Увеличиваем сетевую пропускную способность в Linux с помощью Google TCP BBR https://www.comss.ru/page.php?id=12677
            - Path Quality Part 3: Is BBR the Future of Congestion Avoidance? https://www.thousandeyes.com/blog/path-quality-brr-future-congestion-avoidance
            - TCP BBR-n: Increased throughput for wireless-AC networks https://journals.plos.org/plosone/article?id=10.1371%2Fjournal.pone.0295576
            - When to use and not use BBR https://blog.apnic.net/2020/01/10/when-to-use-and-not-use-bbr/
    - Остальное
        - Блог Джерри - Протокол TCP/IP в действии http://blog.gerryyang.com/tcp/ip/2020/09/08/tcpip-in-action.html
- UNenLab
    - Эмулятор UNetLab — революционный прыжок https://habr.com/ru/articles/262027/
- QUIC
    - Протокол QUIC в деле: как его внедрял Uber, чтобы оптимизировать производительность https://habr.com/ru/companies/Voximplant/articles/463073/
- MASQUE
    - Proxying UDP in HTTP — Internet-Draft `draft-ietf-masque-connect-udp-15`, описывающий CONNECT-UDP для туннелирования UDP через HTTP-прокси. https://www.ietf.org/archive/id/draft-ietf-masque-connect-udp-15.html
- SSH
    - SOCKS Proxy Over SSH https://hjr265.me/blog/socks-proxy-over-ssh/
- DMZ
    - Network Design Scenario #2: DMZ Design https://www.networkdefenseblog.com/post/design-scenario-2-dmz-design
    - Network Design: Dual ISP, DMZ, and the Network Edge https://www.networkdefenseblog.com/post/network-design-network-edge
    - Network Design: Circuit, Active/Active BGP, and other Network Edge Design Considerations https://www.networkdefenseblog.com/post/network-edge-design-part2
    - Designing and Using DMZ Networks to Protect Internet Servers https://www.linuxjournal.com/article/4415
    - Designing a DMZ https://icscsi.org/library/Documents/Best_Practices/SANS%20-%20Designing%20a%20DMZ.pdf
- VPN
    - Клиенты
        - https://github.com/Happ-proxy/happ-desktop
        - Обход блокировок на OpenWRT с помощью Sing-box (VLESS, VMess, Trojan, Shadowsocks) https://web.archive.org/web/20230822134159/https://habr.com/ru/articles/756178/
    - Relay; Реллейные серверы
        - Tutorial for setting up Dokodemo-Door tunnel as relay server https://hiddify.com/manager/domain-worker-cdn-and-tunneling/Tutorial-for-setting-up-Dokodemo-Door-tunnel-as-relay-server/
    - Правила маршрутизации; rule sets
        - MetaCubeX/meta-rules-dat — набор rule-set/GeoIP/GeoSite данных для `mihomo`/Clash.Meta и `sing-box`: `country.mmdb`, `geoip.dat/db/metadb`, `geosite.dat/db`, lite-варианты, MRS bundle и готовые rule-providers для маршрутизации доменов/IP по категориям вроде `cn`, `telegram`, `netflix`, `openai`, `youtube`, `proxy` и `geolocation-!cn`. https://github.com/MetaCubeX/meta-rules-dat
    - OpenVPN
    - WireGuard
    - OpenConnect
        - Поднимаем OpenConnect SSL VPN сервер (ocserv) в docker для внутренних проектов https://dzen.ru/a/ZjP3xxLRw0ucW3dh
        - OpenConnect: недетектируемый VPN, который вам понравится https://habr.com/ru/articles/776256/
    - Shadowsocks
        - Как поднять прокси-сервер с технологией Shadowsocks2022 с помощью Docker — практическая инструкция по запуску `sing-box` в Docker через `docker-compose.yml`: установка Docker, генерация пароля, настройка `SERVER`/`PORT`/`METHOD`, запуск `docker compose up -d`, получение client config и QR через `docker exec sing-box show`, мультиаккаунтинг через `config/config.json` и перезапуск контейнера при изменении пользователей. https://itdog.info/kak-podnyat-proksi-server-s-tekhnologiej-shadowsocks2022-s-pomoshchyu-docker-sozdayom-neskolko-akkauntov-upravlyaem-vsem-cherez-komandnuyu-stroku/
    - Trojan
    - VMess
    - SOCKS
    - ShadowTLS
    - Hysteria
    - NaiveProxy
    - IPIP
    - GRE
        - Настройка туннелей GRE и IPIP в Debian и Ubuntu https://interface31.ru/tech_it/2021/09/nastroyka-tunneley-gre-i-ipip-v-debian-i-ubuntu.html
    - IPSec
        - IKEv2/IPsec
        - L2TP/IPSec
        - IPSec VTI
        - Остальное
            - Развёртывание IPsec VPN в Yandex Cloud с помощью шлюза безопасности https://github.com/yandex-cloud-examples/yc-site-to-site-vpn-with-ipsec-strongswan
    - VLESS
        - Основное
            - Протокол VLESS https://xtls.github.io/ru/development/protocols/vless.html
            - Настройка VLESS + TCP + REALITY + VISION + uTLS https://github.com/XTLS/Xray-core/discussions/3518
            - Что такое VLESS https://dtf.ru/id2385838/3404450-chto-takoe-vless
            - VLESS-TCP-TLS-WS (Recommended) https://deepwiki.com/v2fly/v2ray-examples/3.1.1-vless-tcp-tls-ws-(recommended)
        - XHTTP
            - Кратко про XHTTP для VLESS: что, зачем и как https://habr.com/ru/articles/913324/
    - DMVPN
    - SSTP
        - Как устроен VPN через SSTP https://habr.com/ru/articles/196134/
    - PPTP
    - Lightway
    - Раздельное туннелирование
        - Per-App VPN Guide — руководство по туннелированию трафика отдельных приложений на iOS, macOS, Android, Windows и Linux. Объясняет, как ОС определяют приложение-источник, как MDM назначает VPN управляемым приложениям и когда выбирают маршрутизацию по адресу назначения. Есть рекомендации по развёртыванию и диагностике утечек трафика. https://perappvpn.guide/
    - Архитектура VPN
        - Методичка по построению VPN, осень 2026 — авторский опыт построения схемы на Xray/VLESS/REALITY/XHTTP с разделением адресов входа и выхода: отдельный шлюз, второй IP, WARP и каскад через российский сервер. Разобраны `sendThrough`, `IPOnDemand`, sniffing, утечки IPv6, защита панели управления и `fallbackTag` с `blackhole`. https://habr.com/ru/articles/1103460/
    - Остальное
        - Как ТСПУ ловит VLESS в 2026 и почему XHTTP — следующий шаг https://habr.com/ru/articles/1009542/
        - Как оператор связи видит, что вы используете VPN — техническая сторона вопроса https://habr.com/ru/articles/1017158/
        - Как открыть портал наружу: самый полный гайд по VPN https://habr.com/ru/articles/757920/
        - Cloudflare представила собственный VPN-сервис на базе приложения 1.1.1.1 для мобильных устройств https://habr.com/ru/companies/itsumma/articles/446418/
- XRay
    - Малоизвестные фичи XRay, о которых невозможно молчать https://habr.com/ru/articles/834290/
    - XRay (с VLESS/XTLS): проброс портов, реверс-прокси, и псевдо-VPN https://habr.com/ru/articles/774838/
    - Режимы работы Xray https://xtls.github.io/ru/document/level-1/work.html
- Wireguard
    - WireGuard inside WireGuard: Accessing my homelab through my VPN provider https://sidhion.com/blog/posts/wireguard-inside-wireguard-homelab/
    - Check If a WireGuard Connection Is Up https://hjr265.me/blog/check-if-a-wireguard-connection-is-up/
- DNS
    - Основное
    - Ad blocking
        - DNS Resolvers https://www.privacyguides.org/en/dns/
    - Остальное
- ECH
    - Протокол ECH в браузере https://habr.com/ru/articles/851882/
- IPIP
    - An introduction to Linux virtual interfaces: Tunnels https://developers.redhat.com/blog/2019/05/17/an-introduction-to-linux-virtual-interfaces-tunnels
- L2TP IPIP
- L2TPv3
- GRE (Generic Routing Encapsulation) IPIP
    - An introduction to Linux virtual interfaces: Tunnels https://developers.redhat.com/blog/2019/05/17/an-introduction-to-linux-virtual-interfaces-tunnels
    - ipip_gre_tunneling.md https://gist.github.com/kalyco/22f528066285497141a40c20292e9d3a
    - What is GRE and how does it differ from IP-in-IP? https://www.x4b.net/kb/Technology/GREvsIPIP
- SIT
- VXLAN
- Вирутальные коммутаторы
    - О настройке Open vSwitch непростым языком https://habr.com/ru/articles/325560/ 
- Multicast
    - Multicast IP Address to MAC address mapping https://networklessons.com/multicast/multicast-ip-address-to-mac-address-mapping
- IPFS
    - Merkle DAG
        - Merkle DAG Simplified https://medium.com/@Spazzy757/merkle-dag-simplified-eaece84c4090
        - ProtoSchool: Introducing Merkle DAGs https://proto.school/merkle-dags/04/
    - Практика
        - IPFS Tutorial: Building a Private IPFS Network with IPFS-Cluster for Data Replication https://eleks.com/research/ipfs-network-data-replication/
- P2P
    - Hole punching in libp2p - Overcoming Firewalls https://blog.ipfs.tech/2022-01-20-libp2p-hole-punching/
    - Пробиваем дыры в NAT https://habr.com/ru/articles/763164/
- NAT
    - How NAT traversal works https://tailscale.com/blog/how-nat-traversal-works
- TCP
    - TCP Handshake
    - TCP Congestion Control
    - TCP Segmentation Offload (TSO)
    - Остальное
        - Bringing insights into TCP resets and timeouts to Cloudflare Radar https://blog.cloudflare.com/tcp-resets-timeouts/
- HTTP
    - HTTP/1
        - Key differences between HTTP=1.0 and HTTP=1.1 https://www.ra.ethz.ch/cdstore/www8/data/2136/pdf/pd1.pdf
        - RFC 9112 — стандарт HTTP/1.1. В § 6.3 описаны правила определения длины тела сообщения, в § 11.2 объясняется риск рассинхронизации при несовпадающем разборе запросов. [Русский перевод](https://www.protokols.ru/rfc9112/) · [Оригинал, § 6.3](https://www.rfc-editor.org/rfc/rfc9112.html#section-6.3)
        - Управление соединениями в HTTP/1.x — диаграммы краткосрочных и постоянных соединений, повторное использование TCP-соединения и HTTP pipelining. https://developer.mozilla.org/ru/docs/Web/HTTP/Guides/Connection_management_in_HTTP_1.x
    - HTTP/2
        - Знакомство с HTTP/2 https://timeweb.com/ru/community/articles/znakomstvo-s-http-2-1
        - Путь к HTTP/2 https://habr.com/ru/articles/308846/
    - Chunked Encoding
        - What is HTTP Chunked Encoding? https://www.ioriver.io/terms/http-chunked-encoding
- ТСПУ
    - Установка ТСПУ https://pavel.su/internet/setting-up-tspu/
- Bufferbloat
    - Understanding Bufferbloat: Causes, Effects, and How to Fix It https://www.livewire.co.uk/understanding-bufferbloat-causes-effects-and-how-to-fix-it/
- Head-of-Line Blocking
    - What is Head-of-Line Blocking? https://jumpcloud.com/it-index/what-is-head-of-line-blocking
    - Head-of-line (HOL) blocking in HTTP/1 and HTTP/2 https://engineering.cred.club/head-of-line-hol-blocking-in-http-1-and-http-2-50b24e9e3372
    - Efficient Reduction of HOL Blocking in Multistage Networks ∗ T. Nachiondo, J. Flich, and J. Duato https://www.disca.upv.es/jflich/papers/cac05.pdf
- nftables
    - Остальное
        - Forward a TCP port to another IP or port using NAT with nftables https://jensd.be/1086/linux/forward-a-tcp-port-to-another-ip-or-port-using-nat-with-nftables
    - NAT
        - 6.3. Configuring NAT using nftables https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/security_guide/sec-configuring_nat_using_nftables
        - Простой шлюз в сеть Интернет на nftables в ОС Astra Linux Special Edition https://habr.com/ru/companies/astralinux/articles/858390/
- Анализ траффика
    - Wireshark & tcpdump: A Debugging Power Couple https://medium.com/javarevisited/wireshark-tcpdump-a-debugging-power-couple-c4242cc7c052
    - Packet Sniffing Essentials: Exploring Packet Capture and Analysis using TCPDump and Wireshark https://medium.com/@samuel_ad/packet-sniffing-essentials-exploring-packet-capture-and-analysis-using-tcpdump-and-wireshark-d473196a5ace
    - Remote capturing packet with tcpdump and wireshark. https://gist.github.com/quyenlv/c37352884782b5d2da984f928487a44b
    - D.3. tcpdump: Capturing with “tcpdump” for viewing with Wireshark https://www.wireshark.org/docs/wsug_html_chunked/AppToolstcpdump.html
    - Master remote packet capturing: Combining Wireshark with tcpdump https://www.comparitech.com/net-admin/tcpdump-capture-wireshark/
- Блокировки РКН, DPI и устойчивость VPN
    - «Кривые руки» или новый уровень DPI? Разбор выходных блокировок XRay и VLESS https://habr.com/ru/articles/969618/
    - Как DPI обнаруживает твой VPN? — наблюдения на четырёх стендах VLESS с разной топологией и настройками TLS. Автор обсуждает метаданные TLS, размеры пакетов, интервалы между ними и длительность сессий как возможные признаки туннеля. Гипотезы о работе DPI основаны на замерах у одного хостинг-провайдера. https://habr.com/ru/articles/1109052/
    - Anubis: заморозка приложений по состоянию VPN https://habr.com/ru/articles/1023352/
    - Из-за критической уязвимости VLESS клиентов скоро все ваши VPN будут заблокированы https://habr.com/ru/articles/1020080/
    - Отправим стукачей в ГУЛАГ https://habr.com/ru/articles/1022390/
    - Строим VPN, устойчивый к SpyWare https://habr.com/ru/articles/1022586/
- Остальное
    - Литература по сетям передачи данных https://pavel.su/noc/networking-books/
    - Как найти все российские IP-адреса? https://pavel.su/internet/list-of-russian-ip-addresses/
    - Ищем альтернативу Ngrok в России https://habr.com/ru/articles/833884/
    - Сложно о простом. Самые популярные протоколы и принципы их работы. ARP, ICMP, IGMP, TCP, UDP, SCTP, DNS и DHCP. Часть 1 https://habr.com/ru/companies/timeweb/articles/848604/
    - Сложно о простом. Самые популярные протоколы туннелирования, динамической маршрутизации и принципы их работы. Часть 2 https://habr.com/ru/companies/timeweb/articles/851946/
    - Функционирование сетей на транспортном уровне https://habr.com/ru/companies/nauka/articles/865002/

### Блоги

- https://www.vanwerkhoven.org/blog/
- https://pavel.su/
- https://itdog.info/posts/
- https://www.networkdefenseblog.com/

### Видео

- VPN
    - NaiveProxy
        - VLESS всё. Лучший способ обхода DPI в 2026: NaiveProxy https://youtu.be/vnTgnL1tskw?si=EsFtRjZd2_N-g-7n
    - Остальное
        - как замаскировать и защитить свой ВПН сервер https://www.youtube.com/watch?v=KmEfFwNuY2I
