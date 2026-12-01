# GTM Strategy — Victor Shulga

Плагін-набір скілів для Claude Code, що з **одного URL сайту IT-агенції** будує повну GTM-стратегію
методом **cold audit** (без даних клієнта) і складає її у **Notion українською**.

Побудовано на двох внутрішніх документах студії:
- **Z1 Strategy Task Cards** (Master Blueprint Companion) — 27 task-карток, 4 фази, 6 модулів.
- **Шлях ІТ-агенції / Стадії агенції** — діагностика стадії 0–5, SMF-лінза (L/Cr/$/#), матриці
  22 маркетингових матеріалів × 5 стадій і 47 внутрішніх документів × 5 стадій, мапінг на AGA M1–M5.


---

## Принципи

1. **Cold audit** — на вході лише URL. Усе інше виводиться з публічного вебу + логіки стадій.
2. **Stage-adaptive** — «чим раніше стадія, тим менше всього». Глибина кожного кроку залежить від
   діагностованої стадії. Для Стадії 0–1 важкі кроки (TAM, deep competitor, category) пропускаються.
3. **Checkpointed** — оркестратор зупиняється на 4 чекпоінтах (Стадія → ICP → Positioning → Фінальний план) для рев'ю.
4. **Recommend, not generate** — кроки mat/channels/docs дають пріоритизовані списки (inventory + gap +
   overshoot/undershoot), а не самі артефакти.
5. **Reuse** — де можливо, кроки викликають наявні скіли стеку, якщо встановлені: з цього паку
   `competitor-finder`, `market-research-edp`, `gtm-action-thinker`, `persona-insights-analysis`;
   з outbound-engine-skills `icp-builder`, `persona-builder`, `niche-data-finder`; `account-dossier`
   (account-management-skills), `value-prop-lister` (sales-engine-skills), `offer-factory` (gtm-skills).

---

## Флоу (оркестратор + 13 кроків)

| #  | Скіл | Призначення | Гейт |
|----|------|-------------|------|
| 0  | `gtm-run` | Оркестратор: веде флоу, тримає Notion-сторінку клієнта, передає контекст | — |
| 1  | `gtm-intake` | URL → скрейп сайту → Company Snapshot | — |
| 2  | `gtm-stage-diagnostic` | Стадія 0–5 + SMF-діра + 3 discovery-питання | **GATE 1** |
| 3  | `gtm-market-icp-persona` | Ринки (топ-3) → Тіри (1/2/3) → Персони + Anti-ICP | **GATE 2** |
| 4  | `gtm-market-sizing` | TAM/SAM/SOM (top-down + bottom-up), по тірах | — |
| 5  | `gtm-competitor-gap` | Competitor matrix + GAP + whitespace | — |
| 6  | `gtm-positioning` | Вісь+анкер+ворог, stage-gated + Z1.4 maturity | **GATE 2.5** |
| 7  | `gtm-value-prop` | VP canvas (споживає positioning) | — |
| 8  | `gtm-offers` | Offer ladder + Grand Slam cards | — |
| 9  | `gtm-buyer-journey` | Карта buyer's journey + touchpoints | — |
| 10 | `gtm-materials-plan` | Матриця 22×5: inventory + gap (рекомендації) | — |
| 11 | `gtm-channels-plan` | Канали лідгену під стадію + SMF | — |
| 12 | `gtm-docs-plan` | Матриця 47×7: inventory + gap (рекомендації) | — |
| 13 | `gtm-action-plan` | **30-90-180** з (Стадія + SMF + AGA) | **GATE 3** |
| — | `gtm-audit` | **Самостійний аудит на 23 критерії**: 4 блоки з вагами, бал 0–4 з доказом, бенд Critical/Weak/Working/System, три діри, перші 30 днів. Точка входу, коли потрібна оцінка, а не стратегія | — |
| — | `express-gtm-audit` | **Експрес-аудит за 6 блоками GTM-системи**: 24 критерії, шкала 1–5, лише публічні дані (сайт, кейси, відгуки, LinkedIn, пошук, відповіді ШІ, DNS), «?» = не видно ззовні. Одна HTML-сторінка: дашборд, 3 знахідки, блоки з питаннями на дзвінок. Для підготовки до першого дзвінка і для самоаудиту агенції | — |
| — | `agency-materials-audit` | **Аудит маркетингових матеріалів агенції за стадією**: 3 питання → стадія 0–4, перевірка наявності 22 матеріалів (що зайве, чого бракує), далі прожарка кожного наявного матеріалу за рубрикою (бал 0–5 з вагами, перевірка привʼязки до грошей, топ-3 правки з годинами) | — |

> **v0.10.0:** додано **`agency-materials-audit`** — аудит маркетингових матеріалів агенції: стадія, що зайве і чого бракує з 22 матеріалів, прожарка кожного за рубрикою.
> **v0.9.0:** додано **`website-scraper`** — збір сторінок сайту в CSV. Крок `gtm-intake` і скіл `strategy` (linkedin-strategy-kit) кличуть його першим; тепер він ставиться разом з паком.
> **v0.8.0:** додано **`express-gtm-audit`** — експрес-аудит за 6 блоками GTM-системи з публічних даних, шкала 1–5, «?» для невидимого ззовні; вихід — одна HTML-сторінка з дашбордом і питаннями на дзвінок.
> **v0.4.0:** додано самостійний **`gtm-audit`** — аудит на 23 критерії (Команда 20 · Процеси 30 · Дані 25 · Інтерфейси 25), шкала зрілості 0–4, бенд і план на 30 днів. Працює без Notion і без решти флоу.
> **v0.3.0:** реалізовано **всі кроки `01`–`13` + оркестратор `gtm-run`** (positioning виокремлено в крок 06). 

---

## Дослідження, перевірка ідей і план зростання (8 окремих скілів)

Кроки флоу кличуть їх, якщо встановлені (01 → `website-scraper`, 05 → `competitor-finder`, 03/04 → `market-research-edp`, 06/13 → `gtm-action-thinker`), або їх запускають напряму.

| Скіл | Для чого |
|---|---|
| `website-scraper` | будь-який сайт → чистий CSV: одна сторінка, пагінація, sitemap або внутрішній JSON-ендпоінт; дедуплікація, перевірка порожніх полів, robots.txt і ліміти запитів |
| `competitor-finder` | карта конкурентів з доказами: прямі фірми, фрилансери з маркетплейсів, суміжні постачальники, свій найм, «нічого не робити» |
| `market-research-edp` | дані про ринок, через які проблема покупця стає терміновою (з джерелами), і як кожне перетворити на перший рядок листа |
| `persona-insights-analysis` | записи дзвінків → що покупці кажуть насправді: болі, тригери, заперечення, дослівні цитати |
| `gtm-action-thinker` | стрес-тест ідеї чи плану: що має бути правдою, сліпі плями, критерії зупинки, найдешевший тест |
| `revenue-forecast-writer` | прогноз виручки двічі (від цілі й від реальної потужності), розрив, вузьке місце, план/факт |
| `growth-planner` | інтерв'ю з власником блок за блоком → план зростання по каналах з тижневими числами (HTML-планер) |
| `sales-hiring-brief` | профіль посади, скоркарта, інтерв'ю-кіт, тестове завдання, онбординг 30/60/90 |

`competitor-finder`, `market-research-edp`, `persona-insights-analysis` і `gtm-action-thinker` написані наново; ідею взято з публічної колекції аутбаунд-скілів (подяка всередині кожного SKILL.md). Решта — авторські скіли Victor Shulga.

## Планування й операції (3 окремі скіли)

Окремі інструменти, на які посилаються задачі планування GTM-системи. Не входять у флоу `gtm-run`, кличуться напряму або через Макса (`/max`). Маркетингові скіли (рекомендації, ціни, тексти, SEO тощо) живуть в окремому паку [marketing-engine-skills](https://github.com/victor-shulga/marketing-engine-skills).

| Скіл | Для чого |
|---|---|
| `capacity-plan` | план ресурсів і годин команди |
| `risk-assessment` | оцінка ризиків |
| `status-report` | статус-звіт по проєкту |

**Авторство.** Скопійовано з [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) (Anthropic, Apache-2.0). У кожній теці лежать `LICENSE` оригіналу і `NOTICE.md`: звідки взято і що змінено.

---

## Знання

- `reference/agency-stages.md` — діагностика стадій, SMF, матриці матеріалів/доків, AGA-мапінг.
- `reference/notion-schema.md` — структура Notion-воркспейсу та схема сторінок.
- `reference/gtm-frameworks.md` — перевірені GTM-фреймворки, змаплені на кроки:
  ECP/beachhead, value-prop canvas, 8-step positioning, 4 pricing inputs, 7 GTM-motions, proof-мілстоуни,
  experimentation loop, anti-patterns.

Скіли звертаються до них через `${CLAUDE_PLUGIN_ROOT}/reference/...`.

---

## Встановлення

**Спосіб 1 — через Claude Code marketplace (рекомендовано):**
```
/plugin marketplace add victor-shulga/gtm-strategy-skills
/plugin install gtm-strategy@gtm-strategy-skills
/gtm-strategy:gtm-run https://example-agency.com
```
Оновлення: `/plugin marketplace update gtm-strategy-skills`.

**Спосіб 2 — локально через клон:**
```bash
git clone https://github.com/victor-shulga/gtm-strategy-skills.git
claude --plugin-dir ./gtm-strategy-skills
/gtm-strategy:gtm-run https://example-agency.com
```
Зміни підхоплюються `/reload-plugins`. Або скопіюй папку в `~/.claude/skills/`.

**Оновлення зі старої версії (номери в назвах, до 0.7.0).** 07.10.2026 кроки отримали імена з префіксом паку
замість номерів: `01-intake` → `gtm-intake`, `02-stage-diagnostic` → `gtm-stage-diagnostic`,
`03-market-icp-persona` → `gtm-market-icp-persona`, `04-market-sizing` → `gtm-market-sizing`,
`05-competitor-gap` → `gtm-competitor-gap`, `06-positioning` → `gtm-positioning`, `07-value-prop` → `gtm-value-prop`,
`08-offers` → `gtm-offers`, `09-buyer-journey` → `gtm-buyer-journey`, `10-materials-plan` → `gtm-materials-plan`,
`11-channels-plan` → `gtm-channels-plan`, `12-docs-plan` → `gtm-docs-plan`, `13-action-plan` → `gtm-action-plan`.
Порядок кроків той самий, його веде `gtm-run`. Щоб оновитися, запустіть ту саму команду встановлення ще раз
(`npx skills add victor-shulga/gtm-strategy-skills` або `/plugin marketplace update gtm-strategy-skills`).
Старі теки `01-intake` … `13-action-plan` у `~/.claude/skills/` можна видалити.

---

## Залежності та інтеграції

Працює всередині **Claude Code**. Перед сетапом підключи (скіл сам підкаже, де що потрібно):

| Інтеграція | Для чого | Потрібна? | Auth / налаштування |
|---|---|---|---|
| `WebFetch` + Bash (`curl`, `grep`) | Парсинг сайту агенції: послуги, ICP, копірайт, кейси | **Вбудовано** — без сетапу | — |
| **Notion** (MCP) | Запис фінальних артефактів стратегії у Notion (основний deliverable) | Дуже бажана. Без неї — fallback у локальні `.md` у `gtm-output/` (див. `reference/notion-schema.md`) | Підключити Notion MCP / OAuth |
| **Apify** (MCP) | Скрейп JS-важких сайтів + LinkedIn-команда (роестр, headcount, 6м/1р/2р ріст, median tenure) у кроці gtm-intake | Опційно | Apify MCP / `APIFY_TOKEN` + cookie `linkedin_li_at` (див. `userConfig` у `plugin.json`) |
| **Ahrefs / SimilarWeb** (MCP) | Трафік/SEO-овервʼю в gtm-intake (обовʼязковий у снапшоті) | Опційно, але рекомендовано | Ahrefs MCP (Trial=0 units → fallback SimilarWeb lite) |
| Наявні GTM-скіли (icp-builder, offer-factory, competitor-finder, niche-data-finder…) | Деякі кроки **реюзають** їх, якщо встановлені | Опційно | Якщо їх немає — крок виконує логіку inline |

LLM-ключ окремо не потрібен — усе працює на самому Claude Code. Без Apify/Ahrefs кроки не падають:
headcount-тренд бере pasted LinkedIn Premium значення, а трафік — лайт-фолбек.

---

## Валідація (для контриб'юторів)

```bash
bash scripts/validate.sh
```

Перевіряє структуру плагіна (чистий `python3`, без залежностей): `name:` фронтматера == ім'я папки ·
номери в H1 / «Step N» / Notion-заголовках збігаються з папкою · послідовність кроків `01..NN` без
дір/дублів · оркестратор `gtm-run` посилається на кожен крок · описи YAML-безпечні (без лапок / `: `) ·
JSON валідний і версії `plugin.json` ↔ `marketplace.json` збігаються. Той самий чек ганяє CI
(`.github/workflows/ci.yml`) на кожен push/PR.

---

Built by [Victor Shulga](https://victorshulga.com), Fractional CRO for B2B service companies. Full skill stack: [victorshulga.com/stack](https://victorshulga.com/stack/).
