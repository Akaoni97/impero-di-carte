# CRAFTING — Impero di Carte

Reparto: Claude · Stato: **APPROVATA da Nicholas (22/12/2026) · tutte le fette (C1–C4) fatte e su main**.

Scelte di Nicholas (22/12/2026):
- **Banco da lavoro** + **materiali lavorati**.
- Fabbricano **gli abitanti, su ordine del giocatore** (come per le costruzioni).
- Ricette sbloccate **con le ere e le scoperte**.
- Progetto e codice: Claude.

Regole del gioco che restano valide: niente timer, niente sconfitta, niente punizioni, schede a schermo intero e mai interfacce a scorrimento.

---

## 0. Decisioni di Nicholas (22/12/2026)
1. Liste di materiali (§3) e utilità (§4): **approvate**.
2. Banco: **si costruisce** come gli altri edifici (carta-edificio su un lotto). Arriva come carta garantita quando c'è il Deposito, così il crafting non resta mai bloccato.
3. Attrezzi: **spostati al Banco**, **non occupano più lotti**. Se il Banco non c'è ancora, si fabbricano vicino al fuoco (così la prima scoperta non si blocca).
4. Scorta minima automatica: **approvata**.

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
- **Scorta minima** (approvata, fetta C4) ("tieni sempre 3 fibre"). Gli abitanti la rifanno da soli quando scende, senza ordini ripetuti.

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

| # | Fetta | Stato / come si verifica |
|---|---|---|
| C1 | Carta Banco + edificio 3D + materiali della Pietra (fibre, selce, pelli) + scheda Banco (Materiali, Coda) + abitanti che lavorano davvero al Banco (abilità artigianato) + **attrezzi al Banco senza lotto** + salvataggio | **FATTA, su main**: test headless OK (vedi sotto), MANUAL TEST REQUIRED |
| C2 | 4 utilità della Pietra con effetti e oggetti visibili (scheda Utilità) | **FATTA, su main**: test headless OK (vedi sotto), MANUAL TEST REQUIRED |
| C3 | Ricette di Agricoltura e Bronzo legate a scoperte ed ere, sagome "???" | **FATTA, su main**: test headless OK (vedi sotto), MANUAL TEST REQUIRED |
| C4 | Scorta minima automatica | **FATTA, su main**: test headless OK (vedi sotto), MANUAL TEST REQUIRED |

**C1 · cosa è stato verificato in headless** (sopra il commit `291dfdb` di Codex): la partita normale dà gli stessi risultati di prima. Il Banco arriva in mano con il Deposito. Senza Banco non si ordinano materiali. Un attrezzo non occupa lotti e, prima che ci sia il Banco, si fabbrica al fuoco. Gli abitanti prendono i materiali e fabbricano (3 fibre = 6 legno, uno alla volta al Banco). Le pelli restano bloccate finché non ci sono Lancia o Arco. Le quantità strane vengono rifiutate e la coda arriva al massimo a 5. Annullando, i materiali tornano nel Deposito. La coda resta dopo il salvataggio e il caricamento. Le partite vecchie si caricano e gli attrezzi vecchi già su un lotto si completano. La scheda Banco non scorre. Nessun errore.

**C2 · cosa è stato verificato in headless** (sopra il commit `9b4616c` di Codex): senza Banco non si ordinano utilità. Le 4 utilità si ordinano una volta sola (doppioni e utilità già fatte vengono rifiutate). I consumi sono esatti: 4 fibre, 3 selce, 2 pelli, 1 legno. Gli effetti, misurati con e senza l'utilità: Stuoie, un sonno rende 78 → 90; Otri, capienza del cibo 10 → 16; Lame, raccolta del cibo per le scorte 2,60 s → 2,13 s; Collane, felicità +4 e legami 4 → 5 per evento. Utilità e oggetti si ritrovano dopo il caricamento. La scheda Utilità non scorre. Nessun errore. Gli oggetti stanno accanto al Banco: stuoie arrotolate, otri appesi, rastrelliera delle lame, palo con le collane.

**C3 · cosa è stato verificato in headless:**
- Sblocchi: con la Pietra solo fibre e selce, più le pelli con Lancia o Arco. Con l'argilla compare subito il Vasellame (e le Giare), con i semi no. Il Campo di grano porta la Paglia (e i Cesti). Il Mulino porta la Farina. Con il Forno arriva il Pane, e il Vasellame anche per chi aveva scelto i semi. La Forgia porta Lingotti e Monili, l'Ascia di bronzo porta le Assi e quindi gli Utensili.
- Le ricette bloccate sono "???" con un indizio. Prima dell'era giusta l'indizio è solo "un'era nuova porterà altro".
- Produzione vera di tutti i 5 materiali nuovi e delle 5 utilità nuove, con consumi esatti.
- Effetti misurati con e senza l'utilità: Giare, cibo 10 → 18; Cesti, cibo portato 2 → 3 per viaggio; Pane +5 felicità; Monili +4 felicità e attesa dei viandanti 1,35 volte più veloce; Utensili, cantieri 0,204 → 0,235 al secondo (+15%).
- Le schede Materiali e Utilità ora hanno 2 pagine, sfogliabili con le frecce, senza scorrimento. Nessun errore.

