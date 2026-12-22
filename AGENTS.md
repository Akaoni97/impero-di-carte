# AGENTS — istruzioni per le IA della squadra

Questa repo è il gioco **Impero di Carte** di Nicholas. Ci lavorano tre IA alla pari: Kael, Codex e Claude. Nicholas è il game director e decide lui.

## Da leggere per primi, in quest'ordine
1. `IN-CORSO.md`: il registro della squadra, con chi fa cosa e le regole.
2. Il file dei lavori assegnati a te, se c'è:
   - **Kael → `LAVORI-KAEL.md`** (S5: abitanti che invecchiano, sentieri che cambiano materiale, bilanciamento).
   - **Codex → `LAVORI-CODEX.md`** (lavori assegnati il 22/12/2026, aggiornati fino all'Impero: Album senza scorrimento, illustrazioni, modelli 3D, attrezzi, viandanti speciali, scenetta eureka e Libro delle Scoperte, S5 evoluzione visibile).
3. `ERE.md` per le ere, `CRAFTING.md` per il Banco da Lavoro, `SCOPERTE.md` per le scoperte e l'evoluzione (S1–S4 fatte, S5 divisa fra i tre: §11).

## Regole
- Prima di lavorare: `git pull`, leggi `IN-CORSO.md` e prenota la tua area in una riga. Mai lavoro parallelo sulla stessa area.
- Nessuna pubblicazione o release senza l'ok esplicito di Nicholas. Push raggruppati.
- Il gioco è un solo file, `index.html`. Ogni azione del giocatore passa da `applyOrder` (`ORDER_RULES` + `ORDER_EXEC`).
- Single player. Niente timer, niente sconfitta. Niente interfacce a scorrimento: schede o pagine a schermo intero.
- Verifiche esplicite: non scrivere mai PASS senza una prova. Scrivi VERIFICATO (come) oppure MANUAL TEST REQUIRED.
- Se qualcosa non riesci a farlo, dillo chiaramente invece di inventare alternative.
