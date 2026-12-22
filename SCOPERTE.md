# SCOPERTE — Impero di Carte: un gioco di scoperte ed evoluzione

Reparto: Claude (progetto) · Stato: **approvato da Nicholas il 22/12/2026** ("Perfetto", con le scelte proposte in §6) · **S1 fatta e su main**.

**Richiesta di Nicholas (22/12/2026):** il gioco deve essere incentrato sulle scoperte e sull'evoluzione.

Le regole del gioco restano tutte:
- niente timer, niente sconfitta, niente punizioni;
- single player;
- schede a pagine, mai a scorrimento;
- ogni azione del giocatore passa da `applyOrder`.

---

## 1. Il problema di oggi
Il gioco ha tanti contenuti: 6 ere, circa 120 carte e il Banco. Ma il motore che porta avanti è una **lista da spuntare**: "livello 13 + Fucina + Mulino + 3 case + mura". Funziona, ma sembra un compito.

Le scoperte vere oggi sono poche:
- le due scelte della Pietra (Ascia o Cesta, Argilla o Semi);
- un bivio per era.

In tutto sono circa 10, e quasi tutte le altre carte arrivano dal livello e dalla Slot, non da qualcosa che la cittadina ha *capito*.

**Cosa c'è già da sfruttare:**
- i contatori `state.stats` (cacce, pesca, raccolte, trappole);
- il "cervello del villaggio" di Kael, con tratti e ricordi degli abitanti;
- i bivi delle ere;
- le evoluzioni delle carte (Capanna sulla Tenda, Mattoni sulla Casa di Fango, Magistrato sul Consiglio);
- i vestiti che cambiano con l'era.

---

## 2. I tre pilastri

### Pilastro 1 · Le scoperte nascono da quello che fanno gli abitanti
Ogni scoperta ha una **traccia**: una cosa che la cittadina fa davvero mentre vive. Per esempio:
- portare tante pietre;
- cacciare;
- pescare;
- passare sere tutti insieme attorno al fuoco;
- superare un inverno con il cibo da parte.

Quando la traccia è abbastanza forte, arriva il **momento eureka**:
1. L'abitante che ha fatto di più quella cosa (o che ha il tratto giusto) si ferma.
2. Sopra la sua testa compare una scintilla e un fumetto con l'idea («E se la pietra si scheggiasse così…?»).
3. La carta sbloccata compare sopra di lui e va in mano.
4. Nel diario resta la frase («Giorno 7 · Lia ha scoperto la Corda di Fibre»).
5. Nei ricordi dell'abitante resta la scoperta, così ne parla con gli altri.

Le regole:
- **Ogni partita è un po' diversa.** L'ordine delle scoperte dipende da come giochi: chi caccia tanto scopre prima la Lancia, chi pesca prima la Rete.
- **Nessuna scoperta si perde.** Ogni scoperta ha una **rete di sicurezza**: se la traccia non arriva entro qualche livello, la porta un viandante («Ho visto gente lontano che faceva così…»). Niente si blocca, mai.
- **Calma.** Al massimo un momento eureka al giorno di gioco. Se ne maturano di più, aspettano in fila.
- **Le scoperte sostituiscono la Slot per le loro carte.** Una carta legata a una scoperta non esce dalla Slot finché non è stata scoperta. Dopo sì, per avere doppioni o farla tornare. La Slot resta per tutte le altre carte. *(Da decidere: vedi §6.)*
- **I bivi restano** come "scoperte a scelta": nel momento eureka sono due idee, e scegli tu.

### Pilastro 2 · Il Libro delle Scoperte
È una scheda nuova, che si apre con un pulsante "Scoperte" accanto ad "Album" nella barra in basso. Ha **una scheda per era e le pagine da sfogliare**, senza scorrimento, come il Banco.

