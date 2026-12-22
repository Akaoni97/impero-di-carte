> **ANNULLATO (22/12/2026, decisione di Nicholas):** Impero di Carte resta single player. Questo documento è conservato solo come archivio; la fetta 1 (`applyOrder`) resta nel gioco perché tiene ordinate le azioni del giocatore.

# COOP ONLINE — Impero di Carte

Reparto: Claude · Stato: **fetta 1 fatta; fetta 2 sospesa; architettura definitiva in attesa di Nicholas** · Fase 1: solo progetto, `index.html` non toccato.

Obiettivo (deciso da Nicholas): Nicholas e Luca giocano ognuno da casa sua, online, sulla **stessa cittadina condivisa**. Si può entrare anche da soli; la città ricorda cosa è successo mentre uno mancava (diario "Mentre non c'eri…"). Costo: zero o quasi.

Stati di verifica usati qui: tutto ciò che riguarda la coop è **NOT VERIFIED** (nessun codice scritto). Le osservazioni su `index.html` sono verificate leggendo il sorgente dei commit `5bee138` e `46bfd6a` (le funzioni di stato, salvataggio e azioni sono identiche nei due).

---

## 1. Come è fatto il gioco oggi (letto da `index.html`)

**Struttura del file** (1,5 MB): un primo `<script>` con three.js e add-on incorporati in base64 (~865 KB), un secondo `<script>` con il gioco (~5.700 righe, ~290 KB), più HTML/CSS dell'interfaccia.

**Stato di gioco**
- Tutto passa da un oggetto globale `state` creato da `freshState()`: mano (`hand`), abitanti piazzati (`humans`), cantieri (`projects`), scorte (`stocks`), legami (`bonds`), tempo (`time.day`, `time.t`, `time.speed`), XP/livello, `pendingSpins` della Slot, collezione (`owned`, `seen`, `reserve`), scoperte (`discovery`, `discovery2`, `tools`), desideri (`desire`), viandanti (`wanderer`), obiettivi (`obj`), diario (`diary`, max 60 righe).
- Fuori da `state` vivono due strutture runtime: `placed` (80 lotti, griglia 10×8, edifici finiti) e `HUMANS` (abitanti vivi con bisogni, attività, mesh 3D).
- Dentro `state` ci sono anche campi **solo di interfaccia** (`selected`, `pendingLot`, `selectedHuman`, `_userCam`): in coop dovranno diventare locali a ciascun giocatore.

**Salvataggio locale**
- `saveGame()` scrive un JSON (formato `v:5`) in `localStorage` con chiave `impero-di-carte-diorama-save-v3-prima-fetta`.
- Parte da solo ogni ~6 s e dopo gli eventi importanti; `restoreFromSave()` ricostruisce mondo, cantieri e abitanti.
- Questo pacchetto è già quasi tutto ciò che serve per "spedire la cittadina" via rete. È il punto di partenza migliore.

**Simulazione**
- Gira in tempo reale dentro il ciclo `requestAnimationFrame` → `updateGame(dt)`, con `dt` moltiplicato per la velocità (pausa / 1× / 2×). Un giorno ≈ 240 s di gioco a 1×.
- Usa `Math.random()` ovunque (decisioni degli abitanti, produzione, eventi, Slot).
- Legge e scrive direttamente le posizioni delle mesh 3D (`h.g.position`): **simulazione e grafica sono intrecciate**.

**Azioni del giocatore** (i futuri "ordini" di rete)
- Giocare una carta su un lotto: `selectCard` → `onLotTapped` → `confirmPlacement`.
- Rispondere a un desiderio: `answerDesire(accetta)`.
- Accogliere/rifiutare un viandante: `showWanderer` → scelte di `showChoice`.
- Scegliere una scoperta: `chooseDiscovery`.
- Slot delle Ere: `openSlot` → `spinSlot` → `pickSlotCard`.
- Cambiare velocità/pausa del tempo; annullare un cantiere (`cancelProject`).
- Solo locali (nessun effetto sulla città): camera, selezione abitante, album, diario, audio.