**C4 · cosa è stato verificato in headless:**
- Ogni materiale ha la riga "Tieni sempre" con i pulsanti − e + (ordine `scortaMinima`).
- Con il minimo a 3, gli abitanti fanno 3 fibre da soli. Se se ne usano 2, l'ordine automatico per 2 torna da solo e le fibre risalgono a 3.
- Un ordine manuale già in coda conta: niente doppioni automatici.
- Il minimo non può superare la capienza del Deposito e gli ordini automatici rispettano coda e quantità massime.
- Senza Banco, o con la ricetta bloccata, il minimo non si imposta. Togliere il minimo cancella l'ordine automatico non ancora iniziato.
- I minimi si ritrovano dopo il caricamento. Gli ordini automatici non riempiono diario e notifiche.
- La scheda non scorre anche a 1366×768. Nessun errore.

**Grafica del Banco (22/12/2026, richiesta di Nicholas):** la scheda è ridisegnata nello stile del gioco. Titoli in Cinzel e testi in Spectral, legno scuro con bordi ocra, carte come la Slot (simbolo inciso su legno, colore per era, nome, riga era · tipo, costi con icone in rosso se mancano, effetto). Le schede usano i pulsanti `.tab` del gioco. Sotto il titolo una riga dice chi sta lavorando. La Coda ha righe con mini simbolo, stato e barra di avanzamento come le etichette dei cantieri. Nessuno scorrimento verificato a 1920×1080, 1366×768, 1280×800, 1280×720, 1280×650 e 390×844 (sotto 740 px di altezza 3 carte per pagina).

**Banco premium 3D (22/12/2026, richiesta di Nicholas: "più premium, più stile 3D"):**
- Ogni materiale e utilità ha una **miniatura 3D vera**: modelli piccoli con i materiali e le texture della cittadina; per gli attrezzi in coda si usano i modelli di Codex (`gearModel`). Le miniature sono disegnate una sola volta da un renderer separato e minuscolo, che poi si chiude, e restano salvate come immagini: 18 miniature in 155 ms senza GPU, poi 1 ms. Se il 3D non è disponibile restano i simboli incisi.
- Il pannello è in legno intagliato: cornice doppia, borchie agli angoli, titolo dorato in rilievo, filetto con rombo.
- Le carte sono lastre in rilievo (spessore, luce in alto) che si sollevano al passaggio del mouse. I pulsanti sono in bronzo a sbalzo e si abbassano al clic. I costi stanno in capsule incassate, la barra di avanzamento della coda è incassata e luminosa, e le utilità fatte hanno un sigillo ✓.
- Le ricette da scoprire mostrano la sagoma scura dell'oggetto, come le carte mancanti dell'Album.
- Nessuno scorrimento verificato a 1920×1080, 1366×768, 1280×800, 1280×720, 1280×650, 390×844 e 360×740 (coda su 2 colonne sotto i 700 px di altezza; sui telefoni bassi 2 carte per pagina).

**Era del Bronzo (E1, 22/12/2026):** nuovo materiale **Tessuti** (2 fibre, si impara con la Bottega del Tessitore) e nuova utilità **Vesti di lana** (3 tessuti, il calore scende più piano). Il **Vasellame** si impara anche con la Bottega del Vasaio. Dettagli in `ERE.md`.

**Note C1:** nella barra in alto i materiali lavorati stanno in un solo riquadro "Lavorati", così la barra di Kael resta su una riga; il dettaglio è nel titolo del riquadro e nella scheda Banco. La carta Banco per ora ha il disegno di riserva: serve un'illustrazione come le altre 39 della Pietra. I gesti di Codex funzionano già al Banco (martello in mano se la cittadina ha il Martello); il pezzo in lavorazione visibile sul Banco (`showWorkpiece`) si può aggiungere più avanti.

Stati di verifica: test automatici in headless per ogni fetta, poi **MANUAL TEST REQUIRED** sul PC di Nicholas.

---

## 9. Materiali lavorati nei costi delle carte (fatto 22/12/2026, decisione di Nicholas)
Regola di sicurezza: una carta chiede solo materiali che la cittadina **può sempre fare** in quell'era, così nessuna carta resta bloccata. Fibre e Selce si possono chiedere dall'Agricoltura, perché il Banco arriva garantito col Deposito. La Paglia solo nel Bronzo, perché per arrivarci serve il Campo di Grano. Vasellame, Farina, Lingotti e Assi **non** compaiono nei costi, perché dipendono da scelte o da carte non garantite.

