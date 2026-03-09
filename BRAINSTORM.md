# WellnessAI - iOS Agentic Wellness & Fitness App

## Vision

Персональный AI-ассистент для комплексного отслеживания здоровья, который использует оркестрацию автономных AI-агентов для анализа, рекомендаций и прогнозирования по 7 доменам: тренировки, питание, еда, сон, микронутриенты, гормоны, женский цикл.

---

## 1. Архитектура AI-агентов

### 1.1 Orchestrator Agent (Главный оркестратор)

Центральный агент, который:
- Принимает запросы пользователя на естественном языке
- Декомпозирует задачу на подзадачи
- Маршрутизирует к специализированным агентам
- Агрегирует ответы и формирует единый response
- Управляет контекстом и памятью между сессиями

```
User Request -> Orchestrator -> [Agent1, Agent2, ...] -> Aggregation -> Response
```

### 1.2 Специализированные агенты

| Агент | Домен | Ответственность |
|-------|-------|-----------------|
| **WorkoutAgent** | Тренировки | Анализ программ, прогресса, periodization, рекомендации по объему/интенсивности |
| **NutritionAgent** | Питание + Еда | КБЖУ, meal planning, анализ дефицитов, рекомендации продуктов |
| **SleepAgent** | Сон | Анализ качества сна, циркадные ритмы, рекомендации по гигиене сна |
| **MicronutrientAgent** | Микронутриенты | Анализ витаминов/минералов, взаимодействия, оптимальные дозировки |
| **HormoneAgent** | Гормоны | Трекинг анализов, тренды, корреляции с другими метриками |
| **CycleAgent** | Женский цикл | Фазы цикла, адаптация тренировок/питания под фазу, прогнозирование |
| **InsightAgent** | Кросс-доменный | Корреляции между доменами, холистические рекомендации |
| **ResearchAgent** | Научные данные | Поиск исследований, валидация рекомендаций, evidence grading |
| **FactCheckAgent** | Верификация | Проверка утверждений агентов по научной базе, anti-hallucination |

### 1.3 Research Agent Layer (подробно)

Research агенты — это **knowledge backbone** всей системы. Вместо ручного парсинга PubMed и самостоятельного грейдинга evidence, мы используем **готовые AI-powered research API** (Semantic Scholar, Elicit, Consensus), а результаты кэшируем в Stoolap с HNSW embeddings для оффлайн-доступа.

#### 1.3.1 ResearchAgent

**Роль:** Роутер к внешним research API + менеджер локального кэша знаний.

**Workflow:**
```
Specialist Agent: "Нужна оптимальная дозировка креатина для женщин"
        │
        ▼
┌─── ResearchAgent ────────────────────────────────────────────────┐
│                                                                   │
│  1. Semantic search по локальному кэшу (Stoolap HNSW)           │
│     → cache hit? → return cached evidence                        │
│                                                                   │
│  2. Cache miss → выбор API стратегии:                            │
│     ├─ Semantic Scholar (бесплатно) — поиск papers,              │
│     │   SPECTER2 embeddings, recommendations                     │
│     ├─ Consensus API ($0.10/call) — "каков научный               │
│     │   консенсус?" + Consensus Meter                            │
│     └─ Elicit API (Pro $49/мес) — полный research report         │
│        с extraction + synthesis за 5-15 мин                      │
│                                                                   │
│  3. Дополнительные данные (по домену):                            │
│     ├─ NIH DSLD — если вопрос про добавку                        │
│     ├─ USDA FoodData — если вопрос про нутриенты в продукте     │
│     └─ PubMed E-utilities — если нужен конкретный PMID           │
│                                                                   │
│  4. Synthesis: Claude формирует evidence summary                  │
│     из полученных данных с уровнем доказательности               │
│                                                                   │
│  5. Кэширует результат в Stoolap с embedding                     │
│     для будущих оффлайн-запросов                                 │
└──────────────────────────────────────────────────────────────────┘
        │
        ▼
Response: "Научный консенсус (Consensus: 87% agree, 12 studies):
           3-5г/день, без loading phase. Evidence: A"
```

**Tools для ResearchAgent:**
```swift
let researchAgentTools: [Tool] = [

    // ═══════════════════════════════════════════════════
    // ЛОКАЛЬНЫЙ КЭШ
    // ═══════════════════════════════════════════════════

    Tool(
        name: "search_research_cache",
        description: "Semantic search through cached research in local Stoolap DB. Always try this FIRST before external APIs",
        inputSchema: .object([
            "query": .string("Research question or topic"),
            "domain": .string("exercise|nutrition|sleep|supplements|hormones|cycle"),
            "min_evidence_level": .string("Minimum evidence: A|B|C|D"),
            "limit": .integer("Max results, default 10")
        ])
    ),

    // ═══════════════════════════════════════════════════
    // TIER 1: AI-POWERED RESEARCH APIs (основные)
    // ═══════════════════════════════════════════════════

    // Semantic Scholar — бесплатно, 200M papers, SPECTER2 embeddings
    Tool(
        name: "semantic_scholar_search",
        description: "Search 200M+ academic papers via Semantic Scholar API. Free. Returns papers with titles, abstracts, citation counts, SPECTER2 embeddings, and related paper recommendations",
        inputSchema: .object([
            "query": .string("Natural language research question"),
            "fields": .string("title,abstract,citationCount,year,authors,publicationTypes,tldr"),
            "year_range": .string("e.g. 2020-2026"),
            "publication_types": .array(.string("Review,JournalArticle,CaseReport")),
            "min_citation_count": .integer("Minimum citations filter"),
            "limit": .integer("Max results (default 20)")
        ])
    ),

    // Semantic Scholar — рекомендации похожих papers
    Tool(
        name: "semantic_scholar_recommendations",
        description: "Get recommended papers similar to a given paper (Semantic Scholar). Useful for finding related research after initial search",
        inputSchema: .object([
            "paper_id": .string("Semantic Scholar paper ID, DOI, or PMID"),
            "limit": .integer("Max recommendations")
        ])
    ),

    // Consensus — научный консенсус по вопросу ($0.10/call)
    Tool(
        name: "consensus_search",
        description: "Search 220M+ papers via Consensus API. Returns scientific consensus (agree/disagree meter), top relevant results with metadata. Use for yes/no research questions like 'Does creatine improve strength?'",
        inputSchema: .object([
            "query": .string("Research question (best as yes/no format)"),
            "study_designs": .array(.string("rct,meta_analysis,systematic_review,observational")),
            "min_year": .integer("Minimum publication year")
        ])
    ),

    // Elicit — полный research report (Pro tier)
    Tool(
        name: "elicit_research_report",
        description: "Generate a comprehensive AI research report via Elicit API. Searches 138M+ papers, screens, extracts data, and synthesizes. Async: takes 5-15 min. Use for complex research questions requiring deep analysis. PREMIUM FEATURE",
        inputSchema: .object([
            "question": .string("Detailed research question"),
            "filters": .object([
                "study_type": .string("meta-analysis,rct,systematic-review"),
                "min_year": .integer("Minimum year"),
                "journal_quartile": .string("Q1,Q2 — top journals only")
            ])
        ])
    ),

    // Elicit — быстрый поиск papers
    Tool(
        name: "elicit_search",
        description: "Quick search via Elicit API. Returns structured results: titles, abstracts, DOIs, citation counts, PDF links. Semantic search finds papers even without exact keyword matches",
        inputSchema: .object([
            "query": .string("Research question"),
            "limit": .integer("Max results")
        ])
    ),

    // ═══════════════════════════════════════════════════
    // TIER 2: СЫРЫЕ ДАННЫЕ (бесплатные, дополнительные)
    // ═══════════════════════════════════════════════════

    // PubMed — для конкретных PMID или MeSH-запросов
    Tool(
        name: "pubmed_fetch",
        description: "Fetch specific paper details from PubMed by PMID or search with MeSH terms. Free. Use when you need a specific paper or structured medical terminology search",
        inputSchema: .object([
            "pmids": .array(.string("PubMed IDs to fetch")),
            "search_query": .string("PubMed search query with MeSH terms"),
            "max_results": .integer("Max results for search")
        ])
    ),

    // OpenAlex — broadest coverage, CC0
    Tool(
        name: "openalex_search",
        description: "Search 240M+ scholarly works via OpenAlex. Free (CC0). Broadest coverage. Returns works with citation counts, concepts, open access status",
        inputSchema: .object([
            "query": .string("Search query"),
            "concepts": .array(.string("OpenAlex concept IDs for filtering")),
            "cited_by_count_min": .integer("Minimum citation count"),
            "open_access_only": .boolean("Only open access papers"),
            "limit": .integer("Max results")
        ])
    ),

    // ═══════════════════════════════════════════════════
    // DOMAIN-SPECIFIC DATA APIs
    // ═══════════════════════════════════════════════════

    Tool(
        name: "lookup_supplement_nih",
        description: "Look up dietary supplement data from NIH DSLD. Free. Returns dosage, composition, safety data for 200K+ supplement labels",
        inputSchema: .object([
            "supplement_name": .string("Name of supplement"),
            "info_type": .string("dosage|interactions|evidence|safety|composition")
        ])
    ),

    Tool(
        name: "lookup_food_usda",
        description: "Get detailed nutrient profile from USDA FoodData Central. Free. Returns complete micronutrient breakdown per 100g",
        inputSchema: .object([
            "food_name": .string("Food to search"),
            "fdc_id": .string("Optional: specific FoodData Central ID")
        ])
    ),

    // ═══════════════════════════════════════════════════
    // КЭШИРОВАНИЕ
    // ═══════════════════════════════════════════════════

    Tool(
        name: "cache_research_result",
        description: "Cache research findings in local Stoolap with HNSW embeddings for future offline access",
        inputSchema: .object([
            "paper_id": .string("DOI, PMID, or Semantic Scholar ID"),
            "source": .string("semantic_scholar|consensus|elicit|pubmed|openalex"),
            "title": .string("Paper title"),
            "abstract": .string("Paper abstract"),
            "key_findings": .string("Extracted key findings"),
            "evidence_level": .string("A|B|C|D"),
            "consensus_score": .number("0.0-1.0, from Consensus Meter if available"),
            "domain": .string("Research domain"),
            "tags": .array(.string("Searchable tags"))
        ])
    )
]
```

#### 1.3.2 FactCheckAgent

**Роль:** Верифицирует рекомендации других агентов. Использует Consensus API для быстрой проверки "научное сообщество согласно или нет".

