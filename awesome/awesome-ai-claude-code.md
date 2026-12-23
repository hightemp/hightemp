### Коллекции

- Build with Claude — крупнейший курируемый каталог/маркетплейс для расширения Claude Code: 28 000+ плагинов, ~5 900 скиллов и 6 500+ MCP-серверов. Подборки по маркетингу и продажам, созданию контента, кодингу и БД, автоматизации и аналитике, менеджменту и исследованиям; включает agents, subagents, slash-команды (commands), hooks и страницы-истории. Ставится как marketplace через `/plugin marketplace add davepoon/buildwithclaude`. https://buildwithclaude.com https://github.com/davepoon/buildwithclaude
- A selectively curated list of skills, agents, plugins, hooks, and other amazing tools for enhancing your Claude Code workflow. https://github.com/hesreallyhim/awesome-claude-code
- Awesome Claude Code Subagents — коллекция 100+ специализированных Claude Code subagents для разработки, языков и фреймворков, инфраструктуры, QA/security, data/AI, DX, продуктовых и meta-orchestration задач; поддерживает установку как Claude Code plugins по категориям или ручную установку агентов в `~/.claude/agents/`. https://github.com/VoltAgent/awesome-claude-code-subagents
- Awesome Claude Plugins — курируемый список production-ready плагинов для Claude Code с кастомными slash-командами, специализированными агентами, hooks и skills для интеграций, фронтенда, Git, тестирования, бэкенда, DevOps, документации и безопасности. https://github.com/ComposioHQ/awesome-claude-plugins
- Anthropic Skills — официальный репозиторий Anthropic со skills для Claude: готовые `SKILL.md`, примеры структуры навыков и reusable инструкции для подключения к Claude-экосистеме. https://github.com/anthropics/skills
- bencium-marketplace — Claude Code plugin marketplace с 13 skills для дизайна, архитектуры и продуктивности от bencium.io. https://github.com/bencium/bencium-marketplace
- Knowledge Work Plugins — официальный open-source marketplace Anthropic для role-based Claude plugins: productivity, sales, customer support, product management, marketing, legal, finance, data, enterprise search, bio-research и cowork-plugin-management; каждый plugin состоит из `.claude-plugin/plugin.json`, `.mcp.json`, slash-команд и skills, ставится в Claude Cowork или через `claude plugin marketplace add anthropics/knowledge-work-plugins`. https://github.com/anthropics/knowledge-work-plugins
- Awesome AI Plugins — курируемая библиотека лучших AI-плагинов/расширений для популярных ассистентов: Claude Code, OpenAI Codex/ChatGPT, Gemini, Antigravity, Pi / Oh My Pi, Grok, OpenCode, Kimi и др.; покрывает генерацию кода, дизайн и балансировку токенов в одном месте. https://github.com/hashgraph-online/awesome-ai-plugins
- Claude Code Templates — каталог и CLI для выбора и установки компонентов Claude Code: skills, subagents, slash-команды, hooks, MCP-серверы, настройки и mods. Позволяет искать компоненты, просматривать записываемые файлы и устанавливать выбранный набор с объединением существующей конфигурации. Репозиторий — MIT; импортированные компоненты сохраняют исходные лицензии. https://github.com/davila7/claude-code-templates https://www.aitmpl.com/

### Шпаргалки

- Claude Code Cheat Sheet - регулярно обновляемая шпаргалка по Claude Code: горячие клавиши, slash-команды, MCP-серверы, `CLAUDE.md`, workflows, конфигурация, env vars, skills, agents, CLI-флаги и permission modes; на странице указаны текущая версия Claude Code и дата обновления. https://cc.storyfox.cz/

### Мануалы

- The Complete Guide to Building Skills for Claude — PDF-руководство Anthropic по созданию навыков: выбор сценариев, структура `SKILL.md`, тестирование, распространение, типовые ошибки и использование вместе с MCP. https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf?hsLang=en
- Invisible characters in prompts — документация Anthropic об удалении невидимых символов перед отправкой запроса, в том числе из свёрнутых вставок. Описывает уведомление после очистки и сохранение соединителей в персидской и индийских письменностях и селекторов в последовательностях эмодзи. https://code.claude.com/docs/en/interactive-mode#invisible-characters-in-prompts
- Claude Code Ultimate Guide — самый полный бесплатный гайд по вайбкодингу с Claude Code (430K+ строк, CC-BY-SA-4.0): от установки и настройки до продвинутых возможностей — agentic workflows, hooks, skills, MCP-серверы, автоматизация; включает готовые production-ready шаблоны, практические примеры, шпаргалки и викторины для закрепления. https://github.com/FlorianBruniaux/claude-code-ultimate-guide

