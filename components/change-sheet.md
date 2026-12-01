# Change sheet (il foglio dei cambi di una fase) — proposta 1.59.0

## Scopo

Per l'**ufficio**, al computer, alla larghezza normale della piattaforma: **la fase intera** con i valori che
il reparto ha cambiato dal [tablet](floor.md), in giallo, e sotto ognuno **com'era**. Sostituisce «una scheda
per valore, tutte uguali» (la pagina «Chi ha scritto cosa» di oggi): niente da approvare — il reparto ha
ragione e il valore è già sulla scheda — solo da **vedere**. «Ho visto i cambi» spegne il giallo e scrive chi
ha guardato.

Si arriva qui dall'[avviso sottile nel prodotto](change-notice.md).

## Varianti

| Classe | Cosa |
| --- | --- |
| `rg-change-sheet__row--same` | Una riga **senza cambi**: valori in grigio. |
| `rg-change-sheet__key--changed` | La voce di legenda del cambiato (quadratino col fondo e il filetto di [rg-changed](changed.md)). |

| Elemento | Cosa porta |
| --- | --- |
| `rg-change-sheet` | Il foglio: superficie bianca, filetto intermedio. |
| `rg-change-sheet__head` | `rg-change-sheet__title` («Pressatura · fase 2 · MAGIC SHOPPER LARGE · OCELOT») e `rg-change-sheet__meta` («fatta da Marco · oggi 10:14»). |
| `rg-change-sheet__legend` | Un `<ul>` di `rg-change-sheet__key`: «cambiato dal reparto, sotto com'era» / «uguale a prima». |
| `rg-change-sheet__row` | Una riga della scheda: a sinistra `rg-change-sheet__name` (maiuscolo piccolo), a destra `rg-change-sheet__cells`. Il lato del pezzo va dentro il nome, come [`rg-side-mark rg-side-mark--small`](side-mark.md): scende su una riga sua, lo stesso segno del tablet in piccolo. |
| `rg-change-sheet__cells` | Il `<dl>` delle celle, in **quattro colonne fisse** (si allineano da una riga all'altra). |
| `rg-change-sheet__cell` | Una cella: `<dt class="rg-change-sheet__label">` e `<dd class="rg-change-sheet__value">` (mono 20). Cambiata: `+ rg-changed` e `<dd class="rg-changed__was">`. |
| `rg-change-sheet__foot` | `rg-change-sheet__note` a sinistra, `rg-change-sheet__actions` a destra. |

## Uso e limiti

- **Lo stesso giallo del tablet**, perché è la stessa classe (`rg-changed`). Non si colora una cella in altro modo.
- **Tutta la fase, anche le righe uguali**, in grigio: l'ufficio deve vedere il cambio nel suo contesto (la
  pressata 2 cambiata accanto alla 1 uguale). Le misure che vengono da un'altra fase stanno in fondo, come riga
  `--same` («Misure · dal ricamo»).
- **Quattro colonne** di norma; con righe più larghe si cambia `--rg-change-sheet-cols` sul foglio (non sulla riga:
  le colonne devono allinearsi).
- **«Era …» sempre**, anche «era vuoto». L'unità sta nel valore («200 s»), e nella riga «era» quando cambia.
- **I bottoni**: «Scrivi al reparto» (`rg-button--secondary`) e «Ho visto i cambi» (`rg-button--primary`, icona
  `conferma`), principale **ultimo a destra**. Dopo «Ho visto» il foglio resta consultabile, senza giallo, con
  «visti da Lorenzo · oggi 11:02» nella meta.
- **Al telefono** (≤ 680 px) il nome della riga va sopra e le celle in due colonne; i bottoni si allargano.

## Struttura

```html
<section class="rg-change-sheet" aria-labelledby="cambi-88">
  <header class="rg-change-sheet__head">
    <h2 class="rg-change-sheet__title" id="cambi-88">Pressatura · fase 2 · MAGIC SHOPPER LARGE · OCELOT</h2>
    <p class="rg-change-sheet__meta">fatta da Marco · oggi 10:14</p>
  </header>
  <ul class="rg-change-sheet__legend">
    <li class="rg-change-sheet__key rg-change-sheet__key--changed">cambiato dal reparto, sotto com'era</li>
    <li class="rg-change-sheet__key">uguale a prima</li>
  </ul>
  <div class="rg-change-sheet__row">
    <p class="rg-change-sheet__name">Pressata 1 <span class="rg-side-mark rg-side-mark--small rg-side-mark--davanti">Davanti</span></p>
    <dl class="rg-change-sheet__cells">
      <div class="rg-change-sheet__cell"><dt class="rg-change-sheet__label">Temperatura</dt><dd class="rg-change-sheet__value">155 °C</dd></div>
      <div class="rg-change-sheet__cell"><dt class="rg-change-sheet__label">Pressione</dt><dd class="rg-change-sheet__value">0,6 bar</dd></div>
      <div class="rg-change-sheet__cell rg-changed"><dt class="rg-change-sheet__label">Tempo</dt><dd class="rg-change-sheet__value">200 s</dd><dd class="rg-changed__was">era <del>180 s</del></dd></div>
    </dl>
  </div>
  <div class="rg-change-sheet__row rg-change-sheet__row--same">
    <p class="rg-change-sheet__name">Misure · dal ricamo</p>
    <dl class="rg-change-sheet__cells">
      <div class="rg-change-sheet__cell"><dt class="rg-change-sheet__label">DAVANTI - DIETRO</dt><dd class="rg-change-sheet__value">46,7 × 85,4</dd></div>
    </dl>
  </div>
  <footer class="rg-change-sheet__foot">
    <p class="rg-change-sheet__note">Quello che scrive il reparto è giusto ed è già sulla scheda. «Ho visto» spegne il giallo e scrive chi ha guardato.</p>
    <div class="rg-change-sheet__actions">
      <a class="rg-button rg-button--secondary" href="/prodotti/441/fasi/88/scrivi">Scrivi al reparto</a>
      <button class="rg-button rg-button--primary" type="submit" form="visto-88"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-conferma"></use></svg>Ho visto i cambi</button>
    </div>
  </footer>
</section>
```
