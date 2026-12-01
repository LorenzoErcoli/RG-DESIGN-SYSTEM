# Aggiornare il pin del DS

Il DS non si aggiorna da sé in nessun prodotto. Un rilascio nel DS non cambia nulla nei
consumatori finché qualcuno non sposta il pin con un commit esplicito: è la proprietà per cui il
submodule pinnato a un tag è stato scelto (vedi [integration/README.md](integration/README.md)).
Questo documento dice **come** spostarlo e **cosa verificare** dopo.

Il rovescio di quella proprietà è che un prodotto può restare indietro in silenzio, per mesi,
senza che nessuno se ne accorga. Aggiornare il pin è una decisione, non una manutenzione
automatica: va presa, non subita.

## Procedura

Dalla radice del repo consumatore, con `<path>` uguale al path del submodule dichiarato in
`.gitmodules`:

```bash
git -C <path> fetch --tags
git -C <path> checkout v1.14.0
git add <path>
git commit -m "chore: DS a v1.14.0"
```

Il commit registra il **commit** del submodule, non il nome del tag: il tag serve a rendere
leggibile e intenzionale quale commit. Per questo il messaggio di commit deve nominare la
versione — è l'unico posto in cui resta scritta.

Prima di iniziare, il working tree del consumatore deve essere pulito. Un bump del pin mescolato
ad altro lavoro non è più revisionabile: se qualcosa cambia aspetto, non si distingue la causa.

## Verifica dopo il bump

Nell'ordine. Fermarsi al primo che fallisce.

1. **L'ordine di caricamento è ancora quello.** `tokens.css` per primo, poi i moduli di `styles/`
   nell'ordine di `components.json` → `importOrder`. Chi cambia l'ordine rompe la cascata.
2. **Nessuna classe `.rg-*` definita fuori dal DS.** Dalla radice del prodotto, non deve stampare
   nulla:
   ```bash
   grep -rn "\.rg-[a-z-]*\s*{" --include=*.css --include=*.html . | grep -v <path>/
   ```
3. **I token che il prodotto usa in locale hanno ancora il significato di prima.** È il controllo
   che salta più spesso, perché non produce nessun errore: un token che cambia valore mantenendo
   il nome si vede solo a schermo. Le note di migrazione qui sotto dicono, per ogni versione,
   quali token hanno cambiato significato.
4. **Le schermate reali.** Almeno una vista densa (tabella o coda operativa) e una vista di
   lavoro (pannello + canvas) per ogni app.

## Recuperare più rilasci insieme

Un prodotto indietro di più versioni **non fa un salto solo**. Si sale una nota di migrazione per
volta, verificando in mezzo: se si accorpa tutto, quando qualcosa si rompe non è più possibile
dire quale rilascio l'ha rotto, e l'unica strada che resta è bisecare a mano.

La regola pratica: si separa sempre l'ultimo rilascio dagli altri. Prima si sale fino alla
versione precedente a quella nuova, si verifica, poi si sale all'ultima. Così il confronto è
fra due stati e non fra otto.

## Note di migrazione per versione

Solo le versioni che richiedono un'azione o un controllo nel consumatore. Le altre sono additive
e non hanno note: si sale e basta.

### 1.60.0 — i titoli di contenitore più visibili

Additiva (due token nuovi, nessuna classe toccata), con **un cambio d'aspetto** da guardare dopo il
bump: `rg-h3`, `rg-card__title`, `rg-section-card__title`, `rg-param-section__title`,
`rg-modal__title`, `rg-drawer__title` e `rg-change-sheet__title` passano da 500 a 600
(`--rg-weight-subheading`). Senza AGNext escono in **Bold** di Arial, dove prima uscivano Regular.

- **Dove guardare nella RG Product Suite**: le teste delle section card della fase (Pantografo,
  Sequenza, Consumi), i sotto-titoli `rg-h3` delle tab, le modali, il pannello dell'Assistenza.
  Un titolo lungo in una testa stretta può andare a capo dove prima ci stava: guardarle anche a
  375 px.
- **La carta**: le schede di lavorazione non cambiano (`rg-worksheet-block__title` resta 500 e
  vince su `rg-h3`). La scheda prodotto stampata (`product_sheet.html`) usa `rg-h3` per «Parti»,
  «Materiali — consumo totale», «Filati — consumo totale»: escono in grassetto, titoli corti su
  una riga; una stampa di prova basta.
- **Chi aveva compensato in locale** (un `font-weight` messo a mano su uno di questi titoli) può
  toglierlo:
  ```bash
  grep -rn "font-weight" --include=*.css --include=*.html . | grep -v <path>/ | grep "title\|rg-h3"
  ```

### 1.57.2 — il nome della fase prima, la testa della section card a capo al telefono

Patch, con **due cambi d'aspetto** da guardare dopo il bump (nessuna classe o token toccato):

- **Ogni testata di `rg-section-card` con azioni, al telefono.** Sotto i 680 px `__header` e
  `__actions` vanno a capo: i bottoni possono scendere sotto il titolo e andare a capo fra loro.
  Sopra i 680 px nulla cambia. Nella RG Product Suite: Fasi, Materiali, Consumi materiali e ogni
  altra testa con bottoni; guardarle a 375 px.
- **`rg-step`**: il nome della fase è in bold e va scritto **per primo** dentro
  `rg-step__headline`, poi una riga `rg-cluster` con `rg-step__role`, `rg-scope-mark`,
  `rg-twin-mark`, poi `rg-step__meta`. Il markup vecchio (segni sopra il titolo) regge ma è fuori
  contratto: va portato all'ordine nuovo. Al telefono `rg-step__aside` scende sotto il nome.

