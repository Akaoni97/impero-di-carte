# ERE — Impero di Carte: dall'età della pietra all'impero

Reparto: Claude (progetto) · Stato: **tutte e 6 le ere sono nel gioco** (E1 Bronzo, E2 Ferro, E3 Città, E4 Impero con epilogo, 22/12/2026). Resta il lavoro di squadra: bilanciamento (Kael) e grafica (Codex).

**Decisione di Nicholas (22/12/2026): 6 ere.** Età della Pietra → Agricoltura → Bronzo → Ferro → Città → Impero. L'Età del Rame è storicamente reale, ma è esclusa perché nel gioco sarebbe troppo simile al Bronzo.

Regole del gioco che restano: niente timer, niente sconfitta, niente punizioni; obiettivi morbidi e scoperte a sorpresa; carte guadagnate con XP e Slot delle Ere; schede a schermo intero, mai a scorrimento; single player.

---

## 1. La scaletta storica (riferimento)
| Era storica | Periodo circa (Europa e Mediterraneo) | Era nel gioco |
|---|---|---|
| Paleolitico | fino a ~10.000 a.C. | 1 · Età della Pietra |
| Neolitico | ~10.000 – 3.500 a.C. | 2 · Agricoltura |
| Età del Rame | ~3.500 – 2.200 a.C. | (esclusa) |
| Età del Bronzo | ~2.200 – 1.000 a.C. | 3 · Bronzo |
| Età del Ferro | ~1.000 – 500 a.C. | 4 · Ferro |
| Età classica | ~500 – 27 a.C. | 5 · Città |
| Impero | dal 27 a.C. | 6 · Impero |

## 2. Dove siamo oggi (letto da `index.html`, commit `b05ef61`)
| Era | Carte oggi | Stato |
|---|---|---|
| 1 · Pietra | 39 (con le base) | completa, carte illustrate |
| 2 · Agricoltura | 17 | completa, senza illustrazioni |
| 3 · Bronzo | 8 | "assaggio": da completare |
| 4 · Ferro, 5 · Città, 6 · Impero | 0 | da fare |

Passaggi d'era già nel codice: Pietra → Agricoltura (seconda scoperta + Pozzo o Orto); Agricoltura → Bronzo (livello 5 + Campo di Grano + Casa + Forno o Mercatino).

---

## 3. Come è fatta ogni era (stesso schema per tutte)
- **15–20 carte**: edifici, attrezzi (fabbricati al Banco), un evento-festa, una persona o un viandante speciale.
- **Una scoperta-bivio** a sorpresa: due strade diverse, entrambe valide, come Argilla e Semi oggi.
- **Banco**: 2–3 materiali lavorati nuovi e 2–3 utilità nuove, come nel crafting attuale.
- **Aspetto**: le carte cambiano materiale (pietra → legno → bronzo inciso → ferro brunito → marmo → oro e porpora); la cittadina e i vestiti degli abitanti cambiano con l'era.
- **Territorio**: ogni era apre o valorizza uno dei nove territori della tavola 60×60 (da concordare con Kael).
- **Passaggio**: un obiettivo morbido (livello + 3–4 edifici chiave), mai un timer. Arrivo con banner, diario, +1 giro di Slot.

---

## 4. Era per era

### 1 · Età della Pietra (c'è già)
Fuoco, tende, caccia e raccolta, selce, primo Banco. Territori: B2 Villaggio, A2 Radura ovest, A3 Bosco delle bacche.

### 2 · Agricoltura (c'è già)
Campi, pozzo, forno, case di fango e paglia, mulino a mano, mercatino. Territorio: B3 Piana fertile. Banco: Vasellame, Paglia, Farina.

