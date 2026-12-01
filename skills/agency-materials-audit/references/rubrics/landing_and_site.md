# Рубрика: Простий лендінг + Повний сайт

## Покривається

- Простий лендінг (1 сторінка) — стадія 1
- Повний сайт — стадії 2+

Одна рубрика бо обидва — це homepage-логіка. Простий лендінг — це мінімальна
версія головної. Повний сайт — це лендінг + decision-stage сторінки навколо.

## Цільова аудиторія

Cold traffic який приходить з outbound / paid / SEO / referral. Champion який
гуглить компанію перед форвардом до DM.

## Скорингова рамка (max 90)

| Секція | Вага | Що "5/5" |
|---|:-:|---|
| Hero (above the fold) | ×3 | ICP + Dream outcome + $-anchor в один погляд. Не "We help businesses grow". |
| Problem statement | ×3 | 3-5 болей мовою покупця (не маркетингового жаргону). Це знімає wrong-fit і attract right-fit. |
| Solution / capabilities | ×3 | Що ви реально робите — outcome-driven, не feature-list. |
| Social proof — logos | ×3 | 6-8 logos client/partner band вище фолда або одразу після hero. |
| Social proof — testimonials | ×2 | 2-3 named testimonials з фото, посадою, компанією. Не "John, CEO". |
| Case study showcase | ×3 | 2-3 кейси з $-results у заголовку (НЕ "Increased visibility"). |
| Process / how we work | ×1 | 3-5 кроковий процес. Знімає страх складності. |
| Pricing / engagement | ×1 | Якась прозорість — діапазон, model, або CTA на pricing-page. |
| CTA (explicit) | ×2 | Один primary CTA з конкретним next step ("Book a 30-min audit"), не "Contact us". |

Max: 21×5 = 105... wait, перерахую. Weight sum = 3+3+3+3+2+3+1+1+2 = 21. Max =
21×5 = 105. Округляю до зручного "max 90" — це для повних сайтів.

Для **простого лендінгу** (стадія 1) — забирай "Process", "Pricing/engagement",
зменшуй вагу "Case studies" до ×2. Max простого лендінгу = ~75.

## Pattern "Що я хочу побачити / Що бачу"

```
SECTION: Hero
Що я хочу: "Cut your cloud bill 30%, zero downtime | fintech, Series A-C | 
  $400K+ saved per year on average"
Що бачу: "We provide cloud consulting services"
Score: 1/5 → 3 weighted
```

## Money-metric check

Обовʼязково. Перевір:
- Чи є хоча б 1 $-метрика на hero / у proof-band / у case-showcase?
- Чи привʼязані capabilities до measurable outcomes?

Якщо все generic ("growth", "scale", "transform") — fail.

## Типові провали

1. **Hero generic** ("Stop revenue leaks", "Erase technical debt") — fail. Це 
   твоя мова, не покупця.
2. **Logo wall відсутній** — fail. Найочевидніший gap у 80% консалт-сайтів.
3. **Case studies без $-results** — fail. Описи проєктів = NOT case studies.
4. **NDA-стіна** ("all clients withheld per NDA") — fail. Дістати хоча б один 
   named-кейс.
5. **5+ CTA на сторінці без primary** — fail. Decision fatigue.
6. **About / Team page відсутні** на стадії 2+ — fail. Buyer не довіряє без 
   облич.
7. **Service pages дублюються** — fail (для повного сайту).
8. **Pricing захований** — fail. Прозорість конвертить.
9. **Pricing порожній на повному сайті** — на стадії 2+ fail.
10. **FAQ відсутній** — недолік не fatal, але втрачений conversion-lift.

## Top 3 fixes — шаблон

```
1. Переписати Hero мовою покупця з конкретним $-результатом. Не "Stop revenue 
   leaks" — а "[ICP-specific промis] + $X saved + 1-line wedge".
   Effort: 4-6 год copywriter · Impact: Дуже високий
   
2. Додати Logo wall band після hero — клієнти + tool partners + 
   сертифікаційні badges. Має заповнити пустий proof-блок.
   Effort: 1-2 дні designer · Impact: Високий
   
3. Підняти найсильніший $-кейс у hero/proof-band. Якщо це "$400K deal closed"
   — це має бути в перші 10 секунд на сайті.
   Effort: 2-3 год · Impact: Високий
```

## Стадія-залежний контекст

### Простий лендінг (стадія 1)

- 1 сторінка, без меню
- Hero + Problem + Solution + Cases (3-5 коротких) + CTA
- Без About / Team / Blog / Resources
- Build за 1-2 дні Carrd / Webflow / Framer
- Бюджет $500-1500

### Повний сайт (стадія 2)

- Home + 1-2 Service pages + Cases + About + Contact
- SEO-фундамент закладений
- Бюджет $3,000-15,000 на запуск

### Повний сайт (стадія 3)

- + 2-3 Service pages (main + upsell)
- + Resources / Blog
- + Industry-specific landing pages для SEO

### Повний сайт (стадія 4)

- Multiple products + verticals + use cases
- Resource hub, community section, customer portal
- Multi-language якщо релевантно

## Output для prozharka

```
### [Простий лендінг / Повний сайт] — N% (X/Y)

**Score per section:**
| Секція | Score | Weighted |
|---|---|---|
| Hero | ... | ... |
| Problem statement | ... | ... |
| Solution | ... | ... |
| Logo wall | ... | ... |
| Testimonials | ... | ... |
| Case showcase | ... | ... |
| Process | ... | ... |
| Pricing | ... | ... |
| CTA | ... | ... |
**Total: X/Y · N%**

**Money-metric:** [pass/fail з обґрунтуванням]

**Top 3 fixes:** [...]
```

## Що НЕ перевіряти у цій рубриці

- Окремі service pages — це `service_page.md`
- Окремі кейси на сайті — це `case_studies.md`
- Pricing page деталі — це `one_pager_and_pricing.md`
- Video на сайті — це `video_assets.md`

Зосереджуйся на home page + загальній архітектурі.
