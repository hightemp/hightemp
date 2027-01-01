### Коллекции и каталоги

- https://github.com/punkpeye/awesome-mcp-servers
- https://github.com/punkpeye/awesome-mcp-clients
- MCP.so — каталог и поисковик по популярным MCP-серверам. https://mcp.so/
- MCP Market — каталог MCP-серверов и смежных инструментов. https://mcpmarket.com/
- https://glama.ai/mcp/servers
- https://www.mcp.pizza/
- Smithery — платформа и каталог для подключения и публикации MCP-серверов. https://smithery.ai/
- AWS Labs MCP — набор специализированных MCP-серверов для AWS. https://github.com/awslabs/mcp
- Atomno MCP — каталог MCP-серверов для российских реестров, финансовых и бизнес-систем: ФНС, ЕГРЮЛ, ФССП, Росреестр, ЦБ РФ, госзакупки, 1С и других; доступны локальная установка через `uvx` и hosted REST/MCP. https://atomno-mcp.ru/mcp/
- Официальная коллекция серверов MCP. https://github.com/modelcontextprotocol/servers

### Платформы, хабы и интеграции

- GitMCP — превращает GitHub-репозиторий в remote MCP endpoint для Claude, Cursor, Windsurf, VS Code и других клиентов. https://gitmcp.io/
- Context7 — сервис и MCP-сервер с актуальной документацией и примерами кода для библиотек и API. https://context7.com/
- Toolbox by Smithery — сервер/хаб интеграций, который дает агентам доступ к тысячам сервисов через единый MCP-интерфейс. https://smithery.ai/server/@smithery/toolbox
- ru-mcp — managed MCP-хаб в раннем доступе: единый Streamable HTTP endpoint к 1С, Wildberries, Ozon, ЕГРЮЛ, ФНС и другим российским API; хостинг в РФ и документация на русском языке. https://ru-mcp.ru/
- CopilotKit MCP — гайд и компоненты для подключения своего приложения к любому MCP-серверу. https://docs.copilotkit.ai/learn/connect-mcp-servers
- MCP Studio — инструмент для создания, тестирования и публикации собственных MCP-плагинов/серверов. Ссылка из списка сейчас выглядит нестабильной. https://mcp.getflow.dev/
- Mcpify.ai — no-code платформа для создания MCP-серверов; на сайте есть предупреждение о закрытии сервиса. https://mcpify.ai/

### Серверы MCP

- API и сервисы
    - OpenAPI MCP Server — подключение HTTP/REST API через OpenAPI 3 spec. https://github.com/snaggle-ai/openapi-mcp-server
    - Docker MCP — управление контейнерами Docker через MCP. https://github.com/QuantGeekDev/docker-mcp
    - Postman MCP Server — работа с Postman API, коллекциями и окружениями. https://github.com/delano/postman-mcp-server
    - Exa MCP Server — веб-поиск, code search и research через Exa. https://github.com/exa-labs/exa-mcp-server
- Браузер, десктоп и UI-автоматизация
    - Playwright MCP — официальный MCP-сервер Microsoft для браузерной автоматизации через structured accessibility snapshots. https://github.com/microsoft/playwright-mcp
    - mcp-playwright — MCP-сервер на Playwright для browser automation и web scraping. https://github.com/executeautomation/mcp-playwright
    - Browser MCP — инструмент для автоматизации браузера и рутинных действий через MCP. https://browsermcp.io/
    - Midscene MCP — MCP-сервис Midscene для автоматизации веб-интерфейсов и UI-взаимодействий. https://midscenejs.com/mcp
    - Chrome DevTools MCP — сервер для интеграции с Chrome DevTools Protocol и отладки веб-приложений. https://github.com/benjaminr/chrome-devtools-mcp
    - Stealth Browser MCP — MCP-сервер для разрешённой браузерной автоматизации и тестирования поверх `nodriver`, Chrome DevTools Protocol и FastMCP: 20–97 инструментов для навигации, UI-взаимодействий, CDP-команд, network inspection/interception, dynamic hooks, cookie/storage management и CDP-точного клонирования элементов; работает с Claude Code, Claude Desktop, Cursor и другими MCP-клиентами. https://github.com/vibheksoni/stealth-browser-mcp
    - Computer Control MCP — управление мышью, клавиатурой, OCR и desktop automation через MCP. https://github.com/AB498/computer-control-mcp
    - Talk to Figma MCP — интеграция Cursor/Claude Code с Figma для чтения и изменения дизайна напрямую. https://github.com/grab/cursor-talk-to-figma-mcp