### 1.56.0 — la pagina elenco su una superficie (proposta)

Additiva, con **tre cambi d'aspetto** da guardare dopo il bump (nessuna classe rimossa o rinominata):

- **`rg-search` ha la lente** e non più il filetto a 32 px. Il testo parte a 36 come prima. Se un
  prodotto aveva messo un'icona propria dentro o accanto al campo, ora le lenti sono due: togliere la
  propria.
- **Il nome di `rg-folder` va a capo** invece di troncarsi coi puntini: le tessere con nomi lunghi
  diventano più alte, e quelle della stessa riga con loro.
- **`a.rg-segmented__item` non è più sottolineato**, è a 14 px e alto 34; `[aria-current]` lo segna
  scelto. Una classe locale che copriva il buco (`app-link-segmentato`) si toglie.

Per la pagina Prodotti (RG Product Suite), cosa sostituisce cosa:

| Oggi | Con la 1.56.0 |
| --- | --- |
| due `rg-segmented` in un `rg-cluster` sopra la barra | dentro la barra, nella riga del risultato: `rg-filter-bar__settings` con la Vista (segmented a link, `aria-label="Vista"`) e «Cartelle per» (`rg-filter-bar__setting` + segmented a link) o «Raggruppa per» |
| barra, poi percorso / cartelle / tabella sul fondo | una `rg-section-card` con la barra come primo figlio (niente `__header`); corpo standard per le cartelle, `--flush` per la tabella |
| `app-recent-strip` / `app-recent-card` (CSS locale) | `rg-record-strip` (togliere il CSS locale) |
| `rg-folder-grid` con l'icona disegnata nel template | `rg-folder-grid rg-folder-grid--compact` con `rg-icon rg-folder__icon` → `#rg-icon-cartella` |
| `rg-breadcrumb rg-u-mb-6` sopra le cartelle | dentro il corpo della card, in un `rg-stack`, senza margine |

### 1.55.0 — la barra dei filtri di un elenco (proposta)

Additiva, nessun controllo richiesto. Per le pagine elenco (RG Product Suite):

- la barra è `rg-filter-bar` su un `<form method="get">`; i figli di `rg-filter-bar__row` vanno
  **in quest'ordine**: `__search`, `__toggle`, `__panel` (e dentro il pannello `__more` prima di
  `__extra`), perché i pannelli li mostra il selettore `[open] ~`;
- ogni filtro è `<details class="rg-filter">` con lo **stesso `name`** per tutta la barra; caselle
  con `name` e `value`, ricerca nella lista `rg-filter__find` **senza `name` e con `hidden`**;
- conteggi, ordine dei valori, indirizzi delle etichette e del «Togli» li calcola il server;
- il JavaScript è facoltativo: il controller di riferimento sta in
  [components/filter-bar.md](components/filter-bar.md) e va copiato in un file del prodotto
  (`static/js/rg-filter-bar.js`). Se un `rg-autocomplete` locale era stato messo dentro un filtro,
  si toglie: il suo controller delegato scriverebbe il valore nel campo.

### 1.54.0 — gradini di stampa e piede del ricamo a due file (proposta)

Additiva: senza le classi nuove non cambia niente. Per usarla (RG Product Suite, fascicolo):

- **Piede del ricamo**: nel `<footer class="rg-worksheet-block__foot">` del ricamo aggiungere
  `rg-worksheet-block__foot--sign` e, dopo i campi del consuntivo, un
  `<div class="rg-worksheet-block__sign">` con Operatore, Data, Note in `rg-fill-field--inline`,
  in quest'ordine. **Togliere** il `rg-worksheet-foot` dopo il blocco del ricamo.
- **Gradini**: per il foglio che sfora di poco, la stessa classe `rg-print-fit--N` su **ogni**
  elemento del foglio — il blocco `--long`, i `--continued`, il `rg-worksheet-foot` — senza
  avvolgerli. Uno solo, il primo che basta, rimisurando a ogni ristampa.
- **Controllo**: la riga del tempo per pezzo deve essere un figlio diretto di
  `rg-worksheet-block__body` con `rg-small` (oggi lo è, con `rg-u-mt-2`): il gradino 1 la aggancia lì.
- **Fuori dal DS, segnalato**: il template usa `rg-u-mt-1` su due tabelle del ricamo, che il DS non
  definisce (le utility di margine sono `-2`, `-4`, `-6`): oggi non fa niente.

### 1.53.0 — il `change` del lookup porta la riga scelta (proposta)

Nessun CSS, nessun token: **un controllo**, e solo per chi usa `rg-lookup` con JavaScript proprio.

- Chi ha **copiato il controller di riferimento** da [lookup.md](components/lookup.md) lo riporta in
  pari: due righe, `li._dato = d` in `opzione()` e il `CustomEvent` in `scegli()`.
- Chi **ascolta il `change`** del campo e si teneva la riga in una **mappa per valore** butta la
  mappa e legge `e.detail && e.detail.riga`. Con due righe dello stesso nome la mappa dava
  l'ultima arrivata, non quella scelta.
- Chi legge solo `e.target.value` non ha niente da fare.

In `rg-product-platform` è già fatto (`dcca9f8`, 29/10/2026): `rg-lookup.js` e
`materiale-dal-magazzino.js`.

### 1.52.0 — il PDF incorporato (proposta)

Additiva, nessun controllo richiesto. Per la pagina «Schede di reparto» (RG Product Suite):

- il contenitore del PDF è `rg-pdf-frame`, l'iframe `rg-pdf-frame__doc`, l'attesa
  `rg-pdf-frame__wait rg-empty`, l'errore `rg-pdf-frame__error rg-alert rg-alert--error`;
