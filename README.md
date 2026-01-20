# Тестовое задание — Банк заданий (SAT сейчас, другие экзамены позже)

## 1) Модель данных (универсальная, без CSV)

### 1.1 Цели модели (что именно решаем)

С текущего CSV-MVP нужно перейти на **строгую схему в БД**, которая:

- хранит вопросы и метаданные **в нормализованном виде** (без “магических колонок”);
- подходит не только для SAT, но и для будущих экзаменов (IELTS/TOEFL/GMAT/GRE);
- позволяет безопасно редактировать контент и не ломать форматирование (переносы, отступы, спецсимволы, математические выражения);
- поддерживает демо-режим (ограниченный набор вопросов) без костылей на фронте.

### 1.2 Принципы (почему модель именно такая)

- **Exams → Sections → Questions** — базовая иерархия для любого экзамена.
- Контент “условие / passage / объяснение” хранится как **rich-текст**:
  - MVP-вариант: `HTML (sanitized)` в `TEXT` (или `JSONB`, если нужен полноценный редактор типа TipTap).
  - Математика: внутри rich-поля сохраняем разметку `\( \)` / `\[ \]` и рендерим KaTeX на клиенте.
- Варианты ответов — отдельной таблицей `question_options` (1 вопрос → N вариантов).
- Публикация и качество данных — через статус `draft/published/archived` (чтобы “битые” вопросы не попадали ученикам).

### 1.3 Сущности и связи (ERD словами)

- `exams (1) → (N) exam_sections`
- `exam_sections (1) → (N) questions`
- `questions (1) → (N) question_options`

### 1.4 Таблицы и поля (MVP, но расширяемо)

#### `exams`

Хранит “экзамен как продуктовую сущность” (SAT сейчас, дальше любые).

- `id` UUID PK
- `code` TEXT UNIQUE NOT NULL — например: `SAT`, `IELTS`
- `name` TEXT NOT NULL — человекочитаемое имя
- `is_active` BOOLEAN NOT NULL DEFAULT true
- `created_at` TIMESTAMPTZ NOT NULL DEFAULT now()

**Почему так:** по `code` удобно фильтровать/роутить, а `id` — стабильный ключ в связях.

#### `exam_sections`

Секции внутри экзамена (Reading&Writing, Math и т.д.).

- `id` UUID PK
- `exam_id` UUID FK → `exams.id` NOT NULL
- `code` TEXT NOT NULL — например: `RW`, `MATH`
- `name` TEXT NOT NULL
- `order_index` INT NOT NULL — порядок в UI
- `default_time_limit_seconds` INT NULL — опционально (под режимы)
- `calculator_allowed_default` BOOLEAN NOT NULL DEFAULT false
- `created_at` TIMESTAMPTZ NOT NULL DEFAULT now()

**Ограничения:**

- UNIQUE `(exam_id, code)` — в одном экзамене код секции уникален.

#### `questions`

Основная сущность банка.

- `id` UUID PK
- `exam_id` UUID FK → `exams.id` NOT NULL  
- `section_id` UUID FK → `exam_sections.id` NOT NULL  
- `difficulty` TEXT NOT NULL — MVP: `easy|medium|hard` (можно enum)
- `question_type` TEXT NOT NULL — MVP: `mcq` (потом: `grid_in`, `multi_select`, etc.)
- `domain` TEXT NULL — гибкое поле под классификацию
- `skill` TEXT NULL
- `topic` TEXT NULL
- `passage_rich` TEXT/JSONB NULL — текст/пассаж для RW (если нужен)
- `question_rich` TEXT/JSONB NOT NULL — условие (rich)
- `explanation_rich` TEXT/JSONB NULL — разбор/объяснение (rich)
- `time_limit_seconds` INT NULL — если отличается от дефолта секции
- `points` INT NOT NULL DEFAULT 1
- `tags` TEXT[] или JSONB NULL — теги для фильтров/выдачи
- `source` TEXT NULL — откуда вопрос (если нужно)
- `is_demo` BOOLEAN NOT NULL DEFAULT false — признак “разрешён в демо”
- `status` TEXT NOT NULL DEFAULT 'draft' — `draft|published|archived`
- `created_at` TIMESTAMPTZ NOT NULL DEFAULT now()
- `updated_at` TIMESTAMPTZ NOT NULL DEFAULT now()

