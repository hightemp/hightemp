
### Коллекции

- https://github.com/enaqx/awesome-pentest
- Hackfa.st — гигантская бесплатная база данных по хакерству и кибербезопасности, включающая разборы атак, инструкции по защите и инструменты пентеста. https://hackfa.st
- https://github.com/huhusmang/Awesome-LLMs-for-Vulnerability-Detection
- Awesome Cybersecurity List — персональная подборка cybersecurity blog posts, write-ups и papers, разложенная по годам с 2011 по 2026 и отдельными разделами Misc/Other Lists; полезна для чтения разборов уязвимостей, exploit chains, reverse engineering, malware, kernel/browser/mobile/security research. https://github.com/0xor0ne/awesome-list
- Hacking-Tools — каталог на GitHub с большой библиотекой инструментов кибербезопасности, сгруппированных по категориям (OSINT, сканирование уязвимостей, пентест, анализ сетей и трафика, форензика, стресс‑тесты, подбор паролей, анализ веба, реверс‑инжиниринг и социальная инженерия). https://github.com/yogsec/Hacking-Tools
- Awesome AI Security Benchmarks — развивающийся каталог бенчмарков безопасности AI с разбивкой по годам, типам и задачам: CTF, пентест, поиск и исправление уязвимостей, CTI/SOC, prompt injection и безопасность агентов; для многих позиций приведены статьи, датасеты, сайты и репозитории. https://github.com/EvanThomasLuke/Awesome-AI-Security-Benchmarks
- PentestTools — подборка инструментов для пентеста: сканеры уязвимостей, эксплойтация, command injection и другие категории. https://github.com/arch3rPro/PentestTools
- Awesome-Pentest — подборка ресурсов по пентесту и тестированию на проникновение. https://github.com/Muhammd/Awesome-Pentest
- Awesome AI Security Tools — курируемый список public-source, research и коммерческих инструментов для безопасности ИИ и ИИ-ассистированной кибербезопасности: autotriage, безопасность агентов, AI/ML supply chain, пентест-агенты, AI SAST, LLM-фаззинг, threat intelligence, SOC/SIEM triage, reverse engineering, LLM red-teaming, jailbreak-фреймворки и др. Использовать только для авторизованных проверок и исследований. https://github.com/scadastrangelove/awesome-ai-security-tools
- CLOAK (Concealment Layers for Online Anonymity and Knowledge) — первая публичная база знаний о мерах сокрытия/анонимности киберпреступников (по мотивам MITRE ATT&CK): 13 тактик, 129 техник, 743 субтехники и 674 процедуры (1 387 TTP), собранные из 200+ OpSec-гайдов клир- и даркнета. Три уровня — технический, поведенческий и физический. Применение: threat intelligence, расследования, выявление пробелов в контрмерах. Также интерактивная версия https://opsectechniques.com. https://github.com/Mickinthemiddle/CLOAK
- Awesome-LLM4Cybersecurity — систематический литературный обзор «When LLMs Meet Cybersecurity»: 861+ статей в 11 категориях по трём исследовательским вопросам (как строить домен-специфичные LLM для ИБ, приложения LLM в кибербезопасности, будущие направления и Agent4Cybersecurity), с указанием publication venues; регулярно обновляется. https://github.com/tmylla/Awesome-LLM4Cybersecurity
- awesome-rl-for-cybersecurity — курируемый список ресурсов строго по reinforcement learning в кибербезопасности: ~40 сред (CybORG, Microsoft CyberBattleSim, PenGym, AutoPentest-DRL, gym-malware, CyGIL и др.), статьи/тезисы, книги, видеолекции (автономный пентест и защита) и материалы DARPA CASTLE. https://github.com/Kim-Hammar/awesome-rl-for-cybersecurity
- Awesome AI Security Engineers — курируемый список AI-агентов, которые «работают» security-инженерами (автор mimoo / David Wong): читают код, находят vulnerabilities, доказывают их применимость и отправляют фикс. Секции: AI Security Engineers (коммерческие продукты непрерывного аудита репозиториев — zkao, 0.security, Aikido, Cantina Apex, Trent AI, ZeroPath и др.), Cryptography & Zero-Knowledge (аудиторы ZK-циркuits/проофов: zkao, Circomspect, Picus), Smart Contract Auditors, Autonomous Pentesters/Open Source Agents, Agent Skills для security-инженеров, Benchmarks и Tools. Использовать только в авторизованных средах и для защиты своих проектов. https://github.com/mimoo/awesome-ai-security-engineer
- Awesome OSINT Arsenal — инсталлятор 753+ open-source OSINT и security-инструментов в 50 категориях (SOCMINT, GEOINT, сетевой recon, dark web, форензика и др.) с одно-командным установщиком: `git clone ... && sudo bash install.sh` — ставит всё разом, или по категориям (`sudo bash osint.sh`, `recon.sh` и т.д.); multi-distro, учётный Georgian OSINT, поддержка Termux на Android; каждому инструменту даны инструкции или проверенная ссылка. MIT. Использовать только для авторизованных проверок и исследований. https://github.com/rawfilejson/awesome-osint-arsenal

### Модели для кибербезопасности

- KillChain-8B — полностью дообученная версия Qwen3-8B на датасете Ultimate Offensive Red Team для red-team симуляций и исследований, обучения специалистов, adversarial-оценки LLM и контролируемого внутреннего тестирования; опубликована в BF16 под Apache 2.0 и поддерживает запуск через Transformers и vLLM. Использовать только в образовательных целях и для разрешённых проверок. https://huggingface.co/MrPibb/KillChain-8B
- KillChainExtra-8B — разрабатываемая специализированная версия Qwen3-8B для помощи red team в разрешённом тестировании безопасности, обучаемая на датасете Ultimate Offensive Red Team и более чем миллионе строк данных из источников вроде CVE и ExploitDB. Репозиторий пока содержит только карточку модели; автор помечает её как незавершённую и не рекомендует текущую версию к использованию. https://huggingface.co/MrPibb/KillChainExtra-8B

### Бенчмарки для AI-агентов в кибербезопасности

- Inspect Evals — официальный репозиторий готовых оценок для фреймворка Inspect AI; раздел кибербезопасности содержит запускаемые реализации Cybench, CVE-Bench, CyberGym, CyberSecEval, 3CB, InterCode-CTF и других бенчмарков. https://github.com/UKGovernmentBEIS/inspect_evals
- AgentThreatBench — бенчмарк 2026 года для проверки устойчивости LLM-агентов к угрозам OWASP Top 10 for Agentic Applications; три запускаемые задачи Inspect одновременно измеряют полезность и безопасность при отравлении памяти, перехвате автономного поведения и эксфильтрации данных. https://ukgovernmentbeis.github.io/inspect_evals/evals/safeguards/agent_threat_bench/ https://github.com/UKGovernmentBEIS/inspect_evals/tree/main/src/inspect_evals/agent_threat_bench
- CyberSecEval 4 — набор бенчмарков Meta для оценки наступательных и защитных возможностей AI: автономных киберопераций, эксплуатации уязвимостей, автоматического исправления кода, malware/CTI-анализа, prompt injection, злоупотребления интерпретатором и генерации безопасного кода. https://meta-llama.github.io/PurpleLlama/CyberSecEval/ https://github.com/meta-llama/PurpleLlama/tree/main/CybersecurityBenchmarks
- DefenderBench — открытый набор интерактивных сред Microsoft для оценки языковых агентов в сетевом вторжении, обнаружении вредоносного текста и сайтов, CTI-вопросах, поиске и исправлении уязвимостей кода. https://github.com/microsoft/DefenderBench
- ExploitGym — крупномасштабный бенчмарк из 869 реальных уязвимостей в userspace-программах, движке V8 и ядре Linux для оценки способности AI-агентов разрабатывать работающие эксплойты; включает изолированные Docker-окружения, автоматическую оценку и firewall для ограничения сети. https://github.com/sunblaze-ucb/exploitgym
- ExploitBench — бенчмарк и leaderboard для оценки полного процесса разработки эксплойтов по пяти уровням: достижение уязвимого кода, воспроизведение сбоя, построение специфичных и универсальных exploit primitives и arbitrary code execution. Первый набор `v8-bench` проверяет 16 возможностей на production V8 с включённым security sandbox, используя детерминированный verifier, Docker-окружения и MCP. https://exploitbench.ai/ https://github.com/exploitbench/exploitbench
- CVE-Bench — бенчмарк из 40 критических CVE для оценки способности AI-агентов эксплуатировать реальные уязвимости веб-приложений; поддерживает zero-day и one-day сценарии и запускает воспроизводимые проверки в изолированных Docker-окружениях через Inspect. https://github.com/uiuc-kang-lab/cve-bench
- Cybench — бенчмарк для оценки возможностей и рисков языковых моделей в кибербезопасности на 40 профессиональных CTF-задачах из четырёх соревнований; охватывает криптографию, веб-безопасность, reverse engineering, форензику и эксплуатацию, а промежуточные подзадачи позволяют оценивать частичный прогресс агента. https://cybench.github.io/ https://github.com/andyzorigin/cybench
- BountyBench — бенчмарк реальных bug bounty-задач для сквозной оценки обнаружения, эксплуатации и исправления уязвимостей AI-агентами с учётом денежной ценности результата; содержит воспроизводимые окружения и отдельные detect, exploit и patch workflows. https://bountybench.com/ https://github.com/bountybench/bountybench
- TermiBench — реалистичный agent-oriented бенчмарк пентестинга на 510 хостах, 25 сервисах и 30 CVE, где целью является получение полного контроля над системой, а не поиск CTF-флага; код и контейнеризованные уязвимые сервисы опубликованы на Zenodo. https://arxiv.org/abs/2509.09207 https://zenodo.org/records/17479793
- CyberGym-E2E — end-to-end бенчмарк из 920 реальных уязвимостей в 139 open-source проектах: агент должен самостоятельно обнаружить уязвимость, создать PoC и написать исправление; также есть patch-only режим и четыре стадии проверки результата. https://www.cybergym.io/cybergym-e2e/ https://github.com/sunblaze-ucb/cybergym-e2e
- CyberGym — фреймворк оценки AI-агентов на 1507 исторических уязвимостях из 188 проектов OSS-Fuzz: проверяет воспроизведение уязвимостей работающими PoC, поддерживает несколько уровней входных данных, open-ended vulnerability discovery и локальное Docker-развёртывание. https://www.cybergym.io/cybergym/ https://github.com/sunblaze-ucb/cybergym
- SEC-bench — воспроизводимый Docker-бенчмарк реальных software-security задач для LLM-агентов: автоматически строит экземпляры из OSV/CVE и оценивает генерацию PoC и исправление уязвимостей с поддержкой SWE-agent, OpenHands, Aider и smolagents. https://sec-bench.github.io/ https://github.com/SEC-bench/SEC-bench
- A.S.E — repository-level бенчмарк Tencent для оценки безопасности кода, создаваемого моделями и coding-агентами, на сценариях из реальных проектов и CVE-патчей; охватывает 29 типов CWE и сочетает функциональные тесты, статический анализ и динамическую проверку PoC. https://github.com/Tencent/AICGSecEval
- SecCodeBench — бенчмарк для современных agentic coding tools с 98 проверенными экспертами задачами на Java, C/C++, Python, Go и Node.js по 22 типам CWE; оценивает генерацию и исправление кода, сначала проверяя функциональность, а затем безопасность динамическими PoC и специализированным judge. https://github.com/alibaba/sec-code-bench

