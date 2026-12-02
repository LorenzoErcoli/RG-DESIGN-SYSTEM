# Floor timer (il contatore del ricamo) — proposta 1.63.0

## Scopo

Sul [tablet di reparto](floor.md), **solo nel ricamo**, in testa al corpo: a che punto è il ricamo e **quanto
tempo ci si è lavorato**. Lorenzo, 01/12: nel ricamo i tempi sono «inizio, pausa, fine ricamo» (nelle altre
fasi no); «Fine ricamo» è la «Fatta» del ricamo.

Tre cose in un riquadro basso:

- lo **stato** in maiuscolo piccolo: «Da iniziare», «Ricamo in corso», «In pausa», «Finito»;
- il **tempo lavorato** grande, in mono («42 min», «1 h 12 min»), con l'unità piccola come nella
  [card](floor-card.md);
- a destra, **una o due righe piccole**: «iniziato alle 9:40», «1 pausa di 8 min» (gli orari in mono).

Il DS non conta niente: il numero lo scrive l'app.

## Varianti

Gli stati si separano per **figura**, non per tinta: la famiglia `rg-floor*` non colora gli stati (il colore
è solo per ciò che è cambiato o manca). Niente verde «in corso».

| Classe | Stato | Segno |
| --- | --- | --- |
| `rg-floor-timer--idle` | **da iniziare** | Filetto grigio; il tempo grigio e sottile, di norma «—». Niente righe a destra. |
| `rg-floor-timer--running` | **ricamo in corso** | Filetto **nero** con la **barra nera da 4** a sinistra; un **pallino pieno** davanti allo stato, che diventa nero. |
| `rg-floor-timer--paused` | **in pausa** | Filetto nero **senza barra**; **due stanghette** davanti allo stato; il tempo in **grigio** (è fermo). |
| *(nessuna)* | **finito** | Filetto grigio, il tempo nero, nessun segno: lo dice la parola «Finito». |

| Elemento | Cosa porta |
| --- | --- |
| `rg-floor-timer` | Il riquadro: `<section>` con `aria-label="Tempo del ricamo"`. Griglia a due colonne: stato e tempo a sinistra, righe piccole a destra. |
| `rg-floor-timer__state` | Lo stato, `<p>`: maiuscolo 14 (12 al telefono). Il segno (pallino, stanghette) lo disegna il DS. |
| `rg-floor-timer__time` | Il tempo lavorato, `<p>`: mono 36 grassetto (28 al telefono), cifre tabulari. |
| `rg-floor-timer__unit` | Dentro il tempo: «min», «h», mono 20 (16 al telefono), grigio. |
| `rg-floor-timer__detail` | Facoltativo: `<ul>` di una o due righe a destra, 16 grigio (14 al telefono), allineate a destra. Gli orari in `<time>` (il DS li mette in mono). |

## Uso e limiti

- **Il tempo è quello lavorato**, pause escluse; le pause le dice la riga a destra («1 pausa di 8 min»). Da
  iniziare: «—» con «non iniziato» in testo nascosto.
- **Se l'app aggiorna il numero da sola** (ogni minuto), **niente `aria-live`**: parlerebbe ogni minuto. Lo stato
  cambia con un gesto (Inizia, Pausa, Riprendi, Fine) che ricarica la pagina.
- **Il pallino e le stanghette sono bordi**, non fondi: con i colori forzati (Windows ad alto contrasto) restano.
  Non sono il solo segnale: la parola dello stato c'è sempre.
- **Dove sta.** In testa al corpo. Con le due colonne del tablet orizzontale (≥ 1024) è il primo blocco di
  `rg-floor__context`, sopra le [regolazioni](floor-specs.md); a destra, in `rg-floor__work`, i
  [fili a intervalli di stop](floor-runs.md).
