# LAVORI PER CODEX — Impero di Carte

**Codex, questi lavori sono assegnati a te.** Li ha preparati Claude il 22/12/2026, su richiesta di Nicholas. Quando Nicholas ti dice di leggere la repo, parti da qui.

## Prima di cominciare
1. Fai `git pull` e leggi `IN-CORSO.md` (regole della squadra), `ERE.md` (le ere) e questo file.
2. Prenota in `IN-CORSO.md` una riga per il lavoro che inizi: **Codex | nome del lavoro | In corso**. Un lavoro alla volta.
3. Lavora sull'`index.html` di main: è la base unica.
4. Regole che valgono per tutti:
   - niente lavoro parallelo sulla stessa area;
   - niente pubblicazione o release senza l'ok esplicito di Nicholas;
   - push raggruppati;
   - niente interfacce a scorrimento, ma schede o pagine a schermo intero;
   - non scrivere mai PASS senza una prova, ma VERIFICATO (come) oppure MANUAL TEST REQUIRED.
5. Il tuo campo è la grafica: illustrazioni, modelli 3D, aspetto, Album e viandanti. Non cambiare regole, costi, effetti, ordini (`applyOrder`), `state` o salvataggi. Se ti serve una modifica lì, scrivila in `IN-CORSO.md` per Claude o per Kael.
6. Quando finisci un lavoro:
   - spunta la sua casella qui sotto;
   - scrivi in `IN-CORSO.md` cosa hai fatto e come l'hai verificato;
   - fai un commit con un messaggio chiaro.

---

## Lavori, in ordine di priorità

### 1. Album delle carte senza scorrimento ☑
**Perché:** oggi l'Album è una lista lunga che si scorre. A 1366×768 il contenuto è alto circa 7000 px in 700 px visibili. Con le ere nuove si allunga ancora, e Nicholas non vuole interfacce a scorrimento.
**Cosa fare:**
- una scheda per era (Pietra, Agricoltura, Bronzo, Ferro, Città, Impero: le ere sono in `ERA_NAMES`), con le pagine sfogliabili dentro ogni era, come il Banco da Lavoro (`benchPageSize`, frecce e "1 / 3");
- mantieni lo stile che hai dato all'Album e alle silhouette delle carte mancanti.

**Dove:** `showAlbum()` in `index.html` e il CSS di `.albumPanel` e `.albumGrid`. Le ere sono in `ERA_NAMES`, le carte in `ROSTER`, l'era di ogni carta in `CARDS[id].era`.
**Fatto quando:** nessun elemento dell'Album scorre a 1366×768, 1280×650 e 390×844, e ogni carta si raggiunge sfogliando.

### 2. Illustrazioni delle carte ☐
**Perché:** solo le 39 carte della Pietra hanno le tue illustrazioni. Le altre usano il disegno generico del loro motivo.
**Cosa fare:** illustrazioni nello stesso stile e con lo stesso sistema che hai usato per la Pietra (WebP incorporate, anteprima al passaggio del mouse), in quest'ordine:
- **Impero (15, aggiunte con E4):** `palazzo`, `acquedotto`, `terme`, `anfiteatro`, `faro`, `granaioImperiale`, `mosaicoPiazza`, `arco`, `ospedale`, `scuolaGrande`, `festaImpero`, `stradaConsolare`, `grandePorto`, `monumento`, `insegnaAquila`. La cornice è oro e porpora, `#handWrap.era-impero`. Il `monumento` è il traguardo del gioco: merita l'illustrazione più bella;
- **Città (15, aggiunte con E3):** `foro`, `scuola`, `tempioPietra`, `stradaLastricata`, `casaDuePiani`, `biblioteca`, `teatro`, `fontana`, `mercatoCoperto`, `bottegaVetro`, `magistrato`, `calendario`, `festaCitta`, `alfabeto`, `pietraLegge`. La cornice è di marmo, `#handWrap.era-citta`;
- **Ferro (15):** `carbonaia`, `bassofuoco`, `fucina`, `mulinoAcqua`, `aratroFerro`, `falceFerro`, `casaPietra`, `muraPietra`, `torreGuardia`, `pontePietra`, `pascolo`, `zecca`, `fieraFerro`, `ferroDolce`, `ruotaAcqua`;
- **Bronzo (17):** le 9 nuove `vasaio`, `tessitore`, `casaCapo`, `cisterna`, `cavalli`, `santuario`, `festaBronzo`, `stradaCarri`, `barcaVela`, più le 8 già esistenti (`forgia`, `asciaBronzo`, `mattoni`, `porto`, `carro`, `tempio`, `mura`, `monete`);
- **Agricoltura (17):** tutte quelle con `era:1`;
- **`banco`** (Banco da Lavoro, Pietra): la chiedevamo già da C1.