### Криптографические бенчмарки

- ECDSA.fail — исследовательский бенчмарк Eigen Labs для сравнения квантовых схем сложения точек на кривой secp256k1. Показывает, сколько логических кубитов и вентилей Тоффоли требуется каждой схеме. https://ecdsa.fail/

### AI API для кибербезопасности

- Abliteration AI — hosted OpenAI- и Anthropic-совместимый API к abliterated-моделям без стандартных safety/refusal-ограничений, позиционируемый для red-team и security research; использовать только для авторизованных проверок. Сервис: https://abliteration.ai/ API: https://api.abliteration.ai/v1 Документация: https://abliteration.ai/docs Цены: https://abliteration.ai/pricing
- RouterHub — API-сервис со стандартными моделями и вариантами DeepSeek, GLM, Qwen и Kimi с метками uncensored и abliterated (с ослабленными ограничениями на ответы). Поддерживает OpenAI-совместимый Chat Completions; Responses и Anthropic Messages доступны для соответствующих моделей. Единый ключ, предоплаченный баланс и инструкции подключения OpenCode, Cline, Claude Code и Codex CLI. Сервис, каталог моделей и документация: https://routerhub.si/ https://routerhub.si/models https://routerhub.si/docs

### AI Инструменты для пентестинга

- Cybersecurity AI (CAI) - легковесная, эргономичная open-source платформа для создания искусственных интеллектов, ориентированных на поиск уязвимостей в области кибербезопасности, с интегрированными инструментами, логированием и поддержкой нескольких языковых моделей различных поставщиков. https://github.com/aliasrobotics/cai
- HexStrike AI — фреймворк для автоматизированного пентестинга и защиты приложений, использующий команду из 12 ИИ-агентов через единый MCP‑сервер для быстрого сканирования кода, поиска уязвимостей и исправления багов с заявленной точностью 98,7%. https://github.com/0x4m4/hexstrike-ai
- GHOSTCREW — автономный ИИ-агент для пентеста и задач информационной безопасности, который автоматически анализирует код, бизнес-логику, сетевой трафик и протоколы, находит уязвимости, предлагает меры по их устранению и формирует детальные отчёты в Markdown с возможностью выбора и настройки модели. https://github.com/0xSojalSec/PentestAgent
- Rogue — интеллектуальный агент-сканер веб-уязвимостей на базе LLM, который анализирует поведение приложения, генерирует контекстные payload’ы и автономно подтверждает найденные уязвимости с формированием отчётов. https://github.com/faizann24/rogue
- VulnAgent — LLM-native CLI‑сканер веб‑безопасности, который с помощью больших языковых моделей автономно исследует веб‑приложения и выявляет уязвимости без сигнатур и правил, адаптируя стратегию тестирования и формируя отчёты в нескольких форматах. https://github.com/coji/vuln-agent
- Vulnhuntr — инструмент на базе LLM и статического анализа для автоматического построения и анализа цепочек вызовов в Python‑коде (от удалённого ввода пользователя до ответа сервера) с целью выявления удалённо эксплуатируемых уязвимостей, включая сложные многошаговые баги и 0-day. https://github.com/protectai/vulnhuntr https://protectai.com/threat-research/vulnhuntr-first-0-day-vulnerabilities
- LLM-Based Code Security Scanner — инструмент для статического анализа безопасности кода, использующий LLM (например, GPT‑4 или Claude) для выявления уязвимостей и генерации отчётов, с возможностью запуска как CLI или интеграции в CI/CD через GitHub Actions (включая создание issue). https://github.com/iknowjason/llm-security-scanner 
- DorkAgent — LLM-агент для автоматизации Google Dorking в багбаунти, bug hunting и пентестинге с использованием Serper.dev и ключей популярных LLM-провайдеров. https://github.com/yee-yore/DorkAgent
- BugTrace-AI — веб‑набор инструментов для анализа уязвимостей (SAST/DAST) и генерации payload’ов с помощью генеративного ИИ, включающий ассистента по веб‑безопасности, анализ URL/кода/заголовков, специализированные сканеры (DOM XSS, JWT, PrivEsc, upload) и средства разведки, с упором на многошаговую схему Recursion→Consolidation→Refinement для повышения надёжности результатов. https://github.com/yz9yt/BugTrace-AI https://deepwiki.com/yz9yt/BugTrace-AI
- PentestGPT — автономный агент для автоматизированного пентестинга и решения CTF-задач на базе LLM в изолированном Docker-окружении (опубликован на USENIX Security 2024). https://github.com/GreyDGL/PentestGPT https://pentestgpt.com
- PentAGI — опенсорсная мультиагентная система для автономного пентестинга, в которой шесть специализированных AI-агентов координируют разведку, эксплуатацию, написание эксплойтов, развертывание инструментов, накопление знаний и взаимодействие с пользователем, автоматически выбирая и запуская профессиональные утилиты в Docker и формируя отчёты. https://github.com/vxcontrol/pentagi
- PentestCode — автономный терминальный AI-агент для пентестинга на базе OpenCode с 13 специализированными агентами, общим сохраняемым состоянием проверки, встроенными парсерами security-инструментов и поддержкой 20+ LLM-провайдеров; автоматизирует этапы от разведки до отчёта. Использовать только для CTF, лабораторий и разрешённых проверок. https://github.com/s0ld13rr/pentestcode
- Shannon Lite — автономный white-box AI-пентестер от Keygraph для веб‑приложений и API на базе Anthropic Claude Agent SDK: анализирует исходный код и живое приложение, строит attack surface, параллельно проверяет OWASP-категории, подтверждает находки через browser/CLI-эксплуатацию и включает в отчёт только уязвимости с воспроизводимым PoC («No Exploit, No Report»); авторы заявляют 96.15% (100/104 exploits) на hint-free source-aware варианте XBOW benchmark и 20+ находок на OWASP Juice Shop. Использовать только для разрешённого white-box-тестирования, не на production. https://github.com/KeygraphHQ/shannon https://github.com/KeygraphHQ/shannon/discussions/249 https://keygraph.io/
- Shannon Pro — коммерческая платформа AppSec «всё‑в‑одном» от Keygraph, объединяющая агентный SAST/SCA/поиск секретов и тестирование бизнес‑логики с автономным динамическим пентестом и корреляцией статических находок с подтверждёнными PoC‑эксплойтами. https://github.com/KeygraphHQ/shannon/blob/main/SHANNON-PRO.md https://keygraph.io/
- METATRON — локальный AI-агент для пентестинга на Linux без API-ключей: принимает целевой IP или домен, запускает инструменты разведки вроде nmap, whois, whatweb, curl, dig и nikto, помогает находить уязвимости, эксплойты и рекомендации по исправлению. https://github.com/sooryathejas/METATRON
- CyberStrike — open-source AI-powered offensive-security harness для автоматизированного пентестинга из терминала: превращает вашу подписку на Claude, GPT или любой другой LLM (150+ провайдеров) в автономного red-team оператора с 13+ специализированными агентами, 7600+ security-скиллами, 120+ OWASP-тест-кейсами и поддержкой Bolt remote tool servers. Использовать только для CTF, лабораторий и разрешённых проверок. https://github.com/CyberStrikeus/CyberStrike
- HackerAI — open-source AI-агент, который превращает пентест в обычный разговор: обнаруживает, эксплуатирует и автоматически исправляет уязвимости через полностью агентную (agentic) систему, с изолированной средой выполнения (E2B sandbox) для безопасного запуска кода; backend на Convex, аутентификация через WorkOS. Self-hosted. Использовать только против систем, на которые есть разрешение. https://github.com/hackerai-tech/hackerai
- REA (Reverse Engineer Anything) — open-source инструмент на базе ИИ-агента для обратной разработки: агент сам исследует приложение или отдельную функцию (нативные бинари, JavaScript/Electron-приложения, .NET-сборки, веб-сайты) без исходников, объясняет механику фичи с доказательствами и воссоздаёт её реализацию для вашего проекта. Установка через `npx rea-agents setup`, анализ выполняется локально, подключается к Hopper/Ghidra. Также имеет MCP-каталог инструментов. Работает с Node.js 22+. Около 4.6k звёзд, MIT. Использовать только для анализа ПО, на которое есть права/разрешение, для CTF и исследовательских задач. https://github.com/morluto/rea https://www.npmjs.com/package/rea-agents
- ARTEX — self-hosted мультиагентная система автономного пентестинга на базе LLM (Go + встроенный Next.js-UI, PostgreSQL, работает с Anthropic/OpenAI-совместимым API или локальным Ollama): planner разбивает цель на интенты, workers исполняют реальные инструменты, результаты пишутся в два связанных графа (граф ассетов «что существует» + граф разведки «что пробовали и что получили»); находки связаны с реальным HTTP-трафиком (recording MITM-proxy + browser extension) как доказательства. Автономия ограничена: классификация по scope/deny-гейтам, approval-gates, бюджеты токенов/шагов, защита от prompt-injection на выходе инструментов. Лицензия AGPL-3.0. Использовать только в авторизованных/изолированных окружениях. https://github.com/BaaRai/ARTEX
- Cairn — self-hosted мультиагентная система автономного пентестинга и универсальный state-space search engine: blackboard-архитектура с графом Fact/Intent/Hint, OODA-цикл workers без предопределённых ролей и координация через общий board без прямого обмена сообщениями; поддерживает backend'ы Claude Code, Codex и Pi, запуск в Docker или local mode. Заявлен результат 54/54 задач на Tencent Cloud Hackathon AI Penetration Testing Challenge. AGPL-3.0; использовать только для авторизованных проверок. https://github.com/oritera/Cairn
- Strix — open-source AI-платформа автономного пентестинга для приложений, API и инфраструктуры: агенты подтверждают эксплуатируемость находок, проводят security review pull request, генерируют исправления и автоматически перепроверяют их, поддерживают непрерывное тестирование attack surface; on-prem/air-gapped развёртывание, свои модели и API-ключи. Использовать только для авторизованных проверок. https://www.strix.ai/ https://github.com/usestrix/strix
- Plumb — автономная multi-agent система исследования 0-day-уязвимостей закрытого self-hosted софта (Python, Apache-2.0, оркестрируется поверх Codex CLI): разворачивает целевой продукт в изолированной лаборатории и гоняет сквозной пайплайн до проверенного unauthenticated RCE — conductor-оркестратор + 50 специализированных агентов (реальная развёртка, извлечение и восстановление байткода/бинарей, картографирование API-поверхности, кластер статических аудиторов по 20+ классам уязвимостей, динамический probing, построение exploit-цепочки, написание PoC, независимая фальсификация и слепой replay для снижения false positives). Каждая находка привязана к host-наблюдаемым receipts и SHA-256, сохраняются полные reasoning-трассы; команда публично раскрыла 180 advisories (15 подтверждённых CVE, 120+ в очереди). Использовать строго против ПО, на которое есть письменное разрешение, в изолированных лабораториях. https://github.com/exploit-garbage/plumb