**Conseguenza chiave:** con caso e tempo reale, due copie del gioco "in parallelo" (lockstep) si separerebbero in pochi secondi. Serve **una sola copia autorevole** della simulazione alla volta; gli altri ricevono lo stato e mandano ordini.

---

## 2. Tre architetture possibili

### A — Host fisso, collegamento diretto (WebRTC / PeerJS)
Il PC di Nicholas fa girare la città come oggi; Luca si collega direttamente con un codice stanza, manda ordini e riceve lo stato. Salvataggio solo sul PC di Nicholas.

- **Pro:** nessun account cloud, latenza bassissima, poche modifiche.
- **Contro:** **Luca non può mai giocare da solo**; se Nicholas chiude, Luca resta fermo; alcune reti domestiche bloccano il collegamento diretto (NAT simmetrico) e serve un relay TURN.
- **Costi:** zero (PeerJS offre un server gratuito di "presentazione"; esistono TURN gratuiti con quota mensile).
- **Difficoltà:** media-bassa.
- **Disconnessione:** Luca cade → niente di grave. Nicholas cade → partita sospesa per Luca.
- **Requisiti Nicholas:** cittadina persistente ✔ · Nicholas da solo ✔ · Luca da solo ✘ · diario "mentre non c'eri" ✔ solo per Luca.

### B — Host "mobile" + cittadina nel cloud (Firebase Realtime Database) ⭐ consigliata
La cittadina vive in un piccolo database cloud gratuito. **Chi entra per primo diventa l'host** e fa girare la simulazione; chi arriva dopo è ospite. Ordini, stato e salvataggi passano tutti dal database (niente collegamento diretto, quindi niente problemi di NAT).

- **Pro:** entrambi possono giocare da soli; la città è sempre la stessa per tutti e due; se l'host esce, l'ospite prende il suo posto senza perdere nulla; diario condiviso naturale; un solo servizio.
- **Contro:** serve creare un progetto Firebase (account Google, gratis); serve internet per giocare la città condivisa; latenza un po' più alta (per un gestionale rilassante non conta); dipendenza da un servizio esterno.
- **Costi:** piano gratuito Spark — fino a 100 connessioni contemporanee, 1 GB di dati, ~10 GB/mese di download. Stima per due giocatori (NOT VERIFIED): salvataggio ~50–100 KB, posizioni abitanti 2 volte al secondo ≈ 5–10 MB/ora per l'ospite → decine di ore di gioco al giorno dentro la quota.
- **Difficoltà:** media.
- **Disconnessione:** ospite cade → niente. Host cade → il suo "battito" smette, dopo ~15 s l'ospite diventa host dall'ultimo stato ricevuto (perdita massima: pochi secondi). Internet di casa giù → vedi §4.5.
- **Requisiti Nicholas:** tutti ✔.

### C — Server autoritativo dedicato (la città gira su un server)
Un server sempre acceso fa girare la simulazione; i due giochi sono solo "finestre".

- **Pro:** architettura più pulita, nessun host, base per futuri giocatori extra.
- **Contro:** **la simulazione oggi è intrecciata con three.js** (`h.g.position`): andrebbe separata in un motore "senza grafica" — grosso rifacimento che tocca tutta l'area di Kael. I server gratuiti si addormentano o hanno limiti stretti. Una città che gira anche quando nessuno c'è non serve (niente timer, niente fretta).
- **Costi:** zero solo con piani gratuiti limitati (da verificare caso per caso), altrimenti pochi euro al mese.
- **Difficoltà:** alta.
- **Requisiti Nicholas:** tutti ✔, ma al prezzo più alto.

**Scartata:** sincronizzazione "solo azioni" (lockstep) — impossibile senza riscrivere tutto il caso del gioco con un generatore condiviso e un passo fisso.

---

## 3. Raccomandazione: B (host mobile + Firebase Realtime Database)

