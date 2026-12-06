![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg)

# Nordicore Agent: агент, которому можно доверить смену

**Sanitized case study.** Без кода продукта, клиентских данных и внутренних URL.
Показывает архитектуру и инженерные решения industrial agent platform.


📄 [PDF-версия кейса](docs/case-study.pdf)

## Проблема

На производстве работа живёт в переписке, Excel и голове сменного мастера:
тикет, кто заказал, что уже сделано, почему повтор, где остановились.
LLM-чат добавляет ещё один поток текста, но не решает проблему ответственности:

- кто имеет право запустить действие;
- что считается доказательством выполнения;
- что делать, если инструмент упал;
- где обязателен человек.

## Решение

Платформа вокруг агента, а не «чат с инструментами»:

![Схема контура Nordicore Agent](docs/architecture.png)

```mermaid
flowchart LR
  U[Оператор] --> C[Console]
  C --> A[Agent API]
  A --> O[Orchestrator: tickets/jobs]
  A --> M[MCP tools]
  O --> H[Human approval gate]
  H -->|approved| X[Action]
  A --> L[Learning loop]
  L --> C
```

## Полная карта возможностей

![Полная карта возможностей](docs/capability-map.png)

Не только «тикет → gate → evidence». В агенте восемь слоёв:

| Слой | Что входит |
|---|---|
| **Интерфейсы** | Console/PWA/Capacitor, `/ask` + OpenAPI, планшет цеха, голос/IVR, Telegram/mobile, Service Desk/1C/почта |
| **Ядро агента** | `orchestrator_v9`, dispatcher, tool loop, MCP gateway, local/cloud/hybrid LLM, memory/RAG, tools (FS, browser, git, network) |
| **Власть оператора** | тикеты и tenant, смены/job, human-gate, approvals, trace/evidence, checkpoints/rollback, canary |
| **Безопасность/Ops** | fail-closed, read-only профили, path allowlist, OT-write gate, tenant isolation, health/metrics, audit |
| **Industrial/OT** | Modbus, OPC UA, AAS pilot, ИКСАР glasses/tablet, industrial handoff, incident/shift; без переписывания SCADA/PLC |
| **Знание/язык** | Language Lab: `russian_normative` / `bukvitsa_interpretive`, claims/provenance, eval v3/IAA, SFT/LoRA gate, RAG/corpus |
| **Контент/маркетплейс** | Content Studio, ComfyUI/TTS, QC/publish gate, Ozon/WB/ЯМ, supply chain/PIM, ads read-only |
| **Обучение/MCP** | ACI accept-only, SFT/DPO, canary/snapshots, MCP-пул, sibling products, no silent weights |

Схема выше показывает контур, карта — полный набор слоёв. Агент готовит, MCP достаёт факты, человек подтверждает, `trace_id` фиксирует след.

### 1. Authority слой
Тикет, смена и job закрываются в одном месте. Действие привязано к роли,
tenant/site и подтверждению человека. Агент не получает «все права» по умолчанию.

### 2. Human-in-the-loop
Опасное действие (запись, публикация, изменение доступа) готовится, но не выполняется
без явного approval. В отчёте видно, кто подтвердил и на каком основании.

### 3. Evidence и trace
Каждый шаг оставляет `trace_id`; результат содержит ссылки на факты.
«Сделано» появляется только после подтверждённого выполнения, а не после ответа модели.

### 4. MCP-инструменты
Инструменты изолированы по профилям: read-only, запись, approval.
Нет «тихого» расширения прав; профиль и бюджет описаны явно.

### 5. Learning loop
Обучение идёт только на принятых правках/кейсах; canary и human gate.
Прошлые отчёты не переписываются задним числом.

## Ключевые trade-offs

| Решение | Плюс | Цена |
|---|---|---|
| Human-gate на запись | безопасность | медленнее |
| Детерминированное ядро + LLM | проверяемость | больше кода |
| Монорепо | единый контракт | сложнее onboarding |
| Multi-contour (завод/контент/язык) | не смешиваются правды | больше границ |

## Стек

Python · FastAPI · Pydantic · Node/TypeScript · React · PostgreSQL · Docker · MCP · LLM/RAG · GitHub Actions.

## Результат

- управляемый агент вместо «чата, который что-то сделал»;
- прослеживаемость решений и отказов;
- human-gate там, где ошибка дорогая;
- честные статусы «не выполнено / нет данных».

> Метрики и детали внедрения не раскрываются (NDA). Демо и архитектурный разбор — по запросу.

## Ограничения

- это не замена SCADA/ПАК и не сертификация;
- real OT-write запрещён без отдельного контура и человека;
- продукт приватный; здесь только подход и архитектура.

## Ссылки

- [nordicore.ru](https://nordicore.ru/)
- [Профиль](https://github.com/veless222)

## Лицензия

Текст, схема и PDF: **CC BY-NC-ND 4.0** — можно делиться с указанием авторства,
**без коммерческого использования и без производных работ**.  
Код продукта, реальные данные и доступ к системе в репозиторий не входят.
Подробнее — [NOTICE](NOTICE), полный текст — [LICENSE](LICENSE).
