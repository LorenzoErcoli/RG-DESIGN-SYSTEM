# Floor (la schermata del tablet di reparto) — proposta 1.59.0, compatta 1.60.0, ricamo 1.63.0

## Scopo

La schermata che **chi lavora** apre dal QR del fascicolo: un tablet in verticale (~820 px) portato in giro
per il reparto, o il telefono (375 px). Pilota: **Pressatura**. Nasce dalla bozza approvata da Lorenzo il
01/12 (`ux/tavole/tablet-reparto-bozza-2.png` nella piattaforma, schermate 1 e 2).

Quattro pezzi in colonna:

1. **la barra in alto**, nera, ferma sul tablet (al telefono scorre via, da 1.60.0): la fase («PRESSATURA fase 2 di 10») e, a destra, il bottone col nome
   di chi lavora («Marco ▾»), che porta a [«Chi sei?»](floor-who.md);
2. **la testa del prodotto**: foto da 88 px ([`rg-thumb`](thumb.md) ingrandita), titolo grande, una riga piccola;
3. **il corpo**: i blocchi del lavoro ([prima/dopo](floor-neighbors.md), [righe da cambiare](floor-setting.md),
   [righe della scheda](floor-card.md), [dati chiusi](floor-locked.md); nel ricamo, da 1.63.0, il
   [contatore](floor-timer.md), le [regolazioni di tutta la fase](floor-specs.md) e i [fili a intervalli di
   stop](floor-runs.md));
4. **la barra delle azioni**, ferma in **fondo** alla finestra: l'azione principale larga («Fatta») e una o due
   secondarie strette («Problema», «Pausa»).

Le regole della famiglia `rg-floor*`, che la separano dai componenti d'ufficio:

- **Bersagli da un centimetro.** Si tocca col dito, in piedi, di fretta: 56–64 px, non i 40/44 delle regole
  §11. 64 è `--rg-space-16`; la barra delle azioni 76 (64 al telefono); i nomi 88.
- **Poche scritte, valori grandi.** Il valore è il soggetto, l'etichetta gli sta sotto, piccola.
- **Fondo neutro; colore solo per ciò che è cambiato o manca.** Il giallo del [cambiato](changed.md) e il filetto
  d'avviso di «da compilare». Nient'altro è colorato.
- **Tre linee, tre significati.** Filetto **nero**: si cambia qui. Filetto **grigio**: si legge. **Tratteggio**:
  scritto altrove, chiuso.

«Floor» come *shop floor*, il reparto produttivo. `rg-dept-*` resta il segno del reparto (fascia, tessera).

## Varianti

Nessuna variante della schermata. Gli elementi:

