# Express GTM audit: rubric, tables and sources

Scale per criterion: 1 absent / brings no buyers · 2 weak · 3 exists, not a system · 4 strong ·
5 best in class · `?` not visible from outside (not scored, becomes a call question).
Block score = mean of scored criteria (1 decimal); block 03 = weighted mean (see «Channel weights» below).
Overall = mean of all scored criteria, block 03 entering with its weighted mean.

## 01 · GTM strategy (foundation)

| Criterion | What to check | Where |
|---|---|---|
| ICP | three components, each 1–5, ICP = their mean (table below) | menu, industry pages, "who it's for" on service pages, cases, review platforms |
| Positioning | H1 and claim vs 4–6 peers: do the neighbours use the same words; what AI assistants say about the brand | homepages, review platforms, branded AI answers |
| Offer | entry products, duration, price, how findable; minimum project; what a client can buy next (offer ladder below) | service pages, pricing, review platforms |
| Delivery process | how the buyer's project runs phase by phase and what they hold after each phase (8-point checklist below) | how-we-work, approach, service pages, FAQ, pricing |
| Lead magnets | what is useful before the first call; for which segment; gated or not; any instant-result tool (calculator, self-assessment) | site crawl, blog, LinkedIn |
| Case depth | depth, not count (anatomy table below) | cases |

**ICP = 3 components** (mandatory table: what the site says · what the evidence shows · score):

1. **Target markets**: countries or regions the company sells to. Stated on the site vs office
   locations vs the geography of ALL cases (count by client country) vs review-platform
   locations. A market named only by an office address, with cases pointing elsewhere, caps at 3.
2. **Company type**: industry, size (revenue or headcount), stage, business model. Count the
   industries on the site and the review-platform split; is there a leading type? 10+ industries
   with equal weight caps at 2.
3. **Persona**: the buyer's job titles and what they own. Read "who it's for" on the main
   service pages, CTA wording, roles in case quotes. Generic roles ("leaders", "teams") = 2; one
   named title per service with its pain = 4.

**Delivery process ≠ internal process.** Delivery process = what the buyer gets and when:
phases, deliverables, stop point, what the client must provide. Internal rituals, roles and tools
are not scored here.

**Delivery process checklist** (mandatory table; ✓ = 1, ~ = 0,5):
1. one page for the MAIN service
2. 3–5 phases with weeks or days (a bare "Discovery → Design → Development → QA" caps at 2)
3. what the buyer holds after each phase
4. a stop point with its own price
5. what the client must give (owner, hours a week, access)
6. how progress is shown (format, cadence)
7. what happens when things go wrong (missed date, person replaced, scope change)
8. timelines and price tied to a baseline scenario and consistent with other pages and cases

Points → score: 0–1 → 1 · 1,5–3 → 2 · 3,5–5 → 3 · 5,5–7 → 4 · 7,5–8 and visible in the cases → 5.
Read the service pages in full; never judge from headings.

**Case anatomy** (mandatory table, 5 cases: the flagship, the newest, one per top segment, the
best-looking one). Mark ✓ / ~ / ✕ on 8 features: problem with a number · how the work went
(phases, weeks, rituals) · team (roles, size, both sides) · timeline · engagement model or budget
· result with a measurement basis · client quote with job title · detail (body word count:
1500–2000 words ✓, 1200–1499 ~, under 1200 ✕: a project card, not a case; write the count in the cell). Also scan ALL cases for the
share with a "how we worked" section. Score 2 if the reader cannot picture how their own project
would run, even with 30+ cases.

## 02 · Team (foundation)

| Criterion | What to check | Where |
|---|---|---|
| Head and hands per zone | per zone (marketing · sales: closing and lead gen · presales · account management · processes): is there a head who owns the plan and hands who do the work. 1 = all on the founder or zones empty; 5 = every zone has both. Two people with the same head title = no clear head | org chart, LinkedIn people by company (`harvestapi/linkedin-company-employees`, non-engineering functions), About page |
| Skills for the channels | list the skills the company's real channels need (events → events and partnerships; articles → SEO; announced market US/EU → someone who sold there) and match them to people's experience. 1 = most channels uncovered; 5 = every channel covered | LinkedIn experience, block 03 channels |
| Seniority | heads separately: years in the function and the same role before at a bigger company. 1 = juniors or no sales experience; 3 = heads 3–5 years; 5 = heads 7+ years with the same role before. Work history only: never put career breaks or non-work jobs of named people on the page | LinkedIn experience |
| Hiring | GTM joiners in the last 12–18 months (LinkedIn start dates), their level, open sales/marketing vacancies. An opening for an empty zone is a plus. 1 = nobody joins and nothing is open; 5 = experienced people fill the empty zones | LinkedIn start dates, LinkedIn Jobs, DOU, careers page |