- Дизайн
    - Inspo — MCP-сервер дизайн-референсов для coding agents: собирает и тегирует 2 320 страниц с 832 реальных продакшн-сайтов (десктоп + мобильные капчи, трейс палитр, шрифтов, tech, детекция технологии, послойная «аутопсия» страниц), 68 канонических компонентов-референсов с copy-paste JSX и DESIGN.md для каждого сайта; 15 MCP-инструментов (включая `recommend(brief)` и семантический поиск через Together AI embeddings), работает с Claude Code, Codex, Cursor, OpenCode, Zed и др. Ставится `npx inspo-mcp install`. https://github.com/Nutlope/inspo https://inspomcp.dev
- Аппаратное обеспечение
    - HeyPCB MCP — MCP для проектирования печатных плат: AI-агент по описанию на естественном языке генерирует схему, разводку и производственные файлы (fab) как настоящие KiCad-файлы, а также прошивку и корпус; «One prompt. A fully routed PCB, firmware, and enclosure». https://heypcb.ai/mcp https://heypcb.ai
- Память, код и контекст
    - Память и knowledge graph
        - OpenMemory — единый memory layer для Cursor, Claude, Windsurf и других MCP-клиентов. https://github.com/mem0ai/mem0/tree/main/openmemory
        - Memory Server — официальный MCP-сервер для постоянной памяти Claude через локальный knowledge graph: хранит entities, relations и atomic observations, даёт инструменты `create_entities`, `create_relations`, `add_observations`, `read_graph`, `search_nodes`, `open_nodes`, поддерживает запуск через Docker или `npx` и настройку `MEMORY_FILE_PATH` для JSONL-хранилища. https://www.npmjs.com/package/@modelcontextprotocol/server-memory
        - agentmemory — persistent memory/MCP-сервер для AI coding agents: сохраняет контекст через hooks, MCP или REST API, шарит память между Claude Code, Codex CLI, Cursor, Gemini CLI, OpenCode и другими клиентами, использует локальные embeddings и не требует внешней БД. https://github.com/rohitg00/agentmemory
        - Second Brain (second-brain-cloudflare) — единая система памяти «один brain для всех ИИ-инструментов» (self-hosted на бесплатном тире Cloudflare Workers, MCP-compatible, TypeScript, MIT): хранит один раз — повторно вызывает контекст по смыслу (семантический поиск, а не точное совпадение) в Claude, ChatGPT, Cursor, Codex CLI и любом другом MCP-клиенте. Возможности: запоминание предпочтений/идей/данных о проектах, автоматический захват контекста Claude Code/Codex/Cursor, поиск воспоминаний по смыслу, захват из Obsidian/Notion/почты/календарей (через browser extension, CLI, iOS Shortcuts, web-дашборд), классификация, дедупликация, связи, time-aware ранжирование, напоминания с push (PWA); Team Edition — приватные личные слои + общий командный слой памяти в одном Worker; Memory Explorer (просмотр памяти прямо в чате при поддержке MCP Apps у клиента). Всё (память, вектора, креденшелы, ресурсы) лежит в вашем Cloudflare-аккаунте. Есть desktop-приложение для Windows/macOS и API. https://github.com/rahilp/second-brain-cloudflare https://www.thesecondbrain.dev
    - Semantic search и RAG по кодовой базе
        - Claude Context — MCP-плагин/сервер для semantic code search, который подаёт релевантный контекст из большой кодовой базы в Claude Code, Codex CLI, Gemini CLI, Cursor, Cline, Roo Code и другие AI coding agents; хранит индекс в Milvus/Zilliz и помогает не грузить целые директории в контекст модели на каждый запрос. https://github.com/zilliztech/claude-context
        - claude-context-local — 100% локальная альтернатива Claude Context для semantic code search через MCP: использует EmbeddingGemma и FAISS, не требует API-ключей и облачной векторной БД, хранит embeddings и индекс на машине пользователя и даёт privacy-first codebase context для Claude Code. https://github.com/FarhanAliRaza/claude-context-local
        - mcp-vector-search — local-first MCP-сервер и CLI для semantic code search: индексирует кодовую базу в LanceDB, использует AST-aware парсинг для функций и классов, поддерживает 13 языков, file watching и умеет автоматически настраивать интеграцию с Claude Code, Cursor и другими MCP-клиентами. https://github.com/bobmatnyc/mcp-vector-search
        - semantic-search-mcp — локальный MCP-сервер для semantic code search с hybrid retrieval: комбинирует векторный поиск и `FTS5` keyword matching через `RRF`, использует `Tree-sitter` для 165+ языков, уважает `.gitignore`, автоматически индексирует проект при старте и ставит skills/slash-команды для Claude Code. https://github.com/adam-hanna/semantic-search-mcp
        - project-rag — local-first MCP-сервер для semantic code search и git-history RAG: индексирует код, документацию и конфиги, использует `FastEmbed` + `LanceDB/BM25` hybrid search, поддерживает incremental indexing, PDF extraction и инструменты для Claude Code. https://github.com/Brainwires/project-rag
    - Code intelligence, LSP и рефакторинг
        - SocratiCode — open-source codebase context engine/MCP-сервер для AI coding agents: локально индексирует большие репозитории через Qdrant/Ollama, даёт hybrid semantic + BM25 search, AST-aware chunks, dependency graph, symbol-level impact analysis, searchable API/schema/infra artifacts и shared index для нескольких агентов; поддерживает Claude Code, Cursor, VS Code Copilot, Codex CLI, Gemini CLI, OpenCode и другие MCP-хосты. https://github.com/giancarloerra/SocratiCode
        - Serena — MCP toolkit для coding agents с IDE-подобными инструментами: symbol-aware code retrieval, editing, refactoring и memory; работает через LSP backend для 40+ языков или через JetBrains plugin и подключается к Claude Code, Codex, Cursor, VS Code, JetBrains IDEs и другим MCP-клиентам. https://github.com/oraios/serena
        - agent-lsp — MCP-сервер для language intelligence у coding agents: запускает stateful runtime поверх реальных language servers, держит warm index, даёт type-aware navigation, references/implementations, blast-radius analysis, speculative preview/simulation edits, auto-diagnostics и agent workflows; CI-проверяет поддержку 30 языков. https://github.com/blackwell-systems/agent-lsp
