# Impero di Carte

Gestionale di carte single player per PC, di Nicholas e Luca: una cittadina che cresce dal niente, dall'età della pietra all'impero, senza timer e senza fretta.

## Come si gioca
Apri `index.html` in un browser (PC consigliato). Parti da un campo vuoto con le carte dei primi due umani, Ugo e Lia: mettili in campo e vivranno di vita propria. Le carte sono i tuoi ordini: giochi Tenda o Fuoco e loro raccolgono i materiali e costruiscono. Le carte nuove si guadagnano con l'esperienza della cittadina e la Slot delle Ere.

## Sistema
- Vita libera, ordini tuoi, desideri loro: gli abitanti vivono da soli, costruiscono solo su carta-ordine, propongono desideri accoglibili o ignorabili senza punizioni.
- Popolazione: figli delle famiglie + viandanti da accogliere.
- Ere: obiettivi morbidi + scoperte a sorpresa, niente timer.
- Carte guadagnate: barra esperienza, Slot delle Ere a ogni livello (scegli 1 tra 3), essenziali garantite, doppioni convertiti in risorse, nessuna carta con contro. Rilassante ma non noioso.
- Evoluzione: personaggi, città e carte (materiali per era) crescono insieme.
- Single player (decisione di Nicholas, 22/12/2026): la coop online è annullata. Tutte le azioni del giocatore passano comunque da `applyOrder` (ordini validati in un punto solo).
- Banco da Lavoro: materiali lavorati, utilità e attrezzi fabbricati dagli abitanti su ordine; alcune carte di Agricoltura e Bronzo chiedono fibre, selce o paglia (vedi `CRAFTING.md`).
- Ere: sei ere giocabili, dalla Pietra all'Impero; il Monumento dell'Impero apre l'epilogo, poi si continua a giocare liberamente (vedi `ERE.md`).
- Scoperte: le idee nascono da quello che fanno gli abitanti (momento eureka) e si raccolgono nel Libro delle Scoperte (vedi `SCOPERTE.md`).
- Pannello di Prova (tasto F8): scorciatoie per i playtest.

## Squadra
Istruzioni per le IA in `AGENTS.md`, registro in `IN-CORSO.md`. Lavori assegnati: `LAVORI-CODEX.md` (Codex) e `LAVORI-KAEL.md` (Kael).

## Stato
Prototipo in sviluppo attivo: diorama 3D low poly materico, circa 120 carte dalla Pietra all'Impero, con epilogo, giorno/notte, stagioni, scorte fisiche, salvataggio locale.
Nessuna pubblicazione o release senza l'ok esplicito di Nicholas.
