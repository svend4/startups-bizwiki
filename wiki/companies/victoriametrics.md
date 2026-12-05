---
id: victoriametrics
name: VictoriaMetrics
website: https://victoriametrics.com
sector: ["мониторинг и наблюдаемость (метрики, логи, трейсы)", "база данных временных рядов"]
organization_type: "компания (open source, Enterprise и Cloud; структура владения не указана)"
founded: "не указано (в подвале сайта период авторских прав 2019–2026, это не дата основания)"
headquarters: "Сан-Франциско, США (по статье The Stack, 2023)"
technologies: ["Prometheus-совместимость", "OpenTelemetry", "Grafana", "Kubernetes", "LogsQL", "Jaeger"]
open_source:
  license: "не указано в собранных источниках"
  repository: "https://github.com/VictoriaMetrics/VictoriaMetrics"
hiring:
  - thread: "Ask HN: Who is hiring? (November 2026)"
    hn_item_id: 50380208
    roles: ["Senior Solution Engineer", "Marketing Manager", "Product Marketing Manager (Cloud)", "Enterprise Account Executive", "Technical Expert Engineer"]
    location: "удалённо (EMEA, Северная Америка)"
    employment: не указано
    salary_in_post: не указано
sources:
  - {url: "https://victoriametrics.com/", kind: "сайт компании", accessed: "2026-11-10"}
  - {url: "https://careers.victoriametrics.com/", kind: "страница карьеры (ссылка из поста и с сайта; содержимое не проверялось)", accessed: "2026-11-10"}
  - {url: "https://news.ycombinator.com/item?id=50380208", kind: "пост компании на HN", accessed: "2026-11-10"}
  - {url: "https://thestack.technology/one-to-watch-victoriametrics-the-story-of-a-startup-from-ukraine/", kind: "независимая пресса: The Stack, 2023-03-20", accessed: "2026-12-05"}
verification: сайт
unverified_claims: ["Более 1 млрд загрузок open-source продуктов (пост)", "Цифры экономии памяти и места (сайт, со слов компании)"]
last_verified: "2026-12-05"
---

# VictoriaMetrics

> **Почему в выборке:** база данных временных рядов с открытым исходным кодом. Хороший пример вакансий, где рядом стоят инженеры, продажи и маркетинг.

**VictoriaMetrics** — компания из области наблюдаемости инфраструктуры: метрики, логи и трейсы. Главный продукт — одноимённая база данных временных рядов и система мониторинга. Рядом — VictoriaLogs (язык запросов LogsQL), VictoriaTraces, VictoriaStack (развёртывание on-premises или в облаке) и Anomaly Detection — анализ временных рядов с помощью ИИ.

## Кто они

По сайту, продукты рассчитаны на инженеров и масштабируются от Raspberry Pi и спутников до кластеров с тысячами процессорных ядер (заявление сайта). Есть три варианта: open source (поддержка сообщества), Enterprise (приоритетная поддержка, консультации по архитектуре, помощь с миграцией) и Cloud (полностью управляемый сервис).

В посте компания пишет, что в команде более 60 человек и она полностью удалённая. На сайте это не проверено. Год основания на сайте не указан, штаб-квартира и инвесторы — тоже. По статье The Stack (2023), VictoriaMetrics — украинская компания со штаб-квартирой в Сан-Франциско; это сведения на март 2023 года, и другого независимого подтверждения нет.

## Клиенты и доказательства

Логотипы клиентов на сайте (по подписям в HTML страницы): Adidas, Brandwatch, CERN, DFKI, DSV, DreamHost, Grammarly, GROOVE X, MHI Vestas, MongoDB, Sensedia, Spotify R&D, Synthesio. Четыре из них отдельно упоминаются в тексте сайта: CERN — в подписи к отзыву Cornell University (участник коллаборации CMS в CERN), Grammarly — в отзыве Grammarly Engineering, Spotify и MongoDB — в заголовке записи блога о расширении в Северной Америке. В посте на HN компания называет среди пользователей Spotify, Wix, Grammarly и CERN. В отзывах упомянуты Cornell University, Grammarly, IHI Terrasun, Max Planck Institute for Gravitational Physics и Granulate. Логотип на сайте — это упоминание, а не подтверждённый контракт.

## Чем занимаются, технологии

- Совместимость: замена Prometheus (в отзывах — drop-in), поддержка OpenTelemetry, InfluxDB, Graphite, Datadog; Kubernetes; для трейсов — Jaeger.
- Интеграции: Grafana (VictoriaLogs подключается как источник данных), MCP и «agent skills» для ИИ-ассистентов (по сайту).
- Открытый код: ссылки «GitHub» на сайте ведут на организацию github.com/VictoriaMetrics и основной репозиторий github.com/VictoriaMetrics/VictoriaMetrics. Вклад через pull request приветствуется. Язык реализации и лицензия в собранных источниках не указаны.
- Заявления о ресурсах (со слов компании, базы сравнения не уточнены): VictoriaMetrics — до 80% меньше памяти и до 2,5 раза меньше места; VictoriaLogs — до 93% меньше памяти и до 90% меньше места.

## Кого ищут

**Пост от ноября 2026 года** (удалённо, EMEA и Северная Америка):

- Senior Solution Engineer (Северная Америка и EMEA);
- Marketing Manager (Северная Америка);
- Product Marketing Manager (Cloud, Великобритания);
- Enterprise Account Executive (Северная Америка и EMEA);
- Technical Expert Engineer (Северная Америка).

В посте сказано, что компания особенно ищет людей с опытом в open source, наблюдаемости, мониторинге, инфраструктуре, базах данных, инструментах разработчика и B2B-технологиях. Зарплата не указана.

## Что заявлено, но не проверено

- Более 1 млрд загрузок open-source продуктов (пост).
- Цифры экономии памяти и места (сайт, со слов компании).

## Пробелы

Год основания, основатели, инвесторы, форма собственности, язык реализации, лицензия.

Размер команды по источникам расходится: более 60 человек по посту на HN (ноябрь 2026) и 10–20 сотрудников по The Stack (20.03.2023).

На сайте и в посте основатели и инвесторы не указаны, но по The Stack (20.03.2023) сооснователь — Роман Хавроненко (Roman Khavronenko), а внешнего финансирования не привлекали («Not a dollar» has been raised externally); полный список основателей и сведения об инвесторах после марта 2023 года остаются пробелом.

Число загрузок по источникам расходится: около 120 млн по The Stack (20.03.2023) и более 1 млрд по посту на HN (ноябрь 2026).

## Источники

1. https://victoriametrics.com/ — сайт компании (проверено 10.11.2026).
2. https://careers.victoriametrics.com/ — страница карьеры (ссылка из поста и с сайта; содержимое не проверялось).
3. https://news.ycombinator.com/item?id=50380208 — пост компании (проверено 10.11.2026).
4. https://thestack.technology/one-to-watch-victoriametrics-the-story-of-a-startup-from-ukraine/ — независимая пресса: The Stack, 20.03.2023 (проверено 05.12.2026).
