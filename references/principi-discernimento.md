# I 6 Principi della Dottrina Sociale — Tradotti in Checklist Operativa per Progetti di IA

*Estratti e operazionalizzati dal Capitolo 2 di Magnifica Humanitas, applicati alla progettazione di sistemi di intelligenza artificiale.*

---

## 1. Dignità della persona (§§50-58)

**Affermazione papale**: «Una dignità infinita, inalienabilmente fondata nel suo stesso essere, spetta a ciascuna persona umana, al di là di ogni circostanza e in qualunque stato o situazione si trovi» (§53, citando *Dignitas infinita*).

**Anti-ideologia da smascherare** (§51): l'idea che «ogni persona debba guadagnarsi o giustificare il proprio valore, al punto da attribuire maggior pregio a coloro che sono più efficienti e performanti».

### Checklist operativa

- [ ] Il sistema **non assegna mai un punteggio di "valore umano"** a una persona (creditworthiness algoritmica estesa a giudizi morali, social scoring, ecc.)
- [ ] In nessun caso d'uso la persona viene **ridotta a mezzo** per uno scopo del sistema (es. utenti come "engagement targets", lavoratori come "compute units")
- [ ] Anche in caso di **errore del modello**, la dignità della persona impattata è protetta (no public shaming, no permanenti effetti reputazionali da decisione automatica)
- [ ] Le **fragilità non sono "errori da correggere"** ma realtà da accompagnare (un modello di customer support tratta una persona confusa o anziana con lo stesso rispetto di un power user?)
- [ ] Il sistema **non chiede alla persona di "dimostrare la propria utilità"** per accedere a un servizio essenziale

### Indicatori di violazione (red flags)

- Linguaggio nel codice o documentazione che usa termini come "tier", "vip", "low-value user" applicati a esseri umani
- Pipeline che escludono utenti per "non profitability"
- Sistemi che esigono comportamento "ottimale" per fornire il servizio

---

## 2. Bene Comune (§§59-64)

**Affermazione papale**: «Il bene comune non coincide con la somma dei vantaggi dei singoli, né con l'incrocio dei loro interessi particolari; è un bene più grande, che appartiene a tutti» (§60). È un *plus* relazionale (§61).

**Specifico IA** (§108): «L'IA tende ad accrescere soprattutto il potere di chi dispone già di risorse economiche, competenze e accesso ai dati. […] piccoli gruppi molto influenti possono orientare informazione e consumi, condizionare processi democratici».

### Checklist operativa

- [ ] Il valore generato dal sistema è **un *plus* condiviso** o un vantaggio per pochi a spese di molti?
- [ ] Esiste una **mappa esplicita dei beneficiari diretti e indiretti**?
- [ ] Il progetto **non concentra ulteriore potere** in attori già dominanti senza meccanismi di redistribuzione?
- [ ] Esistono **forme di partecipazione** dei beneficiari nella governance del sistema (advisory board, user councils, audit di comunità)?
- [ ] Il sistema **rispetta i processi democratici** (non produce micro-targeting politico opaco, non amplifica disinformazione)?

### Indicatori di violazione (red flags)

- Business model interamente basato su esternalità negative
- Zero meccanismi di coinvolgimento degli stakeholder esterni al business
- Il "successo" è misurato solo come revenue/engagement senza metriche di welfare

---

## 3. Destinazione universale dei beni (§§65-67)

**Affermazione papale**: «Tra i beni che sono universalmente destinati a tutti, dobbiamo annoverare anche le nuove forme di proprietà: brevetti, algoritmi, piattaforme digitali, infrastrutture tecnologiche, dati» (§67).

**Specifico IA** (§108): «La proprietà dei dati non può essere affidata solo a privati, ma va regolamentata. Essi sono frutto del contributo di molti».

### Checklist operativa

- [ ] I **dati di addestramento** sono stati ottenuti con consenso o con base legale legittima? Le persone i cui dati sono usati hanno una qualche forma di restituzione?
- [ ] Il **modello/sistema** prevede una qualche forma di accesso ridotto/gratuito per chi non può permetterselo (open weights, tier accademico, accesso ONG)?
- [ ] La **conoscenza prodotta** (insight, embeddings, modelli derivati) resta totalmente proprietaria o condivide qualcosa con la comunità?
- [ ] Stiamo **estraendo valore da una conoscenza pubblica** (Wikipedia, paper accademici, codice open source) senza restituire nulla?

### Indicatori di violazione (red flags)

- Training set scraped senza alcuna policy etica
- Risultati interamente chiusi malgrado l'origine pubblica dei dati
- Pricing model che esclude strutturalmente paesi a basso reddito, ricerca, terzo settore

---

## 4. Sussidiarietà (§§68-72)

**Affermazione papale specifica per il digitale** (§71): «Il livello che assorbe competenze, dati e capacità decisionale è costituito da aziende e piattaforme, che definiscono condizioni di accesso, regole di visibilità, forme di relazione e perfino opportunità economiche. La sussidiarietà chiede che tali processi non si impongano dall'alto in modo opaco e unilaterale».

### Checklist operativa

