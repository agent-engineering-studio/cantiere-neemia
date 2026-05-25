# Charter del Cantiere — Template di Output

*Documento finale prodotto dalla skill `cantiere-neemia` al termine del workflow a 6 fasi. Da consegnare come `.md` o convertire in `.docx` per la condivisione con team, comitati etici, board di governance.*

> Personalizzare le sezioni in **{{parentesi graffe}}** con i contenuti specifici del progetto.

---

# Charter di Discernimento del Cantiere
## Progetto: {{NOME PROGETTO}}

**Versione**: {{1.0 / data}}
**Team**: {{nomi/ruoli}}
**Periodo coperto**: {{milestone / sprint / release}}
**Quadro di riferimento**: Cantiere Neemia, framework di discernimento ispirato all'Enciclica *Magnifica Humanitas* di Papa Leone XIV (15 maggio 2026).

---

## 0. Sintesi Esecutiva (1 paragrafo)

{{Il progetto X mira a Y, servendo le persone Z, con un'architettura W. Al termine del discernimento Cantiere Neemia, i 7 Test producono N PASS, M WARN, K FAIL. La raccomandazione del team è: [PROCEDERE / PROCEDERE CON CORREZIONI / RIDISEGNARE]. Vedi sintesi dettagliata al §9.}}

---

## 1. Fase 1 — Pregare: Purpose Statement

### Le 4 domande fondamentali

| Domanda | Risposta |
|---------|----------|
| Dove stiamo andando? | {{descrizione traiettoria 3-5 anni}} |
| Verso quale meta? | {{telos del progetto, valore creato}} |
| Quale direzione come comunità? | {{quale "comunità" è coinvolta, chi decide}} |
| Chi non possiamo perdere? | {{persone/gruppi che rischiano di essere lasciati indietro}} |

### Mission etica (firmata dal team)

> {{Una dichiarazione di 3-5 righe che esprime il valore umano fondamentale che il progetto vuole servire. NON un value proposition di marketing, ma una dichiarazione di intenti etica. Firmata da: ___}}

### Ciò che il progetto NON farà

- {{esempio: non venderemo il sistema a forze di polizia per identificazione biometrica}}
- {{esempio: non automatizzeremo decisioni che richiedono giudizio clinico complesso}}
- {{esempio: non venderemo i dati degli utenti a terze parti}}

---

## 2. Fase 2 — Esaminare in silenzio le rovine: Mappa del Contesto

### Il problema reale

{{Descrizione 1 paragrafo del problema umano che il progetto affronta. NON la features list: il bisogno.}}

### Asimmetrie di potere identificate

| Attore | Forma di potere | Implicazioni per il progetto |
|--------|-----------------|------------------------------|
| {{es: piattaforma X}} | {{controllo dati}} | {{come ci interfacciamo}} |
| {{es: regolatore Y}} | {{normativo}} | {{compliance}} |
| {{...}} | {{...}} | {{...}} |

### Pregiudizi storici nel dominio

{{Quali bias storici sono presenti nei dati / nelle pratiche del settore in cui interveniamo. Esempio: il settore creditizio storicamente discrimina certi gruppi → dobbiamo applicare cautele specifiche.}}

### Soluzioni esistenti studiate

- {{soluzione A: cosa fa bene, cosa fa male, cosa ci insegna}}
- {{soluzione B: ...}}

---

## 3. Fase 3 — Convocare le famiglie: Stakeholder Map

### Cerchio 1 — Chi costruisce

| Stakeholder | Ruolo | Responsabilità |
|-------------|-------|----------------|
| {{...}} | {{...}} | {{...}} |

### Cerchio 2 — Chi usa direttamente

| Gruppo | Sessioni di consultazione svolte | Cosa abbiamo imparato | Cambiamenti di design causati |
|--------|----------------------------------|------------------------|-------------------------------|
| {{utenti tipo A}} | {{N sessioni / metodologia}} | {{insight}} | {{change}} |
| {{...}} | {{...}} | {{...}} | {{...}} |

### Cerchio 3 — Chi subisce impatto indiretto

| Gruppo | Modalità di consultazione | Esito |
|--------|---------------------------|-------|
| {{lavoratori sostituibili}} | {{focus group / open letter / advisory board}} | {{...}} |
| {{comunità impattate}} | {{...}} | {{...}} |

> **Test critico**: se il Cerchio 3 NON è stato consultato, dichiararlo qui esplicitamente. È un debito da pagare prima del go-live.

---

## 4. Fase 4 — Progettare: Architettura del Cantiere

### Architettura tecnica

{{Diagramma o descrizione testuale dei componenti principali. Va bene sintetico, l'architettura tecnica dettagliata vive altrove. Qui ci interessa MAPPARE i componenti che decidono cose che impattano persone.}}

### Componenti che incidono su persone

| Componente | Cosa decide / produce | Sui cui diritti / opportunità impatta | Human-in-the-loop? |
|------------|------------------------|----------------------------------------|---------------------|
| {{...}} | {{...}} | {{...}} | {{sì/no/quando}} |

### Valori inscritti nel design

Per ciascun componente che decide qualcosa, dichiarare:

- **Cosa ottimizza**: {{...}}
- **Cosa NON ottimizza**: {{...}}
- **Quale visione dell'umano è inscritta**: {{una visione esplicita o implicita di chi è "l'utente buono", "l'utente da escludere", ecc.}}

---

## 5. Fase 5 — Le Cinque Prassi: Piano Operativo

### 5.1 Progettazione responsabile

| Decisione | Chi firma | Rollback possibile? |
|-----------|-----------|---------------------|
| {{...}} | {{...}} | {{...}} |

### 5.2 Valutazione d'impatto umano e sociale (HSIA)

- **Metodologia**: {{quale framework usiamo, e.g. AIA del Canada, EU AI Act conformity, IEEE 7000}}
- **Tempi**: {{quando facciamo HSIA: pre-design, pre-deploy, ricorrente}}
- **Metriche**: {{quali indicatori di impatto monitoriamo, oltre alle KPI di business}}

### 5.3 Inclusione dei più fragili

- **Gruppi sotto-rappresentati identificati**: {{...}}
- **Test specifici condotti**: {{...}}
- **Accomodamenti accessibilità**: {{...}}
- **Lingue / culture supportate**: {{...}}

### 5.4 Alfabetizzazione digitale degli utenti

- **Come comunichiamo cosa fa il sistema**: {{onboarding, in-app explanation, tooltips}}
- **Come comunichiamo cosa NON fa**: {{...}}
- **Come educhiamo al diritto di contestazione**: {{...}}

### 5.5 Orientamento a giustizia e pace

- **Use case esplicitamente vietati nei ToS**: {{...}}
- **Due diligence sui clienti**: {{...}}
- **Procedure di sospensione in caso di abuso**: {{...}}

---

## 6. Fase 6 — Custodire: Governance Post-Deploy

### Chain of Accountability

| Tipologia di decisione | Responsabile identificato | Procedura di escalation |
|------------------------|---------------------------|--------------------------|
| {{...}} | {{nome / ruolo}} | {{...}} |

### Trasparenza tecnica

- [ ] Model card pubblicata: {{URL / data}}
- [ ] System card pubblicata: {{URL / data}}
- [ ] Audit logs accessibili (interni): {{...}}
- [ ] Audit logs accessibili (utenti su richiesta): {{...}}

### Diritto di contestazione

- **Come un utente impugna una decisione**: {{...}}
- **Tempo di risposta umana garantito**: {{X giorni lavorativi}}
- **Procedura di rimedio in caso di errore documentato**: {{...}}

### Disarmo (cfr. §110)

- **Audit indipendente**: {{periodicità, chi lo conduce}}
- **Board etico esterno**: {{composizione, poteri reali}}
- **Sunset clause**: {{a quali condizioni il sistema va sospeso}}

---

## 7. I 7 Test di Discernimento — Esito

| Test | Esito | Motivazione | Azione correttiva |
|------|-------|-------------|--------------------|
| 1 — Giovanni Paolo II (più umano?) | 🟢 / 🟡 / 🔴 | {{...}} | {{...}} |
| 2 — Babele (farsi un nome?) | 🟢 / 🟡 / 🔴 | {{...}} | {{...}} |
| 3 — Neemia (comunità con voce?) | 🟢 / 🟡 / 🔴 | {{...}} | {{...}} |
| 4 — Più Fragile (scartabili protetti?) | 🟢 / 🟡 / 🔴 | {{...}} | {{...}} |
| 5 — Accountability (chi rende conto?) | 🟢 / 🟡 / 🔴 | {{...}} | {{...}} |
| 6 — Casa Comune (sostenibilità?) | 🟢 / 🟡 / 🔴 | {{...}} | {{...}} |
| 7 — Disarmo (discutibile e contestabile?) | 🟢 / 🟡 / 🔴 | {{...}} | {{...}} |

---

## 8. Anti-Pattern Babele Rilevati (e Antidoti Applicati)

| Anti-Pattern | Rilevato? | Antidoto applicato |
|--------------|-----------|--------------------|
| B1 — Farsi un nome | {{sì/no/parziale}} | {{...}} |
| B2 — Omologazione linguistica | {{...}} | {{...}} |
| B3 — Efficienza che sacrifica dignità | {{...}} | {{...}} |
| B4 — Decisione opaca dall'alto | {{...}} | {{...}} |
| B5 — Simulazione che sostituisce relazione | {{...}} | {{...}} |
| B6 — Costruzione grandiosa senza limite | {{...}} | {{...}} |
| B7 — Tecnocrazia normalizzata | {{...}} | {{...}} |
| B8 — Concentrazione opaca di potere | {{...}} | {{...}} |
| B9 — Urgenza che cancella discernimento | {{...}} | {{...}} |

---

## 9. Sintesi e Raccomandazione del Team

**Conteggio**: {{N PASS, M WARN, K FAIL}} sui 7 Test.

**Raccomandazione finale**:
- [ ] **PROCEDERE**: il cantiere è ben orientato. Mantenere governance continua. Prossima review: {{data}}.
- [ ] **PROCEDERE CON CORREZIONI**: pubblicare con azioni correttive pianificate entro {{deadline}}. Vedi §7.
- [ ] **PAUSA E REVISIONE**: mid-cycle review obbligatoria entro {{deadline}}. Vedi §7.
- [ ] **RIDISEGNARE**: il progetto non è correggibile senza ripensare assunti fondamentali. Vedi §7 per i FAIL.

### Note del team

{{Spazio libero per riflessioni, dissensi documentati, opinioni dei membri del team che vogliono lasciare traccia.}}

---

## 10. Firme

| Ruolo | Nome | Firma | Data |
|-------|------|-------|------|
| Mastro Costruttore (PM/Lead) | {{...}} | {{...}} | {{...}} |
| Custode della Dignità (Ethics Lead) | {{...}} | {{...}} | {{...}} |
| Operaio del Bene Comune (Product) | {{...}} | {{...}} | {{...}} |
| Guardiano delle Mura (Architect) | {{...}} | {{...}} | {{...}} |
| Profeta della Casa Comune (Sustainability) | {{...}} | {{...}} | {{...}} |
| Ascoltatore degli Ultimi (UX Research / DEI) | {{...}} | {{...}} | {{...}} |

---

## Riferimenti

- **Enciclica integrale**: https://www.vatican.va/content/leo-xiv/it/encyclicals/documents/20260515-magnifica-humanitas.html
- **Capitolo 3 dell'Enciclica** (focus IA): paragrafi 90-130.
- **Skill Cantiere Neemia**: file di riferimento in `references/`.
- **Dichiarazione del Dicastero per la Dottrina della Fede**: *Dignitas infinita* (2024).
- **Antecedenti enciclici sull'IA e tecnica**: *Laudato si'* (2015), *Fratelli tutti* (2020).

---

*«Essere costruttori di comunione, non architetti di Babele.»* — *Magnifica Humanitas* §16

*Documento generato con la skill **Cantiere Neemia**. Versione skill: 1.0 — 2026.*
