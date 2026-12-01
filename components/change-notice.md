# Change notice (avviso sottile: cambi dal reparto) — proposta 1.59.0

## Scopo

Nella **pagina del prodotto**, **una riga** che dice all'ufficio che il reparto ha cambiato dei valori in una
fase: pallino giallo, **nome della fase** in grassetto, il resto in grigio («DAVANTI - DIETRO · 4 valori
cambiati dal reparto · Marco, oggi 10:14»), «Guarda ›» a destra. **Tutta la riga** è il collegamento al
[foglio dei cambi](change-sheet.md).

Sta al posto del riquadro di [rg-proposal-notice](proposal-notice.md) quando c'è **solo da guardare** e non da
decidere: meno peso, perché meno lavoro.

## Perché non è una variante di rg-proposal-notice

`rg-proposal-notice` è un **riquadro** (`<section>` col numero grande, la frase, un elenco di righe-link) e il
suo filetto è **info**: è un lavoro da decidere, lo stesso stato della proposta e di `rg-badge--review`. Qui
l'elemento è **un `<a>` solo**, il segno è il **cambiato** (giallo), e non c'è niente da decidere. Una variante
avrebbe dovuto cambiare l'elemento, lo stato e il colore: è un'altra cosa.

## Varianti

Nessuna.

| Elemento | Cosa porta |
| --- | --- |
| `rg-change-notice-list` | Più fasi cambiate: un `<ul>`, una riga per fase, 8 px fra le righe. |
| `rg-change-notice` | La riga: un `<a>`, alta almeno 48 (56 al tocco), filetto sinistro del cambiato. |
| `rg-change-notice__dot` | Il pallino da 12 px, giallo pieno col filetto (`aria-hidden`). |
| `rg-change-notice__phase` | Il nome della fase, 16 grassetto, nero. |
| `rg-change-notice__text` | Dove, quanti, chi e quando: 14, grigio. Va a capo. |
| `rg-change-notice__go` | «Guarda» + icona `apri` (chevron), a destra. |

## Uso e limiti

- **Solo se ci sono cambi non visti.** Dopo «Ho visto i cambi» la riga sparisce.
- **Il pallino non è il messaggio**: lo è la frase («4 valori cambiati dal reparto»). Con i colori forzati il
  pallino sparisce e la riga resta leggibile.
- **L'intera riga è il collegamento**, con il fuoco nero visibile. Hover: filetto nero e «Guarda» sottolineato.
- **Il numero e le parole** (1 valore / 4 valori) li concorda l'app.
- **Se ci sono anche proposte da decidere**, `rg-proposal-notice` sta sopra e questa riga sotto: prima ciò che
  chiede una decisione.

## Struttura

```html
<a class="rg-change-notice" href="/prodotti/441/fasi/88/cambi">
  <span class="rg-change-notice__dot" aria-hidden="true"></span>
  <span class="rg-change-notice__phase">Pressatura</span>
  <span class="rg-change-notice__text">DAVANTI - DIETRO · 4 valori cambiati dal reparto · Marco, oggi 10:14</span>
  <span class="rg-change-notice__go">Guarda<svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-apri"></use></svg></span>
</a>
```

Più fasi:

```html
<ul class="rg-change-notice-list">
  <li><a class="rg-change-notice" href="…">…</a></li>
  <li><a class="rg-change-notice" href="…">…</a></li>
</ul>
```
