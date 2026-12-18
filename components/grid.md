# Grid

## Scopo

Mettere in fila, a colonne uguali, elementi dello **stesso livello**: una riga di card metriche,
una collezione di card confrontabili. Sta in `styles/rg-layout.css`. Fino alla 1.68.0 la classe
esisteva senza documento; la 1.69.0 la documenta e aggiunge `--5`.

## Varianti

| Classe | Colonne | Note |
|---|---|---|
| `rg-grid` | 12 uguali | La griglia di base. |
| `rg-grid--2` | 2 uguali | |
| `rg-grid--4` | 4 uguali | Per esempio le revisioni di una parte, una delle quali `rg-card--emphasis`. |
| `rg-grid--5` | 5 uguali | **1.69.0.** I cinque numeri del prodotto (Parti totali, Parti validate, Punti totali, Issues aperte, Progettazione) in una riga sola. |

Le colonne sono `repeat(n, minmax(0, 1fr))`: uguali anche se il contenuto di una è più lungo. Il
gap è `--rg-layout-grid-gap` (24 px). **Sotto i 680 px tutte vanno a una colonna** (`rg-grid`,
`--5`, `--4`, `--2`).

## Uso e limiti

- La variante si sceglie dal **numero di elementi**, non dalla larghezza voluta: cinque numeri,
  `--5`; quattro, `--4`. Un elemento in più di quante sono le colonne va a capo sotto, da solo.
- Non serve a impaginare un modulo: per i campi c'è `rg-param-grid` / `rg-form-row`
  ([forms](forms.md)).
- **Il limite di `--5` è la larghezza, non il CSS.** Fra 680 e ~1000 px di finestra la colonna è
  stretta: con `rg-appshell__main` (padding 32 per lato) e gap 24, una card è larga ~118 px a
  768, ~145 a 900, ~165 a 1000, ~185 a 1100. Un `rg-value` (36 px, mono) di sei caratteri come
  `38.522` occupa ~115 px, e la card ne prende 50 fra padding e bordo: **ci sta da ~1000 px di
  finestra in su** (misurato in Chrome col mono di ripiego, Consolas; con GT America Mono può
  servire qualche pixel in più). Sotto, il numero non va a capo ed esce dalla card, sopra il gap
  e fino alla card accanto; un valore con unità (`145 min`) va a capo su due righe. Chi tiene
  cinque numeri lunghi in una riga deve sapere che fra 680 e ~1000 px non ci stanno: o accorcia
  il valore, o accetta che la riga diventi più alta/sbordi in quella fascia. Il DS non cambia la
  dimensione di `rg-value` per una sola griglia.

## Struttura

Il contenitore e i figli diretti, nient'altro: ogni figlio è una cella.

```html
<div class="rg-grid rg-grid--5">
  <article class="rg-card rg-card--metric">
    <p class="rg-card__eyebrow">Parti totali</p>
    <p class="rg-value">12</p>
  </article>
  <article class="rg-card rg-card--metric">
    <p class="rg-card__eyebrow">Parti validate</p>
    <p class="rg-value">9</p>
  </article>
  <article class="rg-card rg-card--metric">
    <p class="rg-card__eyebrow">Punti totali</p>
    <p class="rg-value">38.522</p>
  </article>
  <article class="rg-card rg-card--metric is-warning">
    <p class="rg-card__eyebrow">Issues aperte</p>
    <p class="rg-value">2</p>
  </article>
  <article class="rg-card rg-card--metric">
    <p class="rg-card__eyebrow">Progettazione</p>
    <p class="rg-value">145 <span class="rg-value__unit">min</span></p>
  </article>
</div>
```