- la pagina parte con `rg-pdf-frame--loading`, al `load` dell'iframe lo toglie, in errore lo
  sostituisce con `rg-pdf-frame--error`: nessun `hidden` da gestire sui figli;
- se la barra sopra è più alta o più bassa del default, la pagina regola `--rg-pdf-frame-offset` nel
  suo CSS, su un selettore suo; un'eventuale altezza locale dell'iframe va tolta.

### 1.51.0 — la foto all'inizio della riga (proposta)

**Un controllo e una pulizia.**

- **Controllo**: nelle righe `rg-table__row--expandable` il padding 0 va alla cella che contiene
  `rg-table__toggle` come **figlio diretto**, non più alla prima cella. Se un template avvolge il
  toggle in un altro elemento, o marca `--expandable` una riga senza toggle, quella cella ritrova il
  padding normale. Le pagine con il toggle direttamente nella prima `<td>` non cambiano.
- **Pulizia** (RG Product Suite): sostituire le classi locali della foto in riga e togliere le pezze.

| Locale | DS |
| --- | --- |
| `td.app-cella-foto`, `th.app-cella-foto` | `rg-table__thumb` |
| `img.app-miniatura-riga` | `img.rg-thumb` |
| `img.app-miniatura-riga--compatta` | `rg-thumb--compact` (in `rg-table--compact` non serve) |
| `span.app-cella-foto--vuota` | `span.rg-thumb.rg-thumb--empty` con `aria-hidden="true"` |
| `.rg-table__row--expandable > td.app-cella-foto` / `td.app-cella-toggle` | da togliere: il padding segue il toggle |

Il disegno del ricamo al posto della foto: `rg-thumb--drawing`, e il bottone dice «Ingrandisci il
disegno del ricamo di …».

### 1.50.0 — il campo largo (proposta)

**Niente da fare**: variante additiva di `rg-fill-field`, nessun token nuovo, nessuna regola esistente
cambiata. Per usarla, sui campi **Cartella** e **File** di ogni foglio:

- aggiungere `rg-fill-field--wide` al `div.rg-fill-field` e metterlo **in fondo** a
  `rg-worksheet-block__fields`, dopo i campi da un quarto;