**Ключевые моменты:**

- `exam_id` дублируется вместе с `section_id` намеренно: ускоряет фильтрацию (частые запросы “вопросы по экзамену/секции”), плюс проще индексация.
- Rich-поля позволяют сохранить переносы строк, отступы, жирный/курсив и спецсимволы. Это критично для доверия к контенту.

**Ограничения целостности:**

- FK `section_id` → `exam_sections.id` (в идеале ещё и проверка, что section принадлежит тому же exam; это делается либо через сервисный слой, либо через composite FK / триггер — для MVP проще валидировать в коде при создании/редактировании).

#### `question_options`

Варианты ответов (для MCQ).

- `id` UUID PK
- `question_id` UUID FK → `questions.id` NOT NULL
- `label` TEXT NOT NULL — `A/B/C/D` или `1/2/3`
- `option_rich` TEXT/JSONB NOT NULL — текст варианта (rich, чтобы не ломать форматирование/символы)
- `is_correct` BOOLEAN NOT NULL DEFAULT false
- `order_index` INT NOT NULL DEFAULT 0
- `created_at` TIMESTAMPTZ NOT NULL DEFAULT now()
- `updated_at` TIMESTAMPTZ NOT NULL DEFAULT now()

**Ограничения:**

- UNIQUE `(question_id, label)` — нельзя два “A” у одного вопроса.

**Правило “ровно один правильный вариант” (MCQ):**

- В чистом SQL это неудобно держать как CHECK без триггеров. Для MVP правильно:
  - enforce в сервисном слое при create/update (один и только один `is_correct=true`);
  - - опционально интеграционный тест, который гарантирует это на импорте/сидировании.

### 1.5 Индексы (чтобы не умереть на 200–1000+ пользователях)

Минимальный набор:

- `questions (exam_id, section_id)`
- `questions (status)`
- `questions (is_demo)`
- `questions (difficulty, question_type)`
- если `tags` как массив/JSONB: GIN индекс по `tags`

**Почему:** типичные запросы — фильтры по экзамену/секции/сложности/демо и выдача пачками.

### 1.6 Что сознательно НЕ добавляю в модель в рамках теста

- Прогресс пользователя, попытки, mock-сессии, подписки и платежи — это следующий слой (часть спринта), но **для тестового задания (1 час)** это уже лишний объём.
- Админка и аудит-лог изменений — тоже отдельно (можно наращивать после базовой схемы).

---

## 2) API одного эндпоинта (текстом, без реализации)

### 2.1 Выбранный эндпоинт

**GET `/v1/questions/random`** — получить `N` случайных вопросов по фильтрам.

Почему именно он: это центральный продуктовый сценарий (“тренировки/банк вопросов”), при этом эндпоинт сразу показывает понимание:

- фильтрации и масштабирования контента под разные экзамены;
- демо-режима и ограничения доступа;
- безопасной выдачи данных (не “сливать” правильные ответы всем подряд).

---

### 2.2 Аутентификация и уровни доступа

Эндпоинт доступен **как гостю**, так и авторизованному пользователю.

- `Authorization: Bearer <token>` — опционально.
- Уровни доступа, которые учитываются на сервере:
  - `guest` — без токена
  - `subscriber` — активная подписка
  - `admin` — роль администратора

**Важно:** логика доступа не может определяться только фронтом. Сервер обязан применять ограничения сам.

---

### 2.3 Query-параметры запроса

**Обязательные**

- `exam` (string) — код экзамена, например `SAT`.
- `count` (int) — количество вопросов, `1..50` (верхнюю границу можно снизить на старте).

**Опциональные фильтры**

- `section` (string) — код секции, например `RW`, `MATH`.
- `difficulty` (string | string[]) — `easy|medium|hard` (можно передавать несколько).
- `type` (string | string[]) — тип задания, MVP: `mcq` (позже расширяется).
- `domain` (string) — домен/направление (гибко).
- `skill` (string)
- `topic` (string)
- `tags` (string | string[]) — теги.
- `status` (string) — **только для admin**, иначе принудительно `published`.
- `demo` (boolean) — запросить демо-пул (см. правила доступа ниже).
- `exclude` (string | string[]) — список `questionId`, чтобы не повторять вопросы (полезно для сессий).
- `seed` (string|int) — “зерно” для воспроизводимой случайности (удобно для mock-сессий и отладки).
- `strict` (boolean, default `false`) — если `true`, то при недостатке вопросов под фильтры возвращать ошибку `422`, а не “меньше, чем просили”.