- **Le azioni stanno nella barra in fondo**, non nel riquadro: il contatore si legge, non si tocca. Per stato:

  | Stato | Barra delle azioni (`rg-floor__actions`) |
  | --- | --- |
  | da iniziare | Problema · **Inizia ricamo** (`rg-floor__main`, icona `inizia`) |
  | in corso | Problema · Pausa (`rg-button--secondary`, icona `pausa`) · **Fine ricamo** (`rg-floor__main`, icona `conferma`) |
  | in pausa | Problema · **Riprendi** (`rg-button--secondary`, icona `inizia`, al posto di Pausa) · **Fine ricamo** |
  | finito | Problema · **Tutte le fasi** (come dopo «Fatta») |

  Nessuna classe nuova per la barra: due o tre azioni ci sono già da 1.59.0. Misurato a 375 px (1.64.0, con le
  icone): Problema 78 · Pausa 58 · Fine ricamo 199; in pausa Problema 78 · Riprendi 70 · Fine ricamo 187. Al
  telefono «Pausa» e «Riprendi», che ora hanno l'icona, mettono la parola sotto l'icona come «Problema».
- **Icone (1.64.0).** `inizia` (triangolo) per «Inizia ricamo» e per «Riprendi», `pausa` (due stanghette) per
  «Pausa», `conferma` per «Fine ricamo», come «Fatta». Fino a 1.63.0 le prime due mancavano e i bottoni
  andavano col solo testo ([icons](icons.md)).
- **Misurato** con `examples/rg-floor-ricamo.html`: 85 px sul tablet (verticale e orizzontale), 66 al telefono.

## Struttura

In corso:

```html
<section class="rg-floor-timer rg-floor-timer--running" aria-label="Tempo del ricamo">
  <p class="rg-floor-timer__state">Ricamo in corso</p>
  <p class="rg-floor-timer__time">42<span class="rg-floor-timer__unit">min</span></p>
  <ul class="rg-floor-timer__detail">
    <li>iniziato alle <time>9:40</time></li>
    <li>1 pausa di 8 min</li>
  </ul>
</section>
```

Da iniziare:

```html
<section class="rg-floor-timer rg-floor-timer--idle" aria-label="Tempo del ricamo">
  <p class="rg-floor-timer__state">Da iniziare</p>
  <p class="rg-floor-timer__time"><span aria-hidden="true">—</span><span class="rg-u-visually-hidden">non iniziato</span></p>
</section>
```

In pausa:

```html
<section class="rg-floor-timer rg-floor-timer--paused" aria-label="Tempo del ricamo">
  <p class="rg-floor-timer__state">In pausa</p>
  <p class="rg-floor-timer__time">42<span class="rg-floor-timer__unit">min</span></p>
  <ul class="rg-floor-timer__detail">
    <li>in pausa dalle <time>10:22</time></li>
    <li>1 pausa di 8 min</li>
  </ul>
</section>
```

Finito:

```html
<section class="rg-floor-timer" aria-label="Tempo del ricamo">
  <p class="rg-floor-timer__state">Finito</p>
  <p class="rg-floor-timer__time">1<span class="rg-floor-timer__unit">h</span> 12<span class="rg-floor-timer__unit">min</span></p>
  <ul class="rg-floor-timer__detail">
    <li><time>9:40</time> – <time>11:00</time></li>
    <li>2 pause, 8 min in tutto</li>
  </ul>
</section>
```

La barra delle azioni, prima dell'inizio e in pausa:

```html
<div class="rg-floor__actions">
  <a class="rg-button rg-button--outline" href="/reparto/fasi/88/problema"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-avviso"></use></svg>Problema</a>
  <button class="rg-button rg-button--primary rg-floor__main" type="submit" form="inizia"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-inizia"></use></svg>Inizia ricamo</button>
</div>

<div class="rg-floor__actions">
  <a class="rg-button rg-button--outline" href="/reparto/fasi/88/problema"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-avviso"></use></svg>Problema</a>
  <button class="rg-button rg-button--secondary" type="submit" form="riprendi"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-inizia"></use></svg>Riprendi</button>
  <button class="rg-button rg-button--primary rg-floor__main" type="submit" form="fine"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-conferma"></use></svg>Fine ricamo</button>
</div>
```

La pagina intera: `examples/rg-floor-ricamo.html` (`?stato=inizio`, `?stato=pausa`, `?stato=fine`).
