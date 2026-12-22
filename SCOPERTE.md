# SCOPERTE — Impero di Carte: un gioco di scoperte ed evoluzione

Reparto: Claude (progetto) · Stato: **PROPOSTA, da approvare** (22/12/2026) · Codice: nessuno finché Nicholas non dà l'ok.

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