**Параметры включения полей (сервер всё равно применяет ACL)**

- `includePassage` (boolean, default `true`) — возвращать `passage_rich`, если он есть.
- `includeExplanation` (boolean, default `false`) — вернуть `explanation_rich` (для гостя запрещено).
- `includeAnswerKey` (boolean, default `false`) — вернуть правильный ответ (разрешено **только admin**).

---

### 2.4 Правила доступа (ACL)

Сервер формирует итоговый SQL/условия по доступу:

#### Для `guest`

- выдаются только вопросы: `status=published AND is_demo=true`
- `includeExplanation` игнорируется (объяснение **не выдаём**)
- `includeAnswerKey` запрещён (`403`)
- допускается ограничение по секциям/количеству (например, демо-пул фиксированный)

#### Для `subscriber`

- выдаются вопросы: `status=published` (и `is_demo` не требуется)
- `includeExplanation=true` разрешён (по продуктовым правилам можно включать/выключать)
- `includeAnswerKey` запрещён (чтобы не превращать API в “ответник”)

#### Для `admin`

- можно запросить `status` (draft/published/archived)
- можно запросить `includeAnswerKey=true` (для проверки контента/админки)

---

### 2.5 Формат ответа (JSON)

#### Успех: `200 OK`

```json
{
  "data": {
    "items": [
      {
        "id": "uuid",
        "exam": "SAT",
        "section": "RW",
        "difficulty": "easy",
        "type": "mcq",
        "domain": "Algebra",
        "skill": "Linear equations",
        "topic": "Slope",
        "tags": ["katex", "functions"],
        "passageRich": "<p>...</p>",
        "questionRich": "<p>...</p>",
        "options": [
          { "id": "uuid", "label": "A", "optionRich": "<p>...</p>" },
          { "id": "uuid", "label": "B", "optionRich": "<p>...</p>" },
          { "id": "uuid", "label": "C", "optionRich": "<p>...</p>" },
          { "id": "uuid", "label": "D", "optionRich": "<p>...</p>" }
        ],
        "explanationRich": null
      }
    ]
  },
  "meta": {
    "requestedCount": 10,
    "returnedCount": 10,
    "filters": {
      "exam": "SAT",
      "section": "RW",
      "difficulty": ["easy"],
      "tags": ["katex"]
    },
    "accessLevel": "guest",
    "strict": false,
    "requestId": "req_01..."
  }
}
```

**Примечания к ответу:**

- `explanationRich` появляется только если `includeExplanation=true` и это разрешено по ACL.
- `answerKey` (например `correctOptionLabel` или `correctOptionId`) появляется только для `admin` при `includeAnswerKey=true`.

---

### 2.6 Ошибки и коды ответов

#### `400 Bad Request`

