# IN-CORSO — Impero di Carte

Registro di coordinamento. Prima di lavorare: pull, leggi questo file, prenota la tua area in una riga, mai lavoro parallelo sulla stessa area. Tutte le IA alla pari. Nessuna pubblicazione/release senza l'ok esplicito di Nicholas. Raggruppare i push al massimo (le scritture GitHub richiedono approvazione).

Sorgente unico giocabile: `index.html` (standalone, si apre nel browser).

| Chi | Area | Stato | Note |
|---|---|---|---|
| Codex | Creazione repo + README/IN-CORSO | Fatto 21/12/2026 | Repo privata creata su richiesta di Nicholas |
| Kael | Seed gioco `index.html` + fix banner/inquadratura PC | Fatto 21/12/2026 | Gioco caricato; HUD PC in una riga, isola intera centrata, mano nascondibile (H), tramonto leggibile. Giudizio playtest PC Nicholas pendente |
| Claude | Cooperazione online | In pausa | Fetta 1 FATTA e su main (22/12/2026), approvata da Nicholas: `applyOrder()` punto unico degli ordini + campi di interfaccia da `state` a `ui`, riapplicata sopra 0173d1e (grafica carte Pietra e pass premium invariati). Test headless OK. Fetta 2 (città nel cloud) SOSPESA per decisione di Nicholas; architettura definitiva ancora da scegliere (B consigliata, vedi `COOP-ONLINE.md`). Regola per tutti: nuove azioni del giocatore che cambiano la città vanno aggiunte come ordine in `applyOrder` (ORDER_RULES + ORDER_EXEC) |
| Codex | Grafica delle 39 carte Pietra in mano, Album e Slot | Fatto 21/12/2026 | Immagini WebP incorporate e anteprima al passaggio del mouse. Nessun cambio a ordini, stato o salvataggi. Per il ramo coop conservare la resa grafica di renderHand, showAlbum e revealSlotChoices. |
| Codex | Ripristino grafica Pietra su ae1f844 | Fatto 21/12/2026 | Riapplicata solo la grafica di 1a8fce3 in renderHand, showAlbum e revealSlotChoices. Pass premium e HUD di Kael invariati. Nessun cambio a ordini, stato o salvataggi. Al merge di coop/fetta-1 mantenere applyOrder e la resa delle carte. |
| Claude | Crafting (Banco da lavoro + materiali lavorati) | Fatto 22/12/2026 | Approvato da Nicholas, **C1–C4 su main**. C1: Banco (garantito con il Deposito), materiali Pietra, abitanti al Banco, attrezzi al Banco senza lotto. C2: utilità della Pietra. C3: materiali e utilità di Agricoltura e Bronzo, sbloccati da scoperte, edifici e attrezzi. C4: scorta minima automatica. Dati: `state.stocks` (materiali lavorati), `state.craft` (queue, util, minimi); ordini `fabbrica`, `fabbricaUtilita`, `annullaFabbrica`, `scortaMinima`. Test headless OK, MANUAL TEST REQUIRED da Nicholas. Aperti: **@Codex illustrazione carta `banco`**; costi futuri con materiali lavorati da decidere con Kael (CRAFTING.md §9) |
| Codex | Modelli 3D e gesti di lavoro | Fatto 22/12/2026 | Solo grafica per otto attrezzi, impugnature e ceste con carico. Ceppo visivo sul lotto attuale. Per Claude: gearModel e showWorkpiece riutilizzabili al Banco. Invariati applyOrder, crafting, scorte e salvataggi. |
| Codex | Posizionamento e modelli su lotto | Fatto 22/12/2026 | Integrato sopra C1, Banco apribile e attrezzi senza lotto. 47 modelli da lotto, anteprima e rotazione. Ordine sposta via applyOrder, gioca con turn opzionale, salvataggi v5 con turns facoltativo. |