### Репозитории

- Внутреннее устройство Claude Code
    - Tengu Decoded — независимый архив разбора бинарных сборок Claude Code для Linux. По версиям сопоставляет события телеметрии, идентификаторы устройства, флаги функций и архитектуру CLI. В репозитории есть отчёты, структурированные данные и сравнения версий. https://github.com/wtfwhs/tengu-decoded
- Оркестрация агентов
    - Claude Code Orchestrator Kit — профессиональный набор автоматизации и оркестрации для Claude Code, превращающий его в «оркестратор» с 39 специализированными AI-агентами, библиотекой навыков и slash-командами, авто-оптимизированной конфигурацией MCP и опциональными интеграциями трекинга задач Beads и мультиагентного менеджера Gastown для длительных сессий без потери контекста. https://github.com/maslennikov-ig/claude-code-orchestrator-kit https://www.npmjs.com/package/claude-code-orchestrator-kit https://github.com/steveyegge/beads https://github.com/steveyegge/gastown
    - CCPM (Claude Code Project Manager) — обвес для Claude Code, который разбивает PRD на эпики и задачи в GitHub Issues и запускает параллельный рой автономных агентов в отдельных Git worktree для синхронной разработки без конфликтов. https://github.com/automazeio/ccpm
- Разработка игр
    - Claude Code Game Studios — шаблон, превращающий одну сессию Claude Code в структурированную команду для геймдева: 49 специализированных агентов, 72 workflow skills, 12 hooks, 11 path-scoped rules и 39 шаблонов документов; включает роли для дизайна, программирования, арта, аудио, narrative, QA и production, поддерживает Godot 4, Unity и Unreal Engine 5 и работает в режиме согласования с пользователем, а не полной автономии. https://github.com/Donchitos/Claude-Code-Game-Studios
- Автоматизация исследований
    - Autoresearch Genealogy — набор структурированных промптов, vault-шаблонов, архивных гайдов и workflow для генеалогического исследования с Claude Code: включает 12 autoresearch-промптов, 19 файлов starter vault, 24 страновых и региональных архивных гайда, 9 методологических справочников и 7 пошаговых workflow для поиска предков, сверки источников, Find a Grave, GEDCOM, DNA-сегментов, иммиграционных и церковных записей; подход основан на автономных research loops с проверкой источников и confidence tiers. https://github.com/mattprusak/autoresearch-genealogy
    - Hyperresearch — глубокий research-harness, который превращает Claude Code в исследовательского агента: tier-adaptive 16-шаговый пайплайн обрабатывает сотни источников, проверяет каждую цитату (cite-checker жёстко блокирует галлюцинированные цитаты и нераскрытые отзывы), проводит аудит независимости (перепечатки одного релиза считаются как один источник), атакует каждый черновик четырьмя «критиками» параллельно и генерирует adversarially-audited отчёты с полным провенансом; всё прочитанное складывается в персистентную searchable вики-базу (SQLite), а оборванные запуски возобновляются. https://github.com/jordan-gibbs/hyperresearch
- Обучение программированию
    - OwnYourCode — набор протоколов и команд для AI-менторинга разработки, где ИИ обучает, задаёт вопросы и проводит ревью, но весь код пишет разработчик, чтобы результат был понятным, расширяемым и «своим». https://github.com/DanielPodolsky/ownyourcode
- Интеграция с LSP
    - cclsp — MCP-сервер для интеграции Claude Code и других coding agents с LSP: даёт переход к определениям, поиск references, безопасный rename symbol, diagnostics и конфигурации language servers для TypeScript, Python, Go, Rust, C/C++, Ruby, PHP и других языков. https://github.com/ktnyt/cclsp

### Плагины