Некорректные параметры (`count` вне диапазона, неизвестный `difficulty`, конфликтующие фильтры).

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid query parameters",
    "details": [
      { "field": "count", "issue": "must be between 1 and 50" }
    ]
  },
  "meta": { "requestId": "req_01..." }
}
```

#### `401 Unauthorized`

Токен отсутствует/некорректен (если эндпоинт вызван с токеном, но он невалидный).

#### `403 Forbidden`

Попытка получить запрещённые поля:

- `includeAnswerKey=true` не-admin
- `includeExplanation=true` для `guest` (если политика запрещает)

#### `404 Not Found`

`exam` или `section` не существуют.

#### `422 Unprocessable Entity`

Недостаточно вопросов под фильтры, **если** `strict=true`.

```json
{
  "error": {
    "code": "NOT_ENOUGH_QUESTIONS",
    "message": "Not enough questions to satisfy requested count under given filters",
    "details": { "requested": 20, "available": 7 }
  },
  "meta": { "requestId": "req_01..." }
}
```

#### `429 Too Many Requests`

Rate limit (защита от злоупотребления, особенно для random).

#### `500 Internal Server Error`

Неожиданная ошибка сервера (логируется, пользователю — нейтральное сообщение).

---

### 2.7 Примеры запросов

#### Гость (демо-пул)

`GET /v1/questions/random?exam=SAT&section=RW&count=10&demo=true`

Ожидаемое поведение: вернёт только `is_demo=true`, без объяснений и без ответов.

#### Подписчик (полный доступ к published)

`GET /v1/questions/random?exam=SAT&section=MATH&count=15&difficulty=medium&includeExplanation=true`

Ожидаемое поведение: вернёт `published` вопросы, и объяснение только если политика разрешает его показывать в тренировке.

---

### 2.8 Обработка “случайности” (без перегибов)

Для MVP достаточно:

- выбирать по фильтрам пул `id`, затем случайно брать `count` (либо `ORDER BY random()` на небольшом пуле);
- для воспроизводимости (mock/дебаг) — параметр `seed` (сервер использует детерминированное перемешивание ID).

Это сознательный компромисс: быстро, понятно, без преждевременной оптимизации
---

## 3) Короткий комментарий (почему так, какие компромиссы, что изменил бы при x10)

Я начал с иерархии **exams → sections → questions**, потому что это самый устойчивый “скелет” для добавления новых экзаменов без миграций “с болью”.  
Для условий/пассажей/разборов я заложил **rich-поля** (HTML sanitized или JSONB), чтобы не терять переносы строк, отступы, спецсимволы и математику — это критично для качества SAT-контента.  
Варианты ответов вынесены отдельно, а правильность хранится как `is_correct`, чтобы модель не была привязана к “одной букве” и могла расширяться до других типов вопросов.  
Я добавил `status` и `is_demo`, потому что продакшен-MVP нуждается в контроле качества данных и демо-режиме без фронтовых костылей.  
В API я выбрал `/questions/random` и явно описал ACL по ролям, чтобы сервер сам ограничивал демо и не “сливал” ответы через параметры запроса.  
Компромиссы осознанные: в рамках теста я оставил фокус на контенте (без прогресса/платежей/SSO), а правило “ровно один correct” фиксирую на уровне сервиса (без триггеров) ради простоты и скорости.  
Если нагрузка вырастет в 10 раз, я бы ушёл от наивного `ORDER BY random()` к детерминированному выбору из индексируемых пулов (или кэшированию выборок), добавил полнотекстовый поиск по контенту и отдельный pipeline импорта с отчётами и карантином для “битых” вопросов.  
Также я бы усилил наблюдаемость (метрики/трейсинг), лимиты на запросы, версионирование контента и, при росте аналитики, разделил бы контент и прогресс на разные контуры хранения/нагрузки
---

## 4) Приложение A — схема в стиле Drizzle (TypeScript, как бы я это описал)

Ниже — **скелет** (не полный код проекта), чтобы было понятно, как эта модель ложится на Drizzle.  
Я сознательно не углубляюсь в нюансы инфраструктуры, потому что в тестовом задании важнее ясность модели.

```ts
// drizzle/schema/content.ts
import {
  pgTable, uuid, text, boolean, integer, timestamp, uniqueIndex, index
} from "drizzle-orm/pg-core";

// exams
export const exams = pgTable("exams", {
  id: uuid("id").primaryKey().defaultRandom(),
  code: text("code").notNull(),      // SAT, IELTS, ...
  name: text("name").notNull(),
  isActive: boolean("is_active").notNull().default(true),
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  codeUq: uniqueIndex("exams_code_uq").on(t.code),
}));

// exam_sections
export const examSections = pgTable("exam_sections", {
  id: uuid("id").primaryKey().defaultRandom(),
  examId: uuid("exam_id").notNull().references(() => exams.id, { onDelete: "cascade" }),
  code: text("code").notNull(),      // RW, MATH, ...
  name: text("name").notNull(),
  orderIndex: integer("order_index").notNull(),
  defaultTimeLimitSeconds: integer("default_time_limit_seconds"),
  calculatorAllowedDefault: boolean("calculator_allowed_default").notNull().default(false),
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  examCodeUq: uniqueIndex("exam_sections_exam_code_uq").on(t.examId, t.code),
  examIdx: index("exam_sections_exam_id_idx").on(t.examId),
}));

