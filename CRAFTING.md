# CRAFTING — Impero di Carte

Reparto: Claude · Stato: **PROPOSTA, in attesa di approvazione di Nicholas** · `index.html` non ancora toccato.

Scelte di Nicholas (22/12/2026):
- **Banco da lavoro** + **materiali lavorati**.
- Fabbricano **gli abitanti, su ordine del giocatore** (come per le costruzioni).
- Ricette sbloccate **con le ere e le scoperte**.
- Progetto e codice: Claude.

Regole del gioco che restano valide: niente timer, niente sconfitta, niente punizioni, schede a schermo intero e mai interfacce a scorrimento.

---

## 1. Cosa c'è già (letto da `index.html`, commit `7571bd1`)
- **Materiali base:** legno, pietra, cibo (`state.stocks`). La capienza dipende dal Deposito, ed è maggiore con il Granaio (`stockCap`).
- **Cantieri:** ogni carta-ordine crea un cantiere su un lotto; gli abitanti raccolgono i materiali, li portano e costruiscono (`createProject` → `updateProjects` → `completeProject`).
- **15 carte attrezzo** (Coltello, Lancia, Corda, Slitta, Torcia, Aratro, Falce, Telaio, Ascia di Bronzo, Carro…): si costruiscono come un cantiere **su un lotto** e poi danno un bonus permanente (`state.tools`).
- **Ere:** Pietra → Agricoltura (scoperta Vasi d'argilla + Pozzo, oppure Semi + Orto) → Bronzo (livello 5 + Grano + Casa + Forno/Mercatino).
- **Abilità degli abitanti:** raccolta, caccia, costruzione (`gainSkill`).

Il crafting si aggancia a tutto questo senza cambiare le regole esistenti.

---

## 2. L'idea in breve
1. Si costruisce il **Banco da lavoro**, una carta-edificio dell'età della Pietra.
2. Toccando il Banco si apre la scheda **Banco**, a schermo intero e a pagine.
3. Scegli una **ricetta** e dai l'ordine (es. "Fibre intrecciate ×3").
4. Un abitante libero prende i materiali dal Deposito, va al Banco, lavora (animazione) e posa il risultato nel Deposito.
5. I **materiali lavorati** servono per le **utilità**: oggetti permanenti fabbricati al Banco, che non occupano lotti e danno piccoli vantaggi alla cittadina.
6. Con le ere e le scoperte il Banco impara ricette nuove. Quelle future si vedono come sagome con "???" (scoperte a sorpresa), mai con un conto alla rovescia.

Niente si rovina e niente scade. Se mancano materiali, l'ordine aspetta tranquillo in coda.

---

## 3. Materiali lavorati (proposta, numeri da bilanciare)
Si conservano nel Deposito, con una capienza propria più piccola.

| Era | Materiale | Ricetta | Si sblocca con |
|---|---|---|---|
| Pietra | **Fibre intrecciate** | 2 legno → 1 | Banco da lavoro |
| Pietra | **Selce lavorata** | 2 pietra → 1 | Banco da lavoro |
| Pietra | **Pelli conciate** | 2 cibo → 1 | Lancia o Arco (caccia) |
| Agricoltura | **Vasellame** | 2 pietra + 1 legno → 1 | Scoperta Vasi d'argilla, oppure Forno |
| Agricoltura | **Paglia** | 2 cibo → 1 | Campo di Grano |
| Agricoltura | **Farina** | 2 cibo → 1 | Mulino a Mano |
| Bronzo | **Lingotti di bronzo** | 3 pietra + 1 legno → 1 | Forgia |
| Bronzo | **Assi di legno** | 3 legno → 1 | Ascia di Bronzo |

Le due strade dell'Agricoltura restano diverse: chi sceglie l'argilla ha subito il Vasellame, chi sceglie i semi arriva prima a Paglia e Farina.

---

## 4. Utilità del Banco (proposta, effetti da bilanciare)
Un esemplare ciascuna, permanente, visibile nella cittadina (sul Banco, vicino al fuoco o alle case).

| Era | Utilità | Costo | Effetto proposto |
|---|---|---|---|
| Pietra | Stuoie intrecciate | 3 fibre | gli abitanti si riposano più in fretta |
| Pietra | Otri di pelle | 2 pelli | +6 capienza cibo |
| Pietra | Lame di selce | 2 selce + 1 legno | raccolta del cibo un po' più veloce |
| Pietra | Collane d'osso e conchiglie | 1 selce + 1 fibre | +felicità, legami più rapidi |
| Agricoltura | Giare d'argilla | 2 vasellame | +capienza cibo |
| Agricoltura | Cesti di paglia | 2 paglia + 1 fibre | si trasporta più cibo per viaggio |
| Agricoltura | Pane del forno | 2 farina (serve il Forno) | +felicità costante (non si consuma) |
| Bronzo | Utensili di bronzo | 1 lingotto + 1 assi | costruzione più veloce |
| Bronzo | Monili di bronzo | 2 lingotti | +felicità, i viandanti arrivano più spesso |

Ogni utilità fabbricata dà esperienza alla cittadina, come gli attrezzi.

---

## 5. Come lavorano gli abitanti
- Priorità: **prima i cantieri, poi il Banco**. Un abitante senza lavoro di cantiere prende il primo ordine del Banco. Con 2 abitanti all'inizio la cittadina non si blocca mai.
- Ciclo: prende i materiali dal Deposito → li porta al Banco → lavora qualche secondo → posa il risultato nel Deposito.
- Nuova abilità **artigianato**: chi lavora spesso al Banco diventa un po' più veloce.
- Se mancano i materiali, l'ordine aspetta e gli abitanti continuano a raccoglierli (come già fanno per i cantieri).
- Opzione: **scorta minima** ("tieni sempre 3 fibre"). Gli abitanti la rifanno da soli quando scende, senza ordini ripetuti.

---

## 6. La scheda Banco (interfaccia)
- Schermo intero, con **schede** in alto: Materiali · Utilità · (Coda).
- Ricette in una **griglia a pagine** con frecce, **mai a scorrimento**.
- Ogni ricetta è una piccola carta: ingredienti → risultato, tempo, quanto ne hai.
- Ricette bloccate: sagoma scura con "???" e un indizio morbido ("si impara con un'era nuova").
- Coda: al massimo 5 ordini, ognuno annullabile senza perdite (i materiali già presi tornano nel Deposito).

---

## 7. Coop e salvataggio
- I nuovi comandi passano da `applyOrder` (fetta 1 della coop): `{t:"fabbrica",ricetta,quantita}`, `{t:"annullaFabbrica",id}`, `{t:"scortaMinima",materiale,n}`. Così il crafting è già pronto per la coop.
- Nel salvataggio entrano i materiali lavorati, la coda del Banco e le utilità fabbricate. Le partite vecchie si caricano lo stesso, con i nuovi valori a zero.

---

## 8. Fette di implementazione (dopo l'approvazione)
Ogni fetta è piccola e si prova da sola. Nessuna release senza ok di Nicholas.

| # | Fetta | Come si verifica |
|---|---|---|
| C1 | Carta Banco da lavoro + edificio 3D + 3 materiali Pietra in scorta + scheda Banco + ordine `fabbrica` (lavoro ancora istantaneo) + salvataggio | ordino 2 fibre, il legno scende e le fibre salgono; salvo, ricarico e le ritrovo |
| C2 | Gli abitanti lavorano davvero al Banco (prelievo, animazione, deposito, abilità artigianato, diario) | vedo Ugo o Lia andare al Banco; i cantieri hanno la precedenza |
| C3 | 4 utilità della Pietra con effetti e oggetti visibili | fabbrico gli Otri, la capienza del cibo sale |
| C4 | Ricette di Agricoltura e Bronzo legate a scoperte ed ere, sagome "???" | con l'argilla compare il Vasellame, con i semi no |
| C5 | Scorta minima automatica | imposto 3 fibre: tornano da sole quando le uso |

Stati di verifica: test automatici in headless per ogni fetta, poi **MANUAL TEST REQUIRED** sul PC di Nicholas.

---

## 9. Decisioni che servono da Nicholas
1. **Liste:** vanno bene i materiali (§3) e le utilità (§4)? Togli, aggiungi o rinomina pure.
2. **Banco garantito:** arriva come carta essenziale insieme al Deposito, o si guadagna con XP e Slot come le altre?
3. **Attrezzi al Banco:** le 15 carte attrezzo che ci sono oggi (che ora occupano un lotto mentre si costruiscono) le spostiamo al Banco, senza lotto? Cambierebbe un sistema di Kael, quindi va concordato con lui.
4. **Scorta minima automatica** (C5): la vuoi?
5. **Costi delle carte future:** più avanti alcune carte di Agricoltura e Bronzo potranno chiedere materiali lavorati (es. la Casa di mattoni chiede vasellame). Lo decidiamo dopo C4, insieme a Kael per il bilanciamento.