È l'unica che soddisfa **tutti** i requisiti a costo zero senza riscrivere il gioco: la città persistente sta nel cloud, chiunque dei due può entrare da solo, il diario si sincronizza da sé e la caduta di un giocatore non ferma l'altro. Riusa quasi tutto ciò che il gioco ha già (`saveGame`/`restoreFromSave` diventano "spedisci/ricevi la città").

Alternativa di ripiego, se non vuoi un account Firebase: A per partire, sapendo che Luca non potrà mai giocare da solo.

### 3.1 Il flusso in breve
1. Avvio: il gioco chiede "Gioca da solo (locale)" oppure "Cittadina condivisa" + codice città.
2. Il gioco legge dal cloud chi è host. Nessuno → diventi host: carichi l'ultima città dal cloud e la simuli.
3. C'è già un host → entri come ospite: ricevi la città completa, poi aggiornamenti.
4. L'ospite tocca una carta/lotto → manda un **ordine** (`{tipo, carta, lotto, da:"luca", id}`). L'host lo applica con le stesse funzioni di oggi e tutti vedono il risultato.
5. L'host salva nel cloud ogni ~6 s (come oggi in locale) e tiene un battito ogni ~5 s.
6. Nessuno connesso → **la città dorme**: il tempo non scorre (coerente con "niente timer, niente fretta").

### 3.2 Cosa si sincronizza e quanto spesso
| Dato | Frequenza | Note |
|---|---|---|
| Città completa (pacchetto di `saveGame`) | all'ingresso + ogni ~6 s | anche salvataggio persistente |
| Posizioni/attività abitanti e cane | ~2 volte/s | l'ospite le ammorbidisce (interpolazione) |
| Eventi (cantiere avviato, edificio finito, carta guadagnata, scelta fatta) | subito | servono anche per diario e notifiche |
| Ordini dell'ospite | subito | l'host li esegue in ordine di arrivo |
| Selezione carta / lotto evidenziato dell'altro | subito | solo visivo: "Luca sta guardando la Tenda" |

L'ospite **non simula**: niente `Math.random` locale che decide cose della città. Suoni, uccellini e particelle possono restare locali.

---

## 4. Regole di gioco proposte per la coop

### 4.1 Mani di carte: **una mano condivisa**
- La collezione (`owned`) è della città: è giusto che anche la mano lo sia.
- Mani separate funzionano male con il gioco in solitaria: le carte di chi manca resterebbero bloccate.
- Per evitare che tutti e due prendano la stessa carta: quando uno seleziona una carta, l'altro la vede "in mano a Nicholas" (prenotazione morbida, scade dopo ~20 s o all'annullamento). Sullo stesso lotto vince il primo ordine arrivato all'host; l'altro riceve un avviso gentile, nessuna perdita.
- Ogni cantiere ricorda chi l'ha ordinato (per il diario e un piccolo segno sul cartello).

### 4.2 Slot delle Ere: **a turno, ma senza mai bloccare**
- I livelli sono della città; i giri della Slot (`pendingSpins`, già esistente) si alternano: livello pari a Nicholas, dispari a Luca (o viceversa).
- Se il "turno" è di chi non c'è: chi è presente può girarla lui **oppure** lasciarla in attesa per l'altro (il gioco già accumula i giri non fatti).
- Se sono connessi tutti e due: chi ha il turno gira, l'altro guarda la Slot in diretta.

### 4.3 Scoperte, desideri, viandanti: **chi è presente decide**
- Da soli: decidi tu, come oggi.
- In due: la finestra appare a entrambi; la prima risposta vale, l'altro vede "Luca ha accolto Bram". Nessuna votazione (niente attese, niente fretta).
- Ogni scelta finisce nel diario con il nome di chi l'ha fatta.

### 4.4 Diario "Mentre non c'eri…"
- Ogni voce del diario diventa `{giorno, quando, chi, testo}` (oggi è solo testo, max 60 righe).
- Per ogni giocatore la città ricorda l'ultimo ingresso (`lastSeen`).
- All'ingresso, se l'altro ha giocato nel frattempo, compare una scheda a schermo intero "Mentre non c'eri…" con il riassunto (edifici nuovi, abitanti arrivati, carte guadagnate, scelte fatte), poi si entra.
- Limite di 60 righe da alzare o rendere "a pagine" (schede, niente scorrimento).

