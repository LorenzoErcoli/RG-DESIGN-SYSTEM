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
| `rg-grid--5` | 5 uguali, 3 fra 681 e 1000 px | **1.69.0.** I cinque numeri del prodotto (Parti totali, Parti validate, Punti totali, Issues aperte, Progettazione): una riga sola sui PC, 3 sopra e 2 sotto sui tablet. |

Le colonne sono `repeat(n, minmax(0, 1fr))`: uguali anche se il contenuto di una è più lungo. Il
gap è `--rg-layout-grid-gap` (24 px). **Fino a 680 px tutte vanno a una colonna** (`rg-grid`,
`--5`, `--4`, `--2`).

### Le tre fasce di `rg-grid--5`

| Finestra | Colonne | Dove |
|---|---|---|
| oltre 1000 px | 5, una riga sola | i PC (la riga che ha scelto Lorenzo) |
| 681–1000 px | 3: tre sopra, due sotto | i tablet di reparto |
| fino a 680 px | 1 | il telefono |

Perché la fascia di mezzo: a cinque colonne una card è larga ~118 px a 768 px di finestra, e un
`rg-value` di sei caratteri come `38.522` (36 px, mono) ne occupa ~115 più 50 di padding e bordo.
Il numero non va a capo: usciva dalla card e finiva su quella accanto. A tre colonne la card è
larga ~214 px a 768 e ~291 a 1000, e il numero ci sta con largo margine.

## Uso e limiti

- La variante si sceglie dal **numero di elementi**, non dalla larghezza voluta: cinque numeri,
  `--5`; quattro, `--4`. Un elemento in più di quante sono le colonne va a capo sotto, da solo.
- Non serve a impaginare un modulo: per i campi c'è `rg-param-grid` / `rg-form-row`
  ([forms](forms.md)).
- **Sei caratteri è il massimo per `rg-value` in `--5`.** Appena sopra i 1000 px, con la barra di
  scorrimento, lo spazio dentro la card è di ~115 px e `38.522` ne occupa ~115: ci sta, con mezzo
  pixel di margine (misurato in Chrome col mono di ripiego, Consolas; GT America Mono non provato).
  Un valore di sette caratteri (`138.522`) in quella fascia esce dalla card. Il DS non cambia la
  dimensione di `rg-value` per una sola griglia: se i numeri crescono, si sposta il confine.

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