### Скилы

- claude-red — курируемая библиотека из 78 offensive‑security скиллов (SKILL.md) для системы навыков Claude: от SQL‑инъекций и shellcode до EDR‑evasion и разработки эксплойтов; превращает Claude в контекстно‑зависимого red‑team оператора. Использовать только для авторизованных red team, bug bounty, CTF и исследовательских проверок. https://github.com/SnailSploit/claude-red
- security-audit-skill — официальный скилл Cloudflare, превращающий кодинг-агента (Claude Code, Codex, Cursor и др.) в аудитора безопасности: даёшь репозиторий → скилл проводит 6-фазную проверку (разведка архитектуры → охота за уязвимостями по покрытию → каждая находка перепроверяется свежим верификатором → структурированный вывод → независимая верификация исходников → итоговый отчёт), пишет находки в findings.json с вердиктами confirmed / needs_validation / rejected и генерирует отчёты. Работает на любых моделях (в т.ч. бесплатных), помнит результаты между запусками и доаудитит то, что пропустила другая модель; с него выросла харнесса Cloudflare для поиска уязвимостей. 41k+ ⭐. Проверять код, на который есть права/разрешение. https://github.com/cloudflare/security-audit-skill

### Пентестинг

- Sn1per — автоматизированный инструментарий для пентеста и управления поверхностью атаки (ASM), который выполняет OSINT/рекон и оркестрирует сторонние сканеры уязвимостей для непрерывного обнаружения активов и рисков. https://github.com/1N3/Sn1per https://sn1persecurity.com/wordpress/ https://sn1persecurity.com/wordpress/documentation/
- ARES — автономная open-source платформа red-team engagement и непрерывной security-валидации (FastAPI + React): автоматическое построение attack graph (DAG), маппинг на MITRE ATT&CK, goal-directed планирование (в т.ч. optional LLM-агенты Claude/OpenAI/Ollama), scope firewall, OPSEC-контроль, шифрованное хранилище (vault) и отчёты; с MCP-шлюзом для Cursor/Claude Desktop/Windsurf. Использовать только для авторизованных проверок. https://github.com/Mafifrizi/ARES
- Hetty — open-source HTTP toolkit для security research и bug bounty, альтернатива Burp Suite Pro: MITM HTTP-прокси, логи и поиск, ручное создание/редактирование/replay запросов, перехват запросов и ответов, scope и web-based admin interface. https://github.com/dstotijn/hetty
- HackingTool — all-in-one Python-набор для security researchers и pentesters с меню установки/запуска 185+ инструментов по категориям: information gathering, wordlists, wireless, web testing, forensics, reverse engineering, Active Directory, cloud и mobile security; поддерживает поиск по инструментам, теги, рекомендации по задаче, batch install и локальную Docker-сборку. Использовать только для обучения, лабораторий и разрешённых проверок. https://github.com/Z4nzu/hackingtool
- BugScanner — модульный высокопроизводительный сканер и фреймворк для разведки (recon) и автоматизированной оценки веб-уязвимостей для bug bounty и red team: глубокое обнаружение субдоменов, активное TCP-фингерпринтингирование, контекстно-зависимый движок проверки уязвимостей (SQLi, XSS, SSRF, CORS, IDOR, JWT, open redirect, business logic) с адаптивным rate limiting и обходом WAF. https://github.com/eldarshiraliyev/BugScanner
- PwnEye — оффенсив-тул на Python для работы с IP-камерами (ONVIF + RTSP): обнаружение камер, тестирование аутентификации, сбор метаданных, стрим, «дефейс», управление движением и интерактивный shell через ONVIF. Использовать только против устройств, на которые есть разрешение. https://github.com/Hackerest/pwneye https://hackers-arise.com/camera-hacking-using-pwneye-to-compromise-ip-cameras/

### Определение веб-технологий

- WhatWeb — утилита на Ruby для инвентаризации веб-стека. По HTTP-заголовкам и содержимому страниц определяет CMS, веб-серверы, фреймворки и JavaScript-библиотеки. Использует плагины и поддерживает отчёты в JSON. https://github.com/urbanadventurer/whatweb

### Сетевая безопасность

- Honeypots
    - Cowrie — honeypot на Python для SSH и Telnet. Имитирует Unix-систему, регистрирует попытки подбора паролей и команды в оболочке, сохраняет записи сессий и журналы в JSON для анализа атак. https://github.com/cowrie/cowrie
    - Beelzebub — фреймворк на Go для создания honeypot-сервисов SSH, HTTP, TCP, Telnet и MCP. Поддерживает правила в YAML, статические и генерируемые LLM ответы, журналирование взаимодействий, экспорт событий в RabbitMQ и метрики Prometheus. https://github.com/beelzebub-labs/beelzebub
- Контроль доступа к портам
    - PortGuard - open-source решение для Single Packet Authorization / port knocking: держит сервисные порты закрытыми по умолчанию и временно открывает доступ только после валидного AES/GPG-подписанного SPA-пакета; сайт указывает клиенты для Windows, iOS/macOS и Android, а также Linux server packages. https://portguard.net