### 4.5 Disconnessioni e internet assente
- **Ospite esce:** l'host continua da solo.
- **Host esce:** l'ospite diventa host entro ~15 s dal suo ultimo stato ricevuto.
- **Tutti e due escono:** la città resta salvata nel cloud e dorme.
- **Niente internet:** si può giocare solo la cittadina locale (salvataggio separato, come oggi). La cittadina condivisa si gioca solo online, così non nascono mai due versioni diverse della stessa città.
- **Caso raro:** se due PC risultano host insieme (rete instabile), vince la versione con più tempo di gioco; l'altra viene conservata come copia di sicurezza, mai cancellata.

### 4.6 Velocità del tempo
Condivisa: chiunque la cambia, tutti la vedono, con un avviso "Luca ha messo in pausa".

---

## 5. Sicurezza e privacy (minimo indispensabile)
- I dati sono solo la città (nessun dato personale).
- Accesso al database con autenticazione anonima Firebase + regole che permettono di leggere/scrivere solo la città con il codice segreto.
- La configurazione Firebase finisce in `index.html`: è normale per Firebase (non è una password), la protezione la fanno le regole. La repo resta privata.
- Nessuna pubblicazione online del gioco: ognuno apre `index.html` dal proprio PC.

---

## 6. Impatto su `index.html` e coordinamento con Kael
Servono modifiche mirate nell'area di Kael, da **concordare con lui prima**:
1. Tutte le azioni del giocatore passano da un'unica funzione (es. `applyOrder(ordine)`); in solitaria si chiama direttamente, in coop l'ospite la manda via rete.
2. I campi solo-interfaccia (`selected`, `pendingLot`, `selectedHuman`, `_userCam`) escono da `state`.
3. Un interruttore "modalità ospite" che salta `updateGame` e applica lo stato ricevuto.
4. Diario con autore e momento.

Il codice di rete starà in un blocco separato e ben delimitato (`/* === COOP === */`) dentro `index.html`, così da non mescolarsi con il sistema carte.

---

## 7. Implementazione a fette (dopo l'approvazione)
Ogni fetta è piccola e si prova da sola. Nessuna release senza ok di Nicholas.

| # | Fetta | Come si verifica |
|---|---|---|
| 1 | `applyOrder` + campi UI fuori da `state`, nessuna rete | **Fatta e su main** (22/12/2026), approvata da Nicholas — test headless OK |
| 2 | **SOSPESA per decisione di Nicholas** — Cittadina nel cloud: carica/salva su Firebase, solo un giocatore | apro, gioco, chiudo, riapro da un altro browser: stessa città |
| 3 | Host + ospite: ospite vede la città e le posizioni | due finestre sullo stesso PC, poi due case |
| 4 | Ordini dell'ospite (carte, desideri, viandanti, scoperte, velocità) | Luca gioca una Tenda, Nicholas la vede costruire |
| 5 | Passaggio di host alla disconnessione | chiudo l'host: l'ospite continua entro ~15 s |
| 6 | Diario "Mentre non c'eri…" + Slot a turno + prenotazione carte | gioco da solo, Luca entra e vede il riassunto |

---

## 8. Decisioni che servono da Nicholas
1. **Architettura:** approvi B (Firebase)? Oppure parto da A sapendo che Luca non potrà giocare da solo?
2. **Account Firebase:** se B, il progetto Firebase lo crei tu con il tuo account Google (io non posso creare account); ti guido passo passo.
3. **Mano condivisa** con prenotazione morbida: ok?
4. **Slot a turno** con possibilità di lasciare il giro all'altro: ok? Chi parte?
5. **Città che dorme** quando nessuno c'è: ok?
6. Via libera a parlare con **Kael** delle modifiche al §6 prima della fetta 1.