- Безопасность
    - HexStrike AI — MCP-фреймворк для пентеста и security automation с 150+ инструментами и автономными агентами. https://github.com/0x4m4/hexstrike-ai
- Разведка, OSINT и глобальные данные
    - World Intelligence MCP — MCP-сервер реального времени для глобальной разведки в 30+ доменов (132 инструмента): финансовые рынки, SEC EDGAR, экономические индикаторы, конфликты/ACLED, военная активность, инфраструктура/подводные кабели, авиация, морской трафик, новости (119 RSS) и GDELT, киберугрозы, стихийные бедствия, космос; данные только из бесплатных публичных API (без платных ключей), с Qdrant vector store для семантического поиска по накопленной разведке, дашбордом оперативного центра, CLI и эскалационным скорингом для пользовательских гео-зон. https://github.com/marc-shade/world-intel-mcp

### Инструменты разработки

- MCP Inspector — официальный инструмент для тестирования и отладки MCP-серверов. https://github.com/modelcontextprotocol/inspector

### Курсы

- Hugging Face MCP Course — официальный курс по MCP с практикой и сертификацией. https://huggingface.co/learn/mcp-course/unit0/introduction
- Model Context Protocol (MCP) Curriculum for Beginners — вводный open-source курс Microsoft с примерами на C#, Java, JavaScript, Rust, Python и TypeScript. https://github.com/microsoft/mcp-for-beginners



### Статьи

- Основное
    - API для LLM: разбираем по пунктам, как устроен и как работает протокол MCP https://habr.com/ru/companies/bitrix/articles/965410/?ysclid=mi30eo9oju538844336
    - Model Context Protocol (MCP) – универсальный протокол для взаимодействия с ИИ, и почему это замечательно https://habr.com/ru/articles/899088/
    - Как работают серверы MCP: компоненты, логика и архитектура https://habr.com/ru/articles/925320/
    - Как обезопасить Spring AI MCP сервер с помощью OAuth2 https://habr.com/ru/companies/spring_aio/articles/901360/
    - Test a Remote MCP Server https://developers.cloudflare.com/agents/guides/test-remote-mcp-server/
- Разборы реализаций
    - MerkleDAG class in claude-context codebase. https://medium.com/@ramunarasinga/merkledag-class-in-claude-context-codebase-001de2eb5cd5
