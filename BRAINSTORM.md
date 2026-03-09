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

### 1.3 Паттерн оркестрации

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
│   │   │   │   └── InsightAgent.swift
│   │   │   ├── Tools/                   # Tools для агентов (function calling)
│   │   │   │   ├── DatabaseQueryTool.swift
│   │   │   │   ├── HealthKitTool.swift
│   │   │   │   ├── NutritionLookupTool.swift
│   │   │   │   ├── SemanticSearchTool.swift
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

-- HNSW индексы для векторного поиска
CREATE INDEX idx_food_embedding ON meal_items USING HNSW(food_embedding) WITH (metric = 'cosine', m = 16, ef_construction = 200);
CREATE INDEX idx_exercise_embedding ON workout_exercises USING HNSW(exercise_embedding) WITH (metric = 'cosine', m = 16, ef_construction = 200);
CREATE INDEX idx_conversation_embedding ON ai_messages USING HNSW(content_embedding) WITH (metric = 'cosine', m = 16, ef_construction = 200);
```

---

## 5. AI Agent Design (подробно)

### 5.1 Agent Protocol (Swift)

```swift
protocol WellnessAgent {
    var name: String { get }
    var systemPrompt: String { get }
    var tools: [AgentTool] { get }

    func process(input: AgentInput, context: AgentContext) async throws -> AgentOutput
}

struct AgentInput {
    let userMessage: String
    let conversationHistory: [Message]
    let relevantData: [String: Any]  // данные из БД, релевантные запросу
}

struct AgentContext {
    let userId: String
    let currentDate: Date
    let userProfile: UserProfile
    let recentMetrics: RecentMetrics  // последние метрики из всех доменов
}

struct AgentOutput {
    let response: String
    let recommendations: [Recommendation]?
    let dataUpdates: [DataUpdate]?      // агент может предложить обновить данные
    let followUpAgents: [String]?       // передать другому агенту
    let visualizations: [ChartConfig]?  // конфиги для графиков
}
```

### 5.2 Tool Definitions для Claude API

```swift
// Каждый агент получает набор tools для function calling
let workoutAgentTools: [Tool] = [
    Tool(
        name: "query_workouts",
        description: "Query workout history from database with filters",
        inputSchema: .object([
            "date_from": .string("Start date (ISO 8601)"),
            "date_to": .string("End date (ISO 8601)"),
            "type": .string("Workout type filter"),
            "exercise_name": .string("Specific exercise to search"),
            "limit": .integer("Max results")
        ])
    ),
    Tool(
        name: "calculate_volume",
        description: "Calculate training volume (sets x reps x weight) for a period",
        inputSchema: .object([
            "exercise_name": .string("Exercise name"),
            "period_days": .integer("Number of days to analyze")
        ])
    ),
    Tool(
        name: "get_progressive_overload",
        description: "Analyze progressive overload trend for an exercise",
        inputSchema: .object([
            "exercise_name": .string("Exercise name"),
            "weeks": .integer("Number of weeks to analyze")
        ])
    ),
    Tool(
        name: "semantic_search_exercises",
        description: "Find similar exercises using vector search",
        inputSchema: .object([
            "query": .string("Description of exercise or muscle group"),
            "limit": .integer("Max results")
        ])
    ),
    Tool(
        name: "get_sleep_correlation",
        description: "Correlate workout performance with sleep quality",
        inputSchema: .object([
            "period_days": .integer("Analysis period")
        ])
    )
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

---

## 6. Ключевые фичи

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
2. **Кросс-доменные инсайты** — ни одно приложение не связывает тренировки + питание + сон + гормоны + цикл через AI
3. **On-device database с векторным поиском** — Stoolap дает семантический поиск без облака
4. **Time-travel queries** — уникальная возможность Stoolap для ретроспективного анализа
5. **Privacy-first** — данные здоровья никогда не покидают устройство (кроме AI запросов)
6. **Адаптация под фазу цикла** — тренировки и питание подстраиваются автоматически