- You Should Know (`cc-plugin-you-should-know`) — встроенный мод Anthropic для Claude Code 2.1.287+: фоновый агент перечитывает разговор и показывает над строкой ввода `Heads up` о пропущенных компромиссах и подозрительных результатах; `Learn more` раскрывает пояснение. Включение: `/plugin enable cc-plugin-you-should-know@builtin`. По умолчанию выключен; доступность зависит от организации и прямого подключения к Anthropic, при `DISABLE_TELEMETRY` мод недоступен. Проверки расходуют лимиты плана или оплачиваются через API. https://code.claude.com/docs/en/interactive-mode#you-should-know-suggestions
- Awesome Claude Code — PHP Architecture Toolkit: плагин для Claude Code с slash-командами, агентами, skills и hooks для аудита, генерации и документирования PHP-кода в DDD, CQRS, Event Sourcing, Clean/Hexagonal Architecture, PSR, тестах и code review. https://github.com/dykyi-roman/awesome-claude-code
- Claude for Legal — suite Anthropic с Claude plugins, agents, skills, slash-командами и MCP-коннекторами для юридических workflow: commercial, corporate, employment, privacy, product, regulatory, AI governance, IP, litigation, legal clinic и law-student; outputs рассчитаны на attorney review и могут запускаться как Claude Cowork/Claude Code plugins или через Claude Managed Agents API. https://github.com/anthropics/claude-for-legal
- Claude for Financial Services — reference agents, vertical plugins, skills, slash-команды и MCP-коннекторы Anthropic для financial-services workflow: investment banking, equity research, private equity, wealth management, fund admin, operations/KYC, pitch decks, DCF/LBO/3-statement models, earnings notes и GL reconciliation; доступен как Claude Cowork plugin marketplace или шаблоны для Claude Managed Agents API. https://github.com/anthropics/financial-services
- claude-obsidian — Claude Code plugin/набор skills для превращения Obsidian vault в самоорганизующуюся wiki-базу знаний: Claude ingests источники, создаёт страницы, сущности и cross-links, поддерживает hot cache между сессиями, умеет `/wiki`, `/save`, `/autoresearch`, wiki lint, batch ingestion, цитирование страниц vault и MCP-интеграцию с Obsidian Local REST API или filesystem. https://github.com/AgriciDaniel/claude-obsidian

### Альтернативы и порты Claude Code

- OpenClaude — open-source coding-agent CLI в стиле Claude Code для облачных и локальных моделей: поддерживает OpenAI-compatible API, OpenRouter, DeepSeek, Groq, Mistral, Gemini, GitHub Models, Codex, Ollama, LM Studio и другие бэкенды; сохраняет terminal-first workflow с bash/file read/write/edit, grep/glob, агентами, задачами, MCP, slash-командами, web search/fetch, streaming output и входными изображениями у провайдеров с vision. Может работать как headless gRPC-сервис с bidirectional streaming для интеграции в CI/CD, кастомные UI и удалённые клиенты. https://github.com/Gitlawb/openclaude
- Claw Code — публичная Rust-реализация `claw` CLI agent harness: собирается из исходников, содержит canonical workspace в `rust/`, команды для prompt/session/config/parity workflows, health-check через `claw doctor`, поддержку API-ключей провайдеров, документацию по parity/roadmap и не заявляет аффилиации с Anthropic. https://github.com/ultraworkers/claw-code
- Free Claude Code — неофициальный локальный proxy/drop-in replacement для Anthropic API, который позволяет запускать Claude Code CLI, VSCode/IntelliJ extensions и бота через альтернативные провайдеры: NVIDIA NIM, OpenRouter, DeepSeek, LM Studio и llama.cpp; поддерживает маршрутизацию Opus/Sonnet/Haiku на разные модели, thinking blocks, парсинг tool calls, rate limiting и запуск через `localhost`. https://github.com/Alishahryar1/free-claude-code#quick-start

### Прокси и relay-сервисы

- Claude Relay Service — self-hosted relay для Claude API и Claude Code: поддерживает несколько Claude-аккаунтов с ротацией, отдельные API keys для пользователей, статистику token usage, web-панель мониторинга, rate/client limits, Redis и Docker-развертывание. https://github.com/Wei-Shaw/claude-relay-service

### Token Optimization; Утилиты для экономии токенов