Rule (21.12.2026): block 02 has 4 criteria, the express audit has 25. «Owners of new markets» is folded into skills (announced market → someone who sold there); hiring is visible from outside and is scored, not `?`.

## 03 · Lead generation (pipeline)

**Main question: «Звідки ліди?»** The block opens with the answer, then a mandatory table «Звідки ліди» (Канал · Що видно · Чи дає ліди), sorted from the likely largest source to the smallest. Walk all 10 channels: conferences · webinars · outreach · partners and referrals · acquisitions · LinkedIn · lead magnets and free tools · AI assistants · ads · Google. A channel with no trace stays with «слідів немає». «Що видно» = facts with numbers and dates; «Чи дає ліди» = a conclusion from the traces, labelled as one, because the real split lives in the company's CRM. Judge Google by visits to commercial pages: split non-brand traffic into blog vs service pages and say directly whether SEO brings leads. Say whose each LinkedIn number is: company page or a person.

**Second question: «Скільки запитів і чи є там гроші?»** After «Звідки ліди» comes a mandatory table «Попит у темах» (Тема · Google, buyer queries a month · AI assistants a month · cost per click · if top 3: clicks · their ad value · leads · Money?), one row per service topic, 3–5 topics. Count only queries with buying intent for the service in the main market; broad research queries go into a note, not into the sum. Cost per click is what advertisers already pay per visit, the market's own proof of money. The top-3 columns are a model (20% of searches click, 2% of visitors write), say so next to the table. End with one line tying search to deal size and name the richest topic as the first move.

| Criterion | What to check | Where |
|---|---|---|
| SEO | organic traffic and keywords in the main market; share of traffic from the top page; do service pages get traffic; 2 peers for comparison; buyer demand and cost per click for the company's topics (demand table) | any SEO data tool, search results |
| AI visibility | mandatory: 4 topics × 4 prompts across 4 assistants (64 answers): unbranded mention share, citations, topics with zero, who gets named instead, what the assistants get wrong about the brand | AI assistants, run by hand or by script |
| LinkedIn and content | company page + CEO + sales lead: posts in 12 months, median reactions, topics | LinkedIn |
| Events | conferences, roadshows, webinars in 12 months; speaker or exhibitor roles | site, LinkedIn, event sites |
| Outreach infrastructure | MX, SPF, DKIM selectors, DMARC policy; separate sending domains that resolve; sender profiles | DNS lookup, LinkedIn |
| Inbound capture | tag container contents, visitor identification, lead-magnet gating, response promise | page source, forms |

## 04 · Sales (pipeline)

| Criterion | What to check | Where |
|---|---|---|
| Path to the first meeting | who takes the meeting and how fast (the form and calendar themselves are scored once, in block 03): every CTA → where it lands → calendar or form → promised response time; does the calendar work | site, click through every CTA |
| Buyer materials | FAQ, pricing, engagement models, security page, contradictions between pages | site |
| `?` First call and proposal | only from inside evidence | call |

## 05 · Account management (pipeline)

| Criterion | What to check | Where |
|---|---|---|
| Retention | "client since" in cases, tenure named in quotes, repeat clients across cases | cases, reviews |
| Reviews and referrals | count, date of the latest review, platforms, share with job titles | review platforms |
| `?` Account expansion | only from inside evidence | call |

## 06 · Processes (foundation)

| Criterion | What to check | Where |
|---|---|---|
| Tracking and analytics | tags present in the container: analytics, ads, heatmaps, CRM scripts | page source |
| Forms-to-CRM link | form technology vs CRM tracking script; auto-reply after submit | page source, test submit |
| `?` Metrics and rhythms | only from inside evidence | call |