| Elemento | Cosa porta |
| --- | --- |
| `rg-floor` | Il contenitore della schermata intera (fondo di pagina, colonna alta almeno quanto la finestra). |
| `rg-floor__bar` | La barra nera, ferma in alto (`sticky`). Il fuoco qui è **bianco**. |
| `rg-floor__back` | Facoltativo: il ritorno alle fasi, 56×56, icona `indietro` + testo nascosto. |
| `rg-floor__phase` | Il nome della fase, maiuscolo grassetto; dentro `rg-floor__step` («fase 2 di 10», tondo, più chiaro). |
| `rg-floor__who` | Il bottone col nome di chi lavora; la freccia in giù la disegna il DS. Dentro `rg-floor__who-name`. |
| `rg-floor__product` | La testa del prodotto: un `rg-thumb` (portato a 88) e `rg-floor__heading`. |
| `rg-floor__heading` | `rg-floor__title` (28 grassetto, è l'`<h1>` della pagina) e `rg-floor__meta` (16, grigio). |
| `rg-floor__body` | Il corpo: una colonna con 16 px fra i blocchi (12 al telefono). |
| `rg-floor__context` | (1.60.0) Dentro il corpo: quello che sta **intorno** al lavoro — prima/dopo, scelte, disegno della pressa, misure. Da 1024 px è la colonna di sinistra (5/12); sotto non esiste per l'impaginazione (`display: contents`). |
| `rg-floor__work` | (1.60.0) Dentro il corpo, dopo `__context`: **il lavoro**, le card delle righe; in fondo, da 1.66.0, [per cosa valgono i valori](floor-scope.md). Da 1024 px è la colonna di destra (7/12). |
| `rg-floor__actions` | La barra delle azioni, `position: fixed` in fondo. Dentro solo `rg-button`. |
| `rg-floor__main` | Sul `rg-button` principale (di norma `rg-button--primary`): prende lo spazio che resta, testo 28 grassetto. |

## Uso e limiti

- **La barra delle azioni è ferma, e il corpo le lascia lo spazio da solo.** Se `rg-floor` ha
  `rg-floor__actions` come figlio, si prende in fondo l'altezza della barra (più la *safe area* del telefono);
  e il documento riserva la stessa altezza a un campo raggiunto col Tab (`scroll-padding`, WCAG 2.4.11).
  La barra va **figlia diretta** di `rg-floor`, dopo `rg-floor__body`. Anche in alto il documento riserva
  l'altezza della barra nera, così un campo raggiunto col Tab non le finisce sotto.
- **L'ordine dei bottoni è quello visivo**: secondarie a sinistra, principale **ultima, a destra**, sotto il
  pollice. Secondaria stretta: `rg-button--outline` («Problema», grigia: non è il lavoro); terza facoltativa:
  `rg-button--secondary` («Pausa», nera: è il lavoro).
- **Al telefono** (≤ 680 px), compatta da 1.60.0 («ci vuole un sacco di scroll» e «quello che rimane fisso è
  davvero tanto grande», Lorenzo): la barra nera è alta **48** e **scorre via** con la pagina (fase e nome si
  ritrovano tornando in cima; ogni card dice già la sua riga); resta ferma **solo la barra delle azioni**, alta
  **65** (bottoni da 48). Foto 56, titolo 16, tutto a 12 dai bordi e 12 fra i blocchi. Una secondaria **con
  icona** («Problema») mette la parola a 14 **sotto** l'icona, come una barra di schede: larga 78 invece di 126,
  e la parola resta; da 1.64.0 anche «Pausa» e «Riprendi», che hanno l'icona. Una secondaria senza icona resta
  parola. Con tre azioni nessuno perde niente: misurato a 375 px Problema 78 · Pausa 58 · Fine ricamo 199 (in
  pausa Problema 78 · Riprendi 70 · Fine ricamo 187). Bersagli: nessuno sotto 44.
- **Tablet orizzontale** (≥ 1024 px, da 1.60.0): con `__context` e `__work` nel corpo, **due colonne** 5 a 7 (a
  1180 px: 462 e 646). A sinistra prima/dopo, scelte (etichetta e «Cambia» sopra, valore sotto), disegno e
  misure; a destra le card. Le barre restano, un po' più basse perché l'altezza è poca: in alto 64, in fondo 89
  (bottoni da 64). Senza i due contenitori la schermata resta in una colonna, come prima. Gli avvisi («Fatta»,
  «Scritto sulla scheda»), «Chi sei?» e «Cosa non va?» stanno nel corpo **fuori** dai due: vanno sopra, larghi.
- **Tablet verticale** (681–1023 px): come in 1.59.0, salvo le teste compatte delle card, le misure che partono
  richiuse e il disegno della pressa che, con `rg-floor-fold--closed`, parte chiuso con la miniatura
  ([floor-fold](floor-fold.md)).
- **Misurato** con `examples/rg-floor-pressatura.html` (la pressatura della pagina vera: prima/dopo, 2 scelte,
  disegno chiuso con la miniatura, 4 righe, 5 misure), in Chrome, prima (1.59.0) → dopo (1.60.0): telefono 375 × 812
  **2936 → 1406 px** (3,62 → 1,73 schermate; fermo 21% → 8%); tablet verticale 820 × 1180 **2776 → 1666** (2,35 →
  1,41); tablet orizzontale 1180 × 820 **3004 → 1267** (3,66 → 1,55; fermo 22% → 19%). Col disegno aperto: 1987,
  2517, 1521.
- **Il nome di chi lavora** è un collegamento a «Chi sei?», non un menu: un testo nascosto davanti dice «Chi
  lavora:». Un nome lungo si tronca con i puntini (il bottone non supera metà barra).
- **Senza barra delle azioni** («Chi sei?») la schermata non riserva niente in fondo.
- **Icone.** `conferma` per «Fatta» (e «Fine ricamo»), `avviso` per «Problema», `indietro` per il ritorno,
  `documento` per la scheda macchina; da 1.64.0 `inizia` per «Inizia ricamo» e «Riprendi», `pausa` per
  «Pausa». **Manca nel set** (rg-icons) il **lucchetto**; vedi [icons](icons.md).
- **Non è una pagina d'ufficio.** Al computer la piattaforma resta com'è; quello che l'ufficio vede dei cambi
  del reparto è il [foglio dei cambi](change-sheet.md) e l'[avviso nel prodotto](change-notice.md).

### Il ricamo (proposta 1.63.0)

La schermata del ricamo (bozza approvata da Lorenzo il 01/12, schermata 3) è la stessa schermata, con tre
blocchi suoi nel corpo:

- in `rg-floor__context`: il [contatore](floor-timer.md) (`rg-floor-timer`: da iniziare, in corso, in pausa,
  finito) e le [regolazioni di tutta la fase](floor-specs.md) (`rg-floor-specs`: ago, timing, movimento,
  tensioni, «Cambia», scheda macchina in PDF);
- in `rg-floor__work`: i [fili a intervalli di stop](floor-runs.md) (`rg-floor-runs`): una riga per tratto,
  ogni riga si apre sui suoi stop, ogni stop sui suoi valori e «Cambia» (si corregge **stop per stop**).

La barra delle azioni cambia con lo stato del ricamo, **senza classi nuove**: da iniziare «Problema · Inizia
ricamo»; in corso «Problema · Pausa · Fine ricamo»; in pausa «Problema · Riprendi · Fine ricamo» (Riprendi al
posto di Pausa, `rg-button--secondary`); finito «Problema · Tutte le fasi». «Fine ricamo» è la «Fatta» del
ricamo. I frammenti esatti in [floor-timer](floor-timer.md).

Misurato con `examples/rg-floor-ricamo.html` (31 stop in 10 righe, aperti il tratto 21 – 22 e lo stop 22), in
Chrome: telefono 375 × 812 **1387 px** (1,71 schermate), tablet verticale 820 × 1180 **1655** (1,40), tablet
orizzontale 1180 × 820 **1377** (1,68; due colonne: contatore e regolazioni a sinistra, i fili a destra). Con
tutte le righe chiuse: 1056, 1295, 1018. Nessuno sforamento in larghezza; bersagli: al telefono nessuno sotto
44, sul tablet nessuno sotto 56.

### Dentro l'app-shell della piattaforma

La piattaforma serve la schermata dentro `rg-appshell` (base.html: `rg-topbar--app rg-topbar--sticky` con
«RG · Codice · reparto · Esci», poi `rg-appshell__main`). **Nessuna classe in più**: basta che `rg-floor` sia
**figlio diretto** di `rg-appshell__main`. Allora:

- `rg-appshell__main` perde padding e larghezza massima: la schermata va **da bordo a bordo**;
- la **topbar dell'app scorre via** con la pagina (diventa `position: relative`), e resta ferma solo la barra
  nera del floor, che porta ciò che serve mentre si lavora (fase e chi lavora). Due barre ferme costerebbero
  136 px; «Esci» è un gesto di fine turno e si ritrova tornando in cima. Finché è in vista la topbar sta sopra
  la barra del floor, così il suo menu aperto al telefono non le finisce sotto;
- il floor riempie l'altezza che resta sotto la topbar, senza chiedere altri 100vh;
- dentro `<main class="rg-appshell__main">` il corpo è un `<div class="rg-floor__body">` (un `<main>` dentro un
  `<main>` non va).

Prima della regola, misurato nella piattaforma a 820 px: barra nera a 32 px dai bordi (741 su 805) e, scorrendo,
le due barre ferme entrambe a `top: 0` con lo stesso z-index (la nera copriva «Esci»). Dopo, nella pagina
d'esempio `examples/rg-floor-appshell.html` a 820: barra larga 820 da `left 0`; a 300 px di scorrimento topbar
a −300 e barra del floor a 0; in fondo l'ultimo blocco finisce 40 px sopra la barra delle azioni. A 375 lo
stesso, pagina 375.

```html
<div class="rg-appshell">
  <header class="rg-topbar rg-topbar--app rg-topbar--sticky">…</header>
  <main class="rg-appshell__main">
    <div class="rg-floor">
      <header class="rg-floor__bar">…</header>
      <div class="rg-floor__product">…</div>
      <div class="rg-floor__body">…</div>
      <div class="rg-floor__actions">…</div>
    </div>
  </main>
</div>
```

## Struttura

```html
<div class="rg-floor">
  <header class="rg-floor__bar">
    <a class="rg-floor__back" href="/reparto/prodotti/441"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-indietro"></use></svg><span class="rg-u-visually-hidden">Tutte le fasi</span></a>
    <p class="rg-floor__phase">Pressatura<span class="rg-floor__step">fase 2 di 10</span></p>
    <a class="rg-floor__who" href="/reparto/chi-sei"><span class="rg-u-visually-hidden">Chi lavora: </span><span class="rg-floor__who-name">Marco</span></a>
  </header>

  <div class="rg-floor__product">
    <img class="rg-thumb" src="/products/441/miniatura" alt="">
    <div class="rg-floor__heading">
      <h1 class="rg-floor__title">MAGIC SHOPPER LARGE · OCELOT</h1>
      <p class="rg-floor__meta">tutto il prodotto · 1 prodotto per pressata</p>
    </div>
  </div>

  <main class="rg-floor__body">
    <!-- avvisi, «Chi sei?», «Cosa non va?»: qui, fuori dalle due colonne -->
    <div class="rg-floor__context">
      <!-- rg-floor-neighbors, rg-floor-settings, il disegno (rg-floor-card rg-floor-fold), le misure (rg-floor-locked rg-floor-fold) -->
    </div>
    <div class="rg-floor__work">
      <!-- una rg-floor-card per riga della scheda; ultimo, rg-floor-scope -->
    </div>
  </main>

  <div class="rg-floor__actions">
    <a class="rg-button rg-button--outline" href="/reparto/fasi/88/problema"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-avviso"></use></svg>Problema</a>
    <button class="rg-button rg-button--primary rg-floor__main" type="submit" form="fatta"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-conferma"></use></svg>Fatta</button>
  </div>
</div>
```

Con la terza azione: `<button class="rg-button rg-button--secondary" type="button"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-pausa"></use></svg>Pausa</button>` fra le due.

Con [`rg-floor-fold`](floor-fold.md) la pagina aggiunge, dopo la schermata, le tre righe di script che
chiudono al caricamento i riquadri che il DS vuole chiusi a quella larghezza.

Le pagine intere: `examples/rg-floor-pressatura.html` (la pressatura compatta, con tutto: si guarda a 375, 820
e 1180), `examples/rg-floor.html` (Pressatura, 1.59.0), `examples/rg-floor-chi-sei.html`,
`examples/rg-floor-tre-azioni.html` (tre azioni e una card in modifica), `examples/rg-floor-ricamo.html` (il
ricamo, 1.63.0: `?stato=inizio`, `?stato=pausa`, `?stato=fine`, `?stato=cambia`).