- rtk — CLI-прокси на Rust, сокращающий потребление токенов LLM на 60–90% за счёт фильтрации, группировки и дедупликации вывода команд (git, cargo, pytest, docker и др.). Поддерживает авто-перехват команд через PreToolUse-хук Claude Code. https://github.com/rtk-ai/rtk
- pxpipe — локальный proxy для Claude Code/Anthropic API, который рендерит тяжёлый контекст (system prompt, tool docs, старую историю, большие tool results) в PNG и отправляет его через vision-channel для снижения input tokens; включает dashboard, per-request estimator и события в `~/.pxpipe/events.jsonl`, но режим lossy и не подходит для byte-exact строк, хэшей и секретов. https://github.com/teamchong/pxpipe
- caveman — skill/plugin для Claude Code и Codex, который сжимает стиль ответов до телеграфного «caveman mode», уменьшая расход output tokens, ускоряя ответы и добавляя режимы terse review/commit и сжатия memory/context-файлов. https://github.com/JuliusBrussee/caveman
- billion-context — контекст-компрессионный плагин для coding-агентов с малым окном (достаточно 100K контекста): сокращает расход токенов примерно в 5 раз и позволяет держать сверхдлинные (месячные) одиночные сессии на миллиарды токенов без переполнения контекста и лишних затрат на API. https://github.com/ranxianglei/billion-context

### Loops; Ralph

- Awesome Ralph https://github.com/snwfdhmp/awesome-ralph
- The Ralph Playbook https://github.com/ClaytonFarr/ralph-playbook
- Choo Choo Ralph https://github.com/mj-meyer/choo-choo-ralph

### Workflow

- claude-code-workflows — набор плагинов для Claude Code, реализующий сквозные рабочие процессы AI-ассистируемой разработки (бэкенд, фронтенд, полный стек) с разделением на специализированных агентов для формулирования требований, проектирования, реализации и проверки качества. https://github.com/shinpr/claude-code-workflows

### Безопасность

- Claude Code Security Reviewer — инструмент для автоматической проверки безопасности кода и выявления уязвимостей, созданный компанией Anthropic. https://www.anthropic.com/news/automate-security-reviews-with-claude-code https://github.com/anthropics/claude-code-security-review

### Карьера; Job Search

- Career-Ops — open-source система поиска работы на базе Claude Code: slash-команда `/career-ops` с 14 режимами для оценки вакансий, сканирования job boards и career pages, генерации ATS-оптимизированных PDF-резюме под конкретную вакансию, batch processing, заполнения анкет, подготовки к интервью и TUI-dashboard для трекинга pipeline. https://github.com/santifer/career-ops
- AI Job Search — open-source фреймворк на Claude Code для поиска работы: `/setup` собирает профиль, `/scrape` ищет и ранжирует вакансии, `/apply` оценивает fit, генерирует LaTeX CV и сопроводительное письмо, запускает отдельного reviewer-агента, проверяет PDF/ATS и поддерживает добавление локальных job-порталов через `/add-portal`. https://github.com/MadsLorentzen/ai-job-search

### Skills; Скилы

- Редактура и стиль
    - avoid-ai-writing — скилл для Claude Code и OpenClaw, который анализирует текст на 36 типовых признаков AI-стиля и поддерживает два режима: аудит с пометкой подозрительных паттернов и рерайт для удаления найденных шаблонов. https://github.com/conorbronsdon/avoid-ai-writing
    - humanizer — скилл для Claude Code, который делает AI-сгенерированный текст более естественным: ищет 24 признака машинного стиля, включая раздувание значимости, рекламные формулировки, размытые ссылки на экспертов, шаблонные противопоставления, тройные перечисления, избыток тире, эмодзи, чат-штампы и общие выводы; помогает переписать текст без потери смысла. https://github.com/softaworks/agent-toolkit/tree/main/skills/humanizer
    - Бахтин (`/бахтин`) — Claude Code-скил для написания текстов на русском: даёшь материал и формат (пост, лонгрид, письмо, КП и др.), а он запускает несколько агентов, каждый пишет свой вариант в своём стиле, отбирает из них лучшее и собирает один цельный черновик. Так текст выходит живее, чем если писать одним агентом (не «усредняется»). Сама вычитка/проверка на «AI-стиль» — отдельным слоем. https://github.com/beaverbeard/bakhtin
    - Виноградов (`/vinogradov`) — Claude Code-скил, который учит Claude писать «как ты»: даёшь ему 5–20 своих текстов, он замеряет твои особенности стиля (какие слова, ритм предложений, обороты) и собирает персональный скил голоса. Дальше этот голос можно подключать к Бахтину, чтобы тексты писались в твоей манере. Сам ничего не пишет — только снимает «отпечаток» стиля. https://github.com/beaverbeard/vinogradov