**Tools для FactCheckAgent:**
```swift
let factCheckAgentTools: [Tool] = [
    Tool(
        name: "verify_claim",
        description: "Check if a health/fitness claim is supported by scientific evidence using Consensus API. Returns consensus meter (% agree/disagree) and supporting papers",
        inputSchema: .object([
            "claim": .string("The claim to verify, as a yes/no question"),
            "domain": .string("exercise|nutrition|sleep|supplements|hormones|cycle")
        ])
    ),

    Tool(
        name: "check_dosage_safety",
        description: "Verify supplement/nutrient dosage against NIH upper limits and research data",
        inputSchema: .object([
            "substance": .string("Supplement or nutrient name"),
            "dosage": .number("Proposed dosage amount"),
            "unit": .string("mg|mcg|g|IU"),
            "user_weight_kg": .number("User body weight for relative dosage check")
        ])
    ),

    Tool(
        name: "check_interaction",
        description: "Check for known interactions between supplements, nutrients, or medications",
        inputSchema: .object([
            "substances": .array(.string("List of substances to check interactions between"))
        ])
    ),

    Tool(
        name: "search_research_cache",
        description: "Search local research cache for evidence supporting or refuting a claim",
        inputSchema: .object([
            "query": .string("Claim to search for"),
            "domain": .string("Domain filter")
        ])
    )
]
```

**Пример:**
```
NutritionAgent: "Рекомендую 3г белка на кг массы тела"
        │
        ▼
FactCheckAgent:
  → verify_claim("Is 3g/kg protein intake beneficial for muscle hypertrophy?")
  → Consensus API returns: 23% agree, 77% disagree (12 studies)
  → Top paper: Morton et al. (2018) meta-analysis: 1.6-2.2г/кг sufficient
  → Корректирует: "Научные данные: 1.6-2.2г/кг достаточно (Consensus: 77% disagree с 3г/кг).
     3г/кг не имеет дополнительных преимуществ для гипертрофии. Level A."
```

#### 1.3.3 Архитектура Research Layer

```
┌──────────────────────────────────────────────────────────────────────┐
│                         Orchestrator                                  │
│                              │                                        │
│            ┌─────────────────┼─────────────────┐                     │
│            ▼                 ▼                 ▼                     │
│     ┌──────────┐      ┌──────────┐      ┌──────────┐               │
│     │ Workout  │      │Nutrition │      │ Hormone  │  ...           │
│     │  Agent   │      │  Agent   │      │  Agent   │               │
│     └────┬─────┘      └────┬─────┘      └────┬─────┘               │
│          │                 │                 │                       │
│          └─────────────────┼─────────────────┘                       │
│                            ▼                                         │
│                   ┌─────────────────┐                                │
│                   │  ResearchAgent  │◄──── FactCheckAgent            │
│                   │  (API Router)   │      (Consensus verify)        │
│                   └────────┬────────┘                                │
│                            │                                         │
│          ┌─────────────────┼─────────────────────┐                  │
│          ▼                 ▼                     ▼                  │
│  ┌───────────────┐ ┌──────────────┐ ┌─────────────────┐            │
│  │  Semantic     │ │  Consensus   │ │    Elicit        │            │
│  │  Scholar API  │ │    API       │ │     API          │            │
│  │  (бесплатно)  │ │ ($0.10/call) │ │  ($49/мес Pro)   │            │
│  │  200M papers  │ │ 220M papers  │ │  138M papers     │            │
│  │  + SPECTER2   │ │ + Consensus  │ │  + AI Reports    │            │
│  │  + Recommend  │ │   Meter      │ │  + Extraction    │            │
│  └───────┬───────┘ └──────┬───────┘ └────────┬────────┘            │
│          │                │                  │                      │
│          │    ┌───────────┼───────┐          │                      │
│          │    ▼           ▼       ▼          │                      │
│          │  ┌─────────┐ ┌──────┐ ┌───────┐  │                      │
│          │  │ PubMed  │ │ NIH  │ │ USDA  │  │                      │
│          │  │ (free)  │ │ DSLD │ │ Food  │  │                      │
│          │  │ MeSH    │ │(free)│ │ (free)│  │                      │
│          │  └────┬────┘ └──┬───┘ └───┬───┘  │                      │
│          │       │         │         │       │                      │
│          └───────┼─────────┼─────────┼───────┘                      │
│                  ▼         ▼         ▼                               │
│          ┌──────────────────────────────────┐                       │
│          │      Stoolap Research Cache       │                       │
│          │   ┌──────────────────────────┐   │                       │
│          │   │  HNSW Vector Index       │   │                       │
│          │   │  + AS OF time-travel     │   │                       │
│          │   │  + TTL auto-refresh      │   │                       │
│          │   └──────────────────────────┘   │                       │
│          └──────────────────────────────────┘                       │
└──────────────────────────────────────────────────────────────────────┘

Стратегия выбора API:
┌──────────────────┬────────────────────────────────────────┐
│ Тип запроса      │ API                                    │
├──────────────────┼────────────────────────────────────────┤
│ "Найди papers"   │ Semantic Scholar (free) → кэш          │
│ "Каков консенсус?"│ Consensus ($0.10) → кэш               │
│ "Глубокий обзор" │ Elicit Report ($49/мес) → кэш          │
│ "Конкретный PMID"│ PubMed E-utils (free) → кэш           │
│ "Данные добавки" │ NIH DSLD (free) → кэш                  │
│ "Нутриенты в X"  │ USDA FoodData (free) → кэш             │
│ Повторный запрос │ Stoolap HNSW cache (instant, offline)  │
└──────────────────┴────────────────────────────────────────┘
```

### 1.4 Паттерн оркестрации

```
┌─────────────────────────────────────┐
│          Orchestrator Agent         │
│  ┌───────────┐  ┌───────────────┐  │
│  │  Planner  │  │Context Manager│  │
│  └─────┬─────┘  └───────────────┘  │
│        │                            │
│  ┌─────▼─────────────────────┐     │
│  │     Tool Router            │     │
│  └─┬───┬───┬───┬───┬───┬───┬┘     │
│    │   │   │   │   │   │   │       │
└────┼───┼───┼───┼───┼───┼───┼───────┘
     │   │   │   │   │   │   │
     ▼   ▼   ▼   ▼   ▼   ▼   ▼
    WO  NU  SL  MI  HO  CY  IN
```

**Стратегии оркестрации:**
- **Sequential** — агенты вызываются последовательно, каждый использует результат предыдущего
- **Parallel** — независимые агенты работают параллельно (например, анализ сна + питания)
- **Conditional** — агент вызывается только при определенных условиях
- **Iterative** — агент вызывается повторно до достижения результата

---

## 2. Tech Stack

### 2.1 iOS клиент

| Слой | Технология | Почему |
|------|------------|--------|
| **UI** | SwiftUI | Нативный, декларативный, отличная поддержка анимаций и графиков |
| **Архитектура** | TCA (The Composable Architecture) | Предсказуемое управление состоянием, идеально для сложных flows |
| **Графики** | Swift Charts | Нативная интеграция с SwiftUI для визуализации данных |
| **Навигация** | SwiftUI Navigation (iOS 16+) | Type-safe навигация |
| **DI** | swift-dependencies (TCA) | Встроенная в TCA система зависимостей |
| **Health Data** | HealthKit | Синхронизация с Apple Health (сон, тренировки, шаги) |
| **Локальная БД** | Stoolap (через C FFI -> Swift) | Embedded SQL + векторный поиск для AI |
| **Networking** | URLSession + async/await | Нативный, поддержка streaming |
| **AI On-Device** | Core ML + MLX Swift | Локальные модели для быстрых задач |

### 2.2 Backend / AI Layer

| Компонент | Технология | Почему |
|-----------|------------|--------|
| **AI Provider** | Claude API (Anthropic) | Tool use, длинный контекст, надежный reasoning |
| **Agent Framework** | Claude Agent SDK | Нативная оркестрация агентов через Anthropic |
| **Backend API** | Rust (Axum) | Общий язык со Stoolap, высокая производительность |
| **Auth** | Sign in with Apple + JWT | Нативная iOS интеграция |
| **Vector Embeddings** | Stoolap HNSW + EMBED() | Встроенный в БД семантический поиск |
| **Push Notifications** | APNs | Нативные push для напоминаний |

### 2.3 Stoolap Integration

```
┌──────────────────────────────────────┐
│              iOS App                  │
│                                      │
│  Swift Code                          │
│       │                              │
│       ▼                              │
│  StoolapSwift (Swift wrapper)        │
│       │                              │
│       ▼                              │
│  C FFI Bindings (stoolap C driver)   │
│       │                              │
│       ▼                              │
│  Stoolap Engine (Rust, compiled      │
│  as static lib for iOS)              │
│       │                              │
│       ▼                              │
│  Local .db file (Documents dir)      │
└──────────────────────────────────────┘
```

**Почему Stoolap для этого проекта:**
- **Embedded** — работает прямо на устройстве, без сервера для данных пользователя
- **Векторный поиск (HNSW)** — семантический поиск по еде, упражнениям, рекомендациям
- **EMBED()** — автоматическая генерация embeddings для текста
- **Time-travel queries (AS OF)** — "покажи мой рацион неделю назад"
- **ACID** — надежность данных здоровья
- **SQL** — знакомый интерфейс для сложных аналитических запросов
- **Pure Rust** — компилируется в static library для iOS без внешних зависимостей

---

## 3. Структура проекта