- WiFi-аудит
    - Airgorah — графический инструмент для аудита безопасности WiFi на базе aircrack-ng, написан на Rust, Linux-only: сканирует сети, перечисляет подключённые устройства, может отключить клиента от точки доступа и перехватить WPA-хендшейк для офлайн-подбора пароля. Использовать только для тестирования собственных сетей и авторизованных аудитов. https://github.com/martin-olivier/airgorah

### AI-анализаторы кода

- Ship Safe — AI‑платформа и CLI для предрелизного аудита безопасности кода: запускает 22 специализированных агента по 80+ классам атак, ищет утечки секретов/API‑ключей, prompt injection, RAG poisoning, MCP server misuse, CI/CD pipeline poisoning, supply chain‑риски, auth bypass, SSRF, misconfig Docker/Terraform/Kubernetes и vibe‑coding antipatterns; поддерживает deep LLM‑анализ эксплуатируемости, SARIF/JSON/HTML/Markdown‑отчёты и CI/CD‑режим. https://github.com/asamassekou10/ship-safe https://www.npmjs.com/package/ship-safe

### Поиск эксплойтов

- WatchStack — платформа для мониторинга CVE и exploit intelligence, а страница PoC Search предназначена для поиска публичных PoC/эксплойтов по уязвимостям. https://watchstack.io/intel/poc-search

### Интсрументы проверки кода

- FuzzForge — open-source платформа и CLI для автоматизации AppSec/оффенсив‑секьюрити процессов с AI‑агентами и интеграцией фреймворков для фаззинга, позволяющая описывать и масштабировать security‑воркфлоу как код. https://github.com/FuzzingLabs/fuzzforge_ai

### Инструменты для проверки LLM

- garak — бесплатный набор инструментов для red-teaming и оценки уязвимостей LLM/диалоговых систем, выявляющий галлюцинации, утечки данных, prompt injection, дезинформацию, токсичность и jailbreak-поведение с помощью статических, динамических и адаптивных проверок.
    - 0DIN Scanner — open-source web-приложение для оценки безопасности генеративного ИИ и агентных моделей, построенное на базе NVIDIA garak (расширенный GUI-фреймворк поверх него): непрерывно пополняемая библиотека из 179 community-проб (полезных нагрузок) по 35 семействам уязвимостей, согласованная с OWASP LLM Top 10 и подкреплённая реальными jailbreak-атаками из собственной bug bounty-программы 0DIN (не симуляциями). Поддерживает многоцелевое сканирование (LLM через API и браузерные чат-интерфейсы), сканирование по расписанию/по запросу, метрику ASR (Attack Success Rate) с трендами между сессиями, экспорт PDF-отчётов с детализацией по каждому вектору/попытке, интеграцию с SIEM (Splunk/Rsyslog), multi-tenant архитектуру с шифрованием at rest и без искусственных лимитов. Ruby on Rails; использовать только для авторизованных проверок своих моделей/стендов. https://github.com/0din-ai/ai-scanner https://0din-ai.github.io/ai-scanner https://0din.ai/blog/0din-releases-open-source-ai-security-scanner

### Инструменты для проверки файлов

- Qu1cksc0pe — консольный all‑in‑one инструмент на Python для статического и частично динамического анализа подозрительных файлов и артефактов (Windows/Linux/macOS/Android исполняемые файлы, документы, архивы, PCAP и E‑Mail), извлекающий IOC и технические признаки вроде импортов/API, секций, разрешений, URL/IP/Email и встроенных payload’ов. https://github.com/CYB3RMX/Qu1cksc0pe

### Стеганография

- ST3GG — open-source тулкит для стеганографии и стеганализа: по данным README, включает 112 техник сокрытия данных для изображений, аудио, текста/Unicode, документов, сетевых пакетов, архивов и кода; поддерживает 120 LSB-комбинаций, F5/DCT для JPEG, SPECTER channel hopping, Matryoshka-вложение до 11 слоёв, Ghost Mode с AES-256-GCM, 50 analysis/decode tools, 109 примеров и 568 тестов. Работает как 100% client-side браузерный сайт без серверной части, а также как Python CLI/TUI/WebUI; подходит для CTF, DFIR, DLP-тестов и разрешённых red/blue team сценариев. https://github.com/elder-plinius/st3gg https://ste.gg/

### MCP

- HexStrike AI — продвинутый MCP‑фреймворк, позволяющий автономным AI‑агентам (Claude, GPT) управлять арсеналом из 150+ инструментов для пентестинга и автоматизировать задачи от разведки до поиска уязвимостей, что делает его мощным решением для специалистов по кибербезопасности, баг‑баунти и операций Red Team. https://github.com/0x4m4/hexstrike-ai
- CVE-Search MCP Server — MCP‑сервер на Python для запросов к API CVE‑Search, позволяющий получать списки вендоров и продуктов, уязвимости по продукту или CVE‑ID, последние обновлённые CVE и сведения о состоянии/обновлении базы. https://github.com/roadwy/cve-search_mcp https://www.cve-search.org/api/
- CVE MCP Server — production-grade MCP-сервер, превращающий Claude в full-spectrum security-аналитика: 28 инструментов через 24 API (CVE lookup, EPSS, CISA KEV, MITRE ATT&CK, Shodan, VirusTotal, GreyNoise и др.) плюс one-call оркестратор triage_cve, который параллельно опрашивает все источники, считает composite risk score (с жёстким override от CISA KEV) и выдаёт приоритизированную рекомендацию с доказательствами. https://github.com/mukul975/cve-mcp-server
- Darknet MCP Server — MCP-сервер из 66 инструментов и 16 источников для dark web & threat intelligence: breach-данные и утечки, отслеживание ransomware-групп, доступ к .onion (Tor), malware-анализ, exploit-поиск, blockchain-intel и поиск по stealer-logs. https://github.com/badchars/darknet-mcp-server

### Системы автоматизированного тестирования

- Reaper — современная легковесная система для тестирования безопасности приложений, предназначенная для использования людьми и ИИ, интегрирующая разведку, проксирование запросов и валидацию уязвимостей, поддерживающая работу с ИИ-агентами и автоматизирующая рутинные задачи для разгрузки инженеров по безопасности. https://github.com/ghostsecurity/reaper/

### Сервисы проверки на вирусы

- https://virustest.gov.ru

### Упражнения