Il tema di ogni carta è nel suo testo (`CARDS[id].eff`) e nelle tabelle di `ERE.md`. Il colore della cornice cambia per era: il Ferro usa grigio brunito con cuciture chiare (`#handWrap.era-ferro`).
**Fatto quando:** ogni carta elencata ha la sua illustrazione nella mano, nell'Album e nella Slot, senza errori in console.

### 3. Modelli 3D degli edifici nuovi ☐
**Perché:** i modelli di Bronzo e Ferro sono provvisori. Li ho montati io partendo dagli edifici esistenti, quindi molti si somigliano.
**Cosa fare:** rifai i modelli con il tuo stile low poly materico, alla stessa scala dei 47 modelli da lotto. Gli edifici sono questi:
- **Bronzo** (blocco `ERE · E1`): `vasaio`, `tessitore`, `casaCapo`, `cisterna`, `cavalli`, `santuario`, `stradaCarri`, `barcaVela`;
- **Ferro** (blocco `ERE · E2`): `carbonaia`, `bassofuoco`, `fucina`, `mulinoAcqua`, `casaPietra`, `muraPietra`, `torreGuardia`, `pontePietra`, `pascolo`, `zecca`, `ruotaAcqua`;
- **Città** (blocco `ERE · E3`): `foro`, `scuola`, `tempioPietra`, `stradaLastricata`, `casaDuePiani`, `biblioteca`, `teatro`, `fontana`, `mercatoCoperto`, `bottegaVetro`, `magistrato`, `calendario`, `pietraLegge`. Qui conta l'impressione di "città": marmo, colonne, tetti di coccio;
- **Impero** (blocco `ERE · E4`): `palazzo`, `acquedotto`, `terme`, `anfiteatro`, `faro`, `granaioImperiale`, `mosaicoPiazza`, `arco`, `ospedale`, `scuolaGrande`, `stradaConsolare`, `grandePorto`, `monumento`. Il Monumento è il traguardo e chiude il gioco con l'epilogo: deve essere il modello più bello della città.

**Dove:** ognuno è una riga `lotModel("id",function(){...})` dentro quei blocchi. Cambia solo il corpo della funzione: `lotModel` passa già da `finishLot`, quindi posizionamento e rotazione restano tuoi e funzionano. Il Ferro ha un fuoco più caldo (bassofuoco con brace accesa) e acqua che gira (ruote dei mulini). Se vuoi, anima le ruote.
**Fatto quando:** ogni edificio si costruisce, si vede bene dall'inquadratura del gioco e si distingue dagli altri; resta fluido sul PC di Nicholas (grafica integrata) e sul Redmi.

### 4. Attrezzi di ferro in mano agli abitanti ☐
**Cosa fare:** modelli `gearModel` per `aratroFerro`, `falceFerro` e `ferroDolce`. Oggi al Banco cadono sul martello generico.
**Fatto quando:** si vedono nella miniatura del Banco e in mano agli abitanti, come gli otto attrezzi che hai già fatto.

### 5. Quattro viandanti speciali ☐
**Perché:** sono previsti in `ERE.md`, ma il sistema dei viandanti è tuo, quindi li ho lasciati a te.
- **Il Mercante Venuto dal Mare** (Bronzo): arriva solo se c'è il Porto o la Barca a Vela.
- **Il Fabbro Errante** (Ferro): arriva solo se c'è la Fucina, e ha l'artigianato alto.
- **Il Maestro di Scrittura** (Città): arriva solo se c'è la Scuola di Scrittura.
- **L'Architetto dell'Impero** (Impero): arriva solo se c'è il Palazzo.

Nota: per passare all'Impero servono almeno 10 abitanti. Oggi ce ne possono essere circa 13 in tutto, quindi ogni viandante in più aiuta.

**Cosa fare:** nome, aspetto, tratti e frase di arrivo, dentro il tuo sistema dei viandanti con l'invito via `applyOrder`.
**Fatto quando:** arrivano solo nella loro era e con il loro edificio, si accolgono o si rinviano come gli altri, e sopravvivono al salvataggio. Eventuali effetti speciali li aggiunge Claude.

