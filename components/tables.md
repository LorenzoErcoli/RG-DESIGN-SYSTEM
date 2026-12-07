# Tables

## Scopo

Confrontare record strutturati: materiali, fili, operazioni, consumi, revisioni e risultati.

## Varianti

- **Standard**: densità media, intestazione persistente opzionale.
- **Compact**: grandi dataset, altezza riga minima 36 px.
- **Review**: colonna stato, differenze e azioni contestuali.
- **Matrix**: parametri incrociati; prima colonna e header bloccabili.
- **A griglia** (`rg-table--grid`): la tabella **di carta** da compilare a penna; filetto nero su
  tutte le celle e colonne uguali.
- **Da scrivere a mano** (`rg-table--hand`, 1.38.0): si aggiunge a `--grid` quando su quelle righe
  si scrive *davvero*; le porta a 40 px (~10,6 mm), l'altezza di una grafia.
- **Sottoriga di carta** (`rg-table__row--sub`, 1.49.0): una riga che **appartiene alla
  riga sopra** — le pallette sotto il loro stop. Alta quanto il dato stampato (24 px), attaccata con
  un filetto puntinato. Vedi [Sottoriga di carta](#sottoriga-di-carta-rg-table__row--sub-proposta-1490).
- **Espandibile** (`rg-table__row--expandable` + `rg-table__detail`): una riga-record che
  rivela in loco la propria scomposizione (i sotto-record che la compongono) senza lasciare
  la tabella. Variante, non componente a sé: preserva la semantica tabellare.
- **Miniatura in testa alla riga** (`rg-table__thumb`, 1.51.0): la cella stretta che porta la foto
  del record ([`rg-thumb`](thumb.md)), 64 px, 48 in `--compact`. Vedi
  [Miniatura in testa alla riga](#miniatura-in-testa-alla-riga-rg-table__thumb-1510).
- **Riga di gruppo** (`rg-table__group`, proposta 1.55.0): l'intestazione di una sezione
  dell'elenco quando lo si raggruppa («Raggruppa per Cliente»), con nome e conteggio. Vedi
  [Riga di gruppo](#riga-di-gruppo-rg-table__group-proposta-1550).

## Uso e limiti

Usare quando colonne e confronto sono centrali. Evitare per liste narrative, mobile senza priorità definite o record con troppe azioni. Non usare zebra striping forte: preferire separatori sottili e hover neutro.

### Riga espandibile

Per una riga che si scompone (una voce di costo che mostra i costi che la compongono, un
consumo che mostra i suoi contributi) la scelta è questa variante di `rg-table`, non
`rg-disclosure` (aprirebbe una _sezione di pagina_ e romperebbe la semantica tabellare) né
`rg-step` (è una _sequenza numerata_, una riga-record non lo è).

Regole:

- La `<tr class="rg-table__row--expandable">` madre contiene un `<button class="rg-table__toggle">`
  con `aria-expanded` e `aria-controls` che punta all'`id` della riga di dettaglio. È il trigger:
  non rendere cliccabile l'intera riga (le celle numeriche non devono catturare il click).
- Il dettaglio è una **seconda `<tr class="rg-table__detail">`** con un unico `<td colspan="N">`
  su tutte le colonne, così le colonne della riga madre restano allineate. Dentro, la
  scomposizione è tipicamente una mini-tabella (`rg-table--compact`) o un `rg-key-value`.
- Stato = `aria-expanded` sul toggle + attributo `hidden` sulla riga di dettaglio. Il segno
  `+`/`−` è generato dal DS e segue `aria-expanded`: non aggiungere un secondo indicatore e non
  affidarti al solo colore. Il toggle è alto ≥ 40 px e ha focus visibile.
- La riga di dettaglio associa il proprio contenuto al trigger con `role="region"` +
  `aria-labelledby` sull'`id` del toggle.
- **Il margine lo dà il bottone**: la cella che **contiene** `rg-table__toggle` (figlio diretto della
  `<td>`) ha padding 0, e il bottone porta i 12 px. Dalla 1.51.0 vale per la cella del toggle
  **ovunque sia**; fino alla 1.50.0 valeva per la prima cella della riga, e con una
  [miniatura](#miniatura-in-testa-alla-riga-rg-table__thumb-1510) davanti la prima perdeva il margine e
  la seconda lo aveva doppio. Il toggle va **direttamente** nella `<td>`, non avvolto in un altro
  elemento. In un motore senza `:has()` resta la regola di prima (prima cella), miniatura esclusa.

```html
<div class="rg-table-wrap">
  <table class="rg-table">
    <thead>
      <tr><th>Voce di costo</th><th class="rg-table__numeric">Importo (€)</th><th>Metodo</th></tr>
    </thead>
    <tbody>
      <tr class="rg-table__row--expandable">
        <td>
          <button class="rg-table__toggle" type="button" id="costo-1-toggle"
                  aria-expanded="true" aria-controls="costo-1-detail">
            <span class="rg-table__toggle-label">Ricamo</span>
          </button>
        </td>
        <td class="rg-table__numeric">12,88</td>
        <td>calcolato</td>
      </tr>
      <tr class="rg-table__detail" id="costo-1-detail">
        <td colspan="3">
          <div class="rg-table__detail-inner" role="region" aria-labelledby="costo-1-toggle">
            <table class="rg-table rg-table--compact">
              <thead><tr><th>Contributo</th><th class="rg-table__numeric">€</th></tr></thead>
              <tbody>
                <tr><td>Tempo macchina</td><td class="rg-table__numeric">9,20</td></tr>
                <tr><td>Ammortamento telaio</td><td class="rg-table__numeric">3,68</td></tr>
              </tbody>
            </table>
          </div>
        </td>
      </tr>
    </tbody>
  </table>
</div>
```

A riga chiusa la `<tr class="rg-table__detail">` porta l'attributo `hidden`; il JS che gestisce
il toggle inverte `aria-expanded` e aggiunge/toglie `hidden`, nient'altro.

## Miniatura in testa alla riga (`rg-table__thumb`, 1.51.0)

> «La foto del prodotto all'inizio della riga, negli elenchi.» — Lorenzo, 2026-10-26

La foto del record sta nella **prima colonna**, in una cella `rg-table__thumb`: stretta quanto la
miniatura (come `rg-table__actions`), 8 px sopra e sotto invece di 16 perché l'immagine è già alta, i
12 px ai lati della cella (§5). Dentro c'è una [`rg-thumb`](thumb.md), di solito nel bottone
`rg-lightbox__thumb` che apre l'ingrandimento.

- **Misura**: 64 px; in `rg-table--compact` 48, da sola (nessuna classe in più sulla miniatura).
  Fuori da una tabella compatta, la forma piccola è `rg-thumb--compact`.
- **Riga senza immagine**: la cella c'è lo stesso, con dentro `<span class="rg-thumb rg-thumb--empty"
  aria-hidden="true">` largo quanto la miniatura. Così la colonna non cambia larghezza anche dove
  nessuna riga ha la foto. Il segnaposto tiene la larghezza, non l'altezza: quelle righe restano
  basse.
- **Disegno al posto della foto**: `rg-thumb--drawing` (intero su bianco, filetto rientrato), e il
  bottone dice «il disegno», non «la foto». Vedi [Foto o disegno](thumb.md#foto-o-disegno).
- **Intestazione**: `<th class="rg-table__thumb" scope="col"><span class="rg-u-visually-hidden">Foto</span></th>`
  — «Immagine» se la colonna mescola foto e disegni.
- **Con la riga espandibile**: la miniatura è la prima cella e il toggle la seconda. Non serve niente
  di più: il padding 0 segue il toggle, non la posizione (vedi [Riga espandibile](#riga-espandibile)).
  Il toggle resta alto 40 px dentro una riga da 83: il suo fondo di hover non riempie la cella, ed è
  accettato (la riga intera non è il trigger).
- **Una per riga.** La miniatura è l'identità del record, non il suo contenuto.

(a) Riga con foto e (b) riga senza:

```html
<table class="rg-table">
  <thead>
    <tr>
      <th class="rg-table__thumb" scope="col"><span class="rg-u-visually-hidden">Foto</span></th>
      <th scope="col">Codice RG</th>
      <th class="rg-table__grow" scope="col">Prodotto</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td class="rg-table__thumb">
        <button class="rg-lightbox__thumb" type="button" data-foto="/products/12/immagine"
                aria-label="Ingrandisci la foto di 0432 BOOK TOTE">
          <img class="rg-thumb" src="/products/12/miniatura" alt="" loading="lazy">
        </button>
      </td>
      <td class="rg-table__code">0432</td>
      <td>BOOK TOTE</td>
    </tr>
    <tr>
      <td class="rg-table__thumb"><span class="rg-thumb rg-thumb--empty" aria-hidden="true"></span></td>
      <td class="rg-table__code">0433</td>
      <td>SADDLE</td>
    </tr>
  </tbody>
</table>
```

(c) Riga espandibile con foto e toggle — la miniatura prima, il toggle nella seconda cella:

```html
<tr class="rg-table__row--expandable">
  <td class="rg-table__thumb">
    <button class="rg-lightbox__thumb" type="button" data-foto="/products/12/immagine"
            aria-label="Ingrandisci la foto di 0432 BOOK TOTE">
      <img class="rg-thumb" src="/products/12/miniatura" alt="" loading="lazy">
    </button>
  </td>
  <td class="rg-table__code">
    <button class="rg-table__toggle" type="button" id="art-1-tog"
            aria-expanded="false" aria-controls="art-1-det">
      <span class="rg-table__toggle-label">0432</span>
    </button>
  </td>
  <td>BOOK TOTE</td>
</tr>
<tr class="rg-table__detail" id="art-1-det" hidden>
  <td colspan="3"><div class="rg-table__detail-inner" role="region" aria-labelledby="art-1-tog">…</div></td>
</tr>
```

(d) Mini-tabella compatta — la miniatura è a 48 da sola, segnaposto compreso:

```html
<table class="rg-table rg-table--compact">
  <thead>
    <tr>
      <th class="rg-table__thumb" scope="col"><span class="rg-u-visually-hidden">Foto</span></th>
      <th scope="col">Codice RG</th>
      <th class="rg-table__grow" scope="col">Variante</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td class="rg-table__thumb">
        <button class="rg-lightbox__thumb" type="button" data-foto="/products/13/immagine"
                aria-label="Ingrandisci la foto di 0433 BOOK TOTE NERO">
          <img class="rg-thumb" src="/products/13/miniatura" alt="" loading="lazy">
        </button>
      </td>
      <td class="rg-table__code">0433</td>
      <td>Nero</td>
    </tr>
    <tr>
      <td class="rg-table__thumb"><span class="rg-thumb rg-thumb--empty" aria-hidden="true"></span></td>
      <td class="rg-table__code">0435</td>
      <td>Ecru</td>
    </tr>
  </tbody>
</table>
```

(e) Disegno al posto della foto:

```html
<td class="rg-table__thumb">
  <button class="rg-lightbox__thumb" type="button" data-foto="/products/14/disegno"
          aria-label="Ingrandisci il disegno del ricamo di 0434 OBLIQUE">
    <img class="rg-thumb rg-thumb--drawing" src="/products/14/disegno-miniatura" alt="" loading="lazy">
  </button>
</td>
```

## Riga di gruppo (`rg-table__group`, proposta 1.55.0)

> «Raggruppa per: Nessuno / Cliente / Collezione + Anno / Anno / Categoria» — Lorenzo, 2026-11-16,
> per le pagine elenco con la [barra dei filtri](filter-bar.md).

Quando l'elenco è raggruppato, ogni gruppo è **un `<tbody>` suo** e la sua prima riga è la riga di
gruppo: una sola cella `<th colspan="N" scope="rowgroup">` su tutte le colonne, con il nome del gruppo
(`rg-table__group-name`) e quanti elementi contiene (`rg-table__group-count`).

- **Una tabella sola**, non una tabella per gruppo: le colonne restano allineate da un gruppo
  all'altro e la testata resta una. `scope="rowgroup"` dice al lettore di schermo che la cella
  intesta le righe del suo `<tbody>`.
- **Superficie rientrante** (`--rg-color-surface`) dentro la tabella bianca e filetto intermedio
  sopra: si legge come un divisore, non come una seconda testata (quella ha il filetto nero).
  Nessun fondo di hover: non è un record.
- **Il conteggio porta la parola**: «172 prodotti», «1 prodotto» (§8, l'unità accanto al valore).
  Mono, tabulare, grigio, accanto al nome.
- Peso di livello **contenitore** (500), 14 px anche in `rg-table--compact`.
- **Non si piega** e non è cliccabile. Per una riga che si apre c'è la
  [riga espandibile](#riga-espandibile); per piegare un gruppo intero servirebbe un'altra variante.
- **Gli elementi senza il dato del gruppo** stanno in un gruppo loro, in fondo, con il nome detto:
  «Senza cliente», «Senza collezione». Mai fuori in silenzio.
- Con la [miniatura in testa alla riga](#miniatura-in-testa-alla-riga-rg-table__thumb-1510) il
  `colspan` conta anche la colonna della foto.

```html
<div class="rg-table-wrap">
  <table class="rg-table">
    <caption class="rg-u-visually-hidden">Prodotti raggruppati per cliente</caption>
    <thead>
      <tr><th scope="col">Codice RG</th><th class="rg-table__grow" scope="col">Prodotto</th><th scope="col">Categoria</th></tr>
    </thead>
    <tbody>
      <tr class="rg-table__group"><th colspan="3" scope="rowgroup"><span class="rg-table__group-name">DIOR</span><span class="rg-table__group-count">2 prodotti</span></th></tr>
      <tr><td class="rg-table__code">0432</td><td>BOOK TOTE</td><td>BORSE</td></tr>
      <tr><td class="rg-table__code">0436</td><td>SADDLE</td><td>BORSE</td></tr>
    </tbody>
    <tbody>
      <tr class="rg-table__group"><th colspan="3" scope="rowgroup"><span class="rg-table__group-name">Senza cliente</span><span class="rg-table__group-count">1 prodotto</span></th></tr>
      <tr><td class="rg-table__code">0440</td><td>PROVA LABORATORIO</td><td>BORSE</td></tr>
    </tbody>
  </table>
</div>
```

## Azioni in riga (`rg-table__actions`, dalla 1.17.0)

Le azioni che si ripetono su ogni riga (Apri, Elimina) stanno nell'**ultima colonna**, in una cella
`rg-table__actions`: stretta quanto il contenuto, a destra, senza andare a capo. Sono **a sola icona
con suggerimento** (`rg-icon-button--full` dentro `rg-tooltip`), l'eliminazione in un gruppo suo e per
ultima. Il nome della riga resta un link al dettaglio. Markup completo in
[action-group](action-group.md#struttura).

- Intestazione della colonna: `<th><span class="rg-u-visually-hidden">Azioni</span></th>`.
- Il suggerimento porta il nome del record: «Elimina DAVANTI», non «Elimina».
- Distanza dal bordo: il padding della cella (12 px) basta anche dentro `rg-section-card--flush`.

## Colonna «Qtà»

La forma canonica del valore numerico esiste già (`rg-table__numeric`: destra, mono, cifre
tabulari). Mancava **una sola convenzione per la colonna «Qtà»**, che oggi differisce fra i tab.
Da 1.10.0 la regola è unica e vale in **ogni** tab:

- **Intestazione**: la colonna si chiama `Qtà`. Se **tutte** le righe condividono l'unità,
  questa sta nell'header fra parentesi — `Qtà (m)`, `Qtà (pz)` — e la cella porta il **solo
  numero**. È il caso normale.
- **Cella**: `<td class="rg-table__numeric">` — destra, mono, tabulare. Nessuna variante di
  allineamento nuova: `rg-table__numeric` è già la forma del valore.
- **Unità per riga**: quando l'unità **varia** riga per riga (m, pz, cm…), l'header resta `Qtà`
  senza unità e ogni cella porta il numero seguito da `<span class="rg-table__unit">`. L'unità è
  secondaria e **non sostituisce mai** il numero (regola §8: unità accanto al valore, non al suo
  posto).
- **Precisione**: si conserva la precisione originale; l'arrotondamento è solo di presentazione.
  Lo stato del dato (stimato/validato) resta in una colonna propria con `rg-badge`, non nel numero.

Unità uniforme (nell'header):

```html
<table class="rg-table">
  <thead><tr><th>Codice</th><th class="rg-table__numeric">Qtà (m)</th><th>Stato</th></tr></thead>
  <tbody>
    <tr><td class="rg-table__code">FIL-0281</td><td class="rg-table__numeric">184,42</td><td><span class="rg-badge rg-badge--validated">Validato</span></td></tr>
  </tbody>
</table>
```

Unità per riga (accanto al valore):

```html
<table class="rg-table">
  <thead><tr><th>Materiale</th><th class="rg-table__numeric">Qtà</th></tr></thead>
  <tbody>
    <tr><td>Filato viscosa</td><td class="rg-table__numeric">184,42<span class="rg-table__unit">m</span></td></tr>
    <tr><td>Paillettes</td><td class="rg-table__numeric">1 240<span class="rg-table__unit">pz</span></td></tr>
  </tbody>
</table>
```

## Colonna che prende il resto (`rg-table__grow`, proposta 1.23.0)

Nel layout automatico le colonne si spartiscono lo spazio in proporzione al contenuto, e una tabella
di numeri corti su un foglio largo finisce con sei colonne da 110 px l'una. Quando una colonna sola
chiede larghezza — Note, Descrizione, Colore — la si dichiara con `rg-table__grow` sulla `<th>`:
prende tutto lo spazio che avanza e le altre scendono alla larghezza del proprio contenuto.

- **Una per tabella.** Due colonne avide si dividono lo spazio a caso.
- Non è una larghezza fissa: se i contenuti delle altre colonne crescono, la colonna larga cede.
- **Non usarla per una tabella tutta da compilare**: con le celle vuote le altre colonne non hanno
  contenuto su cui misurarsi e collassano a una parola. Lì serve `rg-table--grid` (sotto), dove
  `rg-table__grow` vale il doppio.

```html
<table class="rg-table rg-table--compact">
  <thead>
    <tr>
      <th class="rg-table__numeric" scope="col">Stop</th>
      <th scope="col">Ago</th>
      <th class="rg-table__grow" scope="col">Note</th>
    </tr>
  </thead>
  <tbody>
    <tr><td class="rg-table__numeric">4</td><td class="rg-table__numeric">3</td><td>Rallentare sulla curva</td></tr>
  </tbody>
</table>
```

## Tabella da compilare a griglia (`rg-table--grid`, proposta 1.24.0)

La tabella **di carta** che si compila a penna riga per riga: eccezioni per stop, controlli per capo.
Nasce dalla prima stampa del [fascicolo compatto](worksheet-block.md#tabelle-eccezioni-per-stop): con la sola
`rg-table--compact` e le celle `td.rg-fill-field--cell`, le righe vuote avevano solo il filo in basso e si
leggevano come **righe da quaderno** — non si capiva in che colonna scrivere — e nel layout automatico le
colonne vuote prendevano larghezze a caso.

- **Griglia**: filetto nero hairline su **tutte** le celle, testata compresa. Nero e non neutro perché la
  tabella si fotocopia. È un'eccezione dichiarata al «niente griglie fitte» delle tabelle a schermo: su carta
  il divisore verticale dice dove si scrive.
- **Colonne uguali**: `table-layout: fixed`, la larghezza non dipende dal contenuto. Le intestazioni lunghe
  vanno a capo dentro la colonna.
- **Una colonna larga**, facoltativa: `rg-table__grow` sulla `<th>` vale **il doppio** delle altre. La
  tabella dichiara quante colonne ha con `style="--rg-table-cols: N"` (se manca vale 6); se le colonne larghe
  sono più di una, lo dice `--rg-table-wide` (1.25.0, se manca vale 1): `style="--rg-table-cols: 6; --rg-table-wide: 2"`.
- **Altezza**: le celle `--cell` sono da 32 px; dentro `rg-worksheet-block--compact` da 24 (~6,4 mm).
  Se su quelle righe si scrive a mano, la griglia non basta e serve
  [`rg-table--hand`](#tabella-su-cui-si-scrive-a-penna-rg-table--hand-proposta-1380).
- Si combina con `rg-table--compact`. Non cambia nulla alle tabelle senza la variante.
- **Non è a schermo**: a schermo i dati si confrontano con `rg-table` e si inseriscono con `rg-field`.

```html
<table class="rg-table rg-table--compact rg-table--grid" style="--rg-table-cols: 6">
  <caption>Eccezioni per stop</caption>
  <thead>
    <tr>
      <th class="rg-table__numeric" scope="col">Stop</th>
      <th scope="col">Piedino</th>
      <th scope="col">Velocità</th>
      <th scope="col">Ago</th>
      <th scope="col">PMI</th>
      <th class="rg-table__grow" scope="col">Note</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td class="rg-table__numeric">4</td>
      <td class="rg-table__numeric">1,5</td>
      <td class="rg-table__numeric">650</td>
      <td class="rg-table__numeric">3</td>
      <td class="rg-fill-field rg-fill-field--cell"></td>
      <td>Rallentare sulla curva</td>
    </tr>
    <tr>
      <td class="rg-fill-field rg-fill-field--cell"></td>
      <td class="rg-fill-field rg-fill-field--cell"></td>
      <td class="rg-fill-field rg-fill-field--cell"></td>
      <td class="rg-fill-field rg-fill-field--cell"></td>
      <td class="rg-fill-field rg-fill-field--cell"></td>
      <td class="rg-fill-field rg-fill-field--cell"></td>
    </tr>
  </tbody>
</table>
```

## Tabella su cui si scrive a penna (`rg-table--hand`, proposta 1.38.0)

`--grid` dice **dove** si scrive; `--hand` dice **quanto spazio c'è per farlo**. Si aggiunge alla
griglia quando la tabella non è un elenco da leggere ma un **modulo che qualcuno compila riga per
riga, mentre lavora**: la tabella degli stop del foglio del ricamo, dove il tempo e la nota di
quello stop si annotano a biro con la macchina in moto.

> «Righe più alte, 18 per pagina. Serve spazio per scrivere le note. E deve essere abbastanza per
> stop.» — Lorenzo, 2026-09-22

- **L'altezza è la mano, non il testo.** È la stessa frase di [fill-field](fill-field.md), e qui è la
  ragione dell'intera variante. Le righe di una tabella densa sono ~26 px (~7 mm): la misura di una
  riga **letta**. La punta della biro ci entra, la grafia no — e in reparto una riga in cui non si
  riesce a scrivere resta vuota, cioè il dato si perde.
- **La misura è 40 px (~10,6 mm).** I 32 px della grafia adulta dichiarati da `rg-fill-field`, più un
  passo: qui la mano scrive **dentro una griglia chiusa sui quattro lati**, non sopra una riga aperta,
  quindi non può sbordare. Sta sulla scala (32 + 8) ed è un **minimo**: una cella con un valore lungo
  che va a capo cresce, come già fa `rg-fill-field__line`.
- **Il dato stampato appoggia dove appoggia la scrittura**: le celle sono allineate **in basso**, così
  il numero dello stop già stampato e il tempo scritto a mano cadono sulla stessa linea invece di
  galleggiare uno a metà cella e l'altro sul filetto. Sopra resta il bianco, che è lo spazio della mano.
- **La testata non si alza**: su di lei non si scrive.
- **Il corpo non si tocca**: resta la misura che gli dà `rg-table--compact` (12 px). Su quei 12 px è
  tarato tutto il foglio — larghezze delle colonne in `ch`, nomi dei materiali accorciati, i due codici
  filo uno sotto l'altro dentro l'altezza di riga.
- **Aria fra la parola e il filetto**: `--rg-space-1` per lato nella **sola testata** (4 px, 8 in
  tutto). Con la griglia «STOP» finiva attaccato alla linea verticale — due segni neri a contatto, e la
  parola si legge peggio di quanto sia scritta. Gli 8 px per lato del corpo sarebbero 16, **metà** di
  una colonna da quattro cifre; nel corpo restano, perché lì è la penna a non dover toccare il filetto.
- **La testata non va a capo**: `white-space: nowrap` è qui, non inline su ogni `<th>` del template che
  stampa il foglio. **Limite dichiarato**: con `table-layout: fixed` una testata che non ci sta
  *sborda* invece di andare a capo. È la scelta: un a capo in testata costa l'altezza di **una riga di
  stop**, mentre una parola che sborda **si accorcia** («Tempo» → «Tem»).
- **Opt-in, e per una ragione precisa.** Nello stesso fascicolo ci sono tabelle che si *leggono*
  soltanto — la legenda dei coni, le fasi della [pagina della parte](part-sheet.md) — e alzarle tutte
  vorrebbe dire pagare in carta uno spazio che nessuno usa. La classe la mette l'app **sulla tabella
  che si compila, e solo lì**.
- Vale a schermo come in stampa: l'altezza è una misura fisica della mano, non un fatto della carta.

### Perché la testata non è più piccola del corpo

Era la richiesta gemella («possiamo anche farle con un font un po' più piccolo»), ed è stata
**provata e scartata sulla misura**. `.rg-table th` è già a `--rg-font-size-xs`, l'ultimo gradino
della scala: per ottenere un gradino bisognava **alzare il corpo** a `--rg-font-size-sm`. Misurato in
Chrome su A4, sulla pagina vera del ricamo, il passo di riga passava da **10,58 a 10,85 mm** e la
pagina **perdeva uno stop**, che finiva da solo sul retro — esattamente quello che la variante esiste per
evitare. Uno stop per pagina vale più di un gradino tipografico; e un token più
piccolo di `xs` non si inventa per un caso locale.

Il problema che quella richiesta voleva risolvere — le parole lunghe sopra colonne da quattro
caratteri — è risolto dalle altre due regole: l'aria laterale e il `nowrap`, più l'abbreviazione
dell'intestazione dove serve.

### Quante righe per pagina

**Diciassette** — e la storia di questo numero vale più del numero stesso (vedi
[la checklist di verifica, §11](../agent/verify-checklist.md)).

Il CSS non sa contare le righe: quante ne entrano è una **misura**, e va presa su una pagina sana. Su A4
con intestazione di pagina (`rg-u-print-a4--head`, margini 30/12 mm) e la testata del foglio del ricamo
sopra la tabella, per il corpo restano **~184 mm**: 17 righe da 10,58 mm ne occupano ~180, e alla
diciottesima mancano ~6 mm. Il resto passa alla pagina dopo con l'intestazione ripetuta (la regola è di
`rg-worksheet-block--long`, in `rg-utilities.css`) — il foglio si stampa fronte-retro e il diciottesimo
stop sta dietro.

> **Fino alla 1.40.0 qui c'era scritto «diciotto», con ~194 mm di spazio.** Era anche il numero
> *chiesto*, ed è il motivo per cui è passato senza che nessuno lo mettesse in dubbio: tornava. Ma il
> foglio degli stop sforava in **larghezza**, e Chrome in stampa rimpiccioliva in silenzio l'intera
> pagina del ~5% — compresi i millimetri con cui si faceva il conto. A grandezza vera sono diciassette.
> Corretto nella **1.40.1**.

**Limite dichiarato**: quel numero dipende da quanto c'è **sopra** la tabella. Una fase con una riga di
campi in meno ne fa entrare una in più, una con un titolo su due righe una in meno. Chi ha bisogno di
un numero esatto di righe per pagina non lo ottiene dal CSS: lo ottiene spezzando la tabella a monte.

**Quando il foglio sfora di poco (proposta 1.54.0).** Con i [gradini di stampa](print-fit.md) la riga
di `--hand` scende: al gradino 1 il dato delle celle va a interlinea stretta (un valore su due righe
non alza più lo stop oltre i 40 px: due righe a interlinea tecnica sono ~42), al gradino 2 la riga
scende a **32 px**, che è il pavimento — l'eccezione dichiarata di
[design-rules §5](../design-rules.md#lo-spazio-in-cui-si-scrive-a-mano-dalla-1380). Misurato sul
ricamo di prova: lo stop passa da 10,6 mm a 8,7–9,0 al gradino 2 (le due righe di filo lo tengono un
po' sopra il pavimento) e a **8,5** ai gradini 3 e 4, dove il resto del foglio scala e la riga no. La
sottoriga resta 24 px a ogni gradino.

```html
<table class="rg-table rg-table--compact rg-table--grid rg-table--hand" style="--rg-table-cols: 8">
  <caption>Stop — tempi e note si scrivono su qualunque riga</caption>
  <thead>
    <tr>
      <th class="rg-table__numeric" scope="col">Stop</th>
      <th class="rg-table__numeric" scope="col">Ago</th>
      <th class="rg-table__code" scope="col">Sopra</th>
      <th class="rg-table__code" scope="col">Sotto</th>
      <th scope="col">Operazione</th>
      <th class="rg-table__grow" scope="col">Materiale</th>
      <th class="rg-table__numeric" scope="col">Tempo</th>
      <th class="rg-table__grow" scope="col">Note</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td class="rg-table__numeric">1</td>
      <td class="rg-table__numeric">2</td>
      <td class="rg-table__code">850/70</td>
      <td class="rg-table__code">850/120</td>
      <td>Appoggio</td>
      <td>1 Tulle TML01012</td>
      <td class="rg-fill-field rg-fill-field--cell"></td>
      <td class="rg-fill-field rg-fill-field--cell"></td>
    </tr>
  </tbody>
</table>
```

## Sottoriga di carta (`rg-table__row--sub`, 1.49.0)

> «Una riga autonoma sotto lo stop dedicato alle pallette.» — Lorenzo, 2026-10-23

Nella tabella degli stop del ricamo (`--grid --hand`) uno stop può avere le **pallette**: dimensione
e colore, «3 MM · C01 (3-1) ARGENTO». Non sono una colonna (la maggior parte degli stop non le ha, e
una colonna vuota su diciassette righe costa larghezza a tutti) e non sono un altro stop: sono **un
pezzo dello stop sopra**. `<tr class="rg-table__row--sub">`, subito sotto la riga a cui appartiene,
con una `<td colspan>` larga quanto la tabella: un'etichetta `rg-label` e il valore.

- **Alta quanto il dato stampato, non quanto la penna**: 24 px (~6,4 mm), non i 40 di `--hand`. Su
  quella riga si legge, non si scrive.
- **Se il valore non si sa e va scritto a mano**, la cella è `td.rg-fill-field--cell` e torna alla
  misura della mano (40 px): l'altezza è la mano, non il testo, anche qui. Etichetta dentro la cella,
  spazio per scrivere dopo.
- **Attaccata alla riga sopra**: il filetto fra le due è **puntinato** (nero), quello sotto resta
  **pieno**. Il pieno chiude lo stop, il puntinato dice «continua». Nero e non grigio: la fotocopia i
  grigi chiari li perde, e un filetto sparito attaccherebbe la sottoriga allo stop *sbagliato*.
- **Non dipende dal solo segno**: l'etichetta ripete di chi è («Pallette dello stop **4**»).
- **In stampa non comincia una pagina** (`break-before: avoid`, in `rg-utilities.css`): misurato in
  Chrome su una tabella da 30 stop con le pallette, spostando il punto di taglio in cinque posizioni:
  senza la regola in due casi su cinque la pagina nuova cominciava con una sottoriga, con la regola
  in nessuno.
- **Specificità**: l'altezza vale con `rg-table--hand`, il puntinato con `rg-table--grid`. Il
  filetto puntinato è dichiarato su tutti e due i lati del bordo collassato (in basso sulla riga sopra,
  via `:has()`, e in alto sulla sottoriga), perché fra pieno e puntinato il bordo collassato tiene il
  pieno. Un motore senza `:has()` tiene il filetto pieno: la sottoriga si legge come una riga in più.

### La cella a cavallo di due righe parla della prima

In `--hand` le celle appoggiano **in basso** (sopra c'è lo spazio della mano). Una cella con
`rowspan` che scavalca la sottoriga — Stop, N. ago — finiva quindi in fondo alla **sottoriga**: il
numero dello stop scendeva accanto alle pallette, invece che ai dati del suo stop.

Dalla 1.49.0 in `--hand` una cella con `rowspan` va **in alto**; dentro
[`rg-worksheet-block--compact`](worksheet-block.md), dove le misure della cella sono del DS (riga 40,
aria sotto 6 px, filetto 1), viene spinta giù quanto basta perché il testo cada **sulla stessa linea**
delle altre celle della prima riga — misurato in Chrome: scarto 0 px. **Limite dichiarato**: se la
prima riga cresce (un valore che va a capo) le altre celle scendono e questa no; resta comunque sulla
prima riga. Fuori dal blocco compatto: in alto e basta.

```html
<table class="rg-table rg-table--compact rg-table--grid rg-table--hand" style="--rg-table-cols: 5">
  <thead>
    <tr>
      <th class="rg-table__numeric" scope="col">Stop</th>
      <th class="rg-table__numeric" scope="col">N. ago</th>
      <th scope="col">Operazione</th>
      <th class="rg-table__grow" scope="col">Materiale</th>
      <th class="rg-table__numeric" scope="col">Tem</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td class="rg-table__numeric" rowspan="2">4</td>
      <td class="rg-table__numeric">2</td>
      <td>Appoggio</td>
      <td>1 Tulle TML01012</td>
      <td class="rg-fill-field rg-fill-field--cell"></td>
    </tr>
    <tr class="rg-table__row--sub">
      <td colspan="4"><span class="rg-label">Pallette dello stop 4</span> 3 MM · C01 (3-1) ARGENTO</td>
    </tr>
    <tr>
      <td class="rg-table__numeric">5</td>
      <td class="rg-table__numeric">2</td>
      <td>Ricamo</td>
      <td>—</td>
      <td class="rg-fill-field rg-fill-field--cell"></td>
    </tr>
    <!-- le pallette ci sono ma non si sa quali: si scrivono -->
    <tr class="rg-table__row--sub">
      <td colspan="5" class="rg-fill-field rg-fill-field--cell"><span class="rg-label">Pallette dello stop 5</span></td>
    </tr>
  </tbody>
</table>
```

Il `rowspan` è **facoltativo**: senza, la sottoriga attraversa tutta la tabella (`colspan` pari al
numero delle colonne) e lo stop si legge lo stesso dal testo dell'etichetta.

## Il tipo accanto al nome: l'accoppiato (proposta 1.67.0)

Un materiale **accoppiato** si segna nella sua cella con `rg-badge rg-badge--laminated` («ACC»),
**prima** del nome e separato da uno spazio. È lo stesso segno della tendina di `rg-lookup` e del
foglio: viola a schermo, nero su bianco col filetto dentro `rg-worksheet-block` / `rg-part-sheet` e in
stampa, dove diventa inline e **non alza la riga** (in `rg-table--hand` la colonna stretta tiene segno e
nome su due righe di testo). Regole e misure in [badges](badges.md#laccoppiato-rg-badge--laminated-proposta-1670).

```html
<td><span class="rg-badge rg-badge--laminated" title="Accoppiato">ACC</span> TOPAZIO RAMIE + TELINA</td>
```

## Il contenitore che scorre, in stampa (`rg-table-wrap`, 1.49.0)

A schermo `rg-table-wrap` ha `overflow-x: auto`: una tabella larga scorre invece di rompere la
pagina. **La carta non scorre**: stampando, Chrome disegnava la barra di scorrimento e **tagliava** la
tabella al bordo del contenitore (visto in un tagliando `rg-cutout`, con l'ultima colonna persa).
In `@media print` il contenitore è `overflow: visible`: la tabella si stampa intera, e nessun prodotto
deve togliere il wrap dai fogli per stamparli.

**Attenzione**: una tabella davvero più larga del foglio adesso **sfora**, e Chrome rimpicciolisce in
silenzio tutta la pagina ([checklist §11](../agent/verify-checklist.md)). È meglio che tagliarla, ma
non è una soluzione: la tabella va fatta stare (colonne in `ch`, `--grid` a layout fisso).

## Struttura

Caption → toolbar filtri → header → righe → paginazione/riepilogo. Header descrittivi; unità nell'header e, se ambiguo, nel valore. Numeri allineati a destra in mono con cifre tabulari. Codici non vanno troncati senza accesso al valore completo.

```html
<div class="rg-table-wrap">
  <table class="rg-table">
    <caption>Consumo fili — revisione 04</caption>
    <thead><tr><th>Codice</th><th>Materiale</th><th class="rg-table__numeric">Consumo (m)</th><th>Stato</th></tr></thead>
    <tbody><tr><td class="rg-table__code">FIL-0281</td><td>Viscosa opaca</td><td class="rg-table__numeric">18.42</td><td>Validato</td></tr></tbody>
  </table>
</div>
```