### 3 · Bronzo (**completato in E1, 22/12/2026**: 8 → 17 carte)
- **Tema:** il primo metallo, il commercio lontano e la ruota.
- **Ci sono già:** Forgia, Casa di Mattoni, Porto Fluviale, Tempio Piccolo, Mura di Legno, Ascia di Bronzo, Carro con Ruote, Monete Primitive.
- **Da aggiungere:** Bottega del Vasaio (tornio), Bottega del Tessitore, Casa del Capo, Cisterna, Stalla dei Cavalli, Santuario sulla collina, Mercato all'aperto, Festa del Bronzo (evento), il Mercante Venuto dal Mare (viandante speciale).
- **Scoperta-bivio:** *La Ruota* (carri e strade, più legno e pietra per viaggio) oppure *La Vela* (porto e pesca, più cibo e viandanti dal mare).
- **Banco:** Lingotti e Assi ci sono già; in più **Tessuti** (fibre + telaio). Utilità: Utensili e Monili ci sono già; in più **Vesti di lana** (felicità d'inverno).
- **Territorio:** C1 Cave orientali (rame e stagno) e C3 Foce e approdo.
- **Passaggio al Ferro:** livello 9 + Forgia + Casa di Mattoni + Porto o Carro + scoperta "la pietra rossa" (minerale di ferro).

### 4 · Ferro (**fatto in E2, 22/12/2026**: 15 carte, vedi sotto)
- **Tema:** il ferro forgiato rende tutto più robusto: campi più ricchi, villaggio fortificato, prime monete vere.
- **Carte:** Fucina del Fabbro, Bassofuoco (forno per il ferro), Carbonaia, Aratro di Ferro, Falce di Ferro, Mulino ad Acqua, Casa di Pietra, Mura di Pietra, Torre di Guardia, Ponte di Pietra, Pascolo Recintato, Zecca, Fiera del Ferro (evento), il Fabbro Errante (viandante).
- **Scoperta-bivio:** *Ferro Dolce* (attrezzi e cantieri più veloci) oppure *Acqua che Muove* (mulini ad acqua: farina e assi senza fatica).
- **Banco:** **Carbone di legna** (legno), **Ferro battuto** (pietra + carbone), **Chiodi**. Utilità: Cardini e Chiodi (cantieri più rapidi), Lanterne di Ferro (si lavora fino a sera), Pentole di Ferro (cibo che rende di più).
- **Territorio:** B1 Dorsale nord (miniere e osservazione).
- **Passaggio alle Città:** livello 13 + Fucina + Mulino ad Acqua + 3 Case di Pietra + Mura di Pietra.

### 5 · Città (**fatto in E3, 22/12/2026**: 15 carte, vedi sotto)
- **Tema:** il villaggio diventa città: piazze, leggi, scrittura, bellezza.
- **Carte:** Foro (piazza della città), Tempio di Pietra, Strada Lastricata, Casa a Due Piani, Scuola di Scrittura, Biblioteca, Teatro, Fontana Pubblica, Mercato Coperto, Bottega del Vetro, Magistrato (evoluzione del Consiglio), Calendario di Pietra, Festa della Città (evento), il Maestro di Scrittura (viandante).
- **Scoperta-bivio:** *La Scrittura* (più esperienza, carte più rare nella Slot) oppure *La Legge* (felicità e legami più stabili, viandanti più spesso).
- **Banco:** **Mattoni cotti**, **Vetro**, **Pergamena**. Utilità: Tavolette e Rotoli (più esperienza), Statue (felicità), Vetrate (case più belle).
- **Territorio:** A1 Bosco alto e la grande pianura: la città si allarga.
- **Passaggio all'Impero:** livello 18 + Foro + Tempio di Pietra + Strada Lastricata + Teatro + almeno 12 abitanti.

### 6 · Impero (**fatto in E4, 22/12/2026**: 15 carte ed epilogo, vedi sotto)
- **Tema:** la cittadina diventa capitale: acqua portata da lontano, grandi opere, territori collegati.
- **Carte:** Acquedotto, Terme, Anfiteatro (spettacoli e feste, niente lotte), Grande Porto, Faro, Palazzo, Strada Consolare (collega i territori della tavola), Granaio Imperiale, Mosaico della Piazza, Arco della Capitale, Ospedale (cura e riposo), Scuola Grande, Festa dell'Impero (evento), l'Architetto dell'Impero (viandante).
- **Scoperta-bivio:** *Le Strade* (tutti i territori collegati, trasporti veloci) oppure *Il Mare* (Grande Porto e Faro: commercio e viandanti da lontano).
- **Banco:** **Marmo lavorato**, **Tessere di mosaico**, **Porpora** (tintura preziosa). Utilità: Mosaici (felicità), Fontane (sete sempre soddisfatta), Insegne dell'Impero.
- **Territorio:** tutti e nove i territori collegati dalla Strada Consolare.
- **Finale morbido:** costruito il **Monumento dell'Impero**, arriva un epilogo (la storia della cittadina, dal primo fuoco alla capitale, presa dal diario). Poi il gioco continua in modalità libera. Niente "fine partita".

---

### E1 · cosa è entrato nel gioco (22/12/2026)
Nicholas ha detto di procedere con le proposte del documento. Rispetto alla lista sopra, il Mercato all'aperto è stato tolto (era un doppione del Mercatino) e il Mercante dal mare è rimandato al sistema dei viandanti di Codex.

| Carta | Costo | Effetto |
|---|---|---|
| Bottega del Vasaio | 4 legno, 3 pietra, 1 paglia | Vasellame al Banco anche senza argilla, +2 felicità |
| Bottega del Tessitore | 5 legno, 3 fibre | Tessuti al Banco, +2 felicità |
| Casa del Capo | 5 legno, 6 pietra, 2 paglia | +15% esperienza, +4 felicità |
| Cisterna | 6 pietra, 1 selce | Si beve qui anche senza pozzo, +3 felicità |
| Stalla dei Cavalli | 6 legno, 2 paglia | +1 legno o pietra a ogni viaggio |
| Santuario sulla Collina | 7 pietra, 1 selce | +6 felicità |
| Festa del Bronzo (evento) | — | Cibo condiviso, legami, esperienza |
| Strada dei Carri (bivio: la Ruota) | 5 legno, 4 pietra | +1 legno e +1 pietra a ogni raccolto |
| Barca a Vela (bivio: la Vela) | 6 legno, 2 fibre | +2 cibo a ogni raccolto, viandanti più spesso |

- **Bivio del Bronzo:** dopo la Forgia arriva la scelta tra la Ruota e la Vela (ordine `bivio`, salvato in `state.ere`).
- **Banco:** il materiale **Tessuti** (2 fibre, serve il Tessitore) e l'utilità **Vesti di lana** (3 tessuti: il calore scende circa il 28% più piano).
- **Modelli 3D:** costruiti a partire da quelli esistenti (forno, casa, mattoni, pozzo, stalla, totem, strada, porto). **@Codex:** sono da rifinire e servono le illustrazioni delle carte.
- **Verificato in headless:** le carte compaiono nella Slot solo dal Bronzo, si costruiscono tutte, gli effetti sono misurati con e senza l'edificio, il bivio si offre dopo la Forgia, non si sceglie due volte ed è salvato, e Tessuti e Vesti vengono fabbricati davvero. Il resto del gioco è invariato. MANUAL TEST REQUIRED.
- **Nota:** il passaggio dal Bronzo al Ferro è arrivato con E2.
- **Correzione in E2:** le 7 carte del Bronzo che escono dalla Slot non entravano nel registro `ROSTER`, che si costruisce prima di loro. Quindi la Slot non le proponeva e l'Album non le mostrava: si ottenevano solo dal bivio. Ora il registro si completa alla fine e le include tutte, Banco compreso. Il test di E1 controllava la carta da sola e non il registro: per questo non l'aveva visto.

### E2 · cosa è entrato nel gioco (22/12/2026)
Nicholas ha detto di procedere. **Passaggio dal Bronzo:** livello 9, Forgia, Casa di Mattoni, Porto oppure Carro. All'arrivo c'è la scoperta "la pietra rossa": banner, diario, esperienza e un giro di Slot. Il Fabbro Errante (viandante) è assegnato a Codex, in `LAVORI-CODEX.md`.

**Catena garantita del ferro** (carte che arrivano da sole, così l'era non si blocca mai):
1. all'arrivo dell'era: Carbonaia e Bassofuoco;
2. quando sono costruite tutte e due: Fucina del Fabbro;
3. dopo la Fucina: Mulino ad Acqua.

| Carta | Costo | Effetto |
|---|---|---|
| Carbonaia (garantita) | 6 legno, 2 pietra | Banco: Carbone di legna |
| Bassofuoco (garantita) | 6 pietra, 2 selce, 1 paglia | Banco: Ferro battuto |
| Fucina del Fabbro (garantita) | 4 legno, 6 pietra, 2 carbone | Banco: Chiodi; sblocca le carte di ferro; +2 felicità |
| Mulino ad Acqua (garantita) | 7 legno, 5 pietra, 2 chiodi | +3 cibo a ogni raccolto |
| Aratro di Ferro (attrezzo) | 2 legno, 2 ferro | +2 cibo per campo di grano |
| Falce di Ferro (attrezzo) | 1 legno, 1 ferro | +1 cibo per campo di grano |
| Casa di Pietra (si ripete) | 3 legno, 8 pietra, 1 chiodi | +3 felicità ciascuna |
| Mura di Pietra | 10 pietra, 1 ferro | +6 felicità |
| Torre di Guardia | 4 legno, 6 pietra, 1 selce | Viandanti più spesso (×1,2), +2 felicità |
| Ponte di Pietra | 8 pietra, 1 selce | Cantieri più rapidi (×1,1) |
| Pascolo Recintato | 6 legno, 2 fibre | +2 cibo a ogni raccolto, a volte pelli, +2 felicità |
| Zecca | 6 pietra, 2 ferro | Il mercatino rende 2 in più |
| Fiera del Ferro (evento) | — | Cibo condiviso, legami, esperienza |
| Ferro Dolce (bivio) | 1 legno, 2 ferro | Cantieri ×1,2 e Banco il 20% più svelto |
| Ruota ad Acqua (bivio) | 6 legno, 4 pietra, 2 chiodi | +1 farina e +1 assi a ogni raccolto |

- Le carte che costano ferro o chiodi escono solo dopo la Fucina, quindi il Banco sa sempre farli. Sono tutte nella Slot dall'era 3, tranne le garantite e quelle del bivio.
- **Bivio del Ferro:** dopo la Fucina si sceglie tra *Ferro Dolce* e *L'Acqua che Muove* (ordine `bivio` con `era:"ferro"`, salvato in `state.ere.ferro`).
- **Banco:**
  - materiali: **Carbone** (3 legno), **Ferro battuto** (2 pietra e 1 carbone), **Chiodi** (1 ferro);
  - utilità: **Cardini e Chiodi** (cantieri ×1,15), **Lanterne di Ferro** (la cittadina produce anche di sera, +3 felicità), **Pentole di Ferro** (+1 cibo a ogni raccolto).
- **Il Banco ora chiede da solo anche i lavorati che servono ad altri lavori del Banco.** Prima lo faceva solo per i cantieri. Esempio: se ordini dei chiodi senza ferro, si mette in coda il ferro battuto e, se manca, anche il carbone.
- **Aspetto:** carte in ferro brunito (cornice grigia, cuciture chiare), Altare di Ferro Brunito nella Slot, "Ferro" nella barra in alto e al Banco.
- **Modelli 3D:** provvisori, montati sugli edifici esistenti. **@Codex:** vedi `LAVORI-CODEX.md`.
- **Pannello di Prova (F8):** nuovi pulsanti "Ferro" (salto d'era) e "Bivio Ferro"; "Tutte le ricette" costruisce anche la catena del ferro.
- **Verificato in headless** (Chrome, test `ferro_test`):
  - 15/15 carte nel registro; nessuna nella Slot prima del Ferro; nella Slot del Ferro le 9 previste;
  - il passaggio non scatta senza Porto né Carro e scatta con il Porto; la catena garantita arriva nell'ordine giusto e tutti gli 11 edifici si costruiscono;
  - effetti misurati con e senza: felicità 47 → 62, Mulino +3 cibo, Ruota +1 farina e +1 assi, Aratro +2, Falce +1, Pentole +1, Lanterne 0 → 10 cibo di notte, Zecca +2;
  - chiodi ordinati da zero: il Banco mette in coda da solo ferro e carbone e li consegna;
  - l'Aratro di Ferro viene fabbricato davvero; la Fiera funziona;
  - il bivio non si offre prima della Fucina, non si sceglie due volte e resta dopo la ricarica.
- **Verificato a schermo:** Pannello di Prova senza scorrimento a 1280×650 e 390×844. Test di Pietra, Bronzo, costi e scorta minima invariati.
- **Non misurati ma presenti nel codice:** Cardini, Ferro Dolce e Ponte di Pietra (velocità dei cantieri), Torre di Guardia (viandanti). MANUAL TEST REQUIRED.

### E3 · cosa è entrato nel gioco (22/12/2026)
Nicholas ha detto di procedere. **Passaggio dal Ferro:** livello 13, Fucina, Mulino ad Acqua, 3 Case di Pietra e Mura di Pietra. All'arrivo c'è la scoperta "la prima legge scritta": banner, diario, esperienza e un giro di Slot. Il Maestro di Scrittura (viandante) è assegnato a Codex, in `LAVORI-CODEX.md`.

**Carte garantite** (così il passaggio non dipende dalla fortuna nella Slot):
- nel Ferro: la Casa di Pietra dal livello 11, e le Mura di Pietra quando ci sono 3 Case di Pietra;
- nelle Città: il Foro all'arrivo e la Scuola di Scrittura dopo il Foro.

| Carta | Costo | Effetto |
|---|---|---|
| Foro (garantita) | 4 legno, 8 pietra, 2 mattoni cotti | +10% esperienza, +5 felicità |
| Scuola di Scrittura (garantita) | 5 legno, 6 pietra, 2 mattoni cotti | Banco: Fogli di papiro; +10% esperienza |
| Tempio di Pietra | 12 pietra, 3 mattoni cotti | +8 felicità |
| Strada Lastricata | 8 pietra, 2 mattoni cotti | +1 legno e +1 pietra a ogni raccolto |
| Casa a Due Piani (si ripete) | 4 legno, 6 pietra, 3 mattoni cotti | +4 felicità ciascuna |
| Biblioteca (dopo la Scuola) | 8 pietra, 3 mattoni cotti, 2 papiro | +15% esperienza |
| Teatro | 10 pietra, 4 mattoni cotti | +8 felicità |
| Fontana Pubblica | 6 pietra, 1 ferro | Si beve qui, +4 felicità |
| Mercato Coperto | 5 legno, 6 pietra, 2 mattoni cotti | +3 legno, pietra o cibo a ogni raccolto |
| Bottega del Vetro | 6 pietra, 2 carbone | Banco: Vetro; +2 felicità |
| Magistrato (evoluzione del Consiglio, dopo la Scuola) | 6 pietra, 2 mattoni cotti, 1 papiro | +6 felicità, viandanti ×1,15 |
| Calendario di Pietra | 8 pietra, 2 selce | +1 cibo per campo di grano |
| Festa della Città (evento) | — | Cibo condiviso, legami, esperienza |
| La Scrittura (bivio, attrezzo) | 2 legno, 2 papiro | +15% esperienza, carte rare più frequenti nella Slot |
| Pietra della Legge (bivio) | 8 pietra, 2 mattoni cotti | +6 felicità, viandanti ×1,25 |

- **Bivio delle Città:** dopo il Foro si sceglie tra *La Scrittura* e *La Legge* (ordine `bivio` con `era:"citta"`, salvato in `state.ere.citta`).
- **Banco:**
  - materiali: **Mattoni cotti** (2 pietra e 1 carbone, dall'arrivo dell'era), **Vetro** (2 pietra e 2 carbone, con la Bottega del Vetro), **Fogli di papiro** (2 fibre, con la Scuola);
  - utilità: **Tavolette e Rotoli** (+10% esperienza), **Statue di Pietra** (+5 felicità), **Vetrate** (+4 felicità).
- **Cambio rispetto al progetto:** la Pergamena è diventata **Fogli di papiro** e si fa con le fibre. La pergamena chiede pelli, e le pelli si fanno solo se la cittadina caccia: non è sicuro che succeda, e la Biblioteca rischiava di bloccarsi.
- **Aspetto:** carte in marmo (pietra chiara calda con cuciture bianche), Altare di Marmo Bianco nella Slot, "Città" nella barra in alto e al Banco. I modelli 3D usano il marmo e i tetti di coccio; sono provvisori (**@Codex**).
- **Album:** segue da solo tutte le ere che esistono, e non va più aggiornato a ogni era nuova.
- **Pannello di Prova (F8):** nuovo pulsante "Città". I due bivi sono diventati un solo pulsante "Bivio", che apre il bivio dell'era in corso. "Tutte le ricette" costruisce anche Foro, Scuola e Bottega del Vetro.
- **Verificato in headless** (Chrome, test `citta_test`):
  - 15/15 carte nel registro; nessuna nella Slot prima delle Città; la Biblioteca solo dopo la Scuola; il Magistrato solo se c'è il Consiglio;
  - le carte garantite arrivano nei momenti giusti e il passaggio scatta solo con tutti i requisiti;
  - tutti gli edifici si costruiscono;
  - effetti misurati con e senza: felicità 39 → 76, esperienza ×1,15 → ×1,50, Strada +2, Mercato Coperto +3, Calendario +1, la Fontana fa bere, utilità felicità +9 ed esperienza +0,10;
  - carte rare nella Slot: 88 → 139 su 400 estrazioni con la Scrittura;
  - le Vetrate ordinate da zero mettono in coda da sole vetro e carbone; La Scrittura viene fabbricata davvero; la Festa funziona;
  - il bivio non si offre prima del Foro, non si sceglie due volte e resta dopo la ricarica.
- **Verificato a schermo:** carte leggibili, Pannello di Prova senza scorrimento a 1280×650 e 390×844. I test di Pietra, Bronzo, Ferro, costi e scorta minima sono invariati. MANUAL TEST REQUIRED.
- **Nota:** il passaggio all'Impero è arrivato con E4.

### E4 · cosa è entrato nel gioco (22/12/2026)
Nicholas ha detto di procedere. **Passaggio dalle Città:** livello 18, Foro, Tempio di Pietra, Strada Lastricata, Teatro e almeno **10 abitanti**. All'arrivo la città diventa capitale: banner, diario, esperienza e un giro di Slot. L'Architetto dell'Impero (viandante) è assegnato a Codex, in `LAVORI-CODEX.md`.
- **Cambio rispetto al progetto:** gli abitanti richiesti sono 10 e non 12. Oggi il gioco ne può avere al massimo circa 13 (Ugo, Lia, Bram, Rurik, Sella, Tam, Nia e i 6 viandanti comuni), e con 12 il passaggio sarebbe stato quasi irraggiungibile. Se arrivano più viandanti, si può rialzare.

**Carte garantite:**
- nelle Città: il Tempio di Pietra al livello 15, la Strada Lastricata al 16 e il Teatro al 17 (dopo la Scuola);
- nell'Impero: il Palazzo all'arrivo, e il Monumento dell'Impero dopo il bivio, al livello 20.

| Carta | Costo | Effetto |
|---|---|---|
| Palazzo (garantita) | 6 legno, 10 pietra, 3 marmo | +15% esperienza, +6 felicità; Banco: Porpora |
| Acquedotto | 12 pietra, 4 mattoni cotti | Si beve qui, +1 cibo per campo di grano, +4 felicità |
| Terme | 8 pietra, 2 marmo, 2 mattoni cotti | +8 felicità |
| Anfiteatro | 14 pietra, 2 marmo | +10 felicità (spettacoli e feste, niente lotte) |
| Faro | 10 pietra, 2 carbone | Viandanti ×1,25 |
| Granaio Imperiale | 6 legno, 8 pietra, 2 mattoni cotti | +20 posti per il cibo |
| Mosaico della Piazza (dopo il Palazzo) | 4 pietra, 4 tessere | +6 felicità |
| Arco della Capitale | 8 pietra, 3 marmo | +8 felicità, +5% esperienza |
| Ospedale | 5 legno, 8 pietra, 2 mattoni cotti | +6 felicità, il sonno scende il 15% più piano |
| Scuola Grande (dopo la Scuola) | 10 pietra, 2 marmo, 2 papiro | +15% esperienza |
| Sigillo dell'Impero (attrezzo, dopo il Palazzo) | 1 bronzo, 1 porpora | +10% esperienza |
| Festa dell'Impero (evento) | — | Cibo condiviso, legami, esperienza |
| Strada Consolare (bivio: Le Strade) | 12 pietra, 3 mattoni cotti | Cantieri ×1,25, +2 legno e +2 pietra a ogni raccolto |
| Grande Porto (bivio: Il Mare) | 10 legno, 8 pietra, 2 chiodi | +4 cibo e +2 legno a ogni raccolto, viandanti ×1,3 |
| Monumento dell'Impero (garantita, il traguardo) | 15 pietra, 4 marmo, 3 tessere, 2 porpora | +12 felicità; apre l'epilogo |

- **Bivio dell'Impero:** dopo il Palazzo si sceglie tra *Le Strade* e *Il Mare* (ordine `bivio` con `era:"impero"`, salvato in `state.ere.impero`).
- **Banco:**
  - materiali: **Marmo lavorato** (3 pietra), **Tessere di mosaico** (1 mattone cotto e 1 pietra), **Porpora** (2 fibre e 2 cibo, con il Palazzo);
  - utilità: **Mosaici** (+6 felicità), **Fontane nelle case** (la sete scende la metà più piano), **Insegne dell'Impero** (+10% esperienza, viandanti ×1,2).
- **Finale morbido:** quando il Monumento è costruito arriva l'**Epilogo**, una pagina con la storia della città. Racconta Ugo e Lia e il primo fuoco, le sei ere, abitanti, edifici e carte scoperte, e le scelte fatte ai bivi. Il giocatore preme "Continua a giocare" e la partita va avanti libera, senza fine partita. L'epilogo appare una volta sola e resta nel salvataggio (`state.ere.impero.epilogo`).
- **Aspetto:** carte oro e porpora, Altare d'Oro e Porpora nella Slot, "Impero" nella barra in alto e al Banco. Modelli 3D provvisori (**@Codex**).
- **Pannello di Prova (F8):** nuovo pulsante "Impero" per il salto d'era; "Bivio" funziona anche per l'Impero; il pulsante "Epilogo" costruisce Palazzo e Monumento e mostra l'epilogo.
- **Verificato in headless** (Chrome, test `impero_test`):
  - 15/15 carte nel registro; nessuna nella Slot prima dell'Impero; il Mosaico e il Sigillo solo dopo il Palazzo;
  - le carte garantite arrivano ai livelli giusti; il passaggio non scatta con 2 abitanti e scatta con 10;
  - il Monumento non arriva senza bivio né al livello 19, e arriva al livello 20;
  - tutti gli edifici si costruiscono;
  - effetti misurati con e senza: felicità 39 → 87, esperienza ×1,20 → ×1,55, Granaio cibo 10 → 30, Grande Porto +4 cibo e +2 legno, Strada Consolare +2 legno e +2 pietra, Acquedotto +1 cibo per campo, Fontane sete 0,385 → 0,192 al secondo, Ospedale sonno 0,204 → 0,174;
  - i Mosaici ordinati da zero mettono in coda da sole tessere, mattoni cotti e carbone; la Festa funziona;
  - l'epilogo non appare senza Monumento, appare con il Monumento, si chiude con "Continua a giocare", non torna, resta dopo la ricarica, e il gioco continua;
  - il bivio non si offre prima del Palazzo, non si sceglie due volte e resta dopo la ricarica.
- **Verificato a schermo:** carte leggibili; epilogo senza scorrimento a 1366×768 e 390×844; Pannello di Prova senza scorrimento a 1280×650 e 390×844. I test delle ere precedenti sono invariati. MANUAL TEST REQUIRED.

## 5. Ritmo indicativo (da bilanciare con Kael)
| Era | Livelli | Carte | Durata di gioco (stima) |
|---|---|---|---|
| Pietra | 1–3 | 39 | 1–2 ore |
| Agricoltura | 3–6 | 17 (+ illustrazioni) | 1–2 ore |
| Bronzo | 6–9 | 17 | 2 ore |
| Ferro | 9–13 | ~16 | 2–3 ore |
| Città | 13–18 | ~16 | 3 ore |
| Impero | 18+ | ~16 | 3+ ore |

Totale previsto: circa 120 carte.

**Aggiornamento 22/12/2026 (Scoperte S4):** i passaggi d'era ora chiedono anche un numero di scoperte dell'era, e i livelli sono scesi di uno (4, 8, 12 e 17). La tabella aggiornata è in `SCOPERTE.md` §10.

---

## 6. Divisione del lavoro proposta
- **Kael:** carte, evoluzione e bilanciamento (area sua): definizioni, costi, effetti.
- **Codex:** illustrazioni delle carte per era, modelli 3D degli edifici nuovi, aspetto per era.
- **Claude:** passaggi d'era e obiettivi, scoperte-bivio, Banco per ogni era (materiali e utilità), epilogo finale, test automatici e Pannello di Prova aggiornato.

Fette: E1 completare il Bronzo → E2 Ferro → E3 Città → E4 Impero → E5 epilogo e modalità libera. Ogni fetta è giocabile da sola.

---

## 7. Decisioni che servono da Nicholas
1. Vanno bene i **temi** e le **carte** proposte per Bronzo, Ferro, Città e Impero? Togli, aggiungi o rinomina pure.
2. Vanno bene le **scoperte-bivio** (Ruota/Vela, Ferro Dolce/Acqua che Muove, Scrittura/Legge, Strade/Mare)?
3. **Finale**: va bene il Monumento dell'Impero con l'epilogo, e poi il gioco libero?
4. **Territori**: le ere aprono i territori della tavola (da concordare con Kael)?
5. ~~Da dove partiamo~~: tutte le ere fatte (E1–E4, con epilogo e gioco libero). La fetta E5 prevista per l'epilogo è stata assorbita in E4.