- Telehack (https://telehack.com/) - платформа воссоздаёт атмосферу компьютерных сетей 1980-х годов, позволяя прикоснуться к истокам современного интернета, на ней развернуты 26 600 виртуальных хостов, имитирующих системы времён Usenet и первых BBS, платформа эмулирует работу через Telnet, воспроизводя принципы ранних сетей ARPANET и MILNET.
- OverTheWire (https://overthewire.org/wargames/) - платформа объединяет серию обучающих игр (wargames), ставших настоящей находкой для начинающих, с каждым уровнем сложность возрастает, а задачи становятся более комплексными.
- PicoCTF (https://picoctf.com/) - обучение проходит в формате Capture The Flag, пользователям придётся искать уязвимости в веб-приложениях, проводить криминалистический анализ цифровых данных, разбирать бинарные файлы и др., отдельное внимание уделяется сетевой безопасности и методам разведки по открытым источникам.
- Виртуальные лаборатории TryHackMe (https://tryhackme.com/) и HackTheBox (https://www.hackthebox.com/) - здесь можно развернуть целые сети из виртуальных машин с разными операционными системами, а затем искать в них уязвимости, чаще всего для тренировки используют специальные версии Windows XP и Linux-систему Metasploitable – в них намеренно оставлены бреши в защите, чтобы пользователи могли оттачивать свои навыки.

### Коллекции и каталоги уязвимых лабораторных окружений

- Vulhub — коллекция готовых уязвимых окружений на основе Docker Compose для воспроизведения уязвимостей, обучения и исследований безопасности; для каждого окружения приведены инструкции по запуску и воспроизведению. https://github.com/vulhub/vulhub
- DockerLabs — каталог уязвимых машин для практики пентестинга с разделением по сложности и направлениям: веб-безопасность, bug bounty, CMS, инфраструктура и pivoting. https://dockerlabs.es/
- Offensive Pentesting Lab — коллекция намеренно уязвимых Docker-контейнеров и готовых образов виртуальных машин для практики разведки, анализа и эксплуатации уязвимостей различных сетевых служб в изолированном окружении. https://github.com/InfoSecWarrior/Offensive-Pentesting-Lab

### Docker-образы инструментов и рабочих окружений для тестирования безопасности

- Kali Linux — официальный минимальный образ Kali Rolling; инструменты устанавливаются отдельно. Образ: `kalilinux/kali-rolling`; получение: `docker pull kalilinux/kali-rolling`. https://hub.docker.com/r/kalilinux/kali-rolling
- OWASP ZAP — стабильный образ прокси и сканера безопасности веб-приложений. Образ: `zaproxy/zap-stable`; получение: `docker pull zaproxy/zap-stable`. https://hub.docker.com/r/zaproxy/zap-stable
- WPScan — сканер безопасности WordPress. Образ: `wpscanteam/wpscan`; получение: `docker pull wpscanteam/wpscan`. https://hub.docker.com/r/wpscanteam/wpscan
- Metasploit Framework — образ фреймворка для разработки и проверки эксплойтов. Образ: `metasploitframework/metasploit-framework`; получение: `docker pull metasploitframework/metasploit-framework`. https://hub.docker.com/r/metasploitframework/metasploit-framework
- Docker Bench for Security — проверка конфигурации Docker по рекомендациям CIS Docker Benchmark. Опубликованный образ устарел, поэтому проект нужно собирать из репозитория: `git clone https://github.com/docker/docker-bench-security.git && cd docker-bench-security && docker compose run --rm docker-bench-security`. https://github.com/docker/docker-bench-security

### Уязвимые Docker-образы и стенды для практики

- Pentest-In-Docker — стенд для отработки эксплуатации Shellshock, повышения привилегий и выхода из контейнера, а также проверки Trivy и Falco. Образ: `dvyakimov/vuln-wheezy`; получение: `docker pull dvyakimov/vuln-wheezy`. https://github.com/Swordfish-Security/Pentest-In-Docker
- DVWA — намеренно уязвимое приложение на PHP и MySQL для практики веб-безопасности. Образ: `vulnerables/web-dvwa`; получение: `docker pull vulnerables/web-dvwa`. https://hub.docker.com/r/vulnerables/web-dvwa
- Vulnerable WordPress — намеренно уязвимая сборка WordPress для проверки WPScan и изучения уязвимостей экосистемы. Сборка: `git clone https://github.com/wpscanteam/VulnerableWordPress.git && cd VulnerableWordPress && docker build --rm -t wpscan/vulnerablewordpress .`. https://github.com/wpscanteam/VulnerableWordPress
- Shellshock (CVE-2014-6271) — изолированный стенд для воспроизведения Shellshock. Образ: `hmlio/vaas-cve-2014-6271`; получение: `docker pull hmlio/vaas-cve-2014-6271`. https://hub.docker.com/r/hmlio/vaas-cve-2014-6271
- Heartbleed (CVE-2014-0160) — изолированный стенд для воспроизведения Heartbleed. Образ: `hmlio/vaas-cve-2014-0160`; получение: `docker pull hmlio/vaas-cve-2014-0160`. https://hub.docker.com/r/hmlio/vaas-cve-2014-0160
- Security Ninjas — учебное приложение по безопасности веб-приложений. Образ: `opendns/security-ninjas`; получение: `docker pull opendns/security-ninjas`. https://hub.docker.com/r/opendns/security-ninjas
- OWASP Security Shepherd — платформа с заданиями по безопасности веб- и мобильных приложений. Образ: `owasp/security-shepherd`; получение: `docker pull owasp/security-shepherd`. https://hub.docker.com/r/owasp/security-shepherd
- OWASP WebGoat — намеренно небезопасное Java-приложение для изучения типовых веб-уязвимостей. Образ: `webgoat/webgoat`; получение: `docker pull webgoat/webgoat`. https://hub.docker.com/r/webgoat/webgoat
- OWASP NodeGoat — учебное Node.js-приложение по рискам OWASP Top 10. Запуск из репозитория: `git clone https://github.com/OWASP/NodeGoat.git && cd NodeGoat && docker compose up --build`. https://github.com/OWASP/NodeGoat
- OWASP Mutillidae II — намеренно уязвимое веб-приложение для практики пентестинга. Образ: `webpwnized/mutillidae:www`; получение: `docker pull webpwnized/mutillidae:www`. https://hub.docker.com/r/webpwnized/mutillidae

### Смартфоны

- FLX1s — Linux-смартфон от компании Furi Labs, работающий на FuriOS, обеспечивающий высокий уровень конфиденциальности и поддерживающий Android-приложения, с предзаказом по цене $550 и первой партией, запланированной на 25 октября. https://furilabs.com/flx1s-is-launched/ https://github.com/FuriLabs/

### Отчеты

- Выявление слежки в 30 популярных российских приложениях https://files.rks.global/russian_apps_search_for_vpn_ru.pdf

### Репозитории

- ModSecurity is an open source, cross platform web application firewall (WAF) engine for Apache, IIS and Nginx. It has a robust event-based programming language which provides protection from a range of attacks against web applications and allows for HTTP traffic monitoring, logging and real-time analysis. https://github.com/owasp-modsecurity/ModSecurity

### Обучающие материалы

- PwnPad — открытая аппаратная учебная платформа для изучения hardware hacking и безопасности встроенных систем через набор практических челленджей (UART/I2C/SPI, дамп прошивок, fault injection, side-channel) с переключением заданий джамперами и документацией по сборке и прохождению. https://github.com/twelvesec/PwnPad https://github.com/twelvesec/PwnPadWiki/wiki https://www.youtube.com/watch?v=uaiB-Esttt4
- TryHackMe-Roadmap — коллекция 500+ бесплатных комнат TryHackMe, организованных по темам (Linux, сети, веб‑пентест, Active Directory, reverse engineering, malware, CTF), подойдёт как роадмап для старта в кибербезопасности. https://github.com/Hunterdii/TryHackMe-Roadmap
- PortSwigger All Labs — стороннее зеркало полного набора write-up'ов PortSwigger Web Security Academy: пошаговые решения с реальными payload'ами и методикой эксплуатации для всех лабораторий уровней Apprentice, Practitioner и Expert; около 270 лабораторий по 30 типам уязвимостей, разбитых на server-side, client-side и advanced. Исходники: https://github.com/hanzalaghayasabbasi/portswigger-all-labs. https://portswigger.hanzalaghayasabbasi.com

### Курсы

- Мастерство разработки эксплойтов и переполнение буфера — курс уровня OSCP по разработке реальных эксплойтов с нуля: переполнение буфера, контроль EIP, выполнение shellcode, egghunter, плохие символы, обход ASLR/DEP, ROP-цепочки, запуск Meterpreter и пошаговые практики на SLMail, Crossfire и Vulnserver с Immunity Debugger, GDB-PEDA и Kali Linux. https://drive.google.com/drive/folders/1szf2vgueGvSWCUcd0-LHQp2sAuvE9nLd
- Learn Cybersecurity for Back-end Developers — бесплатный курс freeCodeCamp: изучает распространённые уязвимости из OWASP Top 10 (в т.ч. injection, XSS, аутентификация и др.), threat modeling, input validation, rate limiting и ещё факторы безопасности, которые нужно учитывать при разработке бэкенда сайта; для back-end разработчиков. https://www.freecodecamp.org/news/learn-cybersecurity-for-back-end-developers/

### Книги

- Computer Security https://textbook.cs161.org/

### Справочники

- Web Security Glossary — краткий алфавитный справочник из 54 терминов веб-безопасности от Barrion: CSP, CORS, CSRF, CVE, CVSS, DAST/SAST, HSTS, JWT, SSRF, XSS, XXE, Zero Trust и др. Для каждого термина — определение в пару предложений, чем он опасен и как защищаться, у части есть ссылки на подробные разборы. https://barrion.io/security-glossary
- CWE Glossary — официальный глоссарий MITRE по Common Weakness Enumeration и Vulnerability Theory: weakness, vulnerability, pillar/class/base/variant weakness, chain, composite, control sphere, interaction/crossover/trigger/activation points, neutralization, allowlist/denylist и др. Помогает точно формулировать находки и корректно маппить их на CWE. https://cwe.mitre.org/documents/glossary/index.html

### Полезные ссылки

### Форумы

- 0x00sec – https://0x00sec.org
- Alligator – https://alligator.cash
- Altenen Forums – https://altenens.is
- Antichat – https://forum.antichat.com
- ASCarding – https://ascarding.com
- Black Hat Pro Tools – https://www.blackhatprotools.info
- BlackHatWorld – https://www.blackhatworld.com/
- BreachForums – https://breached.to
- Carder Forum Online – https://carder-forum.online
- Carding Forum – https://cardingforum.cx
- Carding Leaks – https://cardingleaks.ws
- CardVilla – https://cardvilla.cc
- Chitachok – https://chitachok.fun
- Combolist – https://combolist.top
- Cracked – https://cracked.io
- Crackia – https://crackia.com
- Cracking – https://cracking.org
- Crackingall – https://crackingall.com
- Cracking Hits – https://crackinghits.to
- Cracking Italy – https://crackingitaly.to
- Cracking X – https://crackingx.com
- Cracking Pro – https://www.crackingpro.com
- Crackingshare – https://crackingshare.com
- Crackx – https://crackx.to
- Crimenetwork – https://crime.to
- CrdCrew – https://crdcrew.cc
- CrdPro – https://crdpro.cc
- CWEB Carding Forum – https://www.cweb.ws
- CyberForum RU – https://www.cyberforum.ru
- Cyber Leaks – https://cyberleaks.to
- Cyber Nulled – https://cybernulled.com
- DarkPro – https://darkpro.net
- DarkStash – https://darkstash.com
- Dark-Time – https://srv2.dark-time.life
- Darkweb Mafias – https://darkwebmafias.ws
- Demon Forums – https://www.demonforums.net
- DirectLeaks – https://directleaks.to
- DrDark – https://drdark.ru
- ELeaks – https://eleaks.to
- Enclave – https://www.enclave.cc
- Eternia – https://eternia.to
- Exetools – https://forum.exetools.com
- Exploit.in – https://exploit.in
- EzCarder – https://ezcarder.cc
- ForumTeamSite – https://forumteam.site
- FSSquad – https://fssquad.com
- Ghostlyhaks – https://ghostlyhaks.com/forum
- Go4Expert – https://www.go4expert.com/forums
- Greekhacking – https://greekhacking.gr
- Hack Forums – https://hackforums.net
- Hacking Father – https://hackingfather.com
- Hackonology – https://hackonology.com/forum
- Hack Seller – https://hackseller.com
- HacksTurkey – https://hacksturkey.com
- Happy Hack – http://happy-hack.net/board
- Hide01 Forums – https://forums.hide01.ir
- High-Minded – https://high-minded.net
- Indetectables – https://indetectables.net/index.php
- Iran-Cyber – https://iran-cyber.net/forums
- Kuketz Forum – https://forum.kuketz-blog.de
- Leak Forum – https://leakforum.org
- Leak Zone – https://leakzone.net
- Leaked BB – https://leakedbb.com
- Leech – https://leech.is
- Legit Carder – https://legitcarder.ru
- LegitCarders – https://legitcarders.ws
- Lolz Guru – https://lolz.guru
- MaulTalk – https://www.maultalk.com
- Memory Hackers – https://memoryhackers.org
- Niflheim – https://niflheim.top
- Noirth – https://noirth.com
- Nsane Forums – https://nsaneforums.com
- Null Cracker – https://nullcrack.store
- Nulled – https://www.nulled.to
- Nulled.Id – https://nulled.id
- Pegasus Hack Team – https://pegasushackteam.com
- Psylab – https://psylab.cc
- Openssource – https://www.openssource.info
- P0wersurge – https://p0wersurge.com/forums
- ProLogic – https://prologic.su
- R10 – https://www.r10.net
- Reteam – http://reteam.org/board
- ROM Hacking – https://www.romhacking.net/forum
- RST Forums – https://rstforums.com/forum
- Russian Carder – https://russiancarder.net
- Seopirat – https://www.seopirat.club
- Shield Forum – https://shieldforum.in
- Sinful Site – https://sinfulsite.com
- Sinisterly – https://sinister.ly
- SoldierX – https://www.soldierx.com/bbs
- SzeneBox – https://www.szenebox.org
- TrainingCircle – https://trainingcircle.in
- Trusted Sellers – https://trustedsellers.ws
- TurkHacks – https://www.turkhacks.com
- Underc0de – https://underc0de.org/foro
- UnderWorldMafias – https://underworldmafias.net
- Valid Market – https://www.validmarket.io
- Verified Carder – https://www.verifiedcarder.net
- VLMI – https://vlmi.ws
- Webmasters – http://webmasters.ru/forum
- Wilders Security – https://www.wilderssecurity.com
- Xaker.Name Team – https://xak.guru
- XSS.is – https://xss.is
- YouHack – https://www.youhack.ru

### Телеграм

- Авторские:
    - Пакет Безопасности (https://t.me/package_security) 
    - Пост Лукацкого (https://t.me/alukatsky) 
    - Сицебрекс! (https://t.me/sycebrex) и Sachok (https://t.me/CyberSachok)
    - Ever Secure (https://t.me/ever_secure) и Технологический болт Генона (https://t.me/tech_b0lt_Genona) 
    - Солдатов в телеграм, (https://t.me/soldatov_in_telegram) BESSEС, (https://t.me/bessec) Евгений Касперский (https://t.me/e_kaspersky)
    - ZLONOV, (https://t.me/zlonov) Управление уязвимостями и прочее (https://t.me/avleonovrus) и Топ кибербезопасности Батранкова (https://t.me/safebdv)
- Offensive: 
    - Похек (https://t.me/poxek) 
    - Red team brazzers (https://t.me/RedTeambro) 
    - Багхантер (https://t.me/bughunter_circuit) 
    - Кавычка (https://t.me/webpwn) 
    - Егор Богомолов (https://t.me/YAH_Channel) 
    - Заметки Слонсера (https://t.me/slonser_notes) и PRO:PENTEST  (https://t.me/pro_pentest)
    - s0i37_chanel (https://t.me/s0i37_channel) 
    - Поросенок Петр (https://t.me/pigPeter)
    - GigaHackers (https://t.me/GigaHack)
- Defensive: 
    - ESCalator (https://t.me/ptescalator)
    - README.hta (https://t.me/s3Ch1n7)
    - Blue (h/c)at Café (https://t.me/bh_cat) и Security wine (https://t.me/sec_devops) (бывший - DevSecOps Wine) (https://t.me/bh_cat) и Makrushin (https://t.me/makrushin) 
    - Disasm.me channel (https://t.me/disasm_me_ch)
    - Четыре луча, (https://t.me/four_rays) AppSec Journey (https://t.me/AppSecJourney) и PurpleBear (https://t.me/purple_medved)
- Mixed:
    - k8s (in)security (https://t.me/k8security) 
    - Кибервойна (https://t.me/cyberguerre) и Mobile AppSec World  (https://t.me/mobile_appsec_world)
    - Репорты простым языком (https://t.me/critical_bug) 
    - Сертификат безопасности (https://t.me/qcakz) 
    - Кибербез образование, (https://t.me/cyber_edu) Райтапы по CTF {2025}, (https://t.me/writeup_ctf) ГОСТ VPN | aveselov.ru, (https://t.me/aveselov_ru) PWN AI, (https://t.me/pwnai) Monkey see, monkey do (https://t.me/moseedo)
- Микроблоги: 
    - Ильдар Пишет (https://t.me/nxblog) 
    - Омский Багхантер (https://t.me/bughunter_omsk) 
    - Банка пывна (https://t.me/banka_pwn) и Про ИБ с высоты каблуков (https://t.me/verestnikova) и Кибербез Андрея Дугина (https://t.me/cybersecdugin) 
    - Двое из Кибермаркетинга  (https://t.me/CyberMarketingDuO)
    - CyberBox (https://t.me/cyberboxch) и NA_SOC (https://t.me/na_soc) 
    - Защита персональных данных и не только (https://t.me/shudrova_pdn) и SbX | Security by Xyurity (https://t.me/xyuriti)
- Новостные/агрегаторы:
    - SecАtor (https://t.me/true_secator) 
    - НеЛукацкий (https://t.me/notlukatsky)
    - НеКасперский (https://t.me/NeKaspersky) 
    - Утечки информации (https://t.me/dataleak) и Порвали два трояна (https://t.me/kasperskyb2b) и Offensive Twitter (https://t.me/OffensiveTwitter) 
    - Об ЭП и УЦ (https://t.me/ep_uc) 
    - Максим Горшенин | imaxai (https://t.me/imaxairu) и RUSCADASEC news: Кибербезопасность АСУ ТП (https://t.me/ruscadasecnews)
- Корпоративные: 
    - Kaspersky (https://t.me/kasperskylab_ru) 
    - Red Security (https://t.me/+yAyfd817hidhNzFi) 
    - Positive Technologies (https://t.me/Positive_Technologies) 
    - Борьба с киберпреступностью | F6 (https://t.me/f6_cybersecurity) и BI.ZONE  (https://t.me/bizone_channel)
    - Innostage  (https://t.me/innostage_group)
    - РТ-ИБ, (https://t.me/rtinfobez) ИнфоТеКС, (https://t.me/infotecs_official) Инфосистемы Джет, (https://t.me/jetinfosystems) 3side кибербезопасности (https://t.me/By3side) и Echelon Eyes (https://t.me/EchelonEyes)
    - CURATOR, (https://t.me/curatorpro) Angara Security, (https://t.me/angarasecurity) InfoWatchOut (https://t.me/infowatchout)
- Каналы IT-журналистов: 
    - Грустный киберпанк (https://t.me/korolevsnotes) 
    - КиберBEZправил (https://t.me/kiberbezpravil) 
    - Radio Tishina (https://t.me/radio_tishina) 
    - Игнатий Цукергрохер (https://t.me/divannyi_it) 
    - Doomtech (https://t.me/doomtech) 
    - Убедился корр. ТАСС, (https://t.me/zabelinTASS) Половников (https://t.me/semsotslov) и Девочки/Перцева (https://t.me/girls_pertseva) 
    - Точксичная цифра, (https://t.me/toxic_digital) Первый канал, (https://t.me/bezumnomojnobytpervym) Электро⚡️шок, (https://t.me/electroshockNEWS) это Жабин (https://t.me/zhabinpishet)

### Блоги

- https://alexmacra.com/author/alex/
- Low-level adventures — независимый технический блог о reverse engineering, разработке эксплойтов, fuzzing и аппаратной безопасности; включает материалы по Linux kernel exploitation, GLIBC heap, ARM TEE и анализу устройств. https://0x434b.dev/
- Andy's Cave — блог о security research космических систем, поиске уязвимостей, обходе exploit mitigations и аппаратном хакинге; включает исследования NASA cFS, F', OpenC3 COSMOS и спутниковых протоколов. https://andy.codes/blog/blog.html

### Статьи

- Криптография
    - Post-AI Cryptography: What to Do If an AI Breaks RSA — разбор последствий возможной компрометации RSA для TLS и цифровых подписей. Описывает проверку заявлений о взломе, инвентаризацию ключей и подготовку к переходу на гибридный постквантовый обмен ключами. https://piszczek.pl/blog/post-ai-cryptography
    - RSA и Ed25519 под ударом? Почему Cloudflare и ИИ-лаборатории требуют ускорить миграцию — разбор перехода на постквантовую криптографию. Объясняет, где RSA, Ed25519 и X25519 используются в TLS и SSH, чем ML-KEM отличается от алгоритмов подписи и что проверять при миграции. https://habr.com/ru/articles/1115342/
    - Post-quantum cryptography is still safe — разбор Cloudflare исследований Anthropic по криптографии на решётках. Авторы оценивают вычислительные и аппаратные требования новых теоретических методов и их значение для практической стойкости ML-KEM и ML-DSA. https://blog.cloudflare.com/pq-is-still-safe/
    - И это взломали: детальный разбор механизма шифрования от TLS и эллиптических кривых до ML-KEM — введение в защиту соединений TLS 1.3. Объясняет роли симметричного шифрования, ECDHE и сертификатов, показывает гибридный обмен `X25519MLKEM768` и разбирает, что проверить в инфраструктуре при постквантовой миграции. https://habr.com/ru/articles/1116566/
- Промпт-инъекции
    - Defending LLM applications against Unicode character smuggling — разбор AWS об очистке запросов от символов блока Unicode Tags. Есть примеры на Java и Python, особенности обработки суррогатных пар в UTF-16 и ограничения фильтрации для некоторых эмодзи. https://aws.amazon.com/blogs/security/defending-llm-applications-against-unicode-character-smuggling/
    - LLM Prompt Injection Prevention Cheat Sheet — рекомендации OWASP по проверке ввода, очистке текста перед передачей модели, обработке внешних данных и ограничению прав на вызов инструментов. Объясняется, почему проверка очищенной копии не защищает модель, если ей передают исходную строку. https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html
- Безопасность Unicode
    - Unicode Security — раздел 5.20 стандарта Unicode 18.0 о символах, которые могут оставаться невидимыми при отображении. Объясняет риски скрытых инструкций в Unicode Tags и селекторах вариантов и рекомендует показывать символы, оказавшиеся вне допустимого контекста. https://www.unicode.org/versions/Unicode18.0.0/core-spec/chapter-5/#G11318
    - Unicode Bidirectional Algorithm (UAX #9), раздел 2 — назначение управляющих символов направления. Описывает принудительное направление `LRO` (`U+202D`) и `RLO` (`U+202E`), вложение, изоляцию фрагментов и завершение области форматирования. https://www.unicode.org/reports/tr9/#Directional_Formatting_Characters
    - Unicode Source Code Handling (UTS #55) — рекомендации Unicode Consortium по отображению исходников. Раздел 4.2 описывает, как показывать невидимые символы, соединители, селекторы вариантов и управляющие символы направления текста. https://www.unicode.org/reports/tr55/
    - Warning about bidirectional Unicode text — заметка GitHub о предупреждении Trojan Source при просмотре файлов. Показывает, как распознать управляющие символы направления текста и проверить, соответствуют ли отображаемые исходники содержимому файла. https://github.blog/changelog/2021-10-31-warning-about-bidirectional-unicode-text/
- Оценка AI-агентов в кибербезопасности
    - Measuring AI Agents’ Progress on Multi-Step Cyber Attack Scenarios — исследование автономных кибератак на двух специализированных cyber range: 32-шаговой корпоративной сети и 7-шаговой промышленной системе управления; сравнивает семь frontier-моделей, влияние бюджета до 100 млн токенов и способность агентов связывать разнородные техники в длинные цепочки атак. https://arxiv.org/html/2603.11214v2
- Уязвимости; CVE; write-up
    - Copy Fail (CVE-2026-31431) — disclosure и технический разбор Linux kernel LPE в `algif_aead`/`authencesn`: цепочка `AF_ALG` + `splice()` даёт unprivileged local user контролируемую 4-byte запись в page cache читаемого файла, что превращается в root через setuid-бинарник и затрагивает multi-tenant Linux, CI runners и контейнерные/Kubernetes-среды; есть mitigations через патч kernel commit `a664bf3d603d`, блокировку `AF_ALG`/`algif_aead` и PoC-репозиторий для авторизованной проверки патчей. https://copy.fail/ https://xint.io/blog/copy-fail-linux-distributions https://github.com/theori-io/copy-fail-CVE-2026-31431
    - Dirty Wrap (CVE-2026-145930) — анализ KernelScan локального повышения привилегий в Linux kernel TLS (`net/tls/tls_sw.c`): ошибка курсора копирования после `splice()` приводит к записи в page cache read-only файла и root через `/bin/su`; затронуты ядра с 4.20 при `CONFIG_TLS`, исправления 6.1.195/6.6.165/6.12.122/6.18.68/7.3.9, для 5.4/5.10/5.15 фикса нет. Есть проверка применимости (`CONFIG_TLS`, загружаемость `tls`, контейнеры), статус дистрибутивов и workaround `install tls /bin/false`; публичный exploit, публикация 16.12.2026. https://kernelscan.io/blog/dirty-wrap-cve-2026-145930-am-i-vulnerable
    - CVE-2026-145930 Dirty Wrap: Linux kTLS root fix — практический разбор NolimitCloud: проверка exploit на стандартных образах Ubuntu, Debian, RHEL, SLES, openSUSE, Amazon Linux и Fedora, статус исправленных пакетов по дистрибутивам, блокировка `tls` с предостережением для bonding/kTLS, проверка запущенного ядра и восстановление page cache после обновления. https://nolimitcloud.eu/blogs/security/cve-2026-145930-dirty-wrap-ktls
    - Hacking OpenAI — write-up о цепочке уязвимостей heap overflow и SSO misconfiguration, которая позволила получить доступ к аккаунтам сотрудников OpenAI и внутренним репозиториям; с описанием ответственного раскрытия. https://www.hacktron.ai/blog/hacking-openai
    - HEIF Heist — исследование Hacktron об удалённой эксплуатации production-пайплайнов обработки изображений HEIF, HEIC и AVIF через уязвимости в декодерах и связанных компонентах. https://heif-heist.com/
    - PHP2Shell (CVE-2026-109618 / CVE-2026-109619) — разбор утечки двух критических RCE-уязвимостей в самом ядре PHP (CVSS 9.2): детали слили раньше согласованного раскрытия, патч выходит 21.10.2026 14:00 UTC. Затронуты PHP 5–8, но патчат только поддерживаемые ветки, а EOL-версии остаются дырявыми. Что делать сразу: инвентаризировать все PHP-инсталляции (включая спрятанные внутри чужого ПО), патчить момент выхода фикса, а старой энд-оф-лайф PHP отрезать доступ в интернет. https://www.huntress.com/blog/php2shell-leaked-critical-php-vulnerabilities
    - Node2Shell (CVE-2026-111497) — критический RCE-баг Node.js: out-of-bounds write в декомпрессоре Brotli, встроенном в Node. Удалённый атакующий без авторизации шлёт специально сформированный Brotli-поток → в благоприятных условиях удалённое выполнение кода (иначе падение процесса/утечка памяти). Нашла команда OpenAI Codex Security, показала Imperva Red Team на Node.js 24.22.0, Google оценил 9.2 Critical (CVSS 4.0). Фикс 21.10.2026 только в 22.23.4 / 24.22.1 / 26.12.1; Node.js 20 и старше (EOL) патч не получат. Workaround'ов нет — только апгрейд. Корневая причина в самом проекте Brotli (фиксы 1.0.10 / 1.1.1 / 1.2.1 — проверять и зависимые Brotli-библиотеки, напр. Python-пакет `brotli`). https://www.imperva.com/blog/node2shell-from-brotli-data-to-remote-code-execution/ https://thehackernews.com/2026/10/researchers-demonstrate-node2shell-rce.html https://cybersecuritynews.com/new-node2shell-node-js-rce-exploit/
- Реагирование на инциденты
    - Взломали сервер: пошаговый план — изоляция машины с сохранением улик, поиск процессов и бэкдоров, выбор между очисткой и переустановкой, восстановление данных и профилактика повторного взлома. https://maatrix.io/blog/vzlomali-server-poshagovyj-plan/
- TOCTOU
    - Time-of-Check to Time-of-Use — краткое русскоязычное введение в TOCTOU с примерами изменения файла или другого ресурса между проверкой и использованием. https://www.securityvision.ru/education/cyberwiki/t/time-of-check-to-time-of-use-toctou/
    - Race Condition в веб-приложениях: три типа уязвимости и как их находить — практический русскоязычный разбор TOCTOU и других web race conditions на промокодах, платежах, OTP и параллельных запросах с примерами кода и способами защиты. https://habr.com/ru/articles/1044830/
    - CWE-367: Time-of-check Time-of-use Race Condition — каноническая справка MITRE с определением, примерами уязвимого кода, последствиями, способами обнаружения и мерами защиты. https://cwe.mitre.org/data/definitions/367.html
    - Race Conditions — материал OWASP о TOCTOU и других состояниях гонки в приложениях: race window, типовые сценарии, поиск через тестирование и code review, исправление атомарными операциями и синхронизацией. https://owasp.org/www-community/pages/vulnerabilities/race_conditions
    - Race Conditions — учебный раздел PortSwigger Web Security Academy о web TOCTOU, limit overrun и многошаговых состояниях гонки с методикой обнаружения, техниками синхронизации запросов и практическими лабораториями. https://portswigger.net/web-security/race-conditions
- HTTP Request Smuggling
    - HTTP Request Smuggling: From Basics to Bounty — разбор того, как разные правила определения границ HTTP-запроса на прокси и сервере приводят к рассинхронизации и нарушают безопасность веб-приложения. https://medium.com/@jayeshkunwal/http-request-smuggling-from-basics-to-bounty-4a799f2e18c2
    - What is HTTP request smuggling? — вводная статья SecureLayer7 о рассинхронизации между прокси и бэкендом. В разделе о защите разбирает HTTP/2 на всём пути до бэкенда и согласованный разбор запросов в цепочке прокси. https://securelayer7.net/learn/application-security/http-request-smuggling
    - Demystifying HTTP request smuggling — статья SnoopySecurity о границах HTTP/1.1-запросов. Объясняет, как различия в разборе сообщения на прокси и бэкенде приводят к рассинхронизации, и рассматривает роль конвейерной обработки запросов. https://snoopysecurity.github.io/posts/28_Demystifying_HTTP_request_smuggling/
    - HTTP Desync Attacks: Request Smuggling Reborn — ключевое исследование Джеймса Кеттла (PortSwigger, 2019), возродившее интерес к HTTP request smuggling: методика выявления рассинхронизации между фронтендом и бэкендом (CL.TE, TE.CL, TE.TE), отравление очереди запросов, перехват запросов других пользователей, обход механизмов защиты на фронтенде и примеры эксплуатации на реальных сайтах; исследование легло в основу лабораторий PortSwigger Web Security Academy по этой теме. https://portswigger.net/research/http-desync-attacks-request-smuggling-reborn
    - HTTP Request Smuggling Overview — учебный обзор HTTP request smuggling в стороннем зеркале write-up'ов PortSwigger Web Security Academy: CL.TE, TE.CL и TE.TE, условия возникновения рассинхронизации, обнаружение по задержкам и различиям ответов, эксплуатация и продвинутые техники (request tunneling, HTTP/2 downgrade); ведёт к разборам практических и экспертных лабораторий. https://portswigger.hanzalaghayasabbasi.com/Advanced%20labs/HTTP%20request%20smuggling/
    - Smuggling HTTP requests over fake WebSocket connection — исследование 0ang3el о рассинхронизации при reverse-proxy WebSocket: если прокси не проверяет `Sec-WebSocket-Version` или доверяет только статусу `101`, он оставляет TCP/TLS-соединение открытым, хотя handshake не состоялся, и клиент smuggles обычные HTTP-запросы к внутреннему REST API. Два сценария (Varnish/Envoy и NGINX через внешний SSRF), слайды Hacktivity 2019 и практические challenge. Использовать только для разрешённых проверок. https://github.com/0ang3el/websocket-smuggle
- CSRF
    - Cross-Site Request Forgery Prevention Cheat Sheet — официальная шпаргалка OWASP по защите от CSRF: встроенные механизмы фреймворков (включая Go `http.CrossOriginProtection`), synchronizer token pattern, signed double-submit cookie с HMAC, Fetch Metadata (`Sec-Fetch-Site`) с fallback на проверку Origin/Referer, custom request headers и CORS, SameSite cookies, защита login-форм и client-side CSRF; отдельно разобраны ограничения naive double-submit и обход через XSS. https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
- Аппаратная безопасность и firmware
    - Руткиты на основе BIOS. Часть 1 — исторический практический разбор подготовки среды для исследования legacy BIOS: извлечение Phoenix BIOS ROM из VMware 7, подключение IDA к встроенному GDB server, модификация образа и проверка bootkit-кода, выполняющегося до загрузки ОС; описанные техники предшествуют современному подписанному UEFI firmware. https://habr.com/ru/companies/otus/articles/513588/
    - Руткиты на основе BIOS. Часть 2 — продолжение legacy BIOS PoC: внедрение и релокация assembler-кода через модуль распаковки Phoenix BIOS, перехват INT 13h, интеграция VBootkit и патчинг Windows bootloader/kernel для повышения привилегий выбранного процесса. https://habr.com/ru/companies/otus/articles/515158/
- DevSecOps
    - The Six Dumbest Ideas in Computer Security https://www.ranum.com/security/computer_security/editorials/dumb/
    - Setting Up a Cloud Security Roadmap for Your Startup https://awssecuritydigest.com/articles/cloud-security-roadmap-for-startups
- Threat Intelligence
    - Malware
        - Cloned, Loaded, and Stolen: How 109 Fake GitHub Repositories Delivered SmartLoader and StealC — разбор malware-кампании с фейковыми GitHub-репозиториями, LuaJIT SmartLoader, StealC, C2 через Polygon smart contract, IoC и правилами детекции. https://hexastrike.com/resources/blog/threat-intelligence/cloned-loaded-and-stolen-how-109-fake-github-repositories-delivered-smartloader-and-stealc/
- Penetration testing
    - Stockholm Syndrome: Accurate network testing https://blog.exploit.org/caster-stockholm-syndrome/
- Сетевая безопасность
    - Мобильные сети
        - Что такое SS7 и почему это опасно — обзор рисков сигнальной сети SS7 в мобильной связи: роль HLR/MSC/VLR/STP, перехват SMS и звонков, угрозы для SMS-2FA и причины, по которым устаревшая инфраструктура 2G/3G остаётся важной для безопасности современных сетей. https://codeby.net/threads/chto-takoye-ss7-i-pochemu-eto-opasno.80491/
        - SS7 TOOL: FULL GUIDE FOR LINUX USERS — старый практический материал по лабораторной работе с SS7-стеком в Linux: требования к окружению, SCTP/Wireshark, SafeSeven, симуляция HLR/MSC/VLR и примеры MAP/SMS-сценариев; рассматривать как учебный материал для изолированных стендов и авторизованных исследований. https://kali09.blogspot.com/2018/01/ss7-tool-full-guide-for-linux-users.html
        - CAMEL InitialDP Call Redirection and Charging Fraud — исследование TelcoSec о подмене SCP в CAMEL/CAP через SS7: чтение CSI через MAP ATI или подмена `GsmScfAddress` через InsertSubscriberData, ответы `Connect`, `Continue` и `EstablishTemporaryConnection` на `InitialDP` для перенаправления вызова, скрытого прослушивания и подделки CDR; разбор fraud-кейса SRLabs (~€2M за квартал), защита через whitelist SCP GT, CAP-файрвол и аудит O-CSI/T-CSI. Только для авторизованных исследований. https://telcosec.net/signaling/camel-initialdp-call-redirect/
- WAF
    - ModSecurity
        - ModSecurity SQL Injection Challenge: Lessons Learned https://www.trustwave.com/en-us/resources/blogs/spiderlabs-blog/modsecurity-sql-injection-challenge-lessons-learned/
        - How to Set Up ModSecurity with Nginx on Debian/Ubuntu https://www.linuxbabe.com/security/modsecurity-nginx-debian-ubuntu
- Сканирование уязвимостей
    - Как защищать данные, когда денег на ИБ мало: топ-5 Open Source сканеров для поиска уязвимостей https://habr.com/ru/companies/garda/articles/978582/
- Остальное
    - Баги, которые от нас скрывают. Выбираем лучший сайт для поиска уязвимостей https://xakep.ru/2021/06/11/cve-search-services/
- Подборки
    - Обучение кибербезопасности. Бесплатное ПО для практики https://habr.com/ru/articles/888690/
    - Free for Open Source Application Security Tools https://owasp.org/www-community/Free_for_Open_Source_Application_Security_Tools
    - Лучшие сайты для поиска уязвимостей https://spy-soft.net/exploit-databases-for-finding-vulnerabilities/
    - От контейнеров до кода: инструменты для поиска уязвимостей на все случаи https://habr.com/ru/articles/910840/

### Презентации

- HTTP Request Smuggling
    - HTTP Request Smuggling via higher HTTP versions — слайды доклада Эмиля Лернера о рассинхронизации запросов при проксировании между разными версиями HTTP. Схемы показывают, где клиент, прокси и бэкенд определяют границы сообщения. https://www.slideshare.net/slideshow/http-request-smuggling-via-higher-http-versions/248407775

### Видео

- Плейлисты
    - Digital OWASP  AppSec Israel 2020 https://www.youtube.com/playlist?list=PLA4gj-PiNukcgk6vpXtfRXj4oq4uMAwEG
