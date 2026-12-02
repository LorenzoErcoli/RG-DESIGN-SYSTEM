# Examples

Questa cartella ospiterà esempi minimi e framework-agnostic che mostrano l'applicazione congiunta di token, componenti e pattern.

Ogni esempio futuro dovrebbe includere:

- scopo e pattern di riferimento;
- viewport supportate;
- stati default, loading, empty, error e read-only;
- dati realistici ma non sensibili;
- nota sulle eccezioni;
- verifica accessibilità essenziale.

Ordine consigliato dei primi esempi:

1. Tabella consumi con filtri e unità.
2. Scheda archivio con materiali e revisioni.
3. Split view di revisione.
4. Pagina rulebook con condizioni e test case.

Non introdurre qui un framework o una dipendenza come requisito del design system. Gli esempi specifici di prodotto possono vivere nei rispettivi repository.

## RG Consumption Assistant — dashboard preview

[`rg-dashboard-preview.html`](rg-dashboard-preview.html) è il primo test visivo statico del sistema. Simula una dashboard operativa per la verifica dei consumi di una lavorazione tessile e mette alla prova:

- composizione editoriale a tre zone;
- gerarchia tipografica Identity, Body e Mono;
- cards riepilogative aperte e non decorative;
- tabella tecnica con unità, provenienza e stato;
- pannello laterale di dettaglio e debug;
- uso della palette Perugino limitato ad accenti secondari.

L'esempio **compone i componenti reali `.rg-*`** importando i moduli `styles/*.css` nello stesso ordine delle applicazioni; il CSS locale è ridotto al solo telaio di pagina (griglia a tre zone, header, summary, pannello dettaglio) e non ridefinisce componenti. Resta una prova di contesto, non la fonte dei componenti. Non richiede librerie, JavaScript o font inclusi.

## RG Components Library

[`rg-components-library.html`](rg-components-library.html) è la prima vera base visuale e componibile del design system RG. Non rappresenta un'applicazione: è una specimen page che raccoglie tipografia, colori, controlli, tabelle, superfici, navigazione, messaggi, dati tecnici, gruppi form e blocchi di layout.

Le classi seguono una convenzione sistematica (`.rg-button`, `.rg-card`, `.rg-table`, `.rg-badge`, `.rg-input`, `.rg-inspector`). Gli stili reali e riutilizzabili risiedono in `/styles`; il CSS locale della pagina serve esclusivamente al telaio espositivo `.specimen-*`.

`rg-dashboard-preview.html` è una prova di contesto: dimostra come i **componenti** RG si compongano in una schermata Consumption Assistant, ma non è la fonte primaria dei componenti (quella è la Components Library). Le interfacce applicative saranno progettate componendo e specializzando gli elementi presenti nella Components Library.

La specimen importa `tokens.css` e tutti i moduli `styles/*.css` nello stesso ordine richiesto alle applicazioni. Non copiare stili dalla pagina HTML: importare i moduli e usare le classi `.rg-*`.

## Il tablet di reparto (proposta 1.59.0)

Tre pagine senza CSS locale, perché la barra delle azioni è ferma in fondo alla **finestra** e si guarda solo
in una finestra sua (nella components library stanno dentro iframe da 820 e da 375 px):

- [`rg-floor.html`](rg-floor.html) — la Pressatura, la bozza approvata;
- [`rg-floor-chi-sei.html`](rg-floor-chi-sei.html) — «Chi sei?», senza barra in fondo;
- [`rg-floor-tre-azioni.html`](rg-floor-tre-azioni.html) — tre azioni e una card in modifica;
- [`rg-floor-appshell.html`](rg-floor-appshell.html) — la stessa Pressatura dentro `rg-appshell`, come la serve la piattaforma.
- [`rg-floor-pressatura.html`](rg-floor-pressatura.html) — (1.60.0) la pressatura **compatta** con tutto quello che ha la pagina vera (disegno della pressa, quattro righe, misure); da guardare a 375 × 812, 820 × 1180 e 1180 × 820 (due colonne). Lo script in fondo è quello di `rg-floor-fold`.
- [`rg-floor-ricamo.html`](rg-floor-ricamo.html) — (1.63.0; icone `inizia` e `pausa` nella barra da 1.64.0) il **ricamo** sul tablet: contatore (`rg-floor-timer`), regolazioni di tutta la fase (`rg-floor-specs`), fili a intervalli di stop (`rg-floor-runs`, 31 stop in 10 righe). Stati con `?stato=inizio`, `?stato=pausa`, `?stato=fine`, e `?stato=cambia` per lo stop 22 in modifica: lo script in fondo serve solo alla pagina d'esempio e prende il markup dai `<template>`.
- [`rg-floor-scope.html`](rg-floor-scope.html) — (1.66.0) per cosa valgono i valori (`rg-floor-scope`), in fondo a una pressatura: attivo; `?stato=parte` non attivo; `?stato=cambia` la prima riga in modifica con le scelte a bottoni grandi (`rg-floor-choice`). Da guardare a 375 × 812, 820 × 1180, 1024 × 768 e 1180 × 820; lo script in fondo serve solo alla pagina d'esempio.

`rg-floor-prodotto.svg` è il segnaposto della foto del prodotto, non un'icona del set.

## La testa della fase (1.62.0; tendina nell'angolo dalla 1.65.0)

[`rg-phase-head.html`](rg-phase-head.html) — la testa del blocco della fase con la tendina «Azioni» **aperta**
(`rg-action-menu--caret rg-phase-panel__menu`, voci a gruppi titolati, «Elimina la fase» in fondo)
nell'**angolo in alto a destra**, sulla riga del titolo, e sotto il titolo l'avviso delle fasi doppie
(`__gestures`). Senza CSS locale: va aperta a 1150 e 375 px (la components library la mostra in un iframe da
telefono, tavola 80), perché sotto i 680 px la tendina va a capo sotto il titolo, a destra, e la soglia dipende
dal viewport.
