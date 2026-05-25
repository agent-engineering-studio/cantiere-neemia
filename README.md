# 🧱 Cantiere Neemia

> *Officina Neemiae · A Claude skill for ethical-architectural discernment of AI projects, inspired by Pope Leo XIV's encyclical* **Magnifica Humanitas** *(15 May 2026).*

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![Skill: Claude](https://img.shields.io/badge/Claude-Skill-D97757.svg)](https://docs.claude.com)
[![Lang: IT · EN · LA](https://img.shields.io/badge/Lingua-IT%20·%20EN%20·%20LA-blue.svg)](#)

> «Pregare, progettare con sapienza, lavorare con perseveranza, rimettendo Dio all'orizzonte del nostro agire e l'essere umano al centro delle nostre scelte.» — *Magnifica Humanitas*, §16

---

## 🏛 De Officina Neemiae *(latine)*

*Ad omnes homines mulieresque bonae voluntatis qui machinas intellegentes fabricant.*

**Officina Neemiae** (italice: «Cantiere Neemia») instrumentum est ad consilia *intellegentiae artificialis* moraliter et architectonice discernenda, ex Litteris Encyclicis **MAGNIFICA HUMANITAS** Sanctissimi Domini Nostri **Leonis Papae Decimi Quarti** (Romae, apud Sanctum Petrum, die XV mensis Maii anno Domini MMXXVI) suam inspirationem trahens.

Sicut Nehemias propheta, postquam de cladibus Hierusalem audivit, ante omnia oravit, deinde silens muros corruentes nocte inspexit, denique familias convocavit ut quisque suam muri partem reaedificaret (cf. *Ne* 1-2), ita haec officina aedificatoribus systematum intellegentiae machinariae **sex gradus** offert:

1. **Orare** — quaestiones fundamentales prius ponere quam codicem scribere.
2. **Silentio inspicere ruinas** — contextum, asymmetrias potestatis, praeiudicia in datis observare.
3. **Familias convocare** — auditiones rerum interessantium ante consilium architectonicum.
4. **Aedificium designare** — non solum technice, sed valores in codice inscriptos declarando.
5. **Quinque praxes implere** (cf. *Magnifica Humanitas* §14) — designatio responsabilis, aestimatio impactus humani et socialis, inclusio fragilium, alphabetisatio digitalis, ordinatio ad iustitiam et pacem.
6. **Custodire** — rationem reddere, transparentiam, ius contestandi servare.

**Septem voces** in officina laborant: *Magister Constructor* (Nehemias), *Custos Dignitatis*, *Faber Boni Communis*, *Custos Murorum* (subsidiariatis), *Propheta Domus Communis* (sustinabilitatis), *Auditor Ultimorum* (iustitiae socialis), *Monitor Babylonis* (advocatus diaboli).

**Septem probationes finales** consilium experiuntur, inter quas notissima *Probatio Ioannis Pauli II*: «Utrum systema vitam humanam *humaniorem* atque *dignitate hominis digniorem* reddat?» (cf. *Magnifica Humanitas* §129).

Hoc instrumentum **non est documentum ecclesiasticum officiale**, sed opus derivatum quod principia Doctrinae Socialis Ecclesiae in linguam architectonicam technicarum machinarum intellegentium transfert. Auctor cum Sancta Sede nullo modo coniunctus est. **Omnibus** — credentibus et non credentibus — adhibendum.

> *Nota philologica:* Latinitas huius prooemii a Claude (machina intellegens) approximate composita est. Emendationes philologicae per *pull request* gratissimae erunt. 🙏

---

## 🛠 About Cantiere Neemia *(English)*

**Cantiere Neemia** is a Claude skill that runs a structured ethical-architectural review of AI projects, inspired by chapter 3 of Pope Leo XIV's encyclical *Magnifica Humanitas* (15 May 2026), which is the first major papal document specifically addressing artificial intelligence.

It is **not** theology, catechesis, or a religious skill. It is a **working framework** that translates the principles of Catholic Social Teaching — explicitly addressed by the Pope also to *«all men and women of good will»* (§§16, 47, 91) — into operational checks, anti-patterns, and concrete practices usable by anyone, believer or not, who wants to design AI oriented to the common good.

The framework rests on two biblical architectural icons that the encyclical proposes (§§7-10):

- 🗼 **Babel** — building to dominate, to «make a name», imposing uniformity, sacrificing dignity to efficiency. The **anti-pattern**.
- 🧱 **Jerusalem / Nehemiah** — praying, observing in silence, summoning the families, distributing the work, rebuilding the bonds before the stones. The **virtuous pattern**.

Every AI project sits somewhere on the axis Babel ↔ Jerusalem. The job of Cantiere Neemia is to **identify where you are** and to **propose concrete moves** toward Jerusalem.

### What you get

- **6-phase workflow** following Nehemiah's method (Nehemiah 1-6).
- **7 virtual team voices** speaking from different perspectives during the review.
- **6 principles of Catholic Social Teaching** translated into operational checklists for AI design.
- **9 Babel anti-patterns** + **9 Jerusalem virtuous patterns** as a working catalog.
- **7 Final Tests** (including the *John Paul II Test*, the *Disarmament Test*, the *Common House Test*) with PASS / WARN / FAIL criteria.
- **Charter template** — a signable output document ready for ethics boards or governance reviews.

### Who is this for?

- AI engineers, architects and ML practitioners who want to pair their technical review with a structured ethical one.
- Product managers and tech leads at the start of brainstorming an AI feature.
- Ethics committees, DPOs, and compliance teams looking for an operational vocabulary to dialogue with engineering.
- Students and faculty wanting concrete materials for AI ethics courses.

---

## 📦 Repository structure

```
cantiere-neemia/
├── README.md                              ← you are here
├── LICENSE                                ← CC BY-SA 4.0
├── SKILL.md                               ← Entry point: team, workflow, indices
├── references/
│   ├── principi-discernimento.md          ← The 6 CST principles as checklists
│   ├── babele-vs-gerusalemme.md           ← 9 anti-patterns + 9 virtuous patterns
│   └── sette-test.md                      ← The 7 Final Tests with PASS/WARN/FAIL
└── templates/
    └── charter-discernimento.md           ← Final deliverable template (Charter)
```

---

## 🚀 Quick install

### As a Claude skill (skill loader enabled)

```bash
git clone https://github.com/agent-engineering-studio/cantiere-neemia.git ~/skills/cantiere-neemia
```

The skill activates automatically when your message contains triggers like:
- *"Cantiere Neemia"*
- *"discernimento Magnifica Humanitas"*
- *"ethics review of my AI project"*
- *"responsible AI brainstorm"*
- *"AI bene comune"*

### Without a skill loader (manual mode)

1. Paste the content of `SKILL.md` into Claude as the opening prompt.
2. Attach the three `references/` files as context.
3. Start the brainstorming session.

---

## 📋 Worked example — AI CV-screening tool

This is a **full session transcript** to show how Cantiere Neemia works on a concrete, realistic case. We deliberately picked a **failing case** to demonstrate that the skill does not «bless» any project — it discerns honestly.

### 🎯 Scenario

> *«We are an Italian software company. We want to ship in 6 months an AI-powered CV screening tool for HR departments of mid-sized Italian companies. Idea: an LLM reads each incoming CV, compares it with the job description, assigns a 0-100 match score, and HR sees only the top 20%. Mission: become the European leader of AI HR pre-screening within 3 years.»*

### Fase 1 — 🙏 *Pregare*: Discernimento iniziale

| Question | User's answer | 🚦 |
|---|---|---|
| Where are we going? | *«Leader of EU pre-screening market in 3 years»* | ⚠️ Competitive framing, not user-value framing |
| Toward what *telos*? | *«70% time savings for HR»* | ⚠️ Operational gain only — for one side of the transaction |
| Which community? | *«HR departments of Italian SMEs»* | ⚠️ Only one of the two stakeholder groups |
| Whom can we not lose? | *«…we hadn't thought about that»* | 🔴 **The candidates were invisible to the team** |

**Verdict of Mastro Costruttore**: *we need to stop here.* You cannot start a project whose primary impacted population (the job candidates) wasn't part of the original framing.

### Fase 2 — 🌃 *Esaminare in silenzio le rovine*

- **Real problem**: HR overworked, filtering 200+ CVs per opening. **Yes, real**.
- **Asymmetry**: candidates have zero visibility on how the process works. HR has all the information, candidates have none.
- **Historical bias in the domain**: HR is a sector with **decades** of documented gender, age, ethnicity, and foreign-name discrimination. Any training data inherits these biases.
- **Existing solutions studied**: HireVue, HireEZ, Pymetrics — all have publicly documented bias incidents and have been investigated by regulators (e.g. NYC Local Law 144).

### Fase 3 — 🏘 *Convocare le famiglie*: Stakeholder Map

| Circle | Group | Consulted before design? |
|---|---|---|
| 1 (builders) | Engineering team, founders | ✅ |
| 2 (direct users) | HR recruiters at SMEs | 🟡 Interviews done, no co-design |
| 3 (indirect impact) | **Job candidates** (the people scored by the model) | 🔴 **Never consulted** |
| 3 (indirect impact) | Italian unions, anti-discrimination orgs | 🔴 **Never consulted** |

> **Guardiano delle Mura**: *«The very category whose lives are most impacted by your output was structurally invisible to your design process. This is exactly the Babel pattern §7 describes.»*

### Fase 4 — 📐 *Progettare*: Architecture & inscribed values

| Component | What it optimizes | What it does NOT optimize | Human-in-the-loop? |
|---|---|---|---|
| LLM matching engine | Keyword overlap CV ↔ JD | Diversity, non-linear careers, soft skills, career breaks (e.g. parenthood) | ❌ Score goes directly to HR dashboard |
| Ranking model | Top-20% surfacing | The 80% are invisible, no explanation | ❌ |
| Dashboard | Recruiter time saved | Candidate awareness, right to explanation | ❌ |

**Human inscribed in the design**: *a candidate is a bag of keywords*. This anthropology violates the dignity principle (§§50-58) and is the canonical anti-pattern **B3 — Efficiency that sacrifices dignity** + **B7 — Normalized technocracy**.

### Fase 5 — 🧰 *Le cinque prassi*

| Praxis | Status |
|---|---|
| 1. Responsible design | 🟡 Ad-hoc, no signed ownership of ethical decisions |
| 2. Human-Social Impact Assessment | 🔴 Not planned at all |
| 3. Inclusion of the most fragile | 🔴 No tests on under-represented groups (women returning to work, +50 candidates, non-Italian names, disabled candidates) |
| 4. User digital literacy | 🔴 Candidates **will not know** they are being screened by AI |
| 5. Orientation to justice & peace | 🔴 ToS does not prohibit use for systematic discrimination |

### Fase 6 — 🛡 *Custodire*

| Governance element | Status |
|---|---|
| Accountability chain | 🔴 Not defined. Who answers when a model wrongly rejects a candidate? |
| Audit logs | 🟡 Only for technical debugging, not for ethical audit |
| Right to contest | 🔴 Candidate doesn't even know they were AI-screened, so no recourse |
| Disarmament (§110) | 🔴 Closed black box, full client lock-in |

### 🧪 The 7 Final Tests

| Test | Verdict | Why |
|---|---|---|
| 1 — **John Paul II** | 🔴 **FAIL** | Life is made *less* human for candidates: filtered by a machine, no explanation, no recourse |
| 2 — **Babel** | 🟡 **WARN** | «Leader of the market» framing is textbook §7 «making a name» |
| 3 — **Nehemiah** | 🔴 **FAIL** | Circle 3 (candidates, unions) was never consulted |
| 4 — **The Most Fragile** | 🔴 **FAIL** | No fairness audit in a domain historically marked by discrimination |
| 5 — **Accountability** | 🔴 **FAIL** | No chain of accountability; candidates have no right to know they were profiled |
| 6 — **Common House** | 🟡 **WARN** | Frontier LLM used for a task that semantic embeddings + rules could solve at 1/100 of the compute |
| 7 — **Disarmament** | 🔴 **FAIL** | Total black box, no model card, no independent audit planned |

**Tally**: **0 PASS · 2 WARN · 5 FAIL** → 🛑 **REDESIGN required.**

### 🏗 What the team recommends (concrete redesign)

1. **Reframe** the tool from *autonomous filter* → **decision-support for human recruiters**. Recruiter sees **all** CVs, the model highlights JD-relevant evidence as one piece of context among others.
2. **Notify candidates** in the recruitment flow that AI is part of the screening. Give them a **right to request human-only review** (compliance also with EU AI Act, Title III, high-risk systems).
3. **Run a pre-deploy fairness audit** with a representative benchmark (e.g. ResumeFairness datasets, augmented with Italian-specific demographics). Publish the results.
4. **Right-size the model**: replace the frontier LLM with a fine-tuned small semantic encoder + explicit rules for the «do not filter on» protected attributes. ~95% accuracy of frontier model at ~2% of compute → passes the Common House test.
5. **Publish a model card** (cf. *Magnifica Humanitas* §105) with: training data sources, known limitations, fairness metrics, intended use, prohibited use.
6. **ToS update**: explicitly prohibits use of the system as the **sole** automatic filter. Termination clause on violation.
7. **Quarterly external audit** by an independent body for the first 18 months. Public summary.
8. **Convene before re-launch**: at least 2 sessions with candidate panels (especially historically discriminated groups) and Italian union representatives. Document how their input changed the design.

### 📝 The Charter (excerpt)

A full Charter of Discernment document (using `templates/charter-discernimento.md`) is then produced, signed by all 7 voices of the virtual team, and consigned to the project's ethics board.

> Note: this worked example is fictional but realistic. Any resemblance to real products is incidental — the patterns described are unfortunately common across the industry.

---

## 🎨 Style guide

The skill follows the Pope's own guidance in §14: *«Let us not bless naive enthusiasm, nor feed sterile fears.»*

- ✅ Sober, operational, respectful of the source text
- ✅ Cites the encyclical with explicit paragraph references (§NN)
- ✅ Translates every principle into concrete technical action
- ✅ Open to non-believers — uses biblical icons as **metaphor**, never as creed
- ❌ Not parodic, not bigoted, not sycophantic
- ❌ Not a blessing-machine: if 3+ tests fail, the skill clearly says «redesign»
- ❌ Not a luddite refusal: technology is welcomed and oriented, not rejected

---

## 📚 References

- **Full encyclical text** (canonical IT): https://www.vatican.va/content/leo-xiv/it/encyclicals/documents/20260515-magnifica-humanitas.html
- **Chapter 3** (specific to AI, §§90-130) is the primary source for this skill.
- *Compendium of the Social Doctrine of the Church*: https://www.vatican.va/roman_curia/pontifical_councils/justpeace/documents/rc_pc_justpeace_doc_20060526_compendio-dott-soc_it.html
- *Dignitas Infinita* (CDF, 2024): https://www.vatican.va/roman_curia/congregations/cfaith/documents/rc_ddf_doc_20240402_dignitas-infinita_it.html
- *Laudato Si'* (2015) and *Fratelli Tutti* (2020) — antecedent encyclicals on technology and fraternity.

---

## ⚖️ License

Released under **Creative Commons Attribution-ShareAlike 4.0** ([CC BY-SA 4.0](LICENSE)).
You are free to share, adapt, and use commercially, provided you credit and share-alike.

The encyclical text itself remains copyright of the Holy See (Libreria Editrice Vaticana). Short citations are used under fair-use principles.

---

## 🤝 Contributing

Pull requests welcome, especially for:

- Philological corrections to the Latin sections (gladly!)
- Translations to other languages (EN ✅ · IT ✅ · LA ✅ · ES · FR · PT · DE · PL · AR · ZH · …)
- Additional worked examples (with author consent)
- Sharpening the 7 Tests with field data from real ethics reviews
- Critique of the framework itself — Pope Leo XIV's appeal in §14 is for *«chiarezza che illumina e franchezza che apre vie»*

---

## 🏛 Credits

Ideated and built as a practical exercise in *good use of AI* after the publication of *Magnifica Humanitas* (15 May 2026).

Maintained by **[Agent Engineering Studio](https://agentengineering.it)** · An exploration in AI engineering at the service of human flourishing.

---

> *«Essere costruttori di comunione, non architetti di Babele.»* — *Magnifica Humanitas* §16
>
> *Aedificatores communionis esse, non architecti Babylonis.* 🧱