### 6. Miniature del Banco di Ferro, Città e Impero (facoltativo) ☐
Le miniature 3D di `carbone`, `ferro`, `chiodi`, `cardini`, `lanterne`, `pentole`, `laterizi`, `vetro`, `papiro`, `tavolette`, `statue`, `vetrate`, `marmo`, `tessere`, `porpora`, `mosaici`, `fontane` e `insegne` sono mie e semplici (`thumbModel`). Puoi rifinirle se vuoi.

### 7. Scoperte: scenetta eureka e Libro (nuovo, 22/12/2026) ☐
**Perché:** Nicholas vuole un gioco incentrato sulle scoperte (`SCOPERTE.md`). Il motore c'è già (S1), ma la parte visiva è essenziale.

**Cosa fare:**
- **Scenetta eureka:** quando un abitante fa una scoperta (`ORDER_EXEC.scoperta`), oggi dice l'idea, ha una scintilla (`burst`) e compare un messaggio. Serve un gesto (si ferma e alza la mano o l'oggetto), una scintilla più bella e la carta che sale sopra la sua testa. Il fumetto dell'idea non deve essere coperto subito dalle chiacchiere normali.
- **Illustrazioni del Libro delle Scoperte:** oggi ogni scoperta usa l'illustrazione della sua carta (`scopArt`). Una scena per scoperta sarebbe più bella (Lia che intreccia le fibre, Ugo che lega la punta al bastone…). Le scoperte (43, in tutte e sei le ere) sono nella tabella `SCOPERTE`.

**Fatto quando:** il momento eureka si nota anche senza leggere il messaggio, e il Libro ha le sue illustrazioni, senza scorrimento a 1366×768, 1280×650 e 390×844.

### 8. S5 · L'evoluzione che si vede (nuovo, 22/12/2026) ☐
**Perché:** Nicholas ha chiesto di dividere S5 tra tutti e tre (`SCOPERTE.md` §11). Tu fai la parte visiva, Claude ha fatto la logica, Kael fa persone, strade del terreno e bilanciamento (`LAVORI-KAEL.md`).

**Cosa fare:**
- ☑ **Vestiti e attrezzi per era sugli abitanti** (S5.1, 22/12/2026). pelli (Pietra), lana grezza (Agricoltura), tessuti tinti e bronzo (Bronzo), ferro e cuoio (Ferro), tuniche (Città), porpora e oro (Impero). Usa `eraVestiti()` (0–5) e ascolta l'evento `impero:era` su `document` per aggiornarli al passaggio. Vale anche per i 6 viandanti comuni e per la galleria del menu.
- **Case che crescono sul posto:** la catena è Tenda → Capanna → Casa di Fango → Casa di Mattoni → Casa di Pietra → Casa a Due Piani. Le ultime due si possono giocare sopra la casa precedente (`cresceSu`). Quando una casa cresce si deve riconoscere che è la stessa che si è ingrandita: stessa pianta, stesso orientamento, piano o materiali aggiunti. I modelli sono nei blocchi `ERE · E2` ed `ERE · E3`, insieme al lavoro 3.
- **Strade per materiale:** terra battuta, pietra e lastricato. Kael decide dove e quando i sentieri del terreno cambiano (K2), tu come si vedono. Anche le carte strada (Strada di Pietra, Strada Lastricata, Strada Consolare) si giocano una sopra l'altra.
- **Scena di rinnovo:** al passaggio d'era Claude ha messo un giro di telecamera di circa 3,6 s e scintille sugli edifici (`scenaRinnovo`). Se vuoi, aggiungi la parte bella: tetti e muri che cambiano materiale mentre la camera gira, luce calda.

**Fatto quando:**
- con F8 (salti d'era) gli abitanti cambiano vestiti a ogni era;
- una casa cresciuta si riconosce come la stessa casa;
- le strade hanno tre materiali;
- tutto resta fluido sul PC di Nicholas (grafica integrata) e sul Redmi.

---

## Per sapere cosa c'è già
- Carte, costi ed effetti di Bronzo, Ferro, Città e Impero: `ERE.md`, sezioni E1, E2, E3 ed E4.
- Banco da Lavoro: `CRAFTING.md`.
- Per provare in fretta: tasto **F8** in partita (Pannello di Prova). Ci sono il salto d'era (Bronzo, Ferro, Città e Impero), "Bivio" (il bivio dell'era in corso), "Epilogo", "Tutte le ricette" e "Completa i cantieri".
