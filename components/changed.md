# Changed (il cambiato dal reparto) — proposta 1.59.0

## Scopo

Un segno solo per dire **«questo valore l'ha cambiato il reparto»**: chi lavora l'ha scritto o corretto sul
[tablet](floor.md), è già sulla scheda, e l'ufficio non l'ha ancora guardato. Lo portano la [card del
tablet](floor-card.md), la [riga corta](floor-setting.md), nel ricamo (1.63.0) le [regolazioni](floor-specs.md)
e i valori di uno stop ([floor-runs](floor-runs.md)), e il [foglio dei cambi](change-sheet.md)
dell'ufficio: **stessa classe, stesso giallo**, per costruzione. Una riga di stop chiusa che **contiene** un
cambio lo dice con `rg-floor-runs__mark` («cambiato»): lo stesso segno in piccolo, con la parola.

Tre segni insieme: **fondo giallo chiaro**, **filetto da 2 px** più scuro, e sotto la riga **«era
<del>180</del>»** (o «era vuoto»).

## Il token

`--rg-color-changed` (`#f2c200`) è **un valore solo**. Il fondo e il filetto ne sono **derivati** in
`tokens.css`, non sono decisioni a parte:

| Token | Valore | Contrasto |
| --- | --- | --- |
| `--rg-color-changed` | `#f2c200` (tinta 48°) | sul bianco 1,7:1 — **mai** linea né testo |
| `--rg-color-changed-fill` | 25% nel bianco → `#fcf0bf` | testo `--rg-color-text-label` 12,9:1; `--rg-color-text-secondary` 5,4:1 |
| `--rg-color-changed-edge` | 65% nel nero → `#9d7e00` | sul bianco 3,9:1, sul fondo 3,4:1 (oggetto grafico, WCAG 1.4.11) |

Chi cambia il giallo cambia **una riga**, e la card del tablet e il foglio dell'ufficio cambiano insieme.

## Varianti

Nessuna.

| Classe | Cosa porta |
| --- | --- |
| `rg-changed` | Sul contenitore del valore (la cella, il valore della card, la riga): fondo e filetto. Il filetto è un `outline` con offset negativo: non sposta niente, e con i colori forzati resta una linea. |
| `rg-changed__was` | La riga «era …»: 14 px (16 nella card), `--rg-color-text-label`; il valore di prima in `<del>`, mono. |

## Uso e limiti

- **La riga «era …» non è facoltativa.** È lei a dire il cambio a chi non vede il giallo (in bianco e nero il
  fondo va quasi a bianco, resta il filetto scuro e la parola). Se prima non c'era niente: «era vuoto», senza
  `<del>`.
- **Non è un errore né un avviso.** Il valore è giusto ed è già sulla scheda. Per questo non usa
  `--rg-color-warning` (avviso dei moduli **e** reparto Strass) né `--rg-color-scope` (l'ambito della fase).
- **Vicino all'ambito.** Il giallo sta a 10° dall'ambra di `--rg-color-scope`. Non si confondono per **figura**:
  l'ambito è una campitura **piena** col contorno nero, il cambiato un fondo **chiaro** con un filetto e una
  parola. Il giallo pieno compare solo nel pallino da 12 px di [rg-change-notice](change-notice.md), tondo e
  col filetto. Regole §4, «Il colore del cambiato».
- **Si spegne quando l'ufficio guarda** («Ho visto i cambi»): da lì il valore è un valore come gli altri e la
  classe sparisce. Lo storico di chi e quando resta all'app.
- **Segno da schermo**: non ha `print-color-adjust`; sul foglio stampato il cambio non si segna.

## Struttura

```html
<div class="rg-floor-card__value rg-changed">
  <dt class="rg-floor-card__label">tempo</dt>
  <dd class="rg-floor-card__number">200<span class="rg-floor-card__unit">s</span></dd>
  <dd class="rg-changed__was">era <del>180</del></dd>
</div>
```

Nel foglio dei cambi, «era vuoto»:

```html
<div class="rg-change-sheet__cell rg-changed">
  <dt class="rg-change-sheet__label">Temperatura</dt>
  <dd class="rg-change-sheet__value">160 °C</dd>
  <dd class="rg-changed__was">era vuoto</dd>
</div>
```