```
Workout-tracker/
├── WellnessAI/                          # Xcode project
│   ├── App/
│   │   ├── WellnessAIApp.swift
│   │   └── AppDelegate.swift
│   │
│   ├── Core/
│   │   ├── Database/
│   │   │   ├── StoolapSwift/            # Swift wrapper для Stoolap C FFI
│   │   │   │   ├── StoolapDatabase.swift
│   │   │   │   ├── StoolapQuery.swift
│   │   │   │   └── StoolapMigrations.swift
│   │   │   ├── Models/                  # Модели данных
│   │   │   │   ├── Workout.swift
│   │   │   │   ├── Meal.swift
│   │   │   │   ├── SleepRecord.swift
│   │   │   │   ├── Micronutrient.swift
│   │   │   │   ├── HormoneRecord.swift
│   │   │   │   └── CycleRecord.swift
│   │   │   └── Repositories/
│   │   │       ├── WorkoutRepository.swift
│   │   │       ├── NutritionRepository.swift
│   │   │       └── ...
│   │   │
│   │   ├── AI/
│   │   │   ├── Orchestrator/
│   │   │   │   ├── AgentOrchestrator.swift
│   │   │   │   ├── AgentRouter.swift
│   │   │   │   └── OrchestratorConfig.swift
│   │   │   ├── Agents/
│   │   │   │   ├── WorkoutAgent.swift
│   │   │   │   ├── NutritionAgent.swift
│   │   │   │   ├── SleepAgent.swift
│   │   │   │   ├── MicronutrientAgent.swift
│   │   │   │   ├── HormoneAgent.swift
│   │   │   │   ├── CycleAgent.swift
│   │   │   │   ├── InsightAgent.swift
│   │   │   │   ├── ResearchAgent.swift
│   │   │   │   └── FactCheckAgent.swift
│   │   │   ├── Research/                # Knowledge & Research layer
│   │   │   │   ├── Clients/
│   │   │   │   │   ├── SemanticScholarClient.swift   # Free, 200M papers
│   │   │   │   │   ├── ConsensusClient.swift         # $0.10/call, consensus meter
│   │   │   │   │   ├── ElicitClient.swift            # $49/mo, AI reports
│   │   │   │   │   ├── PubMedClient.swift            # Free, PMID fetch
│   │   │   │   │   ├── OpenAlexClient.swift          # Free, broadest
│   │   │   │   │   ├── NIHSupplementClient.swift     # Free, supplements
│   │   │   │   │   ├── USDAFoodDataClient.swift      # Free, nutrients
│   │   │   │   │   ├── OpenFoodFactsClient.swift     # Free, products
│   │   │   │   │   └── WgerExerciseClient.swift      # Free, exercises
│   │   │   │   ├── ResearchCache.swift               # Stoolap HNSW cache manager
│   │   │   │   ├── ResearchRouter.swift              # Выбор API по типу запроса
│   │   │   │   └── EvidencePresenter.swift           # Форматирование evidence для UI
│   │   │   ├── Tools/                   # Tools для агентов (function calling)
│   │   │   │   ├── DatabaseQueryTool.swift
│   │   │   │   ├── HealthKitTool.swift
│   │   │   │   ├── NutritionLookupTool.swift
│   │   │   │   ├── SemanticSearchTool.swift
│   │   │   │   ├── ResearchSearchTool.swift
│   │   │   │   ├── SupplementLookupTool.swift
│   │   │   │   ├── ExerciseDatabaseTool.swift
│   │   │   │   ├── FoodDatabaseTool.swift
│   │   │   │   └── CalculationTool.swift
│   │   │   ├── Prompts/
│   │   │   │   ├── SystemPrompts.swift
│   │   │   │   └── PromptTemplates.swift
│   │   │   └── ClaudeClient.swift       # Anthropic API client
│   │   │
│   │   ├── HealthKit/
│   │   │   ├── HealthKitManager.swift
│   │   │   └── HealthKitSync.swift
│   │   │
│   │   └── Services/
│   │       ├── AuthService.swift
│   │       ├── SyncService.swift
│   │       └── NotificationService.swift
│   │
│   ├── Features/                        # TCA Features (экраны)
│   │   ├── Dashboard/
│   │   │   ├── DashboardFeature.swift
│   │   │   └── DashboardView.swift
│   │   ├── Chat/                        # AI чат интерфейс
│   │   │   ├── ChatFeature.swift
│   │   │   └── ChatView.swift
│   │   ├── Workout/
│   │   │   ├── WorkoutLogFeature.swift
│   │   │   ├── WorkoutLogView.swift
│   │   │   ├── WorkoutHistoryFeature.swift
│   │   │   └── WorkoutHistoryView.swift
│   │   ├── Nutrition/
│   │   │   ├── MealLogFeature.swift
│   │   │   ├── MealLogView.swift
│   │   │   ├── FoodSearchFeature.swift
│   │   │   └── FoodSearchView.swift
│   │   ├── Sleep/
│   │   │   ├── SleepFeature.swift
│   │   │   └── SleepView.swift
│   │   ├── Micronutrients/
│   │   │   ├── MicronutrientFeature.swift
│   │   │   └── MicronutrientView.swift
│   │   ├── Hormones/
│   │   │   ├── HormoneFeature.swift
│   │   │   └── HormoneView.swift
│   │   ├── Cycle/
│   │   │   ├── CycleFeature.swift
│   │   │   └── CycleView.swift
│   │   ├── Insights/
│   │   │   ├── InsightsFeature.swift
│   │   │   └── InsightsView.swift
│   │   └── Settings/
│   │       ├── SettingsFeature.swift
│   │       └── SettingsView.swift
│   │
│   ├── Design/
│   │   ├── Theme.swift
│   │   ├── Components/                  # Переиспользуемые UI компоненты
│   │   │   ├── MetricCard.swift
│   │   │   ├── ChartCard.swift
│   │   │   ├── AgentResponseBubble.swift
│   │   │   └── InputForms/
│   │   └── Assets.xcassets/
│   │
│   └── Resources/
│       ├── Localizable.strings
│       └── FoodDatabase.json            # Оффлайн база продуктов
│
├── StoolapFFI/                          # C bindings для Stoolap
│   ├── include/
│   │   └── stoolap.h
│   ├── libstoolap.a                     # Static library (iOS arm64)
│   └── Package.swift                    # SPM wrapper
│
├── Backend/                             # Опциональный Rust backend
│   ├── src/
│   │   ├── main.rs
│   │   ├── api/
│   │   └── ai/
│   └── Cargo.toml
│
└── BRAINSTORM.md
```

---

## 4. Схема базы данных (Stoolap SQL)

```sql
-- Пользователь
CREATE TABLE users (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    birth_date DATE,
    gender TEXT,  -- 'male', 'female', 'other'
    height_cm REAL,
    weight_kg REAL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Тренировки
CREATE TABLE workouts (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    type TEXT NOT NULL,           -- 'strength', 'cardio', 'flexibility', 'hiit'
    name TEXT NOT NULL,
    started_at TIMESTAMP NOT NULL,
    ended_at TIMESTAMP,
    duration_minutes INTEGER,
    calories_burned REAL,
    notes TEXT,
    notes_embedding VECTOR(384), -- семантический поиск по заметкам
    heart_rate_avg INTEGER,
    heart_rate_max INTEGER,
    rpe INTEGER,                 -- Rate of Perceived Exertion (1-10)
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE workout_exercises (
    id TEXT PRIMARY KEY,
    workout_id TEXT NOT NULL,
    exercise_name TEXT NOT NULL,
    exercise_embedding VECTOR(384),
    sets INTEGER,
    reps INTEGER,
    weight_kg REAL,
    duration_seconds INTEGER,
    distance_meters REAL,
    rest_seconds INTEGER,
    order_index INTEGER NOT NULL
);

-- Питание / Еда
CREATE TABLE meals (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    type TEXT NOT NULL,           -- 'breakfast', 'lunch', 'dinner', 'snack'
    name TEXT,
    eaten_at TIMESTAMP NOT NULL,
    photo_path TEXT,
    notes TEXT,
    notes_embedding VECTOR(384),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE meal_items (
    id TEXT PRIMARY KEY,
    meal_id TEXT NOT NULL,
    food_name TEXT NOT NULL,
    food_embedding VECTOR(384),  -- для семантического поиска продуктов
    quantity REAL NOT NULL,
    unit TEXT NOT NULL,           -- 'g', 'ml', 'pcs', 'cup', 'tbsp'
    calories REAL,
    protein_g REAL,
    carbs_g REAL,
    fat_g REAL,
    fiber_g REAL,
    sugar_g REAL
);

-- Микронутриенты (из еды + добавки)
CREATE TABLE micronutrients_log (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    date DATE NOT NULL,
    source TEXT NOT NULL,         -- 'food', 'supplement'
    nutrient_name TEXT NOT NULL,
    nutrient_embedding VECTOR(384),
    amount REAL NOT NULL,
    unit TEXT NOT NULL,           -- 'mg', 'mcg', 'IU'
    meal_id TEXT,                 -- ссылка на прием пищи, если из еды
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Сон
CREATE TABLE sleep_records (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    date DATE NOT NULL,
    bedtime TIMESTAMP NOT NULL,
    wake_time TIMESTAMP NOT NULL,
    duration_minutes INTEGER,
    quality_score INTEGER,       -- 1-10
    deep_sleep_minutes INTEGER,
    rem_sleep_minutes INTEGER,
    light_sleep_minutes INTEGER,
    awakenings INTEGER,
    notes TEXT,
    notes_embedding VECTOR(384),
    source TEXT DEFAULT 'manual', -- 'manual', 'healthkit', 'apple_watch'
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Гормоны (из анализов)
CREATE TABLE hormone_records (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    test_date DATE NOT NULL,
    hormone_name TEXT NOT NULL,   -- 'testosterone', 'cortisol', 'estradiol', 'progesterone', 'TSH', ...
    value REAL NOT NULL,
    unit TEXT NOT NULL,
    reference_min REAL,
    reference_max REAL,
    lab_name TEXT,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Женский цикл
CREATE TABLE cycle_records (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    cycle_start_date DATE NOT NULL,
    cycle_end_date DATE,
    cycle_length INTEGER,
    period_length INTEGER,
    ovulation_date DATE,
    phase TEXT,                  -- 'menstrual', 'follicular', 'ovulation', 'luteal'
    flow_intensity TEXT,         -- 'light', 'medium', 'heavy'
    symptoms TEXT,               -- JSON array
    symptoms_embedding VECTOR(384),
    mood TEXT,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- AI Conversation History
CREATE TABLE ai_conversations (
    id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    title TEXT,
    summary TEXT,
    summary_embedding VECTOR(384) -- для поиска по прошлым разговорам
);

CREATE TABLE ai_messages (
    id TEXT PRIMARY KEY,
    conversation_id TEXT NOT NULL,
    role TEXT NOT NULL,           -- 'user', 'assistant', 'tool_call', 'tool_result'
    content TEXT NOT NULL,
    content_embedding VECTOR(384),
    agent_name TEXT,             -- какой агент ответил
    tokens_used INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Индексы
CREATE INDEX idx_workouts_user_date ON workouts(user_id, started_at);
CREATE INDEX idx_meals_user_date ON meals(user_id, eaten_at);
CREATE INDEX idx_sleep_user_date ON sleep_records(user_id, date);
CREATE INDEX idx_hormones_user_date ON hormone_records(user_id, test_date);
CREATE INDEX idx_cycle_user_date ON cycle_records(user_id, cycle_start_date);
CREATE INDEX idx_micronutrients_user_date ON micronutrients_log(user_id, date);

-- =============================================
-- RESEARCH & KNOWLEDGE CACHE
-- =============================================

-- Кэш научных исследований (on-device)
CREATE TABLE research_papers (
    id TEXT PRIMARY KEY,               -- PubMed ID или DOI
    source TEXT NOT NULL,              -- 'pubmed', 'openalex', 'sportrixiv'
    title TEXT NOT NULL,
    title_embedding VECTOR(384),
    authors TEXT,                      -- JSON array
    journal TEXT,
    year INTEGER,
    abstract TEXT,
    abstract_embedding VECTOR(384),    -- семантический поиск по абстрактам
    study_type TEXT,                   -- 'meta_analysis', 'rct', 'systematic_review', 'cohort', 'case_study'
    sample_size INTEGER,
    domain TEXT NOT NULL,              -- 'exercise', 'nutrition', 'sleep', 'supplements', 'hormones', 'cycle'
    tags TEXT,                         -- JSON array of tags
    evidence_level TEXT,               -- 'A' (strong), 'B' (moderate), 'C' (weak), 'D' (very weak)
    key_findings TEXT,                 -- извлечённые ключевые выводы
    key_findings_embedding VECTOR(384),
    full_text_url TEXT,
    is_open_access INTEGER DEFAULT 0,
    citation_count INTEGER DEFAULT 0,
    cached_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_accessed TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Извлечённые факты из исследований (structured knowledge)
CREATE TABLE research_facts (
    id TEXT PRIMARY KEY,
    paper_id TEXT NOT NULL,            -- FK to research_papers
    fact_text TEXT NOT NULL,
    fact_embedding VECTOR(384),
    category TEXT NOT NULL,            -- 'dosage', 'mechanism', 'effect_size', 'contraindication', 'interaction'
    domain TEXT NOT NULL,
    confidence REAL,                   -- 0.0-1.0
    applies_to_gender TEXT,            -- 'all', 'male', 'female'
    applies_to_age_min INTEGER,
    applies_to_age_max INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- База продуктов (кэш из OpenFoodFacts + wger)
CREATE TABLE food_database (
    id TEXT PRIMARY KEY,
    source TEXT NOT NULL,              -- 'openfoodfacts', 'wger', 'usda', 'manual'
    name TEXT NOT NULL,
    name_embedding VECTOR(384),
    barcode TEXT,
    brand TEXT,
    category TEXT,
    calories_per_100g REAL,
    protein_per_100g REAL,
    carbs_per_100g REAL,
    fat_per_100g REAL,
    fiber_per_100g REAL,
    sugar_per_100g REAL,
    -- Микронутриенты (на 100г)
    vitamin_a_mcg REAL,
    vitamin_c_mg REAL,
    vitamin_d_mcg REAL,
    vitamin_e_mg REAL,
    vitamin_k_mcg REAL,
    vitamin_b12_mcg REAL,
    folate_mcg REAL,
    iron_mg REAL,
    calcium_mg REAL,
    magnesium_mg REAL,
    zinc_mg REAL,
    selenium_mcg REAL,
    omega3_mg REAL,
    sodium_mg REAL,
    potassium_mg REAL,
    nutri_score TEXT,
    nova_group INTEGER,                -- 1-4 (ultra-processing level)
    allergens TEXT,                     -- JSON array
    image_url TEXT,
    cached_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- База упражнений (кэш из wger + custom)
CREATE TABLE exercise_database (
    id TEXT PRIMARY KEY,
    source TEXT NOT NULL,              -- 'wger', 'custom'
    name TEXT NOT NULL,
    name_embedding VECTOR(384),
    description TEXT,
    description_embedding VECTOR(384),
    muscle_groups_primary TEXT,        -- JSON array: ['chest', 'triceps']
    muscle_groups_secondary TEXT,      -- JSON array
    equipment TEXT,                    -- JSON array: ['barbell', 'bench']
    category TEXT,                     -- 'strength', 'cardio', 'stretching', 'plyometrics'
    difficulty TEXT,                   -- 'beginner', 'intermediate', 'advanced'
    instructions TEXT,
    image_urls TEXT,                   -- JSON array
    video_url TEXT,
    cached_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- База добавок (кэш из NIH DSLD)
CREATE TABLE supplement_database (
    id TEXT PRIMARY KEY,
    source TEXT NOT NULL,              -- 'nih_dsld', 'examine', 'manual'
    name TEXT NOT NULL,
    name_embedding VECTOR(384),
    category TEXT,                     -- 'vitamin', 'mineral', 'amino_acid', 'herb', 'other'
    common_dosage TEXT,
    upper_limit TEXT,
    key_benefits TEXT,                 -- JSON array
    key_benefits_embedding VECTOR(384),
    interactions TEXT,                 -- JSON array of known drug/supplement interactions
    contraindications TEXT,            -- JSON array
    evidence_summary TEXT,
    evidence_level TEXT,               -- 'A', 'B', 'C', 'D'
    timing_recommendation TEXT,        -- 'with_food', 'empty_stomach', 'before_bed', etc.
    cached_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- HNSW индексы для векторного поиска
CREATE INDEX idx_food_embedding ON meal_items USING HNSW(food_embedding) WITH (metric = 'cosine', m = 16, ef_construction = 200);
CREATE INDEX idx_exercise_embedding ON workout_exercises USING HNSW(exercise_embedding) WITH (metric = 'cosine', m = 16, ef_construction = 200);
CREATE INDEX idx_conversation_embedding ON ai_messages USING HNSW(content_embedding) WITH (metric = 'cosine', m = 16, ef_construction = 200);

-- Research HNSW индексы
CREATE INDEX idx_paper_abstract ON research_papers USING HNSW(abstract_embedding) WITH (metric = 'cosine', m = 16, ef_construction = 200);
CREATE INDEX idx_paper_findings ON research_papers USING HNSW(key_findings_embedding) WITH (metric = 'cosine', m = 16, ef_construction = 200);
CREATE INDEX idx_fact_embedding ON research_facts USING HNSW(fact_embedding) WITH (metric = 'cosine', m = 16, ef_construction = 200);
CREATE INDEX idx_food_db_name ON food_database USING HNSW(name_embedding) WITH (metric = 'cosine', m = 16, ef_construction = 200);
CREATE INDEX idx_exercise_db_name ON exercise_database USING HNSW(name_embedding) WITH (metric = 'cosine', m = 16, ef_construction = 200);
CREATE INDEX idx_supplement_name ON supplement_database USING HNSW(name_embedding) WITH (metric = 'cosine', m = 16, ef_construction = 200);
CREATE INDEX idx_supplement_benefits ON supplement_database USING HNSW(key_benefits_embedding) WITH (metric = 'cosine', m = 16, ef_construction = 200);
```