- [ ] Il sistema **non assorbe decisioni** che dovrebbero rimanere alle persone/comunità più vicine al problema (un'IA medica che diagnostica senza interlocuzione col medico? un'IA scolastica che valuta senza il docente?)
- [ ] Esiste **trasparenza algoritmica** ai livelli appropriati (model card pubblica, system card, eventualmente audit indipendenti)?
- [ ] Le comunità locali/intermedi hanno **strumenti di ricorso** efficaci (non solo formali)?
- [ ] L'**accesso ai dati** generati dagli utenti è regolato? Gli utenti possono esportarli, cancellarli, portarli altrove?
- [ ] La progettazione ha **coinvolto rappresentanze locali**, non solo HQ globale?

### Indicatori di violazione (red flags)

- Black box totale ("trust us, it's better")
- Termini di servizio unilaterali e non negoziabili
- Decisioni che incidono su un'intera categoria professionale prese senza dialogo con quella categoria

---

## 5. Solidarietà (§§73-76)

**Affermazione papale**: «La solidarietà chiede che le scelte in materia di dati, algoritmi, piattaforme e intelligenza artificiale tengano conto non solo del vantaggio immediato di alcuni, ma dell'impatto sull'insieme dei popoli e sulle generazioni che verranno» (§76).

«Riconoscere il lavoro invisibile, spesso sfruttato, che alimenta i modelli algoritmici» (§109).

### Checklist operativa

- [ ] Il sistema **riconosce esplicitamente il lavoro umano** che lo alimenta (data labelers, RLHF workers, content moderators)? Quale paga ricevono? In quali condizioni?
- [ ] Stiamo **costruendo dipendenze** unilaterali (clienti che non possono più tornare indietro)?
- [ ] La **solidarietà intergenerazionale** è considerata: stiamo lasciando ai successori un sistema mantenibile, documentato, comprensibile?
- [ ] Verso paesi/regioni con minore potere tecnologico: stiamo **aiutando a costruire capacità locali** o creando colonialismo digitale?

### Indicatori di violazione (red flags)

- Catena di subfornitori invisibile/non auditata
- Lock-in tecnologico estremo
- Estrazione di valore da paesi in via di sviluppo senza ritorno

---

## 6. Giustizia Sociale (§§77-81)

**Affermazione papale specifica** (§80): «La giustizia esige che si impedisca la nascita di nuove forme di esclusione e privazione di libertà: persone e popoli a cui è negato o ostacolato l'accesso alle tecnologie di base, comunità esposte a sorveglianza invasiva, gruppi sociali penalizzati da algoritmi opachi che riproducono pregiudizi e discriminazioni».

«Cultura dello *scarto*» (§78) come categoria critica.

### Checklist operativa

- [ ] Il modello è stato **testato su gruppi sotto-rappresentati** (etnici, linguistici, di abilità, di età, di reddito)?
- [ ] Esistono **fairness metrics** appropriate al dominio? Sono documentate?
- [ ] Il sistema può essere usato per **sorveglianza di massa**? Esiste una clausola d'uso che lo vieta?
- [ ] Le persone "scartate" dall'algoritmo (loan denied, application rejected, content removed) ricevono una **spiegazione comprensibile** e un **canale di ricorso umano**?
- [ ] Stiamo intervenendo in un dominio storicamente segnato da ingiustizie (giustizia penale, immigrazione, welfare)? Quali **cautele rafforzate** applichiamo?

### Indicatori di violazione (red flags)

- Vendita a regimi autoritari senza due diligence sui diritti umani
- Predictive policing senza audit indipendente
- Sistemi di welfare automatizzati senza diritto di appello reale

---

## I 4 modi di "edificare nel bene" (§§11-14)

Oltre ai 6 principi, l'enciclica propone in §§11-14 quattro **atteggiamenti operativi**:

### 1. Edificare sulla roccia: orientamento di senso
Dichiarare esplicitamente la **mission etica** del progetto, non solo i KPI di business. Avere un *telos*.

### 2. Accettare il limite e la fragilità (§12)
Non vendere il sistema come "soluzione totale". Documentare *che cosa non può fare*. Resistere alla tentazione del "potenziamento senza limiti".

### 3. Corresponsabilità coraggiosa (§13)
Distribuire il lavoro e la responsabilità: «a ciascuno il suo tratto di muro». Non una persona/team che decide tutto. **Sinodalità tecnica**.

### 4. Linguaggio evangelico (§14)
Chiarezza che illumina, franchezza che apre vie. Non entusiasmi ingenui ("rivoluzionerà tutto"), non paure sterili ("ci ucciderà tutti"). **Linguaggio veritiero sull'IA**, sia nei materiali di marketing che nelle interfacce utente.

---

## Come usare questo file

- In **Fase 4 (Progettare)**: usa le checklist per verificare l'architettura proposta
- In **Fase 5 (Costruzione operativa)**: trasforma ogni "Indicatore di violazione" in un'azione preventiva del piano operativo
- Nei **7 Test finali**: incrocia le violazioni gravi con i Test 1-4 (Giovanni Paolo II, Babele, Neemia, Più Fragile)

Ogni violazione di un principio della DSC **non è una "questione etica astratta"**: è un **debito tecnico-sociale** che, prima o poi, si pagherà in fiducia, controversie, e in qualche caso, in danni umani.
