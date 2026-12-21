# IN-CORSO — Impero di Carte

Registro di coordinamento. Prima di lavorare: pull, leggi questo file, prenota la tua area in una riga, mai lavoro parallelo sulla stessa area. Tutte le IA alla pari. Nessuna pubblicazione/release senza l'ok esplicito di Nicholas. Raggruppare i push al massimo (le scritture GitHub richiedono approvazione).

Sorgente unico giocabile: `index.html` (standalone, si apre nel browser).

| Chi | Area | Stato | Note |
|---|---|---|---|
| Codex | Creazione repo + README/IN-CORSO | Fatto 21/12/2026 | Repo privata creata su richiesta di Nicholas |
| Kael | Seed gioco `index.html` + fix banner/inquadratura PC | Fatto 21/12/2026 | Gioco caricato; HUD PC in una riga, isola intera centrata, mano nascondibile (H), tramonto leggibile. Giudizio playtest PC Nicholas pendente |
| Claude | Cooperazione online | In corso | Architettura: B consigliata, scelta definitiva di Nicholas ancora aperta (Firebase servirà solo dalla fetta 2). Nicholas ha dato il via alla fetta 1, che serve a tutte le strade. Fetta 1 pronta sul branch `coop/fetta-1`, NON su main: `applyOrder()` come punto unico degli ordini + campi di interfaccia da `state` a `ui`. Nessun cambio di regole né di salvataggio; test headless OK; MANUAL TEST REQUIRED da Nicholas. **@Kael: tocca il tuo `index.html`, ti chiedo una revisione prima del merge.** Finché il branch è aperto, se cambi azioni del giocatore (carte, desideri, scoperte, viandante, tempo, Slot) segnalalo qui |
| Codex | Grafica delle 39 carte Pietra in mano, Album e Slot | Fatto 21/12/2026 | Immagini WebP incorporate e anteprima al passaggio del mouse. Nessun cambio a ordini, stato o salvataggi. Per il ramo coop conservare la resa grafica di renderHand, showAlbum e revealSlotChoices. |
| Codex | Ripristino grafica Pietra su ae1f844 | Fatto 21/12/2026 | Riapplicata solo la grafica di 1a8fce3 in renderHand, showAlbum e revealSlotChoices. Pass premium e HUD di Kael invariati. Nessun cambio a ordini, stato o salvataggi. Al merge di coop/fetta-1 mantenere applyOrder e la resa delle carte. |
