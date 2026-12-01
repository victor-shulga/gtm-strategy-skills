# Рубрика: Сервісні сторінки

## Покривається

- Сервісні сторінки (1 сторінка на 1 сервіс)

Оцінюй ОКРЕМО кожну service-сторінку. Якщо у клієнта 5 сторінок — це 5 окремих
прожарок з окремими scores.

## Цільова аудиторія

- Покупець який знає що йому потрібен конкретний сервіс і шукає за keyword-ом
- Champion який вже на discovery почув про сервіс і хоче розібратись deeper
- SEO-бот ranking сторінки під keyword

## Скорингова рамка (max 90)

| Секція | Вага | Що "5/5" |
|---|:-:|---|
| Hero-блок | ×3 | H1 з конкретним outcome або цінністю. H2 з ICP. CTA одразу. Не назва сервісу як заголовок. |
| Для кого ця послуга (ICP) | ×3 | Перерахування ICP, ситуацій, ролей. Покупець за 5 секунд розуміє "це про мене" або "не про мене". |
| Які проблеми вирішуємо | ×3 | 3-5 болей мовою клієнта, не маркетингового жаргону. Бажано булети або питання. |
| Що ви отримаєте (results) | ×3 | Чіткий перелік цінності / outcomes для клієнта. Не features, а benefits. З числами де можна. |
| Як це працює (process) | ×2 | Простий 3-5 кроковий процес у форматі roadmap або інфографіки. |
| Чому ми (диференціатори) | ×2 | 3-5 унікальних речей. Не "high-quality" і "reliable" — реальні аргументи. |
| Соціальний доказ (ачівки + testimonials) | ×3 | Achievements + testimonials з фото і лінками. |
| FAQ | ×1 | 3-5 частих питань які знімають обʼєкції. *Чому така ціна?*, *Що якщо не буде результату?* |
| CTA (заклик до дії) | ×2 | Повторення основного offer-а. "Забронювати дзвінок" / "Отримати аудит". Не "Contact us". |

Max: 22×5 = 110. Округлюю до зручного "max 90" якщо щось не релевантно.
Weight sum: 3+3+3+3+2+2+3+1+2 = 22 → max = 110.

## Pattern "Що я хочу побачити / Що бачу"

```
SECTION: Для кого ця послуга (ICP)
Що я хочу: "Для CTO fintech-компаній на Series A-C, у яких рахунок за хмару
  росте швидше за виручку, а CFO вже питає чому"
Що бачу: Не існує. Сервіс описаний для "businesses".
Score: 0/5 → 0 weighted
```

## Money-metric check

Обовʼязково на сервісній сторінці. Перевір:
- Чи в "results" секції є $-числа?
- Чи в case-references є $-results?

Якщо все generic ("transform", "scale", "enhance") — fail.

## Типові провали

1. **H1 = назва сервісу** ("Cloud Cost Optimization Services") — fail. H1 = outcome.
2. **ICP-секції немає** — fail #1. Найчастіша помилка.
3. **Problems-секції немає** — fail. Класичний "WE-frame" замість "YOU-frame".
4. **Results — це features list** ("We do X, Y, Z") — fail. Має бути benefits.
5. **Process — generic 4-кроки** ("Discovery → Design → Build → Deliver") — 
   fail. Має бути specific до сервісу.
6. **"Why us" — adjectives** ("Reliable, scalable, high-quality") — fail.
7. **No testimonials / cases на service page** — fail. Generic homepage 
   testimonials не вписуються в context сервісу.
8. **FAQ відсутній** — undershoot. Втрачений conversion-lift.
9. **CTA веде на /contact** — fail. Має бути specific до сервісу ("Get a free 
   audit of your current cloud bill").
10. **Сторінка дублює іншу service-сторінку** — fail. Service overlap проблема 
    у соло/малих агенціях.

## Top 3 fixes — шаблон

```
1. Додати ICP-секцію — "Для кого цей сервіс". Конкретно: який тип компанії, 
   яка роль, яка ситуація. Покупець за 5 секунд розуміє чи це про нього.
   Effort: 2-4 год copywriter · Impact: Дуже високий
   
2. Замінити H1 з назви сервісу на outcome-based ("Cloud Audit" → 
   "Find out which cloud services are costing you $X+/year for nothing").
   Effort: 1-2 год + A/B test · Impact: Високий
   
3. Замінити generic "Why us" на 3-5 specific differentiators. "Reliable" → 
   "Same architect from kickoff to handover, no junior hand-offs".
   Effort: 3-4 год copywriter · Impact: Високий
```

## Стадія-залежний контекст

- **Стадія 2**: 1-2 service pages для validated offer. Перевір що це реально 
  різні сервіси, не дублі.
- **Стадія 3**: 2-3 service pages (main + upsell або 2 ICP-варіанти). Перевір 
  глибину — кожна сторінка має 9 секцій.
- **Стадія 4**: 5+ service pages, organized by category. Перевір SEO 
  optimization і internal linking.

## Overshoot check

Якщо клієнт стадії 1 з 5+ service pages — це overshoot. Якщо клієнт стадії 2 
з 7+ service pages — undershoot of focus. Класична проблема малих агенцій.

## Output для prozharka

```
### Сервісна сторінка "[Назва]" — N% (X/110)

**Score per section:**
| Секція | Score | Weighted |
|---|---|---|
| Hero | ... | ... |
| ICP | ... | ... |
| Problems | ... | ... |
| Results | ... | ... |
| Process | ... | ... |
| Differentiators | ... | ... |
| Social proof | ... | ... |
| FAQ | ... | ... |
| CTA | ... | ... |
**Total: X/110 · N%**

**Money-metric:** [pass/fail з обґрунтуванням]

**Top 3 fixes:** [...]
```

## Якщо у клієнта 3+ сервісні сторінки

Окрім окремих прожарок — додай cross-page analysis:
- Чи дублюється контент?
- Чи distinct ICP на кожній?
- Чи SEO-keyword competition між власними сторінками?
- Чи treba скоротити з N сторінок до M?
