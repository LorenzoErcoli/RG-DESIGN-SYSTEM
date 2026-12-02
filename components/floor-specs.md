# Floor specs (le regolazioni di tutta la fase) — proposta 1.61.0

## Scopo

Sul [tablet di reparto](floor.md), nel ricamo, i valori che valgono per **tutti gli stop** della fase: ago,
timing, movimento, tensioni. Sono corti, si leggono una volta all'inizio e si cambiano di rado: stanno **in
una riga**, sotto il [contatore](floor-timer.md), con «Cambia» a destra e il collegamento alla **scheda
macchina (PDF)**.

Un riquadro col filetto **nero** (si cambia qui). Ogni valore è un riquadretto su fondo rientrante, senza
bordo: l'etichetta in tondo («Ago»), il valore in mono grassetto («75-90»).

## Varianti

Nessuna. Un valore cambiato dal reparto prende [`rg-changed`](changed.md) sul suo riquadretto, con «era …» sotto.

| Elemento | Cosa porta |
| --- | --- |
| `rg-floor-specs` | Il riquadro, `<section>` con un titolo (anche nascosto: «Regolazioni di tutta la fase»). Griglia: i valori a sinistra, «Cambia» a destra, il PDF sotto i valori. Al telefono i valori prendono tutta la riga e il PDF e «Cambia» stanno sotto, affiancati. |
| `rg-floor-specs__list` | Il `<dl>` dei valori, in fila, che va a capo. |
| `rg-floor-specs__item` | Un valore: `<div>` con `<dt>` e `<dd>`, alto 40 (36 al telefono). |
| `rg-floor-specs__label` | Il `<dt>`: «Ago», 16 (14 al telefono). |
| `rg-floor-specs__value` | Il `<dd>`: «75-90», mono 16 grassetto, non va a capo («110 / 40» resta intero). |
| `rg-floor-specs__change` | Su un `rg-button rg-button--secondary`: «Cambia», alto 56 (44 al telefono). |
| `rg-floor-specs__doc` | Il collegamento alla scheda macchina: icona `documento` + «Scheda macchina (PDF)», sottolineato e grigio come «Modifica» di [floor-locked](floor-locked.md); alto 56 (44 al telefono). |

## Uso e limiti

- **Non è `rg-chip`.** `rg-chip` è un **controllo** (si sceglie, si toglie: ha il puntatore, l'hover, la
  pillola). Questi valori si leggono soltanto, e un valore che sembra un bottone invita a toccarlo. Si
  cambiano **tutti insieme** con «Cambia».
- **«Cambia» apre la modifica** della riga intera: la pagina mette, al posto del riquadro, una
  [`rg-floor-card--editing`](floor-card.md) coi quattro campi (ago, timing, movimento come `rg-select`,
  tensioni). Il bottone ha `aria-describedby` verso il titolo: «Cambia, Regolazioni di tutta la fase».
- **Il valore com'è scritto nella scheda**: «75-90», «-15», «110 / 40». Il DS non formatta.
- **Un valore cambiato dal reparto**: `rg-changed` sul `__item` e `<dd class="rg-changed__was">era <del>-10</del></dd>`
  dopo il valore; la riga «era» va sotto, a tutta larghezza del riquadretto (che si alza). I riquadretti
  accanto restano alti com'erano (allineati in alto).
- **Il PDF si apre in un'altra scheda** (`target="_blank" rel="noopener"`): chi lavora non perde la pagina.
- **Misurato** con `examples/rg-floor-ricamo.html` (4 valori, uno cambiato): 132 px a 820, 160 a 375, 180 nella
  colonna di sinistra a 1180 (i valori vanno su due righe).

## Struttura

```html
<section class="rg-floor-specs" aria-labelledby="regolazioni">
  <h2 class="rg-u-visually-hidden" id="regolazioni">Regolazioni di tutta la fase</h2>
  <dl class="rg-floor-specs__list">
    <div class="rg-floor-specs__item"><dt class="rg-floor-specs__label">Ago</dt><dd class="rg-floor-specs__value">75-90</dd></div>
    <div class="rg-floor-specs__item rg-changed"><dt class="rg-floor-specs__label">Timing</dt><dd class="rg-floor-specs__value">-15</dd><dd class="rg-changed__was">era <del>-10</del></dd></div>
    <div class="rg-floor-specs__item"><dt class="rg-floor-specs__label">Movimento</dt><dd class="rg-floor-specs__value">M</dd></div>
    <div class="rg-floor-specs__item"><dt class="rg-floor-specs__label">Tensioni</dt><dd class="rg-floor-specs__value">110 / 40</dd></div>
  </dl>
  <a class="rg-button rg-button--secondary rg-floor-specs__change" href="?cambia=regolazioni#regolazioni" aria-describedby="regolazioni">Cambia</a>
  <a class="rg-floor-specs__doc" href="/fasi/88/scheda.pdf" target="_blank" rel="noopener"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-documento"></use></svg>Scheda macchina (PDF)</a>
</section>
```

La pagina intera: `examples/rg-floor-ricamo.html`.
