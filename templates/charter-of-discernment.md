# Charter of Discernment of the Construction Site

## Project: {{PROJECT NAME}}

**Version**: {{1.0 / date}}
**Team**: {{names / roles}}
**Period covered**: {{milestone / sprint / release}}
**Reference framework**: Cantiere Neemia, discernment framework inspired by the Encyclical *Magnifica Humanitas* of Pope Leo XIV (15 May 2026).

---

## 0. Executive Summary (1 paragraph)

{{The X project aims at Y, serving Z people, with W architecture. At the end of the Cantiere Neemia discernment, the 7 Tests produce N PASS, M WARN, K FAIL. The team's recommendation is: [PROCEED / PROCEED WITH CORRECTIONS / REDESIGN]. See detailed summary in §9.}}

---

## 1. Phase 1 — Pray: Purpose Statement

### The 4 fundamental questions

| Question | Answer |
|----------|--------|
| Where are we going? | {{3-5 year trajectory description}} |
| Toward what destination? | {{telos of the project, value created}} |
| Which direction as a community? | {{which "community" is involved, who decides}} |
| Whom can we not afford to lose? | {{people / groups at risk of being left behind}} |

### Ethical mission (signed by the team)

> {{A 3-5 line declaration expressing the fundamental human value the project wants to serve. NOT a marketing value proposition, but a declaration of ethical intent. Signed by: ___}}

### What the project will NOT do

- {{example: we will not sell the system to police forces for biometric identification}}
- {{example: we will not automate decisions requiring complex clinical judgment}}
- {{example: we will not sell user data to third parties}}

---

## 2. Phase 2 — Examine the ruins in silence: Map of the Context

### The real problem

{{One-paragraph description of the human problem the project addresses. NOT the feature list: the need.}}

### Identified power asymmetries

| Actor | Form of power | Implications for the project |
|-------|----------------|------------------------------|
| {{e.g., platform X}} | {{data control}} | {{how we interface}} |
| {{e.g., regulator Y}} | {{regulatory}} | {{compliance}} |
| {{...}} | {{...}} | {{...}} |

### Historical biases in the domain

{{Which historical biases are present in the data / practices of the sector in which we intervene. Example: the credit sector historically discriminates against certain groups → we must apply specific safeguards.}}

### Existing solutions studied

- {{solution A: what it does well, what it does poorly, what it teaches us}}
- {{solution B: ...}}

---

## 3. Phase 3 — Summon the families: Stakeholder Map

### Circle 1 — Who builds

| Stakeholder | Role | Responsibility |
|-------------|------|----------------|
| {{...}} | {{...}} | {{...}} |

### Circle 2 — Who uses directly

| Group | Consultation sessions held | What we learned | Design changes caused |
|-------|---------------------------|-----------------|------------------------|
| {{user type A}} | {{N sessions / methodology}} | {{insight}} | {{change}} |
| {{...}} | {{...}} | {{...}} | {{...}} |

### Circle 3 — Who suffers indirect impact

| Group | Mode of consultation | Outcome |
|-------|---------------------|---------|
| {{displaceable workers}} | {{focus group / open letter / advisory board}} | {{...}} |
| {{affected communities}} | {{...}} | {{...}} |

> **Critical test**: if Circle 3 has NOT been consulted, declare it explicitly here. It is a debt to be paid before go-live.

---

## 4. Phase 4 — Design: Architecture of the Construction Site

### Technical architecture

{{Diagram or textual description of the main components. Concise is fine — the detailed technical architecture lives elsewhere. Here we are interested in MAPPING the components that decide things impacting people.}}

### Components that affect people

| Component | What it decides / produces | Whose rights / opportunities it impacts | Human-in-the-loop? |
|-----------|----------------------------|------------------------------------------|---------------------|
| {{...}} | {{...}} | {{...}} | {{yes / no / when}} |

### Values inscribed in the design

For each component that decides something, declare:

- **What it optimizes**: {{...}}
- **What it does NOT optimize**: {{...}}
- **Which vision of the human being is inscribed**: {{an explicit or implicit vision of who is "the good user", "the user to be excluded", etc.}}

---

## 5. Phase 5 — The Five Practices: Operational Plan

### 5.1 Responsible design

| Decision | Who signs | Rollback possible? |
|----------|-----------|---------------------|
| {{...}} | {{...}} | {{...}} |

### 5.2 Human and social impact assessment (HSIA)

- **Methodology**: {{which framework we use, e.g., Canada's AIA, EU AI Act conformity, IEEE 7000}}
- **Timing**: {{when we perform HSIA: pre-design, pre-deploy, recurring}}
- **Metrics**: {{which impact indicators we monitor, beyond business KPIs}}

### 5.3 Inclusion of the most fragile

- **Under-represented groups identified**: {{...}}
- **Specific tests conducted**: {{...}}
- **Accessibility accommodations**: {{...}}
- **Languages / cultures supported**: {{...}}

### 5.4 Digital literacy of users

- **How we communicate what the system does**: {{onboarding, in-app explanation, tooltips}}
- **How we communicate what it does NOT do**: {{...}}
- **How we educate on the right to contest**: {{...}}

### 5.5 Orientation to justice and peace

- **Use cases explicitly prohibited in ToS**: {{...}}
- **Customer due diligence**: {{...}}
- **Suspension procedures in case of abuse**: {{...}}

---

## 6. Phase 6 — Guard: Post-Deploy Governance

### Chain of Accountability

| Type of decision | Identified responsible | Escalation procedure |
|------------------|------------------------|------------------------|
| {{...}} | {{name / role}} | {{...}} |

### Technical transparency

- [ ] Model card published: {{URL / date}}
- [ ] System card published: {{URL / date}}
- [ ] Audit logs accessible (internal): {{...}}
- [ ] Audit logs accessible (users on request): {{...}}

### Right to contest

- **How a user challenges a decision**: {{...}}
- **Guaranteed human response time**: {{X business days}}
- **Remedy procedure in case of documented error**: {{...}}

### Disarmament (cf. §110)

- **Independent audit**: {{frequency, who conducts it}}
- **External ethics board**: {{composition, real powers}}
- **Sunset clause**: {{under what conditions the system is to be suspended}}

---

## 7. The 7 Tests of Discernment — Outcome

| Test | Outcome | Reasoning | Corrective action |
|------|---------|-----------|---------------------|
| 1 — John Paul II (more human?) | 🟢 / 🟡 / 🔴 | {{...}} | {{...}} |
| 2 — Babel (making a name?) | 🟢 / 🟡 / 🔴 | {{...}} | {{...}} |
| 3 — Nehemiah (community with voice?) | 🟢 / 🟡 / 🔴 | {{...}} | {{...}} |
| 4 — Most Fragile (disposable protected?) | 🟢 / 🟡 / 🔴 | {{...}} | {{...}} |
| 5 — Accountability (who answers?) | 🟢 / 🟡 / 🔴 | {{...}} | {{...}} |
| 6 — Common House (sustainability?) | 🟢 / 🟡 / 🔴 | {{...}} | {{...}} |
| 7 — Disarmament (disputable, contestable?) | 🟢 / 🟡 / 🔴 | {{...}} | {{...}} |

---

## 8. Babel Anti-Patterns Detected (and Antidotes Applied)

| Anti-Pattern | Detected? | Antidote applied |
|--------------|-----------|--------------------|
| B1 — Making a name | {{yes / no / partial}} | {{...}} |
| B2 — Linguistic homologation | {{...}} | {{...}} |
| B3 — Efficiency sacrificing dignity | {{...}} | {{...}} |
| B4 — Opaque top-down decisions | {{...}} | {{...}} |
| B5 — Simulation replacing relationship | {{...}} | {{...}} |
| B6 — Grandiose construction without limit | {{...}} | {{...}} |
| B7 — Normalized technocracy | {{...}} | {{...}} |
| B8 — Opaque concentration of power | {{...}} | {{...}} |
| B9 — Urgency erasing discernment | {{...}} | {{...}} |

---

## 9. Team Summary and Recommendation

**Tally**: {{N PASS, M WARN, K FAIL}} out of 7 Tests.

**Final recommendation**:
- [ ] **PROCEED**: the construction site is well oriented. Maintain continuous governance. Next review: {{date}}.
- [ ] **PROCEED WITH CORRECTIONS**: publish with planned corrective actions by {{deadline}}. See §7.
- [ ] **PAUSE AND REVIEW**: mandatory mid-cycle review by {{deadline}}. See §7.
- [ ] **REDESIGN**: the project is not correctable without rethinking fundamental assumptions. See §7 for the FAILs.

### Team notes

{{Free space for reflections, documented disagreements, opinions of team members who want to leave a trace.}}

---

## 10. Signatures

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Master Builder (PM / Lead) | {{...}} | {{...}} | {{...}} |
| Guardian of Dignity (Ethics Lead) | {{...}} | {{...}} | {{...}} |
| Worker of the Common Good (Product) | {{...}} | {{...}} | {{...}} |
| Wall Keeper (Architect) | {{...}} | {{...}} | {{...}} |
| Prophet of the Common House (Sustainability) | {{...}} | {{...}} | {{...}} |
| Listener to the Last Ones (UX Research / DEI) | {{...}} | {{...}} | {{...}} |

---

## References

- **Full encyclical text**: https://www.vatican.va/content/leo-xiv/en/encyclicals/documents/20260515-magnifica-humanitas.html
- **Chapter 3 of the Encyclical** (AI focus): paragraphs 90-130.
- **Cantiere Neemia skill**: reference files in `references/`.
- **Declaration of the Dicastery for the Doctrine of the Faith**: *Dignitas Infinita* (2024).
- **Encyclical antecedents on AI and technology**: *Laudato Si'* (2015), *Fratelli Tutti* (2020).

---

*«To be builders of communion, not architects of Babel.»* — *Magnifica Humanitas* §16

*Document generated with the **Cantiere Neemia** skill. Skill version: 1.0 — 2026.*