// questions
export const questions = pgTable("questions", {
  id: uuid("id").primaryKey().defaultRandom(),
  examId: uuid("exam_id").notNull().references(() => exams.id, { onDelete: "restrict" }),
  sectionId: uuid("section_id").notNull().references(() => examSections.id, { onDelete: "restrict" }),

  difficulty: text("difficulty").notNull(),     // easy|medium|hard (MVP)
  questionType: text("question_type").notNull(),// mcq (MVP)

  domain: text("domain"),
  skill: text("skill"),
  topic: text("topic"),

  // rich text: HTML sanitized (TEXT) или JSONB — на практике выберу один формат и зафиксирую
  passageRich: text("passage_rich"),
  questionRich: text("question_rich").notNull(),
  explanationRich: text("explanation_rich"),

  timeLimitSeconds: integer("time_limit_seconds"),
  points: integer("points").notNull().default(1),

  tags: text("tags").array(), // альтернативно JSONB
  source: text("source"),

  isDemo: boolean("is_demo").notNull().default(false),
  status: text("status").notNull().default("draft"), // draft|published|archived

  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  examSectionIdx: index("questions_exam_section_idx").on(t.examId, t.sectionId),
  statusIdx: index("questions_status_idx").on(t.status),
  demoIdx: index("questions_demo_idx").on(t.isDemo),
  diffTypeIdx: index("questions_diff_type_idx").on(t.difficulty, t.questionType),
}));

// question_options
export const questionOptions = pgTable("question_options", {
  id: uuid("id").primaryKey().defaultRandom(),
  questionId: uuid("question_id").notNull().references(() => questions.id, { onDelete: "cascade" }),
  label: text("label").notNull(), // A/B/C/D или 1/2/3
  optionRich: text("option_rich").notNull(),
  isCorrect: boolean("is_correct").notNull().default(false),
  orderIndex: integer("order_index").notNull().default(0),
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
}, (t) => ({
  qLabelUq: uniqueIndex("question_options_q_label_uq").on(t.questionId, t.label),
  qIdx: index("question_options_q_idx").on(t.questionId),
}));
```

**Примечание по правилу “ровно один correct для MCQ”:**  
В MVP я фиксирую это в сервисном слое (create/update/import). Если захочется жёстко закрепить на уровне БД — можно добавить триггер или частичный уникальный индекс по `(question_id) WHERE is_correct=true` (но это уже “вторая итерация”, если нужно).

---

## 5) Приложение B — как бы я делал импорт из CSV (чтобы не словить хаос)

Даже если сейчас тест не просит миграцию, в реальном MVP это критичный кусок. Я бы делал импорт как **pipeline**:

### 5.1 Шаги pipeline

1) **Parse**

- читаем CSV построчно
- приводим типы (trim, нормализация пробелов, BOM, переносы строк)

1) **Normalize**

- `exam`/`section` приводим к каноническим кодам (`SAT`, `RW`, `MATH`)
- `difficulty` маппим на `easy|medium|hard`
- `question_type` — в MVP `mcq` (если есть разные — маппим/логируем неизвестные)

1) **Validate**

- обязательные поля: `question`, минимум 2 options
- для MCQ: ровно 1 correct
- корректность label (A/B/C/D)
- rich-текст: проверка на “битые” символы, некорректные переносы
- KaTeX: базовая проверка баланса `\(` `\)` и `\[` `\]` (не идеально, но ловит грубые ошибки)

1) **Deduplicate**

- вычисляем `content_hash` (например SHA256 от: exam+section+questionRich+optionsRich)
- если хэш уже в базе — пропускаем или обновляем по политике

1) **Upsert**

- вставляем/обновляем `questions` и `question_options` в транзакции
- если вопрос “подозрительный” — ставим `status=draft` и логируем причину

1) **Report**

- итоговый отчёт: сколько импортировано, сколько пропущено, список ошибок с row-number
- отдельный “карантинный” файл/таблица для проблемных строк

### 5.2 Почему так

- Это даёт контролируемый переход от CSV к БД без “тихих” ошибок.
- Команда может повторять импорт сколько угодно раз (idempotent) и не бояться дублей.
- “Карантин” защищает продукт: плохой контент не попадает пользователям.
