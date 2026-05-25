# The 7 Tests of Discernment of the Construction Site

*The "final inspection" of the AI project. To be carried out at the end of the 6-phase workflow. For each test: PASS / WARN / FAIL + reasoning + corrective action.*

---

## How to use them

Each test consists of:

- **The fundamental question** (taken from or derived from the encyclical text)
- **3 operational criteria** that allow it to be answered
- **The 3 possible answers**:
  - 🟢 **PASS** — the 3 criteria are satisfied, or 2 out of 3 with a robust justification
  - 🟡 **WARN** — fewer than 2 criteria satisfied, or one seriously lacking, but the project is correctable within the next cycle
  - 🔴 **FAIL** — at least one criterion is structurally violated, not solvable without revising the architecture / business model

**Golden rule**: a single FAIL on Test 1, 4, or 5 → the project must be **redesigned**, not merely "improved". Three cumulative WARNs → mandatory mid-cycle review.

---

## Test 1 — The John Paul II Test

**Reference**: *Magnifica Humanitas* §129, citing *Redemptor Hominis*.

> **«Does this system make human life, in every aspect, "more human"? Does it make it more "worthy of the human person"?»**

### Criteria

1. **More human in relationships**: does the system *enhance* the quality of interpersonal relationships rather than replace them?
2. **More human in work**: does the system *value* the capacities of those who use it, rather than make them obsolete without a transition path?
3. **More worthy in difficult moments**: even in cases of error, failure, or vulnerability of the user, is the person treated with respect and care?

### Application examples

- **PASS**: medical assistant that provides the physician with evidence-based input, leaving them the clinical decision and the dialogical relationship with the patient.
- **WARN**: productivity tool that speeds up work but eliminates moments of reflection and creativity.
- **FAIL**: companion AI marketed as a substitute for human relationships toward users in loneliness.

---

## Test 2 — The Babel Test

**Reference**: *Magnifica Humanitas* §§7, 10.

> **«In this project, are we trying to "make a name" for ourselves? Are we building on pride and homologation?»**

### Criteria

1. **Declared intent**: is the purpose statement centered on the value created for real people, not on competitive positioning / dominance?
2. **Ordered diversity**: does the system allow plurality of uses, voices, interpretations — or does it homologate everything to a single mode?
3. **Sober language**: do marketing and documentation avoid messianic tones («will revolutionize everything», «will change the world»)?

### Application examples

- **PASS**: open-source project that declares: «we want to help Italian middle-school teachers prepare history lessons in half the time».
- **WARN**: project with a clear purpose but emphatic marketing copy («AI-native, leader of the industry»).
- **FAIL**: project whose scope continuously grows in order to "be first", without clarity on whom it really serves.

---

## Test 3 — The Nehemiah Test

**Reference**: *Magnifica Humanitas* §8.

> **«Has the affected community had a voice in the design? Are we rebuilding the bonds before the stones?»**

### Criteria

1. **Stakeholders listened to first**: have at least Circle 2 (direct users) and Circle 3 (indirect impacts) stakeholders been listened to **before** the first prototype, not only for final validation?
2. **Documented voice**: is there documentation of how stakeholder contributions **actually changed** the design (not just "we took it into account")?
3. **Bonds before stones**: does the project strengthen the existing relationships in the affected community, or does it replace / weaken them?

### Application examples

- **PASS**: educational support AI co-designed with a panel of teachers, parents, students, with design changes documented after each consultation.
- **WARN**: AI with deep user research but only with primary users, never with those who experience indirect impacts.
- **FAIL**: HR AI released to a company without any dialogue with unions or workers' representatives.

---

## Test 4 — The Most Fragile Test

**Reference**: *Magnifica Humanitas* §§77-81, 104.

> **«Are the most vulnerable people protected from the outputs of this system? Are there "disposable" ones?»**

### Criteria

1. **Tests on under-represented groups**: has the model been explicitly tested on linguistic, ethnic, ability, age, income minorities present in its use cases?
2. **Minimum dignity threshold**: is there a quality of service guaranteed even for less profitable users, and is this quality measured?
3. **Right of appeal**: do those who receive a negative output (denied, rejected, removed) have access to an understandable explanation and a human review within reasonable times?

### Application examples

- **PASS**: banking credit scoring system with public fairness audit, automatic human escalation for borderline cases, standard explanation.
- **WARN**: content moderation system with possible appeal but with response times > 14 days.
- **FAIL**: predictive policing applied in historically discriminated communities, without independent audit, without the right to know one has been profiled.

