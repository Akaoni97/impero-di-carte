# ERE — Impero di Carte: dall'età della pietra all'impero

Reparto: Claude (progetto) · Stato: **PROPOSTA, in attesa delle scelte di Nicholas** · Nessun codice ancora.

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

### 3 · Bronzo (da completare: +8–10 carte)
- **Tema:** il primo metallo, il commercio lontano e la ruota.
- **Ci sono già:** Forgia, Casa di Mattoni, Porto Fluviale, Tempio Piccolo, Mura di Legno, Ascia di Bronzo, Carro con Ruote, Monete Primitive.
- **Da aggiungere:** Bottega del Vasaio (tornio), Bottega del Tessitore, Casa del Capo, Cisterna, Stalla dei Cavalli, Santuario sulla collina, Mercato all'aperto, Festa del Bronzo (evento), il Mercante Venuto dal Mare (viandante speciale).
- **Scoperta-bivio:** *La Ruota* (carri e strade, più legno e pietra per viaggio) oppure *La Vela* (porto e pesca, più cibo e viandanti dal mare).
- **Banco:** Lingotti e Assi ci sono già; in più **Tessuti** (fibre + telaio). Utilità: Utensili e Monili ci sono già; in più **Vesti di lana** (felicità d'inverno).
- **Territorio:** C1 Cave orientali (rame e stagno) e C3 Foce e approdo.
- **Passaggio al Ferro:** livello 9 + Forgia + Casa di Mattoni + Porto o Carro + scoperta "la pietra rossa" (minerale di ferro).

### 4 · Ferro (nuova: ~16 carte)
- **Tema:** il ferro forgiato rende tutto più robusto: campi più ricchi, villaggio fortificato, prime monete vere.
- **Carte:** Fucina del Fabbro, Bassofuoco (forno per il ferro), Carbonaia, Aratro di Ferro, Falce di Ferro, Mulino ad Acqua, Casa di Pietra, Mura di Pietra, Torre di Guardia, Ponte di Pietra, Pascolo Recintato, Zecca, Fiera del Ferro (evento), il Fabbro Errante (viandante).
- **Scoperta-bivio:** *Ferro Dolce* (attrezzi e cantieri più veloci) oppure *Acqua che Muove* (mulini ad acqua: farina e assi senza fatica).
- **Banco:** **Carbone di legna** (legno), **Ferro battuto** (pietra + carbone), **Chiodi**. Utilità: Cardini e Chiodi (cantieri più rapidi), Lanterne di Ferro (si lavora fino a sera), Pentole di Ferro (cibo che rende di più).
- **Territorio:** B1 Dorsale nord (miniere e osservazione).
- **Passaggio alle Città:** livello 13 + Fucina + Mulino ad Acqua + 3 Case di Pietra + Mura di Pietra.

### 5 · Città (nuova: ~16 carte)
- **Tema:** il villaggio diventa città: piazze, leggi, scrittura, bellezza.
- **Carte:** Foro (piazza della città), Tempio di Pietra, Strada Lastricata, Casa a Due Piani, Scuola di Scrittura, Biblioteca, Teatro, Fontana Pubblica, Mercato Coperto, Bottega del Vetro, Magistrato (evoluzione del Consiglio), Calendario di Pietra, Festa della Città (evento), il Maestro di Scrittura (viandante).
- **Scoperta-bivio:** *La Scrittura* (più esperienza, carte più rare nella Slot) oppure *La Legge* (felicità e legami più stabili, viandanti più spesso).
- **Banco:** **Mattoni cotti**, **Vetro**, **Pergamena**. Utilità: Tavolette e Rotoli (più esperienza), Statue (felicità), Vetrate (case più belle).
- **Territorio:** A1 Bosco alto e la grande pianura: la città si allarga.
- **Passaggio all'Impero:** livello 18 + Foro + Tempio di Pietra + Strada Lastricata + Teatro + almeno 12 abitanti.

### 6 · Impero (nuova: ~16 carte, è il traguardo)
- **Tema:** la cittadina diventa capitale: acqua portata da lontano, grandi opere, territori collegati.
- **Carte:** Acquedotto, Terme, Anfiteatro (spettacoli e feste, niente lotte), Grande Porto, Faro, Palazzo, Strada Consolare (collega i territori della tavola), Granaio Imperiale, Mosaico della Piazza, Arco della Capitale, Ospedale (cura e riposo), Scuola Grande, Festa dell'Impero (evento), l'Architetto dell'Impero (viandante).
- **Scoperta-bivio:** *Le Strade* (tutti i territori collegati, trasporti veloci) oppure *Il Mare* (Grande Porto e Faro: commercio e viandanti da lontano).
- **Banco:** **Marmo lavorato**, **Tessere di mosaico**, **Porpora** (tintura preziosa). Utilità: Mosaici (felicità), Fontane (sete sempre soddisfatta), Insegne dell'Impero.
- **Territorio:** tutti e nove i territori collegati dalla Strada Consolare.
- **Finale morbido:** costruito il **Monumento dell'Impero**, arriva un epilogo (la storia della cittadina, dal primo fuoco alla capitale, presa dal diario). Poi il gioco continua in modalità libera. Niente "fine partita".

---

## 5. Ritmo indicativo (da bilanciare con Kael)
| Era | Livelli | Carte | Durata di gioco (stima) |
|---|---|---|---|
| Pietra | 1–3 | 39 | 1–2 ore |
| Agricoltura | 3–6 | 17 (+ illustrazioni) | 1–2 ore |
| Bronzo | 6–9 | 8 → ~17 | 2 ore |
| Ferro | 9–13 | ~16 | 2–3 ore |
| Città | 13–18 | ~16 | 3 ore |
| Impero | 18+ | ~16 | 3+ ore |

Totale previsto: circa 120 carte.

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
5. **Da dove partiamo**: consiglio E1 (completare il Bronzo), così la terza era non è più solo un assaggio.