- nel valore, un `<wbr>` dopo ogni barra rovesciata del percorso (lato server, dopo l'escape HTML del
  valore: `\` → `\<wbr>`), così il percorso va a capo fra le cartelle;
- togliere eventuali pezze locali che accorciavano o rimpicciolivano il percorso (troncamento, `font-size`
  locale, `title` con il percorso intero).

### 1.49.0 — il campo chiave, la sottoriga di carta, la tabella che in stampa non scorre

**Quasi niente da fare**: estensioni additive, nessun token nuovo, nessuna classe rimossa o
rinominata. Due controlli per chi sale il pin:

- **`rg-table-wrap` in stampa è `overflow: visible !important`.** Se un foglio aveva tolto il wrap
  (o messo un `overflow` locale) per non far tagliare la tabella su carta, la pezza si può togliere.
  Una tabella più larga del foglio adesso **sfora** invece di essere tagliata: controllare che la
  pagina non sia scalata (checklist §11).
- **In `rg-table--hand` una cella con `rowspan` va in alto** (prima in basso). Nessun cambio per chi
  non usa `rowspan` nelle tabelle a mano.
- Il QR nella testata a griglia è passato da `grid-column: 2` a `-2` (ultima colonna): identico con
  due colonne.
- Per usarli: `rg-fill-field--key` dentro `rg-worksheet-block__head` («Pezzi da fare»),
  `<tr class="rg-table__row--sub">` sotto lo stop per le pallette (si può riprendere il `rowspan` su
  Stop e N. ago, che ora sta sulla prima riga).

### 1.48.0 — i gruppi nella tendina che chiede all'archivio

**Niente da fare**: estensione additiva di `rg-lookup`, nessun token nuovo, nessuna classe rimossa o
rinominata. I campi a codice (`rg-lookup--code`, i filati) si disegnano come prima.

- Per proporre voci che vengono da posti diversi (di questo prodotto / basi / dal magazzino):
  `rg-lookup__group` + `__group-title` + `__group-list`, e la riga a nome `__name` con la cifra
  `__figure`. Chi ha una COPIA del controller di riferimento (components/lookup.md) la ricopia:
  le frecce devono cercare `.rg-lookup__option` in tutta la lista, non fra i figli diretti.

### 1.47.0 — il campo con unità nella sua larghezza, la testata sul telefono, la barra ferma

**Un controllo**, nessun token nuovo, nessuna classe rimossa o rinominata.

- **Campo con unità dentro `rg-field--wN` — cambia larghezza.** Prima la scatola era `Nch + 32 px`
  e il contenuto ne usciva sopra il vicino; ora è valore (`Nch`) + unità, più larga di prima di circa
  la pastiglia dell'unità (≥ 42 px); per `--w4` il valore è più stretto dei 12ch di prima. Una riga di
  campi può andare a capo in un punto diverso: guardare le schermate con campi numerici in colonne
  dichiarate. Se il prodotto aveva forzato `--rg-input-numeric-width` o una `width` locale sul campo
  con unità per tenerlo dentro, la pezza si toglie. Input e select nudi in un `--wN` non cambiano.
- **Testata sotto i 680 px**: `rg-page-header__heading` è alta quanto il contenuto. Niente da fare;
  una pezza locale su `__heading` (`flex-basis`, `align-content: start`, altezze) si può togliere.
  Sopra i 680 px non cambia niente.
- **`rg-action-bar--sticky`** è nuova: dove un template aveva `position: sticky; bottom: 0` scritto a
  mano sulla barra d'azioni, va sostituito col modificatore (e niente `z-index` locale). Limite: un
  antenato con `overflow` diverso da `visible` spegne lo sticky.

### 1.44.0 — il foglio a schermo

**Niente da fare**, se non lo si vuole. Tre classi additive (`rg-u-screen-a4`,
`rg-u-screen-a4--head`, `rg-u-screen-a4-bar`), nessun token, e **tutte dentro `@media screen`**:
nessuna pagina stampata cambia di un millimetro, nessuna misura di impaginazione si muove, i PDF
che un'app genera e poi misura restano identici.

Chi ha una pagina che **è** un documento di carta (`rg-u-print-a4` o `--head` sul `<body>`) e a
schermo si apre da bordo a bordo:

1. **Avvolgere i fogli** in un contenitore con `rg-u-screen-a4` o `rg-u-screen-a4--head`, secondo
   la `@page` che la pagina usa. Il modificatore si usa **da solo**, come `rg-u-print-a4--head`.
2. **Non metterla sul `<body>`.** Lo sfondo del body si propaga alla tela della finestra: il foglio
   bianco diventerebbe tutto lo schermo e non si staccherebbe da niente. Il body resta con la sua
   classe di stampa; il foglio va su un contenitore dentro.
3. **La barra che non si stampa** (`rg-u-no-print`) prende `rg-u-screen-a4-bar`: stessa colonna,
   nessuna carta sotto. Senza, i bottoni restano larghi quanto il monitor sopra un foglio di 210 mm.
4. **Verificare la stampa una volta**, non perché il DS la cambi, ma perché il contenitore nuovo è
   un elemento in più nel DOM: i `break-before`/`break-after` dei fogli continuano a valere e
   `:first-child` resta il primo figlio del contenitore. Se l'app conta le pagine del PDF, il conto
   deve tornare identico a prima del bump.

E una cosa che il DS **non** fa, dichiarata perché non venga aggiunta in locale: **non disegna i
salti di pagina**. A schermo il browser non sa dove cadrà il taglio; una riga ogni 297 mm direbbe
una bugia. Dove cade il taglio lo mostra il PDF.

### 1.43.0 — il titoletto della fase

Additiva: una classe nuova, `rg-phase-panel__purpose`, nessun token. Chi sale il pin e non la usa non
ha niente da fare.

Chi vuole il titoletto:

1. **Nella testa del blocco**, dopo `rg-phase-panel__gestures` e **prima** di
   `rg-phase-panel__summary`, aggiungere la zona con il campo (un `<div>` dentro la form unica della
   pagina, una `<form>` propria dove la form unica non c'è).
2. **`rg-phase-panel__title` porta il nome di catalogo**, non il nome composto: il pezzo scritto a
   mano sta nel campo. Fuori dalla testa — `rg-step__title`, `rg-phase-switch__title`, percorso,
   foglio — il nome resta **composto**, con un trattino lungo fra due spazi.
3. **Togliere lo «scopo» da `rg-phase-panel__kind`**: lì si ripeteva dal campo che lo scrive, e
   `__kind` torna a dire soltanto «Fase N di M» e la relazione.
4. **Il campo «Scopo» della sezione «Informazioni generali» NON si tocca.** È un parametro di
   catalogo a scelta chiusa che il motore del costo legge, non il titoletto con un'altra interfaccia:
   convivono sulla stessa fase. Se un conto lo legge è un parametro e sta nella sua sezione; se
   nessun conto lo legge ed è lì per distinguere la cosa, è nome e sta nella testa.

E una regola che vale anche per chi non usa il titoletto: **dentro `rg-phase-panel__body` non si mette
niente prima di `rg-phase-panel__sections`**. Quella striscia ha i margini negativi ed è il primo
figlio per contratto; ciò che le sta davanti le finisce sotto per 24 px, e la testa si ritrova due
filetti.

### 1.42.0 — il segno della fase gemella

**Niente da fare.** Due classi additive (`rg-twin-band`, `rg-twin-mark`) e un token additivo
(`--rg-color-twin`, `--rg-color-twin-text`). Nessuna classe esistente cambia comportamento, nessuna
misura di pagina si muove, il foglio stampato è identico.

Chi vuole il segno, nella pagina della fase e nell'elenco delle fasi della parte, legge
[components/twin.md](components/twin.md). Tre cose da sapere prima di scriverlo:

- **La nota della fascia non è facoltativa**: dice il limite («i tempi per pezzo sono di questa
  parte»), ed è metà del significato. Un segno che dica solo «uguale in dietro» fa danno.
- **L'ordine dei figli di `rg-phase-panel`** è `rg-scope-band`, `rg-twin-band`, reparto, `__head`,
  `__body`, `__foot`.
- **Non va sul foglio stampato**, per decisione: due fogli gemelli vanno lavorati tutti e due, e un
  timbro somigliante a quello d'ambito direbbe l'opposto. Le due classi non hanno
  `print-color-adjust: exact`: se una pagina a schermo viene stampata, il colore cade e resta la
  parola.

Chi aveva risolto il gemellaggio con CSS locale (una riga di testo grigia sopra il titolo, un badge)
può togliere l'eccezione: adesso c'è il componente.

### 1.41.0 — il margine in alto, e il piede su una riga

**Da leggere prima di salire il pin**, se il prodotto stampa con `rg-u-print-a4--head`.

**Il margine superiore di `@page rg-a4-head` passa da 30 a 20 mm.** Il DS lassù non disegna niente:
riserva il posto all'intestazione che l'**app** stampa sul PDF dopo l'impaginazione. Il patto, da qui in
avanti, è scritto: **tutto ciò che il PDF stampa in testa — testo e filetto — sta entro 45,4 pt (16 mm)
dal bordo del foglio**, e restano 4 mm d'aria prima del contenuto HTML.

**Cosa fare, nell'ordine.**

1. **Misurare l'intestazione che il prodotto disegna sul PDF**, filetto compreso. Il numero da
   confrontare è 45,4 pt.
2. Se ci sta: salire il pin e basta — si guadagnano 10 mm di pagina.
3. Se **non** ci sta (tipicamente un'intestazione su due righe, com'era quella di RG fino alla 1.40.x):
   **prima** riscriverla su una riga dentro il budget, **poi** salire. Le due misure si cambiano nello
   stesso momento; se scende il margine e non l'intestazione, il testo del PDF finisce **sopra** la
   scheda, e non c'è nessun errore che lo segnali — si vede solo sulla carta.
4. Se l'intestazione non si può accorciare, **restare a `v1.40.2`**. Non c'è un secondo margine
   configurabile: una `@page` non legge le custom property, quindi il valore è uno solo.

**Effetto collaterale già contato**: `rg-part-sheet--no-head`, che torna alla pagina `rg-a4`, si riprende
ora **8 mm** invece di 18.

**E c'è una variante nuova, opt-in: `rg-worksheet-foot--compact`.** Serve quando il piede di un gruppo di
fasi, intero, finisce sul retro del foglio. Mette Operatore, Data e Nota su una riga (1 : 1 : 3) e porta
la nota da 80 a 32 px, con l'etichetta sopra. **Cambia il markup** di quel piede:

```diff
- <div class="rg-worksheet-foot">
+ <div class="rg-worksheet-foot rg-worksheet-foot--compact">
    …
-   <div class="rg-fill-field rg-fill-field--tall rg-worksheet-foot__note">
+   <div class="rg-fill-field rg-worksheet-foot__note">
```

Nel piede compatto la nota **non** porta `rg-fill-field--tall`: la riga è quella base da 32 px. Il piede
normale non cambia — chi non mette la classe non vede differenza — e la variante si mette **solo** dove
il piede rischia di staccarsi dalla sua fase, non ovunque per guadagnare carta.

**Cosa verificare dopo.** Una stampa vera del documento più pieno che il prodotto produce: che
l'intestazione del PDF non tocchi il contenuto, e che il piede stia sotto la sua fase. Prima di contare
righe o pagine vale la [§11 della checklist](agent/verify-checklist.md) — escludere che la pagina sfori
in **larghezza**, altrimenti il conto è falso, e lo è verso l'alto.

### 1.40.0 — il QR si legge

Nessuna classe rimossa o rinominata, nessun token toccato, **niente da cambiare nel markup**. Ma due
cose cambiano da sole appena sale il pin, e vanno **verificate su una stampa vera**.

**Il QR SVG non ha più `shape-rendering: crispEdges`.** Se il prodotto stampava QR inline e i codici
uscivano grigi o non si facevano leggere dal telefono, è questo: su un tracciato con `stroke-width` di
una unità di viewBox, `crispEdges` faceva evaporare il nero (pixel più scuro 217/255 sul PDF a 600 dpi;
ora 0). Se invece il prodotto usa QR **raster** in un `<img>`, non cambia niente: `image-rendering:
pixelated` è rimasto lì.

**Il QR della fase nel foglio compatto passa da 48 a 64 px** (~12,7 → ~16,9 mm), cioè da ~0,31 a
~0,41 mm per modulo. La testata non si alza per questo — è una griglia dalla 1.34.0 e l'altezza la
detta il titolo — ma il QR più grande **pesa lo stesso ~4 mm** sul foglio, e su una pagina già piena
quei millimetri si vedono: **ricontare le pagine**, come da regola della 1.34.0.

> **Corretto nella 1.40.1.** Qui c'era scritto che il foglio del ricamo teneva «i suoi 18 stop». Sono
> **17**. I 18 venivano da un render in cui il foglio sforava in larghezza e Chrome rimpiccioliva
> tutta la pagina del ~5%, in silenzio. Il QR grande costa ~4 mm dei ~7 che mancano al diciottesimo:
> non è il solo colpevole e **non va rimpicciolito** — fra un codice che si legge e uno stop in più, in
> reparto vale di più il codice, e il diciottesimo va sul retro (Lorenzo, 2026-09-23). Prima di contare
> righe per pagina, vedi la §11 di `agent/verify-checklist.md`.

**La regola da portarsi dietro**: la misura di un QR non è il lato del riquadro, è il **modulo**, e sotto
~0,4 mm in stampa il codice smette di farsi leggere. Una URL più lunga ha più moduli e vuole **più
spazio**: se si allunga l'indirizzo, si allarga il riquadro, non si stringe il modulo.

### 1.39.0 — la topbar non fa più slittare la pagina sul telefono

Nessuna classe rimossa o rinominata, nessun token toccato. **Salire il pin basta a togliere il
difetto**: sotto i 680 px nav e azioni scorrono dentro il proprio riquadro e la barra smette di
portarsi dietro la pagina. Ma quella è una rete di sicurezza, non una forma — a 375 px la nav
diventa una striscia da ~170 px. **La forma giusta chiede tre righe di HTML**, una volta sola, nel
template della shell.

**Cosa fare.** Avvolgere `rg-topbar__nav` e `rg-topbar__actions` in `rg-topbar__menu`, e mettere
**prima** del pannello il controllo che lo apre:

```html
<header class="rg-topbar rg-topbar--app rg-topbar--sticky">
  <a class="rg-topbar__brand" href="/">RG</a>

  <details class="rg-topbar__menu-toggle">
    <summary>Menu</summary>
  </details>

  <div class="rg-topbar__menu">
    <nav class="rg-topbar__nav" aria-label="Navigazione principale">…</nav>
    <div class="rg-topbar__actions">…</div>
  </div>
</header>
```

- **L'ordine non è libero.** Il legame fra controllo e pannello lo fa il selettore `[open] ~`: un
  pannello messo prima del `<details>`, o annidato dentro di lui, non si apre.
- **Il `<details>` è vuoto**, e va bene così: il suo `<summary>` è il controllo, il pannello gli sta
  accanto. Il perché sta in [navigation](components/navigation.md#la-barra-sul-telefono-1390).
- **L'etichetta la scrive l'app** (`Menu`, `Sezioni`…). Il segno `+`/`−` lo genera il DS.
- **Non mettere nel pannello quello che deve restare a portata di pollice**: marchio, titolo e
  un'eventuale azione primaria contestuale restano fuori, sulla barra.
- Niente JavaScript da aggiungere.

**Cosa verificare dopo.** Con il browser stretto a 375 px, in console:

```js
document.documentElement.scrollWidth === document.documentElement.clientWidth   // true
```

Se è `false`, l'elemento che sborda non è più la topbar: cercarlo con
`[...document.querySelectorAll('body *')].filter(e => e.getBoundingClientRect().right > innerWidth)`.

**Sopra i 680 px non deve cambiare nulla.** Il controllo è `display: none` e il pannello torna una
riga della barra: nav a sinistra, azioni allineate a destra, barra alta 64 px. Se a schermo largo
qualcosa si è spostato, il markup non è quello qui sopra.

### 1.38.0 — la tabella degli stop si scrive a mano

Nessuna classe rimossa o rinominata, nessun token toccato. **Ma è l'unico rilascio recente in cui
salire il pin non basta: c'è una classe da aggiungere al markup**, altrimenti non cambia niente.

**Cosa fare.** Sulla tabella che il reparto **compila a penna riga per riga** — nel fascicolo RG è la
tabella degli stop del foglio del ricamo — aggiungere `rg-table--hand`:

```diff
- <table class="rg-table rg-table--compact rg-table--grid rg-u-mt-2" style="--rg-table-cols: 12">
+ <table class="rg-table rg-table--compact rg-table--grid rg-table--hand rg-u-mt-2" style="--rg-table-cols: 12">
```

**Dove non metterla.** Su nessun'altra tabella del fascicolo. La legenda dei coni e la tabella delle
fasi della pagina della parte si **leggono**: alzarne le righe è carta spesa per uno spazio che
nessuno usa. La regola per decidere è una domanda sola: *su questa tabella qualcuno scrive?*

**Cosa cambia dove la classe c'è.** Le righe del `tbody` passano da ~26 px (~7 mm) a **40 px
(~10,58 mm)** e i valori già stampati si allineano **in basso** invece che a metà cella. La **testata**
prende 4 px di aria per lato, che la staccano dai filetti verticali, e non va più a capo. Il **corpo
non cambia misura**: resta quella di `rg-table--compact`, e con essa restano valide le larghezze di
colonna e le abbreviazioni tarate su di lei. Ne entrano **17 per pagina A4** (la 1.38.0 diceva 18: era
un render scalato, vedi 1.40.1); dalla diciottesima si va alla pagina dopo con l'intestazione della
tabella ripetuta.

**Una parola di testata che sborda si accorcia.** Con `table-layout: fixed` e il `nowrap` non c'è a
capo: se un'intestazione esce dalla sua colonna, il rimedio è l'abbreviazione nel template («Tempo» →
«Tem»), non una riga in più di testata — che costerebbe uno stop.

**C'è anche una cosa da togliere.** Se il template metteva `style="white-space: nowrap"` sui `<th>` di
quella tabella — serviva a non far andare a capo `OPERAZIONE` e `MATERIALE` — adesso lo fa il DS in
`rg-table--hand thead th`: l'attributo inline si può rimuovere, **dopo** aver salito il pin.
Nell'ordine: tag, pin del submodule, classe sul markup, poi via l'inline. Toglierlo prima significa
una testata che va a capo sul prossimo fascicolo stampato.

**Da contare prima di mandare in reparto.** Un foglio con più di 17 stop prende **una facciata in
più** di prima. Sul fascicolo di prova RG (ricami da 3 stop) le pagine non cambiano — 18 prima e
dopo, 0 gruppi di fasi collegate spezzati — ma un prodotto con ricami lunghi va ristampato e contato.
Vale la regola della 1.34.0.

**Se il prodotto non ha tabelle da compilare a penna**, non c'è niente da fare: si sale e basta.

### 1.37.0 — la nota porta l'etichetta dentro il riquadro

Nessuna classe rimossa o rinominata, nessun token toccato, nessun markup da cambiare. **Ma il foglio
stampato cambia aspetto**, e due riquadri cambiano misura.

**Si vede.** Nei campi `rg-fill-field--tall` dentro `rg-worksheet-block--compact .rg-worksheet-block__fields`
e nella nota del piede (`rg-worksheet-foot__note`) l'etichetta non sta più *sopra* il riquadro ma
**dentro, in alto a sinistra**. Il riquadro del blocco resta 48 px; quello del piede **cresce da 64 a
80 px**. In stampa l'aria fra le sotto-operazioni passa da 8 a **12 px**. Tutto il resto dei campi —
righe da 24 px, celle di tabella, `rg-field` a schermo — non cambia.

**Va controllato solo in un caso.** Se un prodotto stampa dentro un `--tall` del foglio un valore
**già noto e lungo**, tanto da riempire tutto il riquadro: il testo scorre sotto l'etichetta grazie a
un `padding-top`, ma il riquadro cresce di quei ~20 px. Sul fascicolo RG non succede, perché i `--tall`
del foglio sono le note e le note escono vuote. Regola generale invariata: il valore che il sistema
conosce si **stampa come dato**, non dentro un campo da riempire.

**Se il prodotto stampa un fascicolo compatto:** sul fascicolo di prova RG le pagine non cambiano, i
gruppi di fasi collegate restano interi e il margine sulle pagine critiche sale da ~8 a ~33 px. Vale
comunque la regola della 1.34.0: ristampare e contare le pagine prima di mandare in reparto.

### 1.36.0 — i campi del foglio in quattro colonne

Nessuna classe rimossa o rinominata, nessun token toccato, nessun markup da cambiare. **Ma il foglio
stampato cambia aspetto**, e in un punto cambia anche il comportamento del layout.

**Va controllato.** Dentro `rg-worksheet-block--compact` la griglia `__fields` non ha più colonne
automatiche: sono **quattro, fisse**. Prima il numero dipendeva dalla larghezza disponibile, quindi un
prodotto che stampa su un formato diverso dall'A4 con margini da 12 mm — o che mette il blocco dentro
un contenitore più stretto — vedeva tre o cinque colonne e adesso ne vede sempre quattro. Se il
contenitore è stretto, le quattro colonne sono strette: sotto i **680 px** di viewport le colonne
tornano automatiche, ma è un `@media` sul viewport, non sul contenitore. Chi impagina un blocco
compatto in una colonna stretta su schermo largo lo verifichi.

**Si vede.** Sul foglio: i sottotitoli di operazione (`__op`) sono in **grassetto** e non hanno più il
filetto grigio sopra (solo dentro `--compact`; il blocco normale lo tiene); le **etichette** dei campi
sono un gradino più grigie (`--rg-color-text-secondary` invece di `--rg-color-text-label`) dentro
`rg-worksheet-block--compact` e `rg-worksheet-foot`; fra due fasi collegate
(`rg-worksheet-block--continued`) la linea di giunzione è **doppia** (2 px).

**Se il prodotto stampa un fascicolo compatto:** sul fascicolo di prova RG il conto non cambia (20
pagine prima e dopo, 0 gruppi spezzati) e il margine sulle pagine critiche migliora da ~5 a ~8 px.
Vale comunque la regola della 1.34.0: ristampare e contare le pagine prima di mandare in reparto.

### 1.35.0 — la trama della banda comincia dopo il nome

Nessuna classe rimossa o rinominata, nessun token toccato, nessun markup da cambiare. Cambiano due
cose che si vedono e una che non si vede.

**Si vede.** Sulla banda di reparto la striscia della figura non passa più dietro la targhetta col
nome: comincia dove il nome finisce. Sparisce anche il margine bianco (`outline`) attorno a nome e
nota, che serviva solo a coprire la trama sottostante. Chi stampa il fascicolo lo nota subito; chi usa
la banda a schermo (`rg-phase-panel__band`, testate di avanzamento) pure.

**Non si vede, ma va controllato.** La variabile CSS `--rg-dept-inset` **non viene più letta**. Serviva
a ridare alla striscia il margine laterale che la banda ha già come `padding`, e valeva sempre quanto
quel `padding`. Se un prodotto la imposta nel proprio CSS, la riga è morta e va tolta:

```bash
grep -rn "rg-dept-inset" --include=*.css --include=*.html .
```

Per cambiare oggi il margine laterale della striscia si cambia il `padding` della banda, che è la
stessa cosa scritta una volta sola.

**Se il prodotto stampa un fascicolo compatto:** sul fascicolo di prova RG il conto delle pagine non
cambia (20 prima, 20 dopo) e i gruppi di due fasi restano in una pagina sola — l'altezza della banda la
detta il nome, non la striscia. Vale comunque la regola della 1.34.0: ristampare e contare le pagine
prima di mandare in reparto.

### 1.34.0 — il foglio di lavorazione esce in maiuscolo

Nessuna classe rimossa o rinominata, nessun token toccato, nessun markup da cambiare. Ma **il foglio
stampato cambia aspetto**, e per una volta il consumatore se ne accorge subito.

`rg-worksheet-block` e `rg-worksheet-foot` dichiarano `text-transform: uppercase`. Tutto quello che
sta **dentro** il foglio esce in maiuscolo — i valori già stampati, i sottotitoli di operazione, le
righe di calcolo, le didascalie, le intestazioni di tabella. Non è un'opzione: è la forma del foglio.

Due cose da controllare nel prodotto:

```bash
# 1. C'è testo che dentro il foglio DEVE restare minuscolo?
grep -rn "rg-worksheet-block\|rg-worksheet-foot" --include=*.html .
```

Il candidato tipico è un **simbolo di unità** («s», «bar», «°C», «min», «cm»). Se sta in
`rg-fill-field__unit` è già al sicuro — quell'elemento dichiara `text-transform: none`. Se invece è
scritto *dentro* il valore («4 (26,1 × 29,3 cm)»), il CSS non sa distinguerlo dal testo ed esce in
maiuscolo: spostarlo nel suo elemento, oppure accettarlo.

```bash
# 2. Il prodotto forzava già il maiuscolo a monte (filtri |upper, .upper(), dati salvati in caps)?
grep -rn "|upper\||upper\b\|\.upper()" --include=*.html --include=*.py .
```

Non è un errore — il risultato è lo stesso — ma diventa **una regola scritta in due posti**. Meglio
toglierla da monte e lasciare che sia il foglio a decidere come si stampa: il dato resta com'è nel
database, che è dove serve com'è.

**Se il prodotto stampa un fascicolo compatto:** la testata del blocco si riorganizza (il ruolo
scende sotto il titolo, il QR ha una colonna sua) e fra le tre zone della testata torna un po' di
bianco. Il markup non cambia. Sul fascicolo di prova RG il conto delle pagine **non** cambia e i
gruppi di due fasi restano in una pagina sola, ma il margine è sottile: **ristampare e contare le
pagine** prima di mandare in reparto.

### 1.33.0 — il campo a penna cresce invece di sovrapporsi

Nessuna classe rimossa o rinominata, nessun token toccato, nessun markup da cambiare. Un solo punto
da **guardare**: `rg-fill-field__line` passa da `height` a `min-height`.

Prima l'altezza era fissa e un valore stampato troppo lungo usciva **da sopra** il riquadro,
finendo addosso all'etichetta. Ora il campo **si allunga** di una riga di testo. È il comportamento
corretto — su carta due scritte sovrapposte sono un dato perso — ma chi contava sull'altezza fissa
per allineare qualcosa **fuori** dal campo (una colonna accanto, un'altezza calcolata a mano) lo
vede cambiare.

```bash
# dalla radice del prodotto: dove il campo a penna porta un valore già stampato
grep -rn "rg-fill-field__line" --include=*.html --include=*.py . | grep -v <path>/
```

Per ogni occorrenza che **non** è vuota, la domanda è una sola: *se questo valore va a capo, qualcosa
si sposta dove non deve?* Dentro `rg-worksheet-block__fields` la risposta è no — i campi di una fila
restano allineati sul fondo e le basi nere cadono sulla stessa linea.

**Se il prodotto stampa un fascicolo compatto**, `rg-worksheet-block--compact` in `@media print`
diventa più denso (etichette a 10 px, testata su una riga sola, QR a 48 px, titolo più piccolo nel
blocco che continua). **Vale solo in stampa**: a schermo non cambia niente. Da ristampare e guardare:
il numero di pagine cala, e le fasi possono cambiare foglio. Le righe da scrivere **non** cambiano.

**Aggiunte:** `rg-worksheet-foot`, `rg-worksheet-foot__note` — il piede Operatore/Data/Note fuori dal
riquadro della fase. `rg-worksheet-block__foot` resta valido: è un'aggiunta, non una sostituzione.

### 1.13.0 — gerarchia visiva

Revisione di fondazioni: il DS produceva interfacce in cui contenitori e titoli si leggevano
tutti allo stesso livello. Nessun componente nuovo, nessuna classe rinominata, nessuna rimozione:
la superficie di consumo è invariata e **non serve toccare il markup**.

L'aspetto però cambia in modo visibile in ogni vista. È un rilascio da guardare, non solo da
installare.

**Due token cambiano significato mantenendo il nome.** È l'unico punto che può rompere qualcosa
in silenzio: un prodotto che li usa non vede un errore, vede un colore diverso.

| Token | Prima | Dopo | Ruolo nuovo |
| --- | --- | --- | --- |
| `--rg-color-background` | bianco | `neutral-50` | il **fondo della pagina**, non più una superficie |
| `--rg-color-surface` | `neutral-50` | `neutral-100` | la superficie **incassata** (hover, header di modale, righe di dettaglio) |

Il modello nuovo ha tre livelli invece di due: fondo pagina (`--rg-color-background`), contenitore
sollevato (`--rg-color-surface-raised`, bianco), superficie incassata (`--rg-color-surface`). È
lo stesso schema che `rg-workspace` usava già — pannello bianco, stage neutro, canvas bianco — e
che ora vale per tutto il sistema.

**Cosa controllare nel prodotto:**

```bash
# dalla radice del prodotto: ogni riga è un punto da guardare a schermo
grep -rn "rg-color-background\|rg-color-surface" --include=*.css --include=*.html . | grep -v <path>/
```

Per ogni occorrenza, la domanda è una sola: *questo elemento è il fondo della pagina, un
contenitore sollevato, o una superficie incassata?* Un contenitore che usava
`var(--rg-color-background)` per dire "bianco" ora prende un grigio: va spostato su
`--rg-color-surface-raised`.

**Altri cambiamenti visibili, che non richiedono azione:**

- Il corpo del testo passa da 14 a 16 px (`rg-core.css`), la misura che `design-rules.md` §3
  prescriveva già e che `.rg-body` usava già. Le viste dense diventano più alte.
- I titoli dichiarano il proprio peso: pagina 700, contenitore 500. Prima nessun titolo lo
  dichiarava e il peso arrivava dallo user-agent, che manda in grassetto ogni `<h1>`–`<h3>`:
  la gerarchia dipendeva dall'elemento scelto dal consumatore, non dal DS.
- `.rg-section` passa da 32 a 48 px di respiro (`design-rules.md` §5).
- I contenitori generici (`rg-card`, `rg-section-card`) passano al filetto intermedio
  `--rg-color-border-medium`.

**Se il prodotto è su Streamlit:** `integration/streamlit-config.toml` cambia
(`secondaryBackgroundColor` da `#f7f7f5` a `#efefec`) e va **ricopiato** nel `.streamlit/` del
prodotto — è un file che si copia, non che si include, quindi il bump del submodule da solo non
lo aggiorna. La colonna di contenuto Streamlit resta bianca: è una superficie sollevata, non il
fondo della pagina. Alla data di questo rilascio nessun prodotto RG consuma il DS via Streamlit,
quindi la nota vale per il primo che lo farà.

**Aggiunte:**

- `--rg-weight-heading`, `--rg-color-border-medium`, `--rg-color-surface-raised`.
- Modificatore `--emphasis` su `rg-card` e `rg-section-card`, per dichiarare quale contenitore è
  il soggetto della vista. **Una sola per vista**: se tutto è enfatizzato niente lo è, ed è
  esattamente il difetto che questa versione corregge.
