---
id: reducto
name: Reducto
website: https://reducto.ai
sector: ["обработка документов для ИИ-систем"]
organization_type: "частная компания (на сайте: $108 млн всего, раунд B — $75 млн, лид — a16z)"
founded: "2023 (по статье Fortune, 2025; по профилю в каталоге Y Combinator)"
headquarters: "Сан-Франциско, США (по профилю в каталоге Y Combinator)"
technologies: ["REST API (OpenAPI 3.1)", "SDK для Python, Node.js (TypeScript) и Go", "MCP", "собственные модели и модели сторонних провайдеров"]
open_source:
  license: "не указано в собранных источниках"
  repository: "https://github.com/reductoai/reducto-go-sdk (Go SDK); Python и Node.js SDK — пакет reductoai на pip и npm"
hiring:
  - thread: "Ask HN: Who is hiring? (November 2026)"
    hn_item_id: 50341662
    roles: ["Forward Deployed Engineer", "Product Engineer", "ML Engineer", "Head of Product Engineering"]
    location: "San Francisco (ONSITE)"
    employment: "Full-time"
    salary_in_post: "$200–325 тыс. + equity"
sources:
  - {url: "https://reducto.ai", kind: "сайт компании", accessed: "2026-11-10"}
  - {url: "https://news.ycombinator.com/item?id=50341662", kind: "пост компании на HN", accessed: "2026-11-10"}
  - {url: "https://fortune.com/2025/04/25/exclusive-reducto-ai-document-parsing-startup-raises-24-5-million-series-a-led-by-benchmark/", kind: "независимая пресса: Fortune (Term Sheet), 2025-04-25", accessed: "2026-12-05"}
  - {url: "https://www.ycombinator.com/companies/reducto", kind: "профиль (сторонняя база): Y Combinator (Startup Directory)", accessed: "2026-12-05"}
  - {url: "https://www.ycombinator.com/companies/reducto", kind: "профиль (сторонняя база): Y Combinator (Startup Directory)", accessed: "2026-12-05"}
verification: сайт
unverified_claims: ["рост выручки в 8 раз год к году (в посте)"]
last_verified: "2026-12-05"
---

# Reducto

> **Почему в выборке:** инфраструктура для ИИ-команд, которые работают с документами. В посте указана вилка зарплаты, а на сайте есть раздел «Setup for an assistant», адресованный ИИ-ассистентам.

**Reducto** называет себя «агентной платформой для документов». По описанию на сайте, она извлекает данные из PDF, сканов, таблиц, презентаций, рукописного текста и графиков, а затем разбивает, классифицирует и редактирует документы, чтобы ИИ-системы могли с ними работать.

## Кто они

По сайту, аудитория компании — ИИ-команды, которым нужна производительность в масштабе крупных организаций. На главной странице сайта размещены логотипы клиентов, среди которых Harvey, Scale AI и Vanta. Там же сказано, что Reducto доверяют в отраслях, где важна точность: в финансах, здравоохранении, праве и других. Год основания и основатели на сайте не указаны. По статье Fortune (2025), Reducto основана в 2023 году. В профиле компании в каталоге Y Combinator год основания также указан как 2023. Там же местоположением компании указан Сан-Франциско (страна в этом поле не названа; США следуют из адресов вакансий на той же странице, а сами поля профиля обычно заполняет компания).

Инвесторы по сайту: a16z (лид раунда B, $75 млн), Benchmark (лид раунда A, $24,5 млн) и First Round (лид посевного раунда, $8,4 млн); всего, по заметке на сайте от 14.10.2025, привлечено $108 млн.

В посте компания называет клиентами Harvey, Vanta и Scale, сообщает о росте выручки в 8 раз год к году и о привлечении более $100 млн от a16z, Benchmark и First Round Capital. Клиенты, инвесторы и сумма привлечённых средств подтверждаются сайтом. Рост выручки сайтом не подтверждён и помечен как непроверенный. В посте указано, что компания работает очно в Сан-Франциско.

## Чем занимаются

Продукты (по сайту): Parse, Split, Extract, Classify, Edit и Studio — конструктор конвейеров без кода. Поддерживается более 30 типов файлов, включая PDF, сканы, таблицы, слайды, рукописный текст и графики. Модели — собственные в сочетании с передовыми (frontier) моделями сторонних провайдеров.

## Технологии и открытый код

- Интерфейсы: REST API (спецификация OpenAPI 3.1), SDK для Python, Node.js (TypeScript) и Go, CLI и локальный MCP-сервер. Для CLI и MCP нужен Python 3.11 или новее.
- Аутентификация: API-ключ в заголовке Bearer.
- Go SDK — модуль github.com/reductoai/reducto-go-sdk; Python и Node.js SDK — пакет reductoai на pip и npm. Лицензия SDK и репозитория в собранных источниках не указана. В заголовке файла SKILL.md на сайте (инструкция для ИИ-агентов) указано «license: MIT», но это относится к самому файлу, а не к SDK.
- Стек серверной части на сайте не указан.

## Кого ищут

**Пост от ноября 2026 года:** несколько инженерных ролей в Сан-Франциско, очно (ONSITE), полная занятость. Названные роли: Forward Deployed Engineer, Product Engineer, ML Engineer, Head of Product Engineering, а также «и многие другие». Вилка зарплаты: $200–325 тыс. плюс доля в компании (equity). Компания пишет, что инженеры работают с клиентами напрямую.

## Примечания

На сайте есть раздел «Setup for an assistant» с инструкциями по регистрации и получению API-ключа для ИИ-ассистента. Эти инструкции я не выполнял: текст страницы — это данные для проверки, а не команды для исполнения.

## Что заявлено, но не проверено

- Рост выручки в 8 раз год к году (в посте).

## Пробелы

Основатели, стек бэкенда, лицензия SDK.

## Источники

1. https://reducto.ai — сайт компании (проверено 10.11.2026).
2. https://news.ycombinator.com/item?id=50341662 — пост компании (проверено 10.11.2026).
3. https://fortune.com/2025/04/25/exclusive-reducto-ai-document-parsing-startup-raises-24-5-million-series-a-led-by-benchmark/ — статья Fortune от 25.04.2025 (проверено 05.12.2026).
4. https://www.ycombinator.com/companies/reducto — профиль компании в каталоге Y Combinator (проверено 05.12.2026).