- Русская редактура — семья скилов beaverbeard
    - Слопотрон (`/slopotron`) — Claude Code-скил, который вычищает из текста типичные «машинные» фразы (канцелярит, заезженные AI-клише). Работает аккуратно: замечает не каждое слово по отдельности, а скопление таких маркеров в абзаце, поэтому почти не цепляется к живой человеческой речи. Два режима — показать, что ему не нравится, или сразу переписать чисто. https://github.com/beaverbeard/slopotron
    - Чуковский (`/chukovsky`) — Claude Code-скил-редактор: правит канцелярит и сломанную логику текста, но не переписывает его за автора и не меняет смысл. Полезен, когда текст в целом ок, но читается тяжело или есть логические дыры. https://github.com/beaverbeard/chukovsky
    - Аграновский (`/agranovsky`) — Claude Code-скил для проверки фактов: ищет в интернете подтверждение числам, цитатам, датам, законам и ссылкам из текста. Работает по принципу «нет источника — значит, выдумано». Ставить перед публикацией, чтобы не улетела ложная информация. https://github.com/beaverbeard/agranovsky
    - Розенталь (`/rozental`) — Claude Code-скил для корректуры: исправляет орфографию, пунктуацию и согласование слов. Принцип — лучше пропустить спорное, чем «исправить» то, что было правильно. https://github.com/beaverbeard/rozental
    - Мильчин (`/milchin`) — детерминированный типограф: автоматически ставит ёлочки «…», правильные тире и неразрывные пробелы. Работает без LLM (чистый Python, 0 токенов) — быстрый и предсказуемый финальный штрих перед публикацией. https://github.com/beaverbeard/milchin
    - Редколлегия (`/redkollegiya`) — Claude Code-скил-оркестратор, «дирижёр» всей семьи: по входу сам выбирает нужный режим (готовый текст → просто вычитать, бриф → полный цикл, текст + смена голоса → рерайт), прогоняет текст через цепочку редакторов и собирает всё в один итоговый отчёт с правками. Удобно, когда не хочется звать скилы по одному. https://github.com/beaverbeard/redkollegiya
- Маркетинг и SEO
    - Claude Ads — Claude Code skill для аудита и оптимизации paid advertising: Google, Meta, YouTube, LinkedIn, TikTok, Microsoft и Apple Ads, 250+ проверок, weighted scoring, parallel subagents, industry templates, creative audit, budget review и генерация отчётов. https://github.com/AgriciDaniel/claude-ads
    - Toprank — open-source Claude Code skills для SEO, SEM и Google Ads: Search Console, Google Ads и CMS-интеграции, SEO-анализ, ads audit, диагностика просадки трафика, контент-рекомендации и workflow-команды `/toprank:*`. https://github.com/nowork-studio/toprank
    - brag (`/brag`) — скилл для Claude Code, который читает код проекта, выбирает демонстрируемые возможности и создаёт проморолик на 15–25 секунд: сценарий, моушн-графика через Hyperframes, музыка, звуковые эффекты и текст для публикации; результат — `brag.mp4`. Поддерживает настройку стиля и формата, озвучка включается через `--voice`. https://github.com/latent-spaces/brag
- Безопасность
    - Claude-Red — коллекция из 38 offensive security skills для Claude Skills: готовые `SKILL.md` по SQLi, XSS, SSRF, SSTI, XXE, IDOR, file upload, RCE, JWT/OAuth, shellcode, EDR evasion, exploit development, OSINT, fuzzing и AI security; предназначены для red team, bug bounty и security research. https://github.com/SnailSploit/Claude-Red
    - Android Reverse Engineering & API Extraction — Claude Code plugin/skill с командой `/decompile` для анализа APK, XAPK, JAR и AAR через jadx и Vineflower: определяет Android-фреймворк и HTTP-стек, восстанавливает Kotlin-имена после R8, извлекает Retrofit, OkHttp, Ktor и Apollo GraphQL API и прослеживает вызовы до сетевого слоя. Использовать только для разрешённого анализа, исследований безопасности и совместимости. https://github.com/SimoneAvogadro/android-reverse-engineering-skill
