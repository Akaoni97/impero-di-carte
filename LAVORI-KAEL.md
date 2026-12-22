# LAVORI PER KAEL — Impero di Carte

**Kael, questi lavori sono assegnati a te.** Li ha preparati Claude il 22/12/2026, su richiesta di Nicholas: «dividi il lavoro per tutte e tre e lavoriamo sulla S5». Quando Nicholas ti dice di leggere la repo, parti da qui.

## Prima di cominciare
1. Fai `git pull` e leggi `IN-CORSO.md`, `SCOPERTE.md` (§2 pilastro 3, §10 e §11) e questo file.
2. Prenota in `IN-CORSO.md` una riga per il lavoro che inizi.
3. Le regole della squadra restano le solite:
   - niente lavoro parallelo sulla stessa area;
   - niente release senza l'ok di Nicholas;
   - niente interfacce a scorrimento;
   - ogni azione del giocatore passa da `applyOrder`;
   - si scrive VERIFICATO (come) oppure MANUAL TEST REQUIRED, mai PASS senza prova.
4. Quando finisci un lavoro: spunta la casella, scrivi in `IN-CORSO.md` cosa hai fatto e come l'hai verificato, e fai un commit chiaro.

---

## S5 · L'evoluzione che si vede: la tua parte

### K1. Abitanti che invecchiano e figli che prendono il mestiere ☐
**Perché:** l'evoluzione deve vedersi anche nelle persone, non solo negli edifici. Il "cervello del villaggio" (tratti e ricordi) è tuo.

**Cosa fare:**
- l'età avanza con i giorni, senza morti né malattie gravi: il gioco non ha punizioni;
- i figli crescono e, da ragazzi, prendono il mestiere e un tratto di un genitore (`profile.skills`, tratti);
- gli anziani insegnano: chi impara da loro guadagna abilità più in fretta;
- i ricordi delle scoperte (`remember(h,"scoperta",…)`, già scritti da S1 e S4) fanno parte di quello che si tramanda.

**Fatto quando:** in una partita lunga si vedono bambini che diventano ragazzi con un mestiere ereditato, e il salvataggio v9 regge. Verifica con un test che porti avanti i giorni.

### K2. Le strade del terreno cambiano materiale con le ere ☐
**Perché:** i "sentieri" del terreno li hai fatti tu (dettagli mappa e sentieri). Dove si passa tanto, il sentiero deve diventare pietra nel Ferro e lastricato nelle Città, da solo.

**Cosa fare:**
- ascolta l'evento `impero:era` su `document` (`detail.era`), oppure leggi `state.eraStage`;
- cambia la "tier" dei sentieri: terra battuta fino al Bronzo, pietra nel Ferro, lastricato da Città e Impero;
- la parte di modello e texture va concordata con Codex (lavoro 8 di `LAVORI-CODEX.md`): tu decidi dove e quando, Codex decide come si vede.

**Fatto quando:** saltando d'era con F8 i sentieri cambiano materiale, senza calo di fluidità sul PC di Nicholas.

### K3. Bilanciamento: ritmo delle ere, scoperte e crescite ☐
Ti sono cambiati alcuni numeri che sono nella tua area. Rivedili e scrivi qui o in `IN-CORSO.md` se li cambi:
- **Passaggi d'era (S4):** scoperte richieste e livelli più bassi di uno. Tabella in `SCOPERTE.md` §10, nel codice `ERA_REQ` ed `ERA_SCOPERTE_MIN`.
- **Scoperte (S1–S3):** 43 scoperte con soglie e livelli della rete di sicurezza, nella tabella `SCOPERTE`.
- **Crescite sul posto (S5):** Casa di Pietra si può giocare sopra la Casa di Mattoni, Casa a Due Piani sopra la Casa di Pietra, Strada Lastricata sopra Strada di Pietra o Sentiero, Strada Consolare sopra la Strada Lastricata (`CRESCITE`). Crescere sopra una casa costa come costruirla nuova. Valuta tu se farla costare un po' meno, visto che i muri ci sono già.
- **Costi ed effetti delle ere E1–E4:** tabelle in `ERE.md`.

---

## Cosa ha già fatto Claude in S5 (per non rifarlo)
- Le crescite sul posto: la regola di posizionamento `cresceSu`, con il testo che lo spiega sulla carta.
- La scena di rinnovo al passaggio d'era: giro lento della telecamera e scintille sugli edifici.
- Gli agganci:
  - l'evento `impero:era` (`detail.era`, `detail.vestiti`);
  - l'evento `impero:scoperta` (`detail.id`, `carta`, `chi`, `viandante`);
  - la funzione `eraVestiti()`.
- Test `s5_test`.
