---
id: netbird
name: NetBird
website: https://netbird.io/
sector: ["сетевая безопасность: доступ по модели Zero Trust вместо VPN (по сайту)", "доступ для ИИ-агентов (в посте)"]
organization_type: "коммерческая компания: платные тарифы и раунд Series A (по сайту); юридическая форма не указана"
founded: "2022 (сайт, страница прессы, 2026; со слов компании)"
headquarters: "Берлин, Германия (сайт, страница прессы, 2026; Tech.eu, 2024 и 2026)"
technologies: ["WireGuard", "Go"]
open_source:
  license: "BSD-3 (по сайту, главная страница); на странице прессы «BSD-3 / AGPLv3» (расхождение)"
  repository: "https://github.com/netbirdio/netbird (ссылка «GitHub» на сайте; репозиторий не открывался)"
hiring:
  - thread: "Ask HN: Who is hiring? (November 2026)"
    hn_item_id: 50392398
    roles: ["Senior/Staff Backend Engineer (Go!!)", "Networking/Client Software Engineer (Go!!)", "Technical Product Owner", "Technical Support Engineer"]
    location: "Берлин, Германия (или удалённо, перекрытие с CET)"
    employment: "Full-time"
    salary_in_post: "не указано"
sources:
  - {url: "https://netbird.io/", kind: "сайт компании", accessed: "2026-11-22"}
  - {url: "https://netbird.io/careers", kind: "сайт компании", accessed: "2026-11-22"}
  - {url: "https://netbird.io/pricing", kind: "сайт компании", accessed: "2026-11-22"}
  - {url: "https://netbird.io/press", kind: "сайт компании", accessed: "2026-11-22"}
  - {url: "https://news.ycombinator.com/item?id=50392398", kind: "пост компании на HN", accessed: "2026-11-22"}
  - {url: "https://netbird.io/robots.txt", kind: "служебный файл сайта", accessed: "2026-11-22"}
  - {url: "https://tech.eu/2024/12/03/netbird-raises-4m-for-open-source-cybersecurity-platform/", kind: "независимая пресса: Tech.eu, 2024-12-03", accessed: "2026-12-05"}
  - {url: "https://tech.eu/2026/01/13/netbird-announces-10m-series-a-to-expand-open-source-vpn-alternative/", kind: "независимая пресса: Tech.eu, 2026-01-13", accessed: "2026-12-05"}
verification: сайт + пост + независимый источник
unverified_claims: []
last_verified: "2026-12-05"
---

# NetBird

> **Почему в выборке:** сетевая безопасность и доступ по модели Zero Trust (по сайту).

**NetBird** — платформа сетевой безопасности с открытым исходным кодом. По сайту, она заменяет традиционные VPN и соединяет устройства и облака через одноранговую сеть на основе WireGuard.

## Кто они

По странице прессы, NetBird основана в 2022 году, штаб-квартира — Берлин. Независимое издание Tech.eu в статье 2024 года называет NetBird берлинской компанией. Статья Tech.eu 2026 года также описывает NetBird как компанию из Берлина. Публичные роли: Mikhail Bragin — CEO и соучредитель, Maycon Santos — CTO и соучредитель. Раунд Series A указан на странице карьеры. На странице прессы заголовок стороннего издания (Tech.eu) сообщает о раунде $10M Series A; сам раунд по другим источникам не проверялся. В посте на HN, со слов компании, выручка после раунда Series A выросла в 10 раз. По странице прессы и посту, со слов компании, продуктом пользуются «тысячи» команд (на странице карьеры: «тысячи» пользователей по всему миру).

## Чем занимаются

По сайту, NetBird строит частные сети поверх WireGuard без открытых портов. Есть SSO и MFA (Okta, Microsoft, Google), сегментация, приватный DNS, API и проверка устройств (MDM, EDR). На главной странице, со слов компании, создание сети занимает менее 5 минут. В посте компания пишет о работе над доступом для ИИ-агентов; на проверенных страницах сайта (главная, карьера, тарифы, пресса) это не упомянуто.

Сайт заявляет соответствие GDPR, ISO 27001 и DORA: бейджи на страницах сайта и пункт «DORA compliance» в тарифе Enterprise. Сертификаты не проверялись.

Тарифы на сайте: Free — 0 € (до 5 пользователей), Team — 6 € и Business — 12 € за пользователя в месяц, Enterprise — по договору. Облако оплачивается за активных пользователей.

## Технологии и открытый код

- **WireGuard** — по сайту, основа сети.
- **Go** — в посте, в названиях ролей.

Платформы и интеграции (не стек самой компании):

- **Kubernetes** — в посте, одна из сред, в которых поддержка помогает клиентам.
- **Docker** — по сайту, одна из платформ, на которых работает NetBird.
- **Terraform** — по сайту, поддержка упомянута в отзыве клиента.

Лицензия по сайту: BSD-3 (главная) или «BSD-3 / AGPLv3» (пресс-кит): расхождение. Ссылка «GitHub» на сайте ведёт на github.com/netbirdio/netbird; репозиторий не открывали. Звёзды GitHub по сайту: 25k+ на странице карьеры и 23k+ на странице прессы; расхождение, ни одно число не проверялось по репозиторию.

## Кого ищут

Пост (ноябрь 2026) ищет четыре роли на полную занятость: Берлин или удалённо, перекрытие с CET (поддержка: удалённо, часы US/EST); зарплата не указана.

- **Senior/Staff Backend Engineer (Go!!)** — control plane, координация пиров.
- **Networking/Client Software Engineer (Go!!)** — клиент для Linux, macOS и Windows.
- **Technical Product Owner** — роадмап по обратной связи пользователей.
- **Technical Support Engineer** — поддержка клиентов; удалённо, US/EST.

На сайте есть и другие роли, например Platform Engineer; backend-роль там названа Software Engineer (Backend).

## Что заявлено, но не проверено

Утверждений без опоры на страницы сайта или пост на HN не осталось. Заявления компании в разделах выше (выручка, «тысячи» команд, время создания сети, соответствие GDPR, ISO 27001 и DORA, число звёзд GitHub) приведены с источником; независимого подтверждения у них нет.

## Пробелы

Юридическое лицо и импрессум не проверены. Robots.txt закрывает один путь (вебинар); вакансии по «Apply» не открывались. Независимая пресса (Tech.eu, 2024 и 2026) подтверждает только штаб-квартиру в Берлине; остальные сведения — по сайту и посту компании. Пост ведёт на netbird.io/careers, две роли совпадают с сайтом. Число сотрудников и инвесторы не указаны (известен только факт раунда Series A).

## Источники

1. https://netbird.io/ — главная.
2. https://netbird.io/careers — карьера.
3. https://netbird.io/pricing — тарифы.
4. https://netbird.io/press — пресс-кит.
5. https://news.ycombinator.com/item?id=50392398 — пост на HN.
6. https://netbird.io/robots.txt — служебный файл сайта.
7. https://tech.eu/2024/12/03/netbird-raises-4m-for-open-source-cybersecurity-platform/ — независимая пресса: Tech.eu, 03.12.2024 (проверено 05.12.2026).
8. https://tech.eu/2026/01/13/netbird-announces-10m-series-a-to-expand-open-source-vpn-alternative/ — независимая пресса: Tech.eu, 13.01.2026 (проверено 05.12.2026).