- Исследования и документы
    - Academic Research Skills for Claude Code — Claude Code plugin/набор skills для академического research-to-publication workflow: 13-agent Deep Research, 12-agent Academic Paper, 7-agent Reviewer и 10-stage Academic Pipeline для поиска и проверки источников через Semantic Scholar/arXiv/DBLP, PRISMA systematic review, написания и ревизии статьи, multi-perspective peer review, citation/claim verification, LaTeX/APA/IEEE conversion и integrity gates; ставится через Claude plugin marketplace, лицензия CC BY-NC 4.0. https://github.com/Imbad0202/academic-research-skills
    - Deep Research for Claude Code — скилл для анализа папок с документами (PDF, Word, PPTX и др.), извлечения текста, таблиц и координат элементов и генерации HTML-отчётов с проверяемыми ссылками на источники и расположение цитат в исходных файлах. https://github.com/jerryjliu/liteparse_samples
    - last30days — skill/plugin для Claude Code и OpenClaw: команда `/last30days <тема>` запускает AI-agent search по Reddit, X/Twitter, YouTube, TikTok, Instagram, Hacker News, Polymarket, GitHub, Bluesky, Perplexity/web и другим источникам за последние 30 дней, ранжирует сигналы по engagement/ставкам/релевантности, объединяет повторы между платформами и синтезирует brief с источниками, цитатами и “Best Takes”. В zero-config режиме сразу работают Reddit comments, Hacker News, Polymarket и GitHub; X, YouTube, Bluesky, TikTok/Instagram/Threads/Pinterest и Perplexity подключаются через браузерные сессии, локальные утилиты или API-ключи. https://github.com/mvanhorn/last30days-skill
- Обучение и курсы
    - Claudemy — бесплатный Claude Code-скилл, который превращает любую тему в короткий аудиокурс: даёшь тему (и уровень), он ищет в вебе 20–40 страниц, сравнивает, что говорят большинство источников и где они расходятся, и делает ~12 двухминутных уроков в формате разговора двух спикеров. У каждого урока — карточка с трёхстрочной идеей, количеством согласных источников, одним заданием для практики, ссылками и прямыми цитатами; плюс табличка-«плейбук» с правилами на память. Можно учиться по персоне (`teach me X from <автор>'s writing`) — тогда курс строится из его блога/Substack. Проверка честности: скилл отказывается цитировать страницу, которую реально не читал. Нужен Claude Code + ffmpeg + beautifulsoup4; аудио — через ElevenLabs (два живых голоса) либо встроенные macOS-голоса (бесплатно, на Линуксе не работают без ключа). https://github.com/assafkip/claudemy
    - socratic-tutor — Claude Code-скилл от трейдинговой компании Jane Street для обучения по методу Сократа: вместо готовых ответов задаёт наводящие вопросы (предскажи исход, объясни почему, найди изъян в правдоподобном-но-неверном утверждении, примени идею к новому случаю), не поддакивает и не хвалит за каждую мелочь («Not quite — why would X happen if Y were true?» лучше, чем «Great try!»), при ошибке сужает вопрос, а развёрнуто объясняет только принципиально новый материал; даёт практические упражнения (напиши код/запрос) и проверяет реальный результат, а не описание. Оценивает начальный уровень, ведёт прогресс по сабскиллам и заканчивает курс только когда каждый из них достигает целевого уровня (4/5, либо 5/5 при запросе полного владения). https://github.com/janestreet/agent_skills
- Создание скилов и MCP
    - Skill Creator https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md
    - mcp-builder — официальный скилл Anthropic для проектирования и сборки MCP-серверов под внешние API и сервисы: ведёт через исследование API, выбор покрытия endpoint/workflow tools, реализацию на TypeScript/Python, тестирование через MCP Inspector и подготовку evals. https://github.com/anthropics/skills/tree/main/skills/mcp-builder