| Carta | Era | Costo nuovo |
|---|---|---|
| Casa di Fango e Paglia | Agricoltura | 5 legno, 3 pietra, 2 fibre |
| Granaio | Agricoltura | 5 legno, 2 pietra, 2 fibre |
| Forno d'Argilla | Agricoltura | 4 pietra, 1 selce |
| Telaio Primitivo | Agricoltura | 3 legno, 2 fibre |
| Falce di Selce | Agricoltura | 2 legno, 1 selce |
| Stalla | Agricoltura | 5 legno, 2 fibre |
| Mercatino | Agricoltura | 4 legno, 1 fibre, 1 selce |
| Ponte di Legno | Agricoltura | 6 legno, 2 fibre |
| Consiglio del Villaggio | Agricoltura | 4 legno, 3 pietra, 1 selce |
| Forgia | Bronzo | 4 legno, 5 pietra, 2 selce |
| Casa di Mattoni | Bronzo | 3 legno, 6 pietra, 2 paglia |
| Porto Fluviale | Bronzo | 6 legno, 3 fibre |
| Tempio Piccolo | Bronzo | 3 legno, 7 pietra, 2 selce |
| Mura di Legno | Bronzo | 7 legno, 2 fibre |

- Il cantiere **ordina da solo al Banco** quello che manca: in coda compare la scritta "per un cantiere".
- Gli abitanti non vanno a "raccogliere" materiali lavorati in natura: li prendono solo dal Deposito.
- Senza Banco l'etichetta del cantiere dice "(serve il Banco)".
- Nelle carte in mano i materiali lavorati si vedono con il loro simbolo.
- La tabella è `CRAFT_CARD_COSTS` in `index.html` e si ritocca facilmente. **@Kael:** è il tuo bilanciamento, rivedila pure.
- Verificato in headless: Casa di Fango senza Banco consegna legno e pietra e aspetta le fibre (nessuna pietra al loro posto); con il Banco ordina 2 fibre e si costruisce; nel Bronzo la Casa di Mattoni ottiene la paglia e si costruisce. MANUAL TEST REQUIRED.

## 10. Era del Ferro al Banco (E2, 22/12/2026)
- **Materiali:**
  - **Carbone di legna:** 3 legno. Si impara con la Carbonaia.
  - **Ferro battuto:** 2 pietra e 1 carbone. Si impara con il Bassofuoco.
  - **Chiodi:** 1 ferro. Si imparano con la Fucina.
- **Utilità:**
  - **Cardini e Chiodi:** 3 chiodi. Cantieri ×1,15.
  - **Lanterne di Ferro:** 1 ferro e 2 carbone. La cittadina produce anche di sera, +3 felicità.
  - **Pentole di Ferro:** 2 ferro. +1 cibo a ogni raccolto.
- **Novità generale:** il Banco ordina da solo i lavorati che servono ad altri lavori del Banco, non solo quelli dei cantieri. Per esempio, i chiodi fanno partire il ferro battuto, che fa partire il carbone. Gli ordini automatici sono segnati come "per cantiere", uno per ricetta, e restano dentro il limite della coda (5).
- Dettagli e verifiche in `ERE.md`, sezione E2.

## 11. Era delle Città al Banco (E3, 22/12/2026)
- **Materiali:**
  - **Mattoni cotti:** 2 pietra e 1 carbone. Dall'arrivo dell'era.
  - **Vetro:** 2 pietra e 2 carbone. Si impara con la Bottega del Vetro.
  - **Fogli di papiro:** 2 fibre. Si imparano con la Scuola di Scrittura.
- **Utilità:**
  - **Tavolette e Rotoli:** 2 papiro. +10% esperienza.
  - **Statue di Pietra:** 4 pietra e 1 ferro. +5 felicità.
  - **Vetrate:** 2 vetro. +4 felicità.
- Dettagli e verifiche in `ERE.md`, sezione E3.

## 12. Era dell'Impero al Banco (E4, 22/12/2026)
- **Materiali:**
  - **Marmo lavorato:** 3 pietra.
  - **Tessere di mosaico:** 1 mattone cotto e 1 pietra. Marmo e Tessere si fanno dall'arrivo dell'era.
  - **Porpora:** 2 fibre e 2 cibo. Si impara con il Palazzo.
- **Utilità:**
  - **Mosaici:** 3 tessere. +6 felicità.
  - **Fontane nelle case:** 2 marmo e 1 ferro. La sete scende la metà più piano.
  - **Insegne dell'Impero:** 2 porpora e 1 bronzo. +10% esperienza, viandanti ×1,2.
- Dettagli e verifiche in `ERE.md`, sezione E4.