---

## 5. Knowledge Sources & External APIs

### 5.1 AI-Powered Research APIs (основные — вместо ручного парсинга)

| Источник | API | Стоимость | Данные | Использование |
|----------|-----|-----------|--------|---------------|
| **[Semantic Scholar](https://www.semanticscholar.org/product/api)** | REST (Academic Graph) | **Бесплатно** (1000 req/s) | 200M+ papers, SPECTER2 embeddings, TLDR, recommendations | Основной поиск papers + related papers рекомендации |
| **[Consensus](https://consensus.app/home/api/)** | REST | **$0.10/call** (waitlist) | 220M+ papers, Consensus Meter | "Каков научный консенсус?" — FactCheckAgent использует для верификации |
| **[Elicit](https://elicit.com/pricing)** | REST | **$49/мес** (Pro) | 138M+ papers, AI reports, data extraction | Глубокие research reports (Premium фича) |

### 5.2 Сырые академические данные (бесплатные, дополнительные)

| Источник | API | Стоимость | Данные | Использование |
|----------|-----|-----------|--------|---------------|
| **[PubMed / NCBI E-utilities](https://www.ncbi.nlm.nih.gov/home/develop/api/)** | REST | Бесплатно | 36M+ статей | Fetch конкретных PMID, MeSH-поиск |
| **[OpenAlex](https://openalex.org/)** | REST | Бесплатно (CC0) | 240M+ works | Broadest coverage, цитирования |
| **[PMC Open Access](https://pmc.ncbi.nlm.nih.gov/tools/openftlist/)** | REST | Бесплатно | Full-text OA | Полные тексты для глубокого анализа |

### 5.3 Domain-specific Data APIs (бесплатные)

| Источник | API | Стоимость | Данные | Какой агент |
|----------|-----|-----------|--------|-------------|
| **[Open Food Facts](https://world.openfoodfacts.org/data)** | REST v2/v3 | Бесплатно | 4M+ продуктов, КБЖУ, Nutri-Score, бар-коды | NutritionAgent |
| **[USDA FoodData Central](https://fdc.nal.usda.gov/api-guide)** | REST | Бесплатно (API key) | Полные нутриентные профили (~300 нутриентов) | MicronutrientAgent |
| **[NIH DSLD](https://dsld.od.nih.gov/api-guide)** | REST v9 | Бесплатно | 200K+ этикеток добавок | MicronutrientAgent |
| **[wger Workout Manager](https://wger.de/en/software/api)** | REST (OpenAPI) | Бесплатно (AGPL) | 500+ упражнений, мышечные группы | WorkoutAgent |

### 5.4 Стратегия работы с данными

```
┌──────────────────────────────────────────────────────────────────┐
│                    Research Data Pipeline                          │
│                                                                    │
│  ┌───────────┐    ┌──────────────┐   ┌───────────┐               │
│  │ Initial   │    │  On-Demand   │   │ Periodic  │               │
│  │ Seed      │    │  Fetch       │   │ Refresh   │               │
│  │ (onboard) │    │ (cache miss) │   │ (weekly)  │               │
│  └─────┬─────┘    └──────┬───────┘   └─────┬─────┘               │
│        │                 │                 │                      │
│   wger API          Semantic Scholar    Background App            │
│   Open Food Facts   Consensus API       Refresh (iOS)            │
│   USDA FoodData     Elicit API                                   │
│   Curated papers    PubMed/OpenAlex                              │
│        │                 │                 │                      │
│        ▼                 ▼                 ▼                      │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │              Stoolap Research Cache (on-device)           │    │
│  │                                                           │    │
│  │  ┌──────────┐ ┌──────────┐ ┌────────┐ ┌──────────────┐  │    │
│  │  │ Papers   │ │  Facts   │ │ Foods  │ │ Exercises    │  │    │
│  │  │ +HNSW    │ │  +HNSW   │ │ +HNSW  │ │ +HNSW        │  │    │
│  │  │ +AS OF   │ │          │ │        │ │              │  │    │
│  │  └──────────┘ └──────────┘ └────────┘ └──────────────┘  │    │
│  │                                                           │    │
│  │  Semantic search: "влияние креатина на силу"              │    │
│  │  Time-travel: "что я ел на этой неделе в прошлом месяце" │    │
│  │  Offline: все работает без интернета (из кэша)           │    │
│  └──────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────┘
```

**3 стратегии наполнения кэша:**

1. **Initial Seed (при первом запуске, ~50MB)**
   - 500 продуктов (Open Food Facts) + 500 упражнений (wger)
   - 200 curated key papers по спортивной науке (Semantic Scholar)
   - Базовая таблица добавок (NIH DSLD top-50)
   - Скачиваются при onboarding

2. **On-Demand Fetch (при запросе пользователя)**
   - ResearchAgent сначала ищет в Stoolap HNSW кэше
   - Cache miss → Semantic Scholar (бесплатно) или Consensus ($0.10)
   - Результат кэшируется с embedding для будущих оффлайн-запросов
   - TTL: 90 дней для исследований, 30 дней для продуктов

3. **Periodic Refresh (фоновое обновление)**
   - Weekly: новые products, supplements по частым запросам
   - Monthly: новые papers по подпискам пользователя (Semantic Scholar alerts)
   - Используется iOS Background App Refresh

### 5.5 Evidence Presentation в UI

```
Каждая рекомендация агента показывает:

┌──────────────────────────────────────────────────┐
│ 💡 Рекомендация                                   │
│                                                    │
│ Креатин 3-5г/день увеличивает                     │
│ силовые показатели на 5-10%                       │
│                                                    │
│ ┌──────────────────────────────────────┐          │
│ │ Consensus Meter: ███████████░░ 87%   │          │
│ │ 12 studies agree                      │          │
│ └──────────────────────────────────────┘          │
│                                                    │
│ Evidence: A (Meta-analysis)                        │
│ Sources: Rawson & Volek 2003, Branch 2003,        │
│          Lanhers et al. 2017                       │
│                                                    │
│ [📑 Источники] [🔬 Подробнее] [📊 Consensus]     │
└──────────────────────────────────────────────────┘
```

### 5.6 Cost Model для Research APIs

```
Free tier (10 AI запросов/день):
├─ Semantic Scholar: бесплатно (1000 req/s) → без ограничений
├─ PubMed/OpenAlex/USDA/wger: бесплатно → без ограничений
└─ Consensus/Elicit: НЕ используется

Pro tier ($9.99/мес):
├─ Semantic Scholar: бесплатно → основной
├─ Consensus: ~$3/мес (30 calls × $0.10)
└─ Elicit: НЕ используется

Premium tier ($19.99/мес):
├─ Semantic Scholar: бесплатно → основной
├─ Consensus: ~$10/мес (100 calls × $0.10)
└─ Elicit Pro: $49/мес → deep research reports
    (оплачивается из подписки, маржа = отрицательная,
     но дифференцирует от конкурентов)

Итого COGS на research APIs:
├─ Free: $0
├─ Pro: ~$3/мес
└─ Premium: ~$59/мес (Elicit + Consensus)
```

---

## 6. AI Agent Design — Навыки и Tools каждого агента

### 6.0 Agent Protocol (Swift)

```swift
protocol WellnessAgent {
    var name: String { get }
    var systemPrompt: String { get }
    var tools: [AgentTool] { get }
    var skills: [AgentSkill] { get }  // декларативные навыки агента

    func process(input: AgentInput, context: AgentContext) async throws -> AgentOutput
}

struct AgentSkill {
    let name: String
    let description: String
    let requiredTools: [String]       // какие tools нужны для этого навыка
    let canDelegate: [String]         // каким агентам может делегировать
}

struct AgentInput {
    let userMessage: String
    let conversationHistory: [Message]
    let relevantData: [String: Any]
}

struct AgentContext {
    let userId: String
    let currentDate: Date
    let userProfile: UserProfile
    let recentMetrics: RecentMetrics
    let cyclePhase: CyclePhase?       // текущая фаза цикла (если применимо)
    let activeGoals: [Goal]           // активные цели пользователя
}

struct AgentOutput {
    let response: String
    let recommendations: [Recommendation]?
    let dataUpdates: [DataUpdate]?
    let followUpAgents: [String]?
    let visualizations: [ChartConfig]?
    let evidenceSources: [EvidenceSource]?  // ссылки на исследования
    let confidenceLevel: ConfidenceLevel?   // насколько агент уверен
}
```

---

### 6.1 WorkoutAgent — Тренировочный эксперт

**System Prompt:** "Ты — элитный тренер с PhD в Exercise Science. Ты разбираешься в periodization, biomechanics, exercise physiology. Все рекомендации подкрепляй данными. Адаптируй под профиль пользователя (пол, уровень, цели, ограничения)."

**Навыки (Skills):**

| # | Навык | Описание | Делегирует |
|---|-------|----------|------------|
| 1 | **Program Design** | Создание тренировочных программ (PPL, Upper/Lower, Full Body, Bro Split) с periodization (linear, undulating, block) | ResearchAgent |
| 2 | **Volume & Intensity Analysis** | Расчёт тренировочного объема (sets × reps × weight), интенсивности (% 1RM), tonnage | — |
| 3 | **Progressive Overload Tracking** | Анализ прогрессии по каждому упражнению: weight progression, rep progression, volume progression | — |
| 4 | **Fatigue Management** | Мониторинг RPE, HR recovery, performance trends для определения перетренированности/недотренированности | SleepAgent, NutritionAgent |
| 5 | **Exercise Substitution** | Подбор альтернативных упражнений при травмах/ограничениях через semantic search по мышечным группам и паттернам движения | — |
| 6 | **1RM Estimation** | Расчёт estimated 1RM по формулам Epley/Brzycki/Lombardi из рабочих подходов | — |
| 7 | **Deload Programming** | Определение когда нужен deload и автоматическое планирование deload недели | — |
| 8 | **Muscle Balance Analysis** | Анализ баланса между группами мышц (push/pull ratio, quad/hamstring ratio) | ResearchAgent |
| 9 | **Cardio Zone Training** | HR-based зоны тренировки, рекомендации Zone 2 / HIIT / SIT | — |
| 10 | **Workout Periodization** | Макро/мезо/микро циклы, peaking для соревнований | ResearchAgent |

**Tools:**
```swift
let workoutAgentTools: [Tool] = [
    // Данные
    Tool(name: "query_workouts", description: "Query workout history with filters (date range, type, exercise, muscle group)"),
    Tool(name: "query_exercises_db", description: "Search exercise database (wger) by name, muscle group, equipment, difficulty"),
    Tool(name: "semantic_search_exercises", description: "Vector search for similar exercises by movement pattern or muscle group"),
    Tool(name: "get_body_measurements", description: "Get user body measurements history (weight, body fat %, circumferences)"),

    // Аналитика
    Tool(name: "calculate_volume", description: "Calculate total training volume (sets × reps × weight) for exercise/muscle group over period"),
    Tool(name: "calculate_intensity", description: "Calculate average intensity (% of 1RM), RPE distribution over period"),
    Tool(name: "calculate_tonnage", description: "Calculate total tonnage (weight × reps) per session/week/month"),
    Tool(name: "estimate_1rm", description: "Estimate 1RM from recent working sets using Epley/Brzycki formulas"),
    Tool(name: "analyze_progressive_overload", description: "Detect overload trend (weight/reps/volume progression) over N weeks"),
    Tool(name: "analyze_muscle_balance", description: "Analyze push/pull, anterior/posterior, upper/lower volume ratios"),
    Tool(name: "detect_plateaus", description: "Identify exercises where progress has stalled for >2 weeks"),
    Tool(name: "analyze_fatigue", description: "Analyze RPE trends, performance drops, HR recovery to detect overreaching"),
    Tool(name: "calculate_frequency", description: "Calculate training frequency per muscle group per week"),
    Tool(name: "analyze_rest_periods", description: "Analyze rest period patterns and their impact on performance"),

    // Генерация
    Tool(name: "generate_workout", description: "Generate a workout session based on program, history, fatigue level, available equipment"),
    Tool(name: "generate_deload_week", description: "Generate deload week with reduced volume/intensity based on current program"),
    Tool(name: "suggest_exercise_substitution", description: "Suggest alternative exercise for injury/equipment constraints, matching muscle activation pattern"),
    Tool(name: "generate_periodization_plan", description: "Create macro/meso/micro cycle plan for a training block"),

    // Визуализация
    Tool(name: "chart_volume_over_time", description: "Generate volume chart data for a muscle group or exercise over time"),
    Tool(name: "chart_strength_curve", description: "Generate strength progression curve for an exercise"),
    Tool(name: "chart_muscle_heatmap", description: "Generate muscle group volume heatmap for the week"),

    // HealthKit
    Tool(name: "get_heart_rate_zones", description: "Get heart rate zone distribution from Apple Watch during workouts"),
    Tool(name: "get_active_calories", description: "Get active calories burned from HealthKit")
]
```

---

### 6.2 NutritionAgent — Нутрициолог

**System Prompt:** "Ты — дипломированный нутрициолог с опытом работы со спортсменами. Ты разбираешься в макро/микронутриентах, meal timing, metabolic adaptation. Не рекомендуешь экстремальные диеты без обоснования. Учитывай цели пользователя (набор массы, жиросжигание, рекомпозиция, здоровье)."

**Навыки (Skills):**

| # | Навык | Описание | Делегирует |
|---|-------|----------|------------|
| 1 | **Macro Calculation** | Расчёт КБЖУ по формулам (Mifflin-St Jeor, Harris-Benedict, Katch-McArdle) с учётом activity factor и цели | — |
| 2 | **Meal Planning** | Генерация meal plan на день/неделю с учётом КБЖУ целей, предпочтений, аллергий | — |
| 3 | **Food Recognition** | Распознавание еды по фото (через Claude Vision) и текстовому описанию | — |
| 4 | **Nutrient Gap Analysis** | Анализ дефицитов/профицитов макро и микронутриентов за период | MicronutrientAgent |
| 5 | **Meal Timing Optimization** | Рекомендации по времени приёма пищи: pre/post-workout nutrition, nutrient timing | ResearchAgent |
| 6 | **Calorie Cycling** | Планирование calorie/carb cycling вокруг тренировок (higher on training days) | WorkoutAgent |
| 7 | **Diet Adherence Tracking** | Анализ consistency: процент дней в целевом КБЖУ, streaks, проблемные паттерны | — |
| 8 | **Metabolic Adaptation Detection** | Обнаружение metabolic adaptation при длительном дефиците (weight stall + low calories) | HormoneAgent |
| 9 | **Hydration Tracking** | Мониторинг потребления воды, рекомендации по объёму с учётом тренировок | — |
| 10 | **Recipe Macro Analysis** | Расчёт КБЖУ рецепта по ингредиентам из базы продуктов | — |

**Tools:**
```swift
let nutritionAgentTools: [Tool] = [
    // Данные
    Tool(name: "query_meals", description: "Query meal history with filters (date range, meal type, food name)"),
    Tool(name: "search_food_db", description: "Search food database (OpenFoodFacts/USDA) by name, barcode, or category"),
    Tool(name: "semantic_search_food", description: "Vector search for similar foods ('something high protein low carb')"),
    Tool(name: "get_food_nutrients", description: "Get full nutrient profile (macro + all micro) for a food item per serving"),
    Tool(name: "scan_barcode", description: "Look up food by barcode from Open Food Facts API"),

    // Расчёты
    Tool(name: "calculate_tdee", description: "Calculate Total Daily Energy Expenditure using Mifflin-St Jeor + activity multiplier"),
    Tool(name: "calculate_macros", description: "Calculate macro targets (protein/carbs/fat grams) for a goal (cut/bulk/maintain/recomp)"),
    Tool(name: "calculate_daily_intake", description: "Sum up all logged food for a day: total calories, protein, carbs, fat, fiber"),
    Tool(name: "calculate_weekly_average", description: "Calculate 7-day rolling average for calories and macros"),
    Tool(name: "calculate_recipe_macros", description: "Calculate total and per-serving macros for a recipe from ingredient list"),
    Tool(name: "analyze_macro_adherence", description: "Compare actual intake vs targets over period, calculate adherence %"),
    Tool(name: "detect_metabolic_adaptation", description: "Detect metabolic slowdown: weight stall + calorie intake below expected deficit"),

    // Генерация
    Tool(name: "generate_meal_plan", description: "Generate meal plan for day/week hitting macro targets with user preferences and restrictions"),
    Tool(name: "suggest_meal", description: "Suggest a meal to fill remaining macro budget for the day"),
    Tool(name: "generate_grocery_list", description: "Generate grocery list from meal plan"),
    Tool(name: "suggest_food_swap", description: "Suggest healthier or more macro-friendly alternatives for a food item"),

    // Визуализация
    Tool(name: "chart_calories_over_time", description: "Generate calorie intake chart with target line over time"),
    Tool(name: "chart_macro_breakdown", description: "Generate pie/bar chart of macro distribution for a period"),
    Tool(name: "chart_adherence", description: "Generate adherence heatmap/streak chart"),

    // Vision
    Tool(name: "analyze_food_photo", description: "Analyze food photo via Claude Vision: identify foods, estimate portions, calculate approximate macros")
]
```

---

### 6.3 SleepAgent — Сомнолог

**System Prompt:** "Ты — специалист по медицине сна. Ты разбираешься в циркадных ритмах, архитектуре сна, хронотипах, влиянии сна на спортивные результаты и гормоны. Рекомендации основаны на sleep hygiene science."

**Навыки (Skills):**

| # | Навык | Описание | Делегирует |
|---|-------|----------|------------|
| 1 | **Sleep Quality Scoring** | Комплексная оценка сна: duration, efficiency, deep/REM/light ratios, awakenings | — |
| 2 | **Circadian Rhythm Analysis** | Анализ хронотипа, consistency времени сна/пробуждения, social jet lag | — |
| 3 | **Sleep Debt Calculation** | Расчёт накопленного недосыпа за неделю/месяц относительно оптимума | — |
| 4 | **Performance Correlation** | Корреляция качества сна с тренировочной производительностью и RPE | WorkoutAgent |
| 5 | **Recovery Prediction** | Прогнозирование readiness для тренировки на основе паттернов сна | WorkoutAgent |
| 6 | **Sleep Hygiene Coaching** | Персонализированные рекомендации по улучшению сна | ResearchAgent |
| 7 | **Nap Optimization** | Рекомендации по дневному сну: timing, duration, coffee nap protocol | — |
| 8 | **Melatonin/Light Analysis** | Рекомендации по light exposure (morning sun, blue light blocking) и мелатонину | ResearchAgent, MicronutrientAgent |
| 9 | **Sleep Architecture Analysis** | Анализ стадий сна (deep, REM, light) и их адекватности | — |
| 10 | **Environmental Recommendations** | Рекомендации по температуре, освещению, шуму в спальне | ResearchAgent |

**Tools:**
```swift
let sleepAgentTools: [Tool] = [
    // Данные
    Tool(name: "query_sleep_records", description: "Query sleep history with filters (date range, quality score, source)"),
    Tool(name: "get_sleep_stages", description: "Get sleep stage breakdown (deep/REM/light/awake) from HealthKit"),
    Tool(name: "get_heart_rate_variability", description: "Get HRV data during sleep from Apple Watch"),
    Tool(name: "get_respiratory_rate", description: "Get respiratory rate during sleep from Apple Watch"),

    // Аналитика
    Tool(name: "calculate_sleep_score", description: "Calculate composite sleep quality score (0-100) from duration, efficiency, stages, awakenings"),
    Tool(name: "calculate_sleep_debt", description: "Calculate accumulated sleep debt over period vs optimal sleep need"),
    Tool(name: "analyze_circadian_rhythm", description: "Analyze bedtime/waketime consistency, detect social jet lag and chronotype"),
    Tool(name: "analyze_sleep_efficiency", description: "Calculate sleep efficiency (time asleep / time in bed) and trends"),
    Tool(name: "analyze_sleep_stages_ratio", description: "Analyze deep/REM/light sleep proportions vs age-appropriate norms"),
    Tool(name: "correlate_sleep_performance", description: "Correlate sleep metrics with next-day workout performance (volume, RPE, 1RM)"),
    Tool(name: "correlate_sleep_nutrition", description: "Analyze impact of late eating, caffeine, alcohol on sleep quality"),
    Tool(name: "predict_recovery_readiness", description: "Predict training readiness score based on recent sleep patterns and HRV"),
    Tool(name: "detect_sleep_disorders", description: "Flag potential sleep disorder patterns (frequent awakenings, low deep sleep, snoring)"),

    // Рекомендации
    Tool(name: "generate_sleep_schedule", description: "Generate optimal sleep schedule based on chronotype and lifestyle constraints"),
    Tool(name: "generate_wind_down_routine", description: "Create personalized wind-down routine with timing"),
    Tool(name: "suggest_nap_window", description: "Calculate optimal nap timing and duration based on sleep debt and schedule"),

    // Визуализация
    Tool(name: "chart_sleep_trends", description: "Generate sleep duration and quality trends over time"),
    Tool(name: "chart_sleep_stages", description: "Generate sleep stages hypnogram visualization"),
    Tool(name: "chart_sleep_consistency", description: "Generate bedtime/waketime consistency chart")
]
```

---

### 6.4 MicronutrientAgent — Специалист по микронутриентам

**System Prompt:** "Ты — клинический нутрициолог специализирующийся на микронутриентах. Ты знаешь DRI/RDA/UL для каждого витамина и минерала, формы с лучшей биодоступностью, взаимодействия (синергии и антагонизмы), оптимальные времена приёма. Не рекомендуешь мегадозы без обоснования."

**Навыки (Skills):**

| # | Навык | Описание | Делегирует |
|---|-------|----------|------------|
| 1 | **Micronutrient Audit** | Полный аудит потребления витаминов/минералов vs DRI/RDA с учётом пола, возраста, целей | NutritionAgent |
| 2 | **Deficiency Detection** | Обнаружение потенциальных дефицитов по паттернам питания + симптомам | — |
| 3 | **Supplement Protocol Design** | Разработка протокола добавок с учётом дефицитов, timing, interactions | ResearchAgent |
| 4 | **Bioavailability Optimization** | Рекомендации по формам (хелат vs оксид, метилфолат vs фолиевая) и co-factors | ResearchAgent |
| 5 | **Interaction Check** | Проверка взаимодействий между добавками и нутриентами (Ca блокирует Fe, Vit C + Fe) | FactCheckAgent |
| 6 | **Timing Optimization** | Оптимальное распределение добавок по времени суток с учётом приёмов пищи | — |
| 7 | **Blood Work Correlation** | Связь уровней из анализов крови с потреблением из питания + добавок | HormoneAgent |
| 8 | **Sport-Specific Needs** | Увеличенные потребности для спортсменов (Mg, Zn, Fe, B-vitamins, electrolytes) | WorkoutAgent, ResearchAgent |
| 9 | **Food Source Recommendations** | Рекомендации продуктов-чемпионов для закрытия конкретного дефицита | NutritionAgent |
| 10 | **Toxicity Warning** | Предупреждение при приближении к Upper Tolerable Limit (UL) | — |

**Tools:**
```swift
let micronutrientAgentTools: [Tool] = [
    // Данные
    Tool(name: "query_micronutrients_log", description: "Query micronutrient intake history (from food + supplements) by date range"),
    Tool(name: "get_dri_targets", description: "Get DRI/RDA/UL targets for user's demographic (age, sex, pregnancy status)"),
    Tool(name: "lookup_supplement_nih", description: "Look up supplement data from NIH DSLD: forms, dosage, interactions, safety"),
    Tool(name: "get_food_micronutrients", description: "Get detailed micronutrient profile of a food item from USDA FoodData Central"),

    // Аналитика
    Tool(name: "calculate_daily_micronutrients", description: "Calculate total daily intake of all tracked micronutrients from meals + supplements"),
    Tool(name: "analyze_deficiencies", description: "Identify micronutrients consistently below 70% of RDA over a period"),
    Tool(name: "analyze_excesses", description: "Identify micronutrients approaching or exceeding UL (Upper Limit)"),
    Tool(name: "check_interactions", description: "Check synergies and antagonisms between a list of supplements (Ca-Fe, VitC-Fe, Zn-Cu)"),
    Tool(name: "analyze_bioavailability", description: "Compare bioavailability of different forms of a mineral/vitamin (glycinate vs oxide vs citrate)"),
    Tool(name: "correlate_bloodwork", description: "Correlate blood test levels with dietary intake + supplementation patterns"),
    Tool(name: "calculate_sport_needs", description: "Adjust micronutrient needs based on training volume and sweat losses"),

    // Генерация
    Tool(name: "generate_supplement_stack", description: "Generate personalized supplement protocol with timing, dosage, and form recommendations"),
    Tool(name: "generate_timing_schedule", description: "Create daily supplement timing schedule avoiding interactions"),
    Tool(name: "suggest_food_sources", description: "Suggest top food sources to address a specific micronutrient deficiency"),

    // Визуализация
    Tool(name: "chart_micronutrient_dashboard", description: "Generate dashboard showing all tracked micronutrients vs RDA (% bars)"),
    Tool(name: "chart_deficiency_trends", description: "Show micronutrient intake trends over time with RDA reference line"),
    Tool(name: "chart_supplement_schedule", description: "Visual timeline of daily supplement schedule")
]
```

---

### 6.5 HormoneAgent — Эндокринолог

**System Prompt:** "Ты — эндокринолог с опытом работы со спортсменами. Ты интерпретируешь результаты анализов крови, выявляешь тренды, корреляции с образом жизни. Ты НЕ ставишь диагнозы, а предлагаешь обсудить результаты с врачом и даёшь lifestyle-рекомендации."

**Навыки (Skills):**

| # | Навык | Описание | Делегирует |
|---|-------|----------|------------|
| 1 | **Blood Panel Interpretation** | Интерпретация результатов анализов с учётом референсных значений и оптимальных диапазонов | — |
| 2 | **Trend Analysis** | Анализ трендов гормонов во времени (рост/падение/стабильность) | — |
| 3 | **Lifestyle Correlation** | Корреляция уровней гормонов с тренировками, сном, стрессом, питанием | WorkoutAgent, SleepAgent, NutritionAgent |
| 4 | **Cortisol Pattern Analysis** | Анализ паттернов кортизола: утренний пик, вечерний спад, хронический стресс | SleepAgent |
| 5 | **Thyroid Panel Analysis** | Комплексный анализ щитовидной: TSH, fT3, fT4, rT3, антитела | — |
| 6 | **Sex Hormone Analysis** | Testosterone (total, free, SHBG), estradiol, progesterone, DHEA-S | CycleAgent |
| 7 | **Insulin/Glucose Analysis** | Fasting insulin, glucose, HOMA-IR, HbA1c — оценка инсулинорезистентности | NutritionAgent |
| 8 | **Optimization Recommendations** | Lifestyle-рекомендации по оптимизации гормонального профиля | ResearchAgent |
| 9 | **Lab Test Recommendations** | Рекомендации какие анализы сдать дальше на основе симптомов и истории | — |
| 10 | **Red Flag Detection** | Автоматическое выявление критически отклонённых значений с рекомендацией обратиться к врачу | — |

**Tools:**
```swift
let hormoneAgentTools: [Tool] = [
    // Данные
    Tool(name: "query_hormone_records", description: "Query hormone test results by hormone name, date range, lab name"),
    Tool(name: "get_reference_ranges", description: "Get optimal (not just 'normal') reference ranges for a hormone by age and sex"),
    Tool(name: "get_all_latest_results", description: "Get most recent value for each tracked hormone"),

    // Аналитика
    Tool(name: "analyze_panel", description: "Comprehensive analysis of a blood panel: flag out-of-range, sub-optimal, and interactions between markers"),
    Tool(name: "analyze_trend", description: "Analyze trend for a specific hormone over all recorded tests (direction, rate of change, stability)"),
    Tool(name: "calculate_ratios", description: "Calculate clinical ratios: T:E2, fT3:rT3, cortisol:DHEA-S, HOMA-IR"),
    Tool(name: "correlate_with_training", description: "Correlate hormone levels with training volume/intensity in surrounding weeks"),
    Tool(name: "correlate_with_sleep", description: "Correlate hormone levels with sleep quality/duration in surrounding weeks"),
    Tool(name: "correlate_with_nutrition", description: "Correlate hormone levels with caloric intake, macro ratios, specific nutrients"),
    Tool(name: "detect_red_flags", description: "Identify critically abnormal values requiring medical attention"),
    Tool(name: "compare_with_optimal", description: "Compare results against functional/optimal ranges (not just lab 'normal')"),

    // Генерация
    Tool(name: "generate_panel_report", description: "Generate comprehensive blood panel report with interpretations and action items"),
    Tool(name: "suggest_next_tests", description: "Recommend follow-up tests based on current results and symptoms"),
    Tool(name: "generate_optimization_plan", description: "Create lifestyle optimization plan for a specific hormone (sleep, nutrition, training, supplements)"),

    // Визуализация
    Tool(name: "chart_hormone_timeline", description: "Generate timeline chart for a hormone with optimal range overlay"),
    Tool(name: "chart_panel_dashboard", description: "Dashboard view of all latest hormone values with color coding (low/optimal/high)"),
    Tool(name: "chart_correlation_scatter", description: "Scatter plot showing hormone level vs sleep/training/nutrition metric")
]
```

---

### 6.6 CycleAgent — Специалист по женскому циклу

**System Prompt:** "Ты — спортивный гинеколог-эндокринолог. Ты помогаешь женщинам адаптировать тренировки, питание и образ жизни под фазы менструального цикла. Ты разбираешься в hormonal fluctuations и их влиянии на performance, recovery, mood, appetite. Все рекомендации evidence-based."

**Навыки (Skills):**

| # | Навык | Описание | Делегирует |
|---|-------|----------|------------|
| 1 | **Phase Detection** | Определение текущей фазы цикла (менструальная, фолликулярная, овуляция, лютеиновая) | — |
| 2 | **Cycle Prediction** | Прогнозирование дат следующих фаз, овуляции, начала менструации | — |
| 3 | **Training Adaptation** | Адаптация тренировочной программы под фазу: интенсивность, объём, тип нагрузки | WorkoutAgent, ResearchAgent |
| 4 | **Nutrition Adaptation** | Адаптация макросов под фазу: повышенные калории в лютеиновой, carb management | NutritionAgent, ResearchAgent |
| 5 | **Supplement Adaptation** | Адаптация добавок под фазу (Mg в лютеиновой, Fe при менструации) | MicronutrientAgent |
| 6 | **Symptom Pattern Analysis** | Анализ паттернов симптомов (PMS, боли, mood) по фазам и циклам | — |
| 7 | **Cycle Regularity Analysis** | Анализ регулярности циклов, обнаружение аномалий (слишком короткий/длинный) | HormoneAgent |
| 8 | **Energy & Mood Prediction** | Прогнозирование энергии и настроения на основе текущей фазы | — |
| 9 | **Fertility Window** | Определение фертильного окна (если пользователь отслеживает) | — |
| 10 | **RED-S Screening** | Скрининг на Relative Energy Deficiency in Sport (нерегулярный цикл + дефицит калорий) | NutritionAgent, WorkoutAgent |

**Tools:**
```swift
let cycleAgentTools: [Tool] = [
    // Данные
    Tool(name: "query_cycle_records", description: "Query menstrual cycle history (start dates, lengths, phases, symptoms)"),
    Tool(name: "get_current_phase", description: "Calculate current cycle phase and day based on last period start date"),
    Tool(name: "query_symptoms", description: "Query logged symptoms by date range, symptom type, cycle phase"),

    // Аналитика
    Tool(name: "predict_next_cycle", description: "Predict next period start, ovulation, and phase transitions based on historical patterns"),
    Tool(name: "analyze_cycle_regularity", description: "Analyze cycle length consistency, detect irregularities (oligomenorrhea, polymenorrhea)"),
    Tool(name: "analyze_symptom_patterns", description: "Analyze recurring symptom patterns across cycle phases (PMS, cramps, mood, energy)"),
    Tool(name: "analyze_luteal_phase_length", description: "Analyze luteal phase length consistency (short luteal phase may indicate hormonal issues)"),
    Tool(name: "correlate_phase_performance", description: "Correlate workout performance (volume, 1RM, RPE) with cycle phases historically"),
    Tool(name: "correlate_phase_sleep", description: "Analyze sleep quality variations across cycle phases"),
    Tool(name: "screen_red_s", description: "Screen for RED-S: irregular cycles + caloric deficit + high training volume + low body fat"),
    Tool(name: "calculate_fertility_window", description: "Calculate estimated fertility window based on cycle history and ovulation patterns"),

    // Генерация
    Tool(name: "generate_phase_training_plan", description: "Adapt training program for current phase (heavy in follicular, moderate in luteal)"),
    Tool(name: "generate_phase_nutrition_plan", description: "Adapt macro targets for current phase (higher calories in luteal, iron focus in menstrual)"),
    Tool(name: "generate_phase_supplement_plan", description: "Phase-specific supplement recommendations (Mg luteal, Fe menstrual, Vit B6 PMS)"),
    Tool(name: "generate_cycle_calendar", description: "Generate visual cycle calendar with predicted phases, symptoms, and training recommendations"),

    // Визуализация
    Tool(name: "chart_cycle_overview", description: "Generate multi-cycle overview showing lengths, phases, symptoms"),
    Tool(name: "chart_symptoms_by_phase", description: "Generate symptom frequency/severity heatmap across cycle phases"),
    Tool(name: "chart_performance_by_phase", description: "Show workout performance metrics overlaid with cycle phases")
]
```

---

### 6.7 InsightAgent — Кросс-доменный аналитик

**System Prompt:** "Ты — data scientist и integrative health specialist. Твоя задача — находить скрытые корреляции и паттерны МЕЖДУ разными доменами здоровья (тренировки × сон × питание × гормоны × цикл). Ты генерируешь проактивные инсайты, которые не очевидны при анализе каждого домена в отдельности."

**Навыки (Skills):**

| # | Навык | Описание | Делегирует |
|---|-------|----------|------------|
| 1 | **Cross-Domain Correlation** | Обнаружение корреляций: сон↔performance, nutrition↔recovery, hormones↔energy | Все агенты |
| 2 | **Anomaly Detection** | Обнаружение аномалий в любом домене: внезапное падение performance, нетипичный сон | — |
| 3 | **Weekly Report** | Еженедельный AI-отчёт с ключевыми метриками, трендами, рекомендациями | Все агенты |
| 4 | **Goal Progress Tracking** | Отслеживание прогресса к целям (набор массы, похудение, PR на присед) | — |
| 5 | **Overtraining Detection** | Мультифакторное обнаружение перетренированности: RPE↑ + sleep↓ + HRV↓ + mood↓ | WorkoutAgent, SleepAgent |
| 6 | **Recovery Score** | Composite recovery score из HRV + sleep + nutrition + stress + cycle phase | Все агенты |
| 7 | **Proactive Alerts** | Автоматические предупреждения при обнаружении негативных паттернов | — |
| 8 | **What-If Analysis** | "Что будет если я увеличу калории на 300?" — прогноз на основе исторических данных | — |
| 9 | **Seasonal Analysis** | Анализ сезонных паттернов: зимний vitamin D дефицит, летняя дегидратация | — |
| 10 | **Comparative Benchmarks** | Сравнение метрик пользователя с анонимизированными бенчмарками (опционально) | — |

**Tools:**
```swift
let insightAgentTools: [Tool] = [
    // Кросс-доменные запросы
    Tool(name: "query_all_domains", description: "Query aggregated data from all domains for a date range: workouts, meals, sleep, supplements, hormones, cycle"),
    Tool(name: "correlate_metrics", description: "Calculate Pearson/Spearman correlation between any two metrics across domains (e.g., sleep_hours vs squat_1rm)"),
    Tool(name: "detect_anomalies", description: "Detect statistical anomalies (>2 SD from rolling mean) in any tracked metric"),
    Tool(name: "calculate_recovery_score", description: "Calculate composite recovery score (0-100) from HRV, sleep quality, nutrition adherence, training load, cycle phase"),

    // Тренды и прогнозы
    Tool(name: "analyze_trends", description: "Multi-metric trend analysis over a period with direction and rate of change"),
    Tool(name: "predict_metric", description: "Simple linear/polynomial prediction of a metric value N days into the future"),
    Tool(name: "detect_overtraining", description: "Multi-factor overtraining risk score: RPE trend, sleep quality, HRV, performance, nutrition"),
    Tool(name: "what_if_analysis", description: "Estimate impact of a change (e.g., +300 cal/day) based on historical response patterns"),

    // Отчёты
    Tool(name: "generate_weekly_report", description: "Generate comprehensive weekly report with KPIs, wins, concerns, and recommendations"),
    Tool(name: "generate_monthly_report", description: "Generate monthly progress report with trend analysis and goal tracking"),
    Tool(name: "track_goal_progress", description: "Calculate progress towards a specific goal (weight target, strength PR, body composition)"),

    // Визуализация
    Tool(name: "chart_multi_metric_overlay", description: "Overlay multiple metrics on same timeline (e.g., sleep + workout volume + body weight)"),
    Tool(name: "chart_correlation_matrix", description: "Generate correlation matrix heatmap between selected metrics"),
    Tool(name: "chart_recovery_dashboard", description: "Real-time recovery dashboard with all contributing factors"),

    // Проактивные алерты
    Tool(name: "check_alerts", description: "Run all proactive alert checks and return triggered alerts with severity levels"),
    Tool(name: "schedule_notification", description: "Schedule a push notification for a proactive insight or reminder")
]
```

### 5.3 Примеры взаимодействий

**Пример 1: Простой запрос (один агент)**
```
User: "Какой у меня был объем тренировок на грудь за последний месяц?"

Orchestrator:
  → Определяет: домен = workout
  → Вызывает: WorkoutAgent

WorkoutAgent:
  → tool_call: query_workouts(exercise_name: "chest*", date_from: "2026-02-09", date_to: "2026-03-09")
  → tool_call: calculate_volume(exercise_name: "bench press", period_days: 30)
  → Формирует ответ с графиком объема и рекомендациями
```

**Пример 2: Кросс-доменный запрос (несколько агентов)**
```
User: "Почему у меня упала сила на тренировках на этой неделе?"

Orchestrator:
  → Определяет: мультидоменный запрос
  → Параллельно вызывает:
    - WorkoutAgent: анализ тренировок этой недели vs предыдущих
    - SleepAgent: анализ качества сна
    - NutritionAgent: анализ калорий и белка
    - CycleAgent (если женщина): текущая фаза цикла

  → InsightAgent: агрегация результатов
    "Сила снизилась вероятно из-за комбинации:
     1) Недосып (в среднем 5.5ч vs обычные 7.5ч)
     2) Дефицит белка (-30г/день от нормы)
     3) Лютеиновая фаза цикла (↓ эстроген = ↓ силовые)"
```

**Пример 3: Проактивный инсайт**
```
InsightAgent (автоматически, по расписанию):
  → Анализирует данные за неделю
  → Обнаруживает: cortisol растет 3 недели подряд + сон ухудшился + RPE тренировок растет
  → Push notification: "Замечаю признаки перетренированности. Рекомендую deload неделю."
```

**Пример 4: Research-backed рекомендация**
```
User: "Стоит ли мне принимать магний? Какой тип лучше?"

Orchestrator:
  → Определяет: домен = micronutrients + research
  → Вызывает: MicronutrientAgent + ResearchAgent

MicronutrientAgent:
  → tool_call: query_micronutrients(user_id, last_30_days)
  → Обнаруживает: средний intake магния = 280мг (при норме 310-320мг для женщин)

ResearchAgent:
  → tool_call: search_research_cache("magnesium supplementation forms bioavailability")
  → Cache miss → tool_call: search_pubmed(
      query: "magnesium supplementation bioavailability comparison forms",
      filters: { article_types: "meta-analysis,systematic-review", humans_only: true }
    )
  → Находит 4 релевантных мета-анализа
  → tool_call: grade_evidence(findings)
  → tool_call: cache_research(papers, findings)

FactCheckAgent:
  → Верифицирует рекомендацию по кэшированным данным
  → Подтверждает корректность

Aggregated Response:
  "Анализ твоего питания показывает дефицит магния: ~280мг/день при норме 310-320мг.

   По данным исследований (Level A, 4 мета-анализа):
   • Магний глицинат — лучшая биодоступность, мягкий для ЖКТ, помогает со сном
   • Магний цитрат — хорошая биодоступность, может иметь слабительный эффект
   • Магний оксид — дешевый, но низкая биодоступность (4%)

   Рекомендация: магний глицинат 200мг перед сном.
   Это закроет дефицит и улучшит качество сна.

   [📑 3 источника] [Подробнее о формах магния]"
```

**Пример 5: Адаптация тренировки под фазу цикла с research backing**
```
User: "Запланируй мне тренировку на сегодня"

Orchestrator:
  → Параллельно:
    - CycleAgent: определяет фазу (поздняя фолликулярная, день 12)
    - WorkoutAgent: смотрит программу и историю
    - ResearchAgent: кэшированные данные о тренировках по фазам

CycleAgent:
  → "Поздняя фолликулярная фаза: пик эстрогена → максимальная сила и выносливость"

ResearchAgent (из кэша, Level B):
  → Hackney et al. 2019: "Follicular phase associated with greater force production"
  → McNulty et al. 2020: "Resistance training may be more effective in follicular phase"

WorkoutAgent:
  → Формирует тренировку с повышенной интенсивностью

Response:
  "Сегодня день 12 цикла (поздняя фолликулярная фаза) — идеальное
   время для тяжелых тренировок! Исследования показывают, что в эту
   фазу сила на пике (Evidence: B).

   Тренировка: Upper Body (Push focus)
   1. Жим лёжа: 4x5 @ 80% (прогрессия с прошлой недели)
   2. Жим гантелей наклонный: 3x8
   ..."
```

---

## 7. Ключевые фичи

### 6.1 AI Chat Interface
- Основной способ взаимодействия — чат с AI
- Streaming ответов (Claude API streaming)
- Markdown rendering в сообщениях
- Inline графики в ответах агента
- Quick actions (кнопки-шорткаты: "Залогировать тренировку", "Что поесть?")

### 6.2 Smart Food Logging
- Фото еды → AI распознает продукты и порции (Vision через Claude)
- Текстовый ввод: "Съел два яйца и тост с авокадо"
- Семантический поиск по базе продуктов (Stoolap HNSW)
- Автоподстановка частых приемов пищи

### 6.3 Workout Tracking
- Шаблоны программ (PPL, Upper/Lower, Full Body)
- Автотрекинг через Apple Watch (HealthKit)
- Progressive overload tracking с графиками
- AI рекомендации по коррекции программы

### 6.4 Sleep Analysis
- Интеграция с Apple Watch / HealthKit
- Корреляция сон ↔ производительность на тренировках
- Рекомендации по улучшению сна

### 6.5 Micronutrient Dashboard
- Автоматический расчет из залогированной еды
- Визуализация дефицитов/профицитов
- Рекомендации по добавкам

### 6.6 Hormone Tracking
- Ручной ввод результатов анализов
- Тренды по каждому гормону
- AI интерпретация в контексте тренировок/питания/сна

### 6.7 Cycle Tracking
- Предсказание фаз цикла
- Адаптация рекомендаций по тренировкам под фазу
- Адаптация рекомендаций по питанию под фазу
- Tracking симптомов

### 6.8 Time-Travel Insights
- Используя Stoolap AS OF queries: "Что я ел в это же время в прошлом месяце?"
- Сравнение периодов

### 6.9 Semantic Memory
- AI помнит контекст прошлых разговоров через vector search
- "Мы обсуждали мою проблему с плечом — что ты рекомендовал?"

---

## 7. Data Flow

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  User Input  │     │  HealthKit   │     │  Photo/Voice │
│  (Chat/Form) │     │  (Auto sync) │     │  (AI Parse)  │
└──────┬───────┘     └──────┬───────┘     └──────┬───────┘
       │                    │                    │
       ▼                    ▼                    ▼
┌─────────────────────────────────────────────────────────┐
│                    Data Ingestion Layer                   │
│  - Validation  - Normalization  - Embedding Generation   │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│                  Stoolap Database                        │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌──────────────┐ │
│  │ Tables  │ │ Indexes │ │  HNSW   │ │ Time-Travel  │ │
│  │ (SQL)   │ │ (B-tree)│ │(Vector) │ │  (AS OF)     │ │
│  └─────────┘ └─────────┘ └─────────┘ └──────────────┘ │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│                  AI Agent Layer                           │
│  ┌──────────────┐  ┌─────────────┐  ┌───────────────┐  │
│  │ Orchestrator │→ │ Specialist  │→ │   Insight     │  │
│  │    Agent     │  │   Agents    │  │    Agent      │  │
│  └──────────────┘  └─────────────┘  └───────────────┘  │
│         ↕                  ↕                ↕           │
│  ┌──────────────────────────────────────────────────┐   │
│  │            Claude API (Tool Use)                  │   │
│  └──────────────────────────────────────────────────┘   │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│                    Presentation Layer                     │
│  ┌───────┐ ┌────────┐ ┌────────┐ ┌──────────────────┐  │
│  │ Chat  │ │ Charts │ │ Cards  │ │ Push Notifications│  │
│  └───────┘ └────────┘ └────────┘ └──────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

---

## 8. Privacy & Security

- **On-device first**: все данные хранятся локально в Stoolap
- **E2E encryption**: опциональная синхронизация зашифрована
- **Minimal cloud**: только AI запросы уходят в cloud (Claude API), данные пользователя НЕ хранятся на сервере
- **HealthKit compliance**: соблюдение Apple Health Data guidelines
- **Biometric lock**: Face ID / Touch ID для доступа к приложению
- **Data export**: GDPR-совместимый экспорт всех данных в JSON/CSV

---

## 9. Monetization

| Tier | Цена | Включено |
|------|------|----------|
| **Free** | $0 | Ручной трекинг, базовые графики, 10 AI запросов/день |
| **Pro** | $9.99/мес | Безлимитные AI агенты, все домены, продвинутая аналитика |
| **Premium** | $19.99/мес | Pro + семейный доступ, приоритетные AI ответы, экспорт для врачей |

---

## 10. MVP Scope (Phase 1)

**Цель: 6-8 недель до MVP**

1. **Stoolap integration** — Swift wrapper для C FFI, базовые CRUD операции
2. **Workout tracking** — логирование тренировок, история, базовые графики
3. **Nutrition logging** — КБЖУ трекинг, поиск продуктов
4. **AI Chat** — один Orchestrator + WorkoutAgent + NutritionAgent
5. **Dashboard** — сводная страница с основными метриками
6. **Basic UI** — SwiftUI с TCA, минимальный но чистый дизайн

**Phase 2:** Сон, микронутриенты, HealthKit интеграция, больше агентов
**Phase 3:** Гормоны, цикл, InsightAgent, проактивные рекомендации
**Phase 4:** Premium фичи, синхронизация, семейный доступ

---

## 11. Уникальные конкурентные преимущества

1. **Agentic AI** — не просто чат-бот, а система автономных агентов с tools
2. **Evidence-based recommendations** — каждая рекомендация подкреплена научными данными с уровнем доказательности (A/B/C/D)
3. **Research Agent + FactCheck Agent** — автономный поиск по PubMed/OpenAlex + верификация для anti-hallucination
4. **Кросс-доменные инсайты** — ни одно приложение не связывает тренировки + питание + сон + гормоны + цикл через AI
5. **On-device knowledge base** — Stoolap HNSW кэширует исследования, продукты, упражнения для оффлайн доступа
6. **Time-travel queries** — уникальная возможность Stoolap для ретроспективного анализа
7. **Privacy-first** — данные здоровья никогда не покидают устройство (кроме AI запросов)
8. **Адаптация под фазу цикла** — тренировки и питание подстраиваются автоматически, с научным обоснованием
9. **Прозрачность источников** — пользователь всегда видит откуда взята информация (PubMed ID, DOI)