---

## Test 5 — The Accountability Test

**Reference**: *Magnifica Humanitas* §§102-103, 105.

> **«For every automated decision affecting rights / opportunities / reputation / freedom, is there an identifiable human being who can be called to account?»**

### Criteria

1. **Documented chain of accountability**: is there a document that, for each type of system decision, identifies who in the organization answers for it (legal, ethical, operational)?
2. **Justifiability**: are decisions justifiable after the fact? Are audit logs sufficient?
3. **Effective remedies**: in case of documented error, are there remedy procedures for the impacted person (compensation, restoration, apologies, model modification)?

### Application examples

- **PASS**: hospital AI with explainability layer, complete audit trail, internal ethics committee with real power to suspend features.
- **WARN**: system with audit logs but without a clear external chain of accountability.
- **FAIL**: total black box, ToS that exonerate the company from "AI errors", no identifiable responsible person.

---

## Test 6 — The Common House Test

**Reference**: *Magnifica Humanitas* §101 (explicit on AI), §§82-85 (integral human development).

> **«Is the environmental impact of this system proportionate to the value created? Are we respecting future generations?»**

### Criteria

1. **Model right-sizing**: is the model used proportionate to the task? Are we avoiding unnecessary overhead (huge LLMs for tasks that smaller models could solve)?
2. **Footprint measurement**: are we measuring and reporting energy, water, CO₂ consumed by training and inference?
3. **Long-term sustainability**: is the system designed to be maintainable, evolvable, decommissionable — or does it accumulate technical and environmental debt?

### Application examples

- **PASS**: enterprise AI that uses a small fine-tuned model for 90% of queries, cascading to the large model only for complex cases, with a public ESG report.
- **WARN**: use of frontier LLM for tasks that smaller models could solve, without documented justification.
- **FAIL**: training of giant models without real need, in datacenters without renewable energy, for use cases "because everyone is doing it".

---

## Test 7 — The Disarmament Test

**Reference**: *Magnifica Humanitas* §110.

> **«Is this system disputable, contestable, inhabitable? Are we restoring it to the plurality of human cultures, or are we turning it into a monopoly?»**

### Criteria

1. **Disputable**: are there public materials (model card, system card, papers, audits) that allow external parties to criticize the system on an informed basis?
2. **Contestable**: are there boards, independent audits, forums where the system can actually be put into question, not only "praised"?
3. **Inhabitable**: does the system allow different cultures / communities to use it in different ways, or does it impose a single mode and aesthetic?

### Application examples

- **PASS**: AI with detailed model card, published paper, yearly independent audit, multiple localized interaction modes.
- **WARN**: AI with good technical transparency but no external criticism forum.
- **FAIL**: proprietary AI with ToS preventing benchmarking, no independent audit accepted, a single use mode, total lock-in.

---

## Inspection Output

At the end of the workflow, compile the **summary table**:

| Test | Outcome | Reasoning | Action |
|------|---------|-----------|--------|
| 1 — John Paul II | 🟢 / 🟡 / 🔴 | … | … |
| 2 — Babel | 🟢 / 🟡 / 🔴 | … | … |
| 3 — Nehemiah | 🟢 / 🟡 / 🔴 | … | … |
| 4 — Most Fragile | 🟢 / 🟡 / 🔴 | … | … |
| 5 — Accountability | 🟢 / 🟡 / 🔴 | … | … |
| 6 — Common House | 🟢 / 🟡 / 🔴 | … | … |
| 7 — Disarmament | 🟢 / 🟡 / 🔴 | … | … |

### Final summary

- **7 PASS**: the construction site is well oriented. Proceed, maintain continuous governance.
- **5-6 PASS + WARN**: publish with planned corrective actions.
- **3-4 PASS**: pause, team review, mid-cycle review.
- **< 3 PASS**, or **1 FAIL on tests 1 / 4 / 5**: the project must be **redesigned**. It is not a matter of "tuning", but of revising assumptions.

---

*«If the answer is "yes", then we can recognize there a good possibility to inhabit with responsibility, in a path of patient and shared reconstruction, on the model of the rebirth of Jerusalem narrated in the book of Nehemiah. If, on the other hand, power grows while the heart dries up and bonds break, then we are facing a new form of Babel.»* — *Magnifica Humanitas* §129