Ogni scoperta ha tre aspetti possibili:
| Stato | Come si vede |
|---|---|
| **Fatta** | Illustrazione, nome, chi l'ha scoperta e in che giorno («Giorno 12 · Ugo»), cosa ha portato |
| **Vicina** | Silhouette con un indizio a parole («Qualcuno ha notato che il fuoco cambia l'argilla…») e a che punto è, sempre a parole: *qualcuno ci ha fatto caso → ci stanno pensando → manca poco* |
| **Lontana** | Solo «? ? ?» e l'era |

Niente numeri e niente barre: gli indizi fanno venire voglia di giocare "ancora un giorno" senza trasformare tutto in una lista.

### Pilastro 3 · Un'evoluzione che si vede
Le cose crescono **sul posto** invece di essere sostituite:
- **Case:** Tenda → Capanna → Casa di Fango → Casa di Mattoni → Casa di Pietra → Casa a Due Piani. Ogni passo si gioca sulla casa che c'è, e la famiglia resta la stessa.
- **Sentieri:** dove si passa tanto, il sentiero battuto diventa pietra con il Ferro e lastricato con le Città, da solo.
- **Abitanti:** vestiti e attrezzi cambiano con le ere: pelli, lana, bronzo, ferro, tuniche, porpora. Gli abitanti invecchiano, e i figli crescono e prendono il mestiere dei genitori.
- **Passaggio d'era:** diventa la **grande scoperta** dell'era, non una lista. Serve aver fatto un certo numero di scoperte dell'era (per esempio 6 su 10) più un edificio chiave. Il livello conta meno. All'arrivo la cittadina "si rinnova" con una breve scena: la camera gira sulla città, tetti e strade cambiano materiale, e poi il banner.

---

## 3. Prima fetta: catalogo indicativo (Pietra e Agricoltura)
Sono numeri da bilanciare con Kael. Le carte sono quelle che esistono già: cambia solo *come* arrivano.

| Scoperta | Traccia (cosa la fa nascere) | Chi la scopre | Porta |
|---|---|---|---|
| Selce scheggiata | 10 pietre portate | chi ne porta di più | Coltello di Selce |
| La punta sul bastone | 4 cacce | il cacciatore (Ugo, Rurik) | Lancia con Punta di Pietra |
| Fibre intrecciate | 8 raccolte | la raccoglitrice (Lia, Sella) | Corda di Fibre |
| L'ago d'osso | 3 cacce riuscite (ossa) | chi ha il tratto paziente o abile | Ago d'Osso |
| Carne sul fuoco | 3 cacce con il Fuoco acceso | chi cucina di più | Spiedo di Legno |
| Il freddo che conserva | la prima notte fredda con cibo nel Deposito | chi ha patito il freddo | Fossa del Ghiaccio |
| L'acqua è piena di pesci | 3 pesche | il pescatore | Rete da Pesca |
| Le api nel tronco | 6 raccolte nel bosco delle bacche | chi raccoglie | Miele Selvatico |
| La trappola | 5 cacce, anche andate male | il cacciatore | Trappola per Conigli |
| Il racconto | 5 sere tutti attorno al fuoco | Tam il Vecchio Saggio, se c'è | Cerchio delle Storie |
| Ocra sulle mani | il Cerchio e 10 giorni insieme | chi ha il tratto creativo | Pittura a Ocra |
| L'acqua nel campo | il Campo di Grano e 3 raccolti | chi lavora i campi | Canale d'Irrigazione |
| Il grano diventa farina | 5 raccolti di grano | chi lavora i campi | Mulino a Mano |
| Animali che restano | il Recinto e 5 cacce | il cacciatore | Stalla |

Le prime scelte (Ascia o Cesta, Argilla o Semi) restano bivi, presentati come momento eureka.

---

## 4. Come si fa (parte tecnica)
- **Dati nuovi:** `state.scoperte = { fatte:{id:{giorno, chi}}, tracce:{...contatori} }` nel salvataggio v9, con valori di partenza se manca.
- **Vecchi salvataggi:** le scoperte che corrispondono a carte già possedute risultano fatte, così nessuno perde niente.
- **Definizioni:** `SCOPERTE[id] = { era, traccia, soglia, chi, porta, indizio, rete }`, in un blocco solo: Kael le ritocca senza toccare il resto.
- **Tracce:** contatori agganciati ai punti che esistono già (raccolta, caccia, pesca, consegna di materiali, sere al fuoco, notti fredde). Ogni contatore si tiene anche per abitante, per sapere chi scopre.
- **Momento eureka:** un controllo calmo, come il bivio (ogni pochi secondi, mai sopra un'altra finestra), una fila di eureka e al massimo uno al giorno. Ordine `scoperta` via `applyOrder`.
- **Libro delle Scoperte:** scheda a pagine con lo stesso stile e lo stesso impaginato del Banco (`benchPageSize`).
- **Pannello di Prova (F8):** "Prossima scoperta ora" e "Tutte le scoperte dell'era".
- **Test automatici:**
  - ogni traccia fa nascere la sua scoperta;
  - la rete di sicurezza funziona;
  - mai due eureka nello stesso giorno;
  - il salvataggio vecchio e quello nuovo si caricano;
  - il Libro non scorre a 1366×768, 1280×650 e 390×844.

---

## 5. Divisione del lavoro e fette
- **Claude:** il motore delle scoperte (tracce, eureka, rete di sicurezza, ordini, salvataggio), il Libro (dati e prima interfaccia), il Pannello di Prova e i test.
- **Kael:** il catalogo e il bilanciamento delle scoperte (sono carte ed evoluzione, la sua area), il legame con il cervello del villaggio (ricordi, tratti, chi scopre) e l'evoluzione delle case sul posto.
- **Codex:** la scenetta eureka (gesto, scintilla, carta che compare), le illustrazioni del Libro, i vestiti per era e le strade che cambiano.

| Fetta | Cosa | Chi |
|---|---|---|
| S1 | Motore + Libro + le 14 scoperte di Pietra e Agricoltura | Claude, con Kael sui numeri |
| S2 | Scoperte di Bronzo e Ferro | Claude e Kael |
| S3 | Scoperte di Città e Impero | Claude e Kael |
| S4 | Passaggi d'era come grandi scoperte | Claude e Kael |
| S5 | Evoluzione visibile: case sul posto, strade, vestiti, scena del passaggio | Codex e Kael, Claude per la logica |

Ogni fetta si può giocare da sola. Dopo S1, Nicholas la prova e decide se continuare così.

---

## 6. Decisioni che servono da Nicholas
1. Va bene la direzione, cioè **scoperte nate dalle azioni, Libro delle Scoperte ed evoluzione visibile**, e si parte con **S1**?
2. **Le carte delle scoperte non escono più dalla Slot** finché non sono scoperte: sì o no? Se no, la Slot resta com'è e la scoperta diventa una scorciatoia.
3. **Indizi solo a parole** (*ci stanno pensando*, *manca poco*) oppure anche una piccola barra?
4. **Passaggio d'era come grande scoperta**, con meno peso al livello: sì, oppure si tiene la lista attuale?
5. La **rete di sicurezza** con il viandante che porta l'idea va bene?

---

## 7. S1 · cosa è entrato nel gioco (22/12/2026)
**Decisioni prese:** Nicholas ha risposto "Perfetto" alla proposta, quindi valgono le scelte scritte in §2 e §6:
- le carte delle scoperte escono dalla Slot solo dopo la scoperta;
- gli indizi sono solo a parole;
- la rete di sicurezza è il viandante;
- il passaggio d'era come grande scoperta resta per S4.

- **14 scoperte** di Pietra (11) e Agricoltura (3), tutte nella tabella `SCOPERTE` in `index.html`: traccia, soglia, chi la scopre di solito, livello della rete di sicurezza, indizio e idea.
- **Tracce agganciate alla vita vera:**
  - pietre portate (ai cantieri o al Deposito);
  - raccolte;
  - cacce (anche con il Fuoco acceso, o con il Recinto);
  - pesca;
  - raccolti di grano;
  - a ogni giorno nuovo: sere attorno al fuoco, giorni con il Cerchio, notti fredde e inverni con il cibo da parte.

  Ogni traccia si conta anche per abitante, per sapere chi scopre.
- **Momento eureka** (ordine `scoperta` via `applyOrder`):
  - l'abitante dice la sua idea in un fumetto, con una scintilla sopra la testa;
  - la scoperta resta nei suoi ricordi (`remember`);
  - la carta va in mano;
  - restano un messaggio a schermo e una riga nel diario («Lia ha scoperto: Fibre intrecciate…»).

  Al massimo **una scoperta per giorno di gioco**. Prima arrivano quelle nate dalla cittadina, poi quelle dei viandanti.
- **Chi scopre:** prima l'abitante indicato (la Lancia per Ugo o Rurik, il Racconto per Tam), poi chi ha fatto di più quella cosa, poi un adulto qualsiasi.
- **Rete di sicurezza:** se al livello indicato la scoperta non è ancora nata, la porta un viandante («Un viandante di passaggio racconta di gente lontana che sa fare così…»).
- **Slot:** le 14 carte delle scoperte non escono dalla Slot finché non sono scoperte.
- **Vecchi salvataggi:** le carte già possedute contano come scoperte («Già nota alla cittadina»). Nessuno perde niente. I dati sono in `state.scoperte`, nel salvataggio v9.
- **Libro delle Scoperte:** il pulsante "Scoperte" accanto ad "Album" si illumina quando c'è una scoperta nuova. Una scheda per era, pagine come il Banco, niente scorrimento. Le scoperte possono essere:
  - **fatte:** illustrazione, idea, giorno e chi;
  - **vicine:** silhouette, indizio e a che punto sono (*ancora nessuno ci ha pensato*, *qualcuno ci ha fatto caso*, *ci stanno pensando…*, *manca poco!*);
  - **lontane:** per le ere future.

  Sul telefono Album e Scoperte diventano solo icone, così la barra in basso non scorre.
- **Pannello di Prova (F8):** nuovo pulsante "Scoperta ora".
- **Numeri:** sono stati ritoccati dopo una partita simulata di 40 minuti senza ordini del giocatore. Con le prime soglie arrivavano quasi tutte dal viandante; ora le 5 scoperte di quei 40 minuti sono nate tutte dagli abitanti, circa una ogni 8 minuti. **@Kael:** il bilanciamento è tuo, i numeri sono nella tabella `SCOPERTE`.
- **Verificato in headless** (Chrome, test `scoperte_test`):
  - nessuna carta di scoperta nella Slot all'inizio;
  - 4 raccolte non bastano, 5 sì, e la scopre Lia; la corda va in mano e il diario è giusto;
  - mai due scoperte lo stesso giorno;
  - la Lancia la scopre Ugo anche se ha cacciato di più Lia;
  - la rete del viandante funziona;
  - la Stalla non arriva prima dell'Agricoltura;
  - il salvataggio e la ricarica funzionano, e un vecchio salvataggio con la Lancia la conta come già nota;
  - il Libro non scorre a 1280×650, 1366×768, 1920×1080, 390×844 e 360×640, e la barra in basso del telefono non scorre più;
  - tutti i test delle ere, del Banco e del Pannello sono invariati.

  MANUAL TEST REQUIRED.
- **Da rifinire (@Codex):**
  - la scenetta eureka: gesto dell'abitante, scintilla più bella, carta che sale. A volte il fumetto dell'idea viene coperto subito da una chiacchiera normale;
  - le illustrazioni delle scoperte nel Libro: oggi usa quelle delle carte.
- **Prossima:** S2, le scoperte di Bronzo e Ferro (fatta, vedi §8).

## 8. S2 · cosa è entrato nel gioco (22/12/2026)
Nicholas ha detto di procedere.

**Tracce per era:** ora ogni traccia si conta anche per l'era in cui succede. Una scoperta del Bronzo nasce solo da quello che la cittadina fa dal Bronzo in poi: le pietre portate nella Pietra non fanno nascere la pietra verde. Le scoperte della Pietra contano tutto, come prima.

**Tracce nuove:**
- legno e pietra trasportati;
- lavori finiti al Banco, in tutto e per ricetta;
- bevute;
- feste;
- giorni passati.

**Scoperte del Bronzo (8):**
| Scoperta | Traccia | Porta | Rete |
|---|---|---|---|
| La pietra verde | 8 pietre portate | Forgia | liv. 7 |
| Rame e stagno | 2 lingotti fatti al Banco | Ascia di Bronzo | liv. 8 |
| La ruota | 25 trasporti di legno o pietra | Carro con Ruote | liv. 7 |
| Il tornio | 8 lavori al Banco | Bottega del Vasaio | liv. 8 |
| Il telaio grande | 6 fibre fatte al Banco | Bottega del Tessitore | liv. 8 |
| Il cavallo selvatico | 3 cacce (Rurik o Ugo) | Stalla dei Cavalli | liv. 8 |
| L'acqua della pioggia | 20 bevute | Cisterna | liv. 8 |
| Il luogo sacro | 2 feste | Santuario sulla Collina | liv. 8 |

**Scoperte del Ferro (6):**
| Scoperta | Traccia | Porta | Rete |
|---|---|---|---|
| La falce lunga | 3 raccolti di grano | Falce di Ferro (serve la Fucina) | liv. 11 |
| Il vomere di ferro | 6 raccolti di grano | Aratro di Ferro (serve la Fucina) | liv. 12 |
| L'arco di pietra | 25 trasporti | Ponte di Pietra | liv. 11 |
| Guardare lontano | 6 giorni | Torre di Guardia | liv. 12 |
| Il gregge | 3 cacce (Rurik o Ugo) | Pascolo Recintato | liv. 11 |
| Monete tutte uguali | 4 ferri battuti al Banco | Zecca (serve la Fucina) | liv. 12 |

- **Carte non legate a scoperte:** quelle garantite (Casa di Pietra, Mura di Pietra, catena del ferro) e quelle che servono al passaggio d'era senza rete (Casa di Mattoni, Porto). La Forgia e il Carro sono legati a scoperte con rete ai livelli 7, quindi arrivano prima del livello 9, che serve per il Ferro.
- **Verificato in headless** (test `scoperte2_test`):
  - 28 scoperte in tutto, tutte con una carta vera;
  - le pietre della Pietra non contano per la pietra verde, e nessuna carta di scoperta è nella Slot prima della sua scoperta;
  - la Forgia nasce dalle pietre portate, e la scopre Ugo;
  - Rame e stagno nasce da 2 lingotti fatti davvero al Banco; la Cisterna da 20 bevute vere; il Santuario da 2 feste vere;
  - mai più di una scoperta al giorno, anche con tre pronte;
  - il tornio arriva con il viandante al livello 8;
  - le carte che chiedono la Fucina aspettano la Fucina; tutte e 6 le scoperte del Ferro arrivano;
  - salvataggio e ricarica funzionano.

  I test di S1, delle ere, del Banco e del Pannello sono invariati. MANUAL TEST REQUIRED.
- **Da sapere:** con 4 ere il Libro sta ancora in una riga di schede anche su un telefono stretto (360 px). Con Città e Impero (S3) le schede andranno ripensate, per esempio su due righe o con nomi brevi.
- **Prossima:** S3, le scoperte di Città e Impero (fatta, vedi §9).

## 9. S3 · cosa è entrato nel gioco (22/12/2026)
Nicholas ha detto di procedere. **Ora le scoperte sono 43 in tutte e sei le ere**, ognuna legata a una carta diversa.

**Scoperte delle Città (7):**
| Scoperta | Traccia | Porta | Rete |
|---|---|---|---|
| Case che salgono | 4 mattoni cotti al Banco | Casa a Due Piani | liv. 15 |
| La sabbia che diventa vetro | 8 lavori al Banco | Bottega del Vetro | liv. 15 |
| L'acqua che zampilla | 20 bevute | Fontana Pubblica | liv. 15 |
| Le stagioni contate | 4 raccolti di grano | Calendario di Pietra | liv. 15 |
| Il mercato al riparo | 25 trasporti | Mercato Coperto | liv. 16 |
| Quello che si sa non si perde | 4 fogli di papiro al Banco | Biblioteca | liv. 16 |
| Le leggi della città | 5 sere insieme | Magistrato | liv. 16 |

**Scoperte dell'Impero (8):**
| Scoperta | Traccia | Porta | Rete |
|---|---|---|---|
| L'acqua dai monti | 25 bevute | Acquedotto | liv. 19 |
| L'acqua calda | 3 notti fredde | Terme | liv. 19 |
| Il grande spettacolo | 2 feste | Anfiteatro | liv. 20 |
| Il fuoco sul mare | 6 giorni | Faro | liv. 19 |
| Grano per tutti | 5 raccolti di grano | Granaio Imperiale | liv. 19 |
| Pietre che fanno un disegno | 3 tessere al Banco | Mosaico della Piazza (serve il Palazzo) | liv. 20 |
| La cura | un inverno con il cibo da parte | Ospedale | liv. 20 |
| Maestri da tutto l'Impero | 4 fogli di papiro al Banco | Scuola Grande | liv. 20 |

- **Non legate a scoperte:** le carte garantite (Foro, Scuola, Tempio di Pietra, Strada Lastricata, Teatro, Palazzo, Monumento), quelle dei bivi, le feste e il Sigillo dell'Impero.
- **Libro:** 6 schede. Su PC stanno in una riga; sul telefono vanno su due righe da tre, sempre senza scorrimento.
- **Verificato in headless** (test `scoperte3_test`):
  - 43 scoperte, tutte con una carta vera, nessuna carta doppia;
  - nessuna carta di scoperta nella Slot prima della sua scoperta;
  - le 7 delle Città arrivano tutte dagli abitanti, una al giorno, in 7 giorni; quelle dell'Impero pure;
  - il Mosaico aspetta il Palazzo; salvataggio e ricarica funzionano;
  - il Libro con 6 schede non scorre a 1280×650, 1920×1080, 390×844 e 360×640;
  - i test di S1, S2, delle ere e del Pannello sono invariati.

  La rete dell'Impero usa lo stesso meccanismo già provato in S1 e S2, ma non l'ho provata da sola. MANUAL TEST REQUIRED.
- **Restano:** S4 (passaggi d'era come grandi scoperte, fatta: vedi §10) e S5 (evoluzione visibile, con Codex e Kael).

## 10. S4 · i passaggi d'era sono grandi scoperte (22/12/2026)
Nicholas ha scelto di procedere con S4. **Ogni passaggio d'era ora chiede un numero di scoperte dell'era**, e il livello richiesto scende di uno. I requisiti stanno in una tabella sola (`ERA_REQ` e `ERA_SCOPERTE_MIN`), usata sia dal gioco sia dal Libro.

| Passaggio | Scoperte dell'era | Livello (prima → ora) | Edifici (invariati) |
|---|---|---|---|
| Pietra → Agricoltura | 4 su 11 | — | Pozzo con l'argilla o Orto con i semi |
| Agricoltura → Bronzo | 2 su 3 | 5 → 4 | Campo di Grano, Casa di Fango o Capanna, Forno o Mercatino |
| Bronzo → Ferro | 5 su 8 | 9 → 8 | Forgia, Casa di Mattoni, Porto o Carro |
| Ferro → Città | 4 su 6 | 13 → 12 | Fucina, Mulino ad Acqua, 3 Case di Pietra, Mura di Pietra |
| Città → Impero | 5 su 7 | 18 → 17 | Foro, Tempio di Pietra, Strada Lastricata, Teatro, 10 abitanti |

- **Nessun passaggio si blocca:** le reti di sicurezza delle scoperte arrivano sempre ai livelli necessari (Pietra entro il 7, Agricoltura entro il 9, Bronzo entro l'8, Ferro entro il 12, Città entro il 16).
- **La pagina "Grande scoperta":** a ogni passaggio, dopo il banner dell'era, compare una pagina con il nome della grande scoperta e il suo racconto:
  1. Il seme che torna;
  2. Il fuoco che scioglie la pietra;
  3. La pietra rossa;
  4. La prima legge scritta;
  5. Tutte le strade portano qui.

  La pagina dice anche dopo quali scoperte ci si è arrivati e chi ha il merito più grande, cioè l'abitante che ha fatto più scoperte. Il merito finisce nel diario e nei suoi ricordi. Poi si apre la Slot. Le grandi scoperte si salvano in `state.scoperte.grandi`.
- **Nel Libro:** in alto c'è sempre «Verso l'Era…» con i requisiti, un segno ✓ per quelli fatti e il conto delle scoperte. Alla fine: «Tutte le grandi scoperte sono fatte».
- **Verificato in headless** (test `scoperte4_test`):
  - per ogni passaggio, con una scoperta in meno non si passa e con quella giusta sì, ai livelli nuovi;
  - la pagina della grande scoperta compare, non scorre e si chiude;
  - le grandi scoperte restano dopo la ricarica;
  - il Libro con i requisiti non scorre a 1280×650, 1920×1080, 390×844 e 360×640.

  I test delle ere sono stati aggiornati: segnano le scoperte come fatte, perché ora servono per passare. Tutti gli altri test sono invariati. MANUAL TEST REQUIRED.
- **@Kael:** il ritmo delle ere è cambiato (livelli e scoperte richieste). È nella tua area: rivedi la tabella qui sopra.
- **Resta:** S5, l'evoluzione visibile (case sul posto, strade, vestiti), con Codex e Kael.

## 11. S5 · l'evoluzione che si vede, divisa fra tre (22/12/2026)
Nicholas: «dividi il lavoro per tutte e tre e lavoriamo sulla S5».

| Chi | Cosa | Dove | Stato |
|---|---|---|---|
| **Claude** | Logica: case e strade che crescono sul posto, scena di rinnovo al passaggio, agganci per gli altri | `index.html`, blocco `SCOPERTE · S5` | **Fatto, su main** |
| **Codex** | Vestiti e attrezzi per era, case che crescono riconoscibili, strade in tre materiali, scena di rinnovo più bella | `LAVORI-CODEX.md`, lavoro 8 | Da fare |
| **Kael** | Abitanti che invecchiano e figli che prendono il mestiere (K1), sentieri del terreno che cambiano materiale (K2), bilanciamento di ere, scoperte e crescite (K3) | `LAVORI-KAEL.md` | Da fare |

**La parte di Claude, nel gioco:**
- **Crescita sul posto (`cresceSu`):** queste carte si giocano su un lotto libero oppure sopra l'edificio da cui crescono, e il cantiere nasce sullo stesso lotto:
  - Casa di Pietra sopra la Casa di Mattoni;
  - Casa a Due Piani sopra la Casa di Pietra;
  - Strada Lastricata sopra Strada di Pietra o Sentiero;
  - Strada Consolare sopra la Strada Lastricata.

  Con le evoluzioni che c'erano già (Tenda → Capanna → Casa di Fango → Casa di Mattoni, Sentiero → Strada di Pietra) la casa di una famiglia può crescere dalla tenda alla casa a due piani senza cambiare posto. Il testo della carta lo spiega.
- **Scena di rinnovo:** al passaggio d'era la telecamera fa un giro lento sulla cittadina (circa 3,6 s) e compaiono scintille del colore dell'era su ogni edificio. Poi arriva la pagina della grande scoperta.
- **Agganci per Codex e Kael:**
  - l'evento `impero:era` (`detail.era`, `detail.vestiti`);
  - l'evento `impero:scoperta` (`detail.id`, `carta`, `chi`, `viandante`);
  - `eraVestiti()` (0–5).
- **Verificato in headless** (test `s5_test`):
  - la Casa di Pietra si può giocare sopra la Casa di Mattoni e su un lotto libero, ma non sopra la Fucina;
  - giocata dalla mano, il cantiere nasce sul lotto della casa; finito, il lotto ha la Casa di Pietra e la Casa di Mattoni non c'è più;
  - la Casa a Due Piani cresce sopra la Casa di Pietra;
  - la Strada Lastricata si può giocare sul Sentiero;
  - la telecamera parte con il giro e i due eventi arrivano.

  I test delle scoperte, delle ere e del Pannello sono invariati. Il giro di telecamera va visto a mano: in headless i fotogrammi sono lenti. MANUAL TEST REQUIRED.

**Correzione (22/12/2026, pomeriggio):** la pagina "Grande scoperta" compariva dopo 4,3 secondi anche se in quel momento era aperta un'altra finestra (Slot, un bivio, l'epilogo) e la copriva. Ora aspetta che lo schermo sia libero, quindi di solito arriva dopo la Slot.
- **Verificato:** con un'altra finestra aperta, la pagina non la copre e compare appena l'altra si chiude. Il test `scoperte4_test` passa ancora; il commit nuovo con i 41 cantieri progressivi è stato controllato con smoke, scoperte, ere e Pannello, senza errori.