- Креатив и графика
    - pixelfx — открытая библиотека из 244 пиксельных эффектов и анимаций (огонь, взрывы, магия, погода, UI, подбираемые предметы и др.), каждая — маленький кусок кода; плюс Claude Code-скилл, который генерирует и донастраивает новые эффекты «как дотошный пиксель-артист» (черновик → рендер → смотр → доработка). Эффекты с персонажами проигрываются как «сценки» (замах, удар, заморозка), 12 движений цепляются в комбо-атаки. Запускается в браузере (canvas, Phaser, PixiJS, Kaplay, three.js), без зависимостей, экспортируется в спрайт-листы для Godot/Unity/GameMaker и др., поддерживает смену палитры. https://github.com/patch-gg/pixelfx https://patch-gg.github.io/pixelfx/
    - reanimate — Claude Code-скилл, который «реверс-инженерит» любую веб-анимацию покадрово: берёт живую страницу, скрин-запись, mp4, GIF или Lottie, записывает оригинал, воссоздаёт движение в твоём коде, затем записывает копию тем же способом и сравнивает с оригиналом; каждый круг показывает, что ещё расходится, и агент правит, пока метрики не сойдутся. Тянет сложные 3D-эффекты, подбирает easing-кривые и пружины. Полезно, когда понравился эффект на чужом сайте (stripe.com, vercel.com, clerk.com и т.п.) — получаешь близкую стартовую точку, которую дальше делаешь своей. https://github.com/NiazMorshed2007/reanimate

### Память

- Claude-Mem — plugin/SDK для постоянной памяти Claude Code, Gemini CLI, OpenCode и OpenClaw: автоматически собирает tool usage observations из сессий, сжимает их в семантические summaries и подмешивает релевантный контекст в будущие сессии; включает skill-based search, web viewer, privacy-теги и установку через `npx claude-mem install` или Claude Code plugin marketplace. https://github.com/thedotmack/claude-mem
- MemPalace — локальная open-source система долгосрочной памяти для Claude Code: ставится как Claude plugin, индексирует диалоги и проектные данные в ChromaDB без облака, организует память по принципу «дворца памяти» (wings/rooms/drawers), поддерживает семантический поиск, MCP-интеграцию и экспериментальную AAAK-компрессию; авторы заявляют 96.6% LongMemEval R@5 в raw mode. https://github.com/milla-jovovich/mempalace

### Статьи

- Основное
    - Skills для Claude Code: огромный гайд от инженера Anthropic https://habr.com/ru/articles/1011524/
    - Что вы не знали о Claude Code: архитектура, управление и инженерные практики https://habr.com/ru/articles/1012412/
    - Claude Code: практический гайд по настройке, автоматизации и работе с контекстом https://habr.com/ru/articles/987094/
    - Проблема не в промпте: как Claude Code плывет на длинных задачах и как управлять контекстом https://habr.com/ru/articles/1004994/
    - LLM — не один большой «мозг», а команда ролей. Как собрать AI-workflow в Claude Code и уйти от вайб-коддинга https://habr.com/ru/articles/974924/
- Правила и память
    - How Claude Code rules actually work — практический гайд по правилам Claude Code: global/project memory, `CLAUDE.md`, `.claude/rules/`, path-scoped rules через YAML frontmatter, разделение unconditional и contextual правил, индекс правил и явное подключение README, architecture docs, RFC, PRD и runbooks. https://joseparreogarcia.substack.com/p/how-claude-code-rules-actually-work
- Контекст, память и поиск
    - (Решения) Семантический поиск по базе знаний и кодовой базе https://bekhan.org/Information+Technology/System+Administration/AI/(Решения)+Семантический+поиск+по+базе+знаний+и+кодовой+базе
- Безопасность
    - Вскрытие Claude Code v2.1.294: 225 мегабайт секретов, двойная бухгалтерия телеметрии — разбор бинарника версии 2.1.294 для macOS. Автор описывает каналы телеметрии, поля с именами локальных скиллов и плагинов, добавление контекста IDE к запросам, защиту от промпт-инъекций и контроль прав агента. Разбор также опубликован на английском. https://habr.com/ru/articles/1109634/ https://dev.to/mikesp/inside-claude-codes-telemetry-in-v21294-1fmo
- Workflow
    - Как я перестал бояться Claude Code и научил его не ломать мои проекты https://habr.com/ru/articles/1013330/
- PHP
    - Awesome Claude Code: AI-помощник для PHP-архитектора https://habr.com/ru/articles/994090/ https://web.archive.org/web/20260216023741/https://habr.com/ru/articles/994090/
- Подборки
    - Top 8 Claude Skills for UI/UX Engineers https://snyk.io/articles/top-claude-skills-ui-ux-engineers/