## Trust track · «Довіра до сайту» (separate, 0–100)

Would a stranger believe the site enough to book a call? A claim counts only if the reader can check
it in one click without talking to sales. Scored 1–5 per criterion; trust = Σ(score ÷ 5 × weight),
rescaled to 100 over scored criteria if any is `?`. Never part of the 24-criteria overall.

| Criterion | Weight | 5 = | 2 = |
|---|---|---|---|
| Independent ratings | 15 | rating + count + link to the source (Clutch, G2, DOU, Google, LinkedIn recommendations) above the fold, latest review ≤ 6 months | no third party, or a badge without a link |
| Verifiable testimonials | 15 | photo + full name + title + company + link to the person or the exact review, concrete result, first person | no names, initials, stock avatars, third-person review summaries |
| Named cases | 15 | named clients with a case page each, NDA cases labelled honestly, case count visible before the click (a live counter generated from the CMS) | anonymous "a fintech company", logo wall with no cases |
| Faces | 15 | founder or sales lead with photo and LinkedIn next to the form, leadership page, real photos | no people, stock or AI faces (check image file names) |
| Consistent numbers | 15 | same number on home, About, meta description, LinkedIn, review platform; some imperfect numbers shown | drift between pages, "0+" counters in HTML, "100% satisfaction"; one drift caps at 2 |
| Legal entity and reachability | 10 | contracting entity, addresses, phone, email on own domain, NDA option at the form | email only, free-mail address |
| Certificates and partnerships | 10 | badges relevant to the ICP (HIPAA, SOC 2 or PCI, ISO 27001, ISO 19650), each linked to verification; dated press | generic unlinked badges, awards older than 2 years |
| Pulse | 5 | dated content ≤ 60 days, history with links | "coming soon" blocks, newest post a year old |

