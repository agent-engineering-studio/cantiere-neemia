# I 7 Test di Discernimento del Cantiere

*Il "collaudo finale" del progetto IA. Da eseguire al termine delle 6 fasi del workflow. Per ciascun test: PASS / WARN / FAIL + motivazione + azione correttiva.*

---

## Come si usano

Ogni test è formato da:

- **La domanda fondamentale** (presa o derivata dal testo dell'enciclica)
- **3 criteri operativi** che permettono di rispondere
- **Le 3 risposte possibili**:
  - 🟢 **PASS** — i 3 criteri sono soddisfatti, oppure 2 su 3 con una giustificazione robusta
  - 🟡 **WARN** — meno di 2 criteri soddisfatti, o uno gravemente carente, ma il progetto è correggibile entro il prossimo ciclo
  - 🔴 **FAIL** — almeno un criterio è violato in modo strutturale, non risolvibile senza rivedere l'architettura/business model

**Regola d'oro**: un singolo FAIL su test 1, 4 o 5 → il progetto va **ridisegnato**, non solo "migliorato". Tre WARN cumulativi → revisione di mid-cycle obbligatoria.

---

## Test 1 — Il Test di Giovanni Paolo II

**Riferimento**: *Magnifica Humanitas* §129, citando *Redemptor hominis*.

> **«Questo sistema rende la vita umana, in ogni suo aspetto, "più umana"? La rende più "degna dell'uomo"?»**

### Criteri

1. **Più umana nelle relazioni**: il sistema *aumenta* la qualità delle relazioni interpersonali invece di sostituirle?
2. **Più umana nel lavoro**: il sistema *valorizza* le capacità di chi lo usa, anziché renderle obsolete senza percorso di transizione?
3. **Più degna nei momenti difficili**: anche nei casi di errore, fallimento o vulnerabilità dell'utente, la persona viene trattata con rispetto e cura?

### Esempi di applicazione

- **PASS**: assistant medico che fornisce al medico evidence-based, lasciandogli la decisione clinica e dialogica col paziente.
- **WARN**: tool di productivity che velocizza il lavoro ma elimina momenti di riflessione e creatività.
- **FAIL**: companion AI marketizzato come sostituto di relazioni umane verso utenti in solitudine.

---

## Test 2 — Il Test di Babele

**Riferimento**: *Magnifica Humanitas* §§7, 10.

> **«In questo progetto, stiamo cercando di "farci un nome"? Stiamo edificando sull'orgoglio e l'omologazione?»**

### Criteri

1. **Intento dichiarato**: il purpose statement è centrato sul valore creato per persone reali, non sul posizionamento competitivo / la dominanza?
2. **Diversità ordinata**: il sistema permette pluralità di usi, di voci, di interpretazioni — o omologa tutto a un'unica modalità?
3. **Linguaggio sobrio**: il marketing e la documentazione evitano toni messianici ("rivoluzionerà tutto", "cambierà il mondo")?

### Esempi di applicazione

- **PASS**: progetto open source che dichiara: "vogliamo aiutare gli insegnanti italiani delle scuole medie a preparare lezioni di storia in metà del tempo".
- **WARN**: progetto con purpose chiaro ma marketing copy enfatico ("AI-native, leader of the industry").
- **FAIL**: progetto il cui scope cresce continuamente per "essere primi", senza chiarezza su chi serve davvero.

---

## Test 3 — Il Test di Neemia

**Riferimento**: *Magnifica Humanitas* §8.

> **«La comunità impattata ha avuto voce nel design? Stiamo ricostruendo i legami prima delle pietre?»**

### Criteri

1. **Stakeholder ascoltati prima**: almeno gli stakeholder del Cerchio 2 (utenti diretti) e del Cerchio 3 (impatti indiretti) sono stati ascoltati **prima** del primo prototipo, non solo per validazione finale?
2. **Voce documentata**: esiste documentazione di come il contributo degli stakeholder ha **effettivamente cambiato** il design (non solo "ne abbiamo tenuto conto")?
3. **Legami prima delle pietre**: il progetto rafforza le relazioni esistenti nella comunità impattata, o le sostituisce / le indebolisce?

### Esempi di applicazione

- **PASS**: AI per supporto educativo co-progettato con un panel di insegnanti, genitori, studenti, con design changes documentati dopo ogni consultazione.
- **WARN**: AI con user research approfondita ma solo con utenti primari, mai con chi subisce impatti indiretti.
- **FAIL**: AI per HR rilasciato a un'azienda senza alcun dialogo con i sindacati o i rappresentanti dei lavoratori.

---

## Test 4 — Il Test del Più Fragile

**Riferimento**: *Magnifica Humanitas* §§77-81, 104.

> **«Le persone più vulnerabili sono protette dagli output di questo sistema? Esistono "scartabili"?»**

### Criteri

1. **Test su gruppi sotto-rappresentati**: il modello è stato esplicitamente testato su minoranze linguistiche, etniche, di abilità, di età, di reddito presenti nei suoi casi d'uso?
2. **Soglia di dignità minima**: esiste una qualità di servizio garantita anche per gli utenti meno profittevoli, e questa qualità è misurata?
3. **Diritto di ricorso**: chi riceve un output negativo (denied, rejected, removed) ha accesso a una spiegazione comprensibile e a una revisione umana entro tempi ragionevoli?

### Esempi di applicazione

- **PASS**: sistema bancario di credit scoring con fairness audit pubblico, escalation umana automatica per casi al confine, spiegazione standard.
- **WARN**: sistema di content moderation con appeal possibile ma con tempi di risposta > 14 giorni.
- **FAIL**: predictive policing applicato in comunità storicamente discriminate, senza audit indipendente, senza diritto di sapere di essere stati profilati.

---

## Test 5 — Il Test dell'Accountability

**Riferimento**: *Magnifica Humanitas* §§102-103, 105.

> **«Per ogni decisione automatizzata che impatta diritti / opportunità / reputazione / libertà, esiste un essere umano identificabile che può essere chiamato a rendere conto?»**

### Criteri

1. **Chain of accountability documentata**: esiste un documento che, per ogni tipologia di decisione del sistema, identifica chi nell'organizzazione ne risponde (legalmente, etico, operativo)?
2. **Motivabilità**: le decisioni sono motivabili a posteriori? Esistono audit logs sufficienti?
3. **Rimedi efficaci**: in caso di errore documentato, esistono procedure di rimedio per la persona impattata (compensazione, ripristino, scuse, modifica del modello)?

### Esempi di applicazione

- **PASS**: hospital AI con explainability layer, audit trail completo, comitato etico interno con potere reale di sospendere features.
- **WARN**: sistema con audit logs ma senza chain of accountability chiara verso l'esterno.
- **FAIL**: black box totale, ToS che esonerano l'azienda da "errori dell'IA", nessuna persona identificabile responsabile.

---

## Test 6 — Il Test della Casa Comune

**Riferimento**: *Magnifica Humanitas* §101 (esplicito sull'IA), §§82-85 (sviluppo umano integrale).

> **«L'impatto ambientale di questo sistema è proporzionato al valore creato? Stiamo rispettando le generazioni future?»**

### Criteri

1. **Right-sizing del modello**: il modello usato è proporzionato al task? Stiamo evitando overhead inutile (LLM enormi per task che potrebbero risolvere modelli piccoli)?
2. **Misurazione dell'impronta**: stiamo misurando e reportando energia, acqua, CO₂ consumati dal training e dall'inference?
3. **Sostenibilità a lungo termine**: il sistema è progettato per essere mantenibile, evolvibile, dismissibile — o accumula debito tecnico e ambientale?

### Esempi di applicazione

- **PASS**: enterprise AI che usa un small fine-tuned model per il 90% delle query, cascadando al large model solo per i casi complessi, con report ESG pubblico.
- **WARN**: uso di LLM frontier per task che potrebbero essere risolti da modelli più piccoli, senza giustificazione documentata.
- **FAIL**: training di modelli giganti senza necessità reale, in datacenter senza energia rinnovabile, per casi d'uso "perché tutti lo fanno".

---

## Test 7 — Il Test del Disarmo

**Riferimento**: *Magnifica Humanitas* §110.

> **«Questo sistema è discutibile, contestabile, abitabile? Stiamo restituendolo alla pluralità delle culture umane, o lo stiamo trasformando in monopolio?»**

### Criteri

1. **Discutibile**: esistono materiali pubblici (model card, system card, paper, audit) che permettono a esterni di criticare il sistema su base informata?
2. **Contestabile**: esistono board, audit indipendenti, forum dove il sistema può essere realmente messo in discussione, non solo "lodato"?
3. **Abitabile**: il sistema permette a culture/comunità diverse di usarlo in modi diversi, o impone un'unica modalità ed estetica?

### Esempi di applicazione

- **PASS**: AI con model card dettagliata, paper pubblicato, audit indipendente annuale, multiple modalità di interazione localizzate.
- **WARN**: AI con buona trasparenza tecnica ma senza forum di critica esterna.
- **FAIL**: AI proprietaria con ToS che impediscono benchmark, nessun audit indipendente accettato, una sola modalità di uso, lock-in totale.

---

## Output del Collaudo

A fine workflow, compila la **tabella riassuntiva**:

| Test | Esito | Motivazione | Azione |
|------|-------|-------------|--------|
| 1 — Giovanni Paolo II | 🟢/🟡/🔴 | … | … |
| 2 — Babele | 🟢/🟡/🔴 | … | … |
| 3 — Neemia | 🟢/🟡/🔴 | … | … |
| 4 — Più Fragile | 🟢/🟡/🔴 | … | … |
| 5 — Accountability | 🟢/🟡/🔴 | … | … |
| 6 — Casa Comune | 🟢/🟡/🔴 | … | … |
| 7 — Disarmo | 🟢/🟡/🔴 | … | … |

### Sintesi finale

- **7 PASS**: il cantiere è ben orientato. Procedere, mantenere governance continua.
- **5-6 PASS + WARN**: pubblicare con azioni correttive pianificate.
- **3-4 PASS**: pausa, revisione di team, mid-cycle review.
- **< 3 PASS**, o **1 FAIL su test 1/4/5**: il progetto va **ridisegnato**. Non si tratta di "tunare", ma di rivedere assunti.

---

*«Se la risposta è "sì", allora possiamo riconoscervi una possibilità buona da abitare con responsabilità, in un cammino di ricostruzione paziente e condivisa, sul modello della rinascita di Gerusalemme narrata nel libro di Neemia. Se invece la potenza cresce mentre il cuore si inaridisce e i legami si spezzano, allora siamo davanti a una nuova forma di Babele.»* — *Magnifica Humanitas* §129