Mandatory in the section: the 8-row table, the formula, a «Шлях перевірки» table (at least the review
source link, 2–3 testimonial authors' LinkedIn, the founders, every badge, 2 case pages), one
number-drift line, «Що зробити» with the 3 cheapest fixes, and call questions. Use the same facts as
block 05 (reviews) and block 01 (case depth). Never link a page that shows a dead brand or a
competitor's name as proof.

## Call questions

Each block ends with 2–3 questions for what is `?` or inferred. Questions ask about the last 12
months in concrete terms ("which title actually bought", "how many proposals went out in Q3"),
never about budget, authority, need or timing as a checklist.

## Writing lessons (from scored audits)

- H1 and every block H2 carry the finding with a number, not the topic.
- One scale legend everywhere: "1 = немає або не дає покупців"; bar caption "повна ширина = 5".
- Count reviews as reviews, never as clients.
- Date every "since" claim with its source.
- One reading per fact: the same quote cannot be a copy error in one block and loyalty in another.
- Repetition costs points: each headline number at most in the thesis and its own block.
- ICP rounding is always questioned: state "у підсумок блоку йде округлене 3".
- Dark mode: chips with `color:#fff` on `var(--ink)` vanish; use `color:var(--bg)`.

## Розклад на складові (block 01, added 23.10.2026)

Three cards at the top of block 01. Each row: ✓ є = 1 · ~ частково = 0,5 · ✕ немає = 0, one line of evidence.

| Card | Components | What counts as ✓ |
|---|---|---|
| Офер (9) | вхідний продукт · ціна · строк · що на руках · зняття ризику · наступний крок · апсел · хай-тікет офер · логічний ланцюжок | a named first product; a price or range on the site; days or weeks; a list of deliverables; a guarantee or a priced stop point; where the first product leads; a service for a client who already bought; an offer that covers a whole function, monthly or yearly; every step leads to the next one |
| Value Proposition (4) | бажаний результат · докази · час до результату · зусилля клієнта | the buyer's outcome in their words (tender won, approval, revenue), not the vendor's activity; proof the reader can check (named case with a measured result, linked review); a time to first result; what the client must give, kept small |
| ICP (3) | цільові ринки · тип компанії · персона | same 1–5 scores as the ICP table; ≥4 green, 3 amber, ≤2 red |

Card header: «X з N» coloured by share (≥0,7 green · ≥0,5 amber · below red) and a segmented bar, one segment per component.

## Сходи оферів (block 01, added 14.12.2026)

Under the «Розклад на складові» cards. One buyer climbs the ladder, and each next service covers a bigger part of their work.

| Part | What goes in |
|---|---|
| 4 steps | безкоштовно → лоу-тікет → фронтенд → хай-тікет: name, price, which part of the client's work it covers; ✓ is on the site · ~ partly (no price, no description) · ✕ missing |
| 3 links | between neighbouring steps: ✓ / ~ / ✕ and one line why it leads further or does not |
| «Логічні продовження» | one row per service, 3–5 rows: service · what the site offers next ✓ / ~ / ✕ · which service to add |

Rules: read every service page before scoring. Use only public pages, never what was said on a call. Write «немає сервісу для апселу», not «ви не пропонуєте». A strong entry product without an upsell caps the «Офер» criterion at 3. Suggested services go into the last column only, marked as a proposal by its header.

## Позиціонування: перший екран головної (block 01, added 10.12.2026)

Under the «Розклад на складові» cards. The yardstick: does a person from the ICP understand in 5 seconds what is sold, to whom and why to believe it.

| Part | What goes in |
|---|---|
| Screenshot | homepage at 1440×900, what is visible without scrolling, taken on the audit day; JPEG ~1100 px wide, embedded in the page, wrapped in a link to the site |
| Pins (5–7) | on the H1, subheadline, body line, CTA, header contact, hero visual, proof if any. ✓ forest = works · ~ amber = half · ✕ coral = missing or harmful. Placed beside the text, never on top of it |
| List on the right | the same numbers: mark + the on-screen text quoted in bold + one sentence why |
| «Чого на екрані немає» | rows with a coral ✕ and a bold label: для кого · результат з цифрою · доказ · вхідний продукт · відмінність. Keep only what is really missing |
| «Що зробити · приклад тексту» | H1 / Sub / CTA / під кнопкою in the site's language; numbers only from the company's own cases |

Score 1–5 = the «Позиціонування» criterion of block 01; the panel title shows it as «N/5 · N×20%».

## Bowtie dashboard: stage mapping

| Stage | Score = |
|---|---|
| Формування попиту | weighted mean: webinars · LinkedIn · articles · stands and talks · lead magnets that bring people by themselves |
| Захоплення попиту | weighted mean: outreach · networking at events · Google commercial queries · AI assistants · catalogs · the door (form, calendar) |
| Продажі | mean of block 04 scored criteria |
| Утримання · Відгуки · Розширення | the three block 05 criteria, one stage each |
| Foundation tiles | 01 strategy criteria + Value Proposition (points ÷ 4 × 5) · 02 team · 06 processes |

% = score ÷ 5 × 100. Bands: 90–100 норма · 80–89 майже норма · 50–79 увага · below 50 проблема · `?` grey.

Rules (21.12.2026):
- «Події» counts in Формування попиту only with a stand or a talk. Attending without either = networking with buyers already in market → scored under Захоплення попиту as «нетворкінг на виставках».
- An on-site popup offer is capture, not a formation lead magnet; a formation lead magnet brings people by itself (checklist, calculator, report).
- Content with ≈0 organic traffic scores at most 2.
- A channel with no named person running it scores at most 2, note «немає людини». Outreach that nobody runs = 1.
- No dedicated salesperson (the founder or delivery sells) = every sales criterion ≤ 2, so the stage is ≤ 40%.
- Check before showing: an open vacancy for a lead-gen person, a salesperson or an account manager with nobody in the role = the matching stage is red.

### Channel weights (22.12.2026)

Score 1–5 = how well the channel works now. Weight ×1–×3 = how many leads it can bring on this company's market.
Stage and block 03 = Σ(score × weight) ÷ Σ(weights). A small channel gets a low weight, never a lower score.

- Small market where buyers can be listed by name: outreach ×3 · webinars ×3 · networking ×2 · LinkedIn ×2 · Google, AI, catalogs, door, articles ×1.
- A market with real search demand: raise Google and AI.
- Block 03 on the page carries a table «Стеля каналу»: channel · score · weight · why this weight. Under it the Google ceiling = buyer queries a month × 20% × 2%, labelled as a model.
- The weights are expert judgement, say so next to the table. Market size not counted = «?», never invented.
