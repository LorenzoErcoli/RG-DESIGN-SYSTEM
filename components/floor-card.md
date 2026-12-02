# Floor card (una riga della scheda) — proposta 1.59.0, testa compatta 1.60.0

## Scopo

Sul [tablet di reparto](floor.md), **una riga della scheda** della fase — «Pressata 1 · davanti» — con i suoi
**valori grandi** (temperatura, pressione, tempo) e, in testa a destra, «Cambia». È il soggetto della
schermata: chi lavora la guarda da un metro, col pezzo in mano.

Il **lato del pezzo** (davanti / dietro / davanti e dietro) sta in testa, grande, col segno
[rg-side-mark](side-mark.md): è l'informazione che in reparto conta di più. Valori in mono a 36 px con l'unità piccola accanto e l'etichetta **sotto**; tre per riga, **anche al telefono**
(numero a 28, da 1.60.0).
Filetto **nero**: si cambia qui.

## Varianti

| Classe | Stato | Cosa cambia |
| --- | --- | --- |
| `rg-floor-card` | normale | Valori e «Cambia» (secondario) nella testa. |
| `rg-floor-card--todo` | **da compilare**: la scheda non ha i valori | Filetto d'avviso a sinistra; sotto la testa `rg-floor-card__alert` («La scheda non ha i valori: scrivili tu.»); i valori vuoti; il bottone della testa diventa principale, nero pieno («Scrivi i valori»). |
| `rg-floor-card--editing` | **in modifica** | Al posto dei valori `rg-floor-card__form`: campi da 64 px col testo a 20, `<select>` per le scelte, «Annulla» e «Salva». Filetto nero da 2 px. |

Stati del **singolo valore** (`rg-floor-card__value`):

| Classe | Stato | Segno |
| --- | --- | --- |
| *(nessuna)* | normale | Numero nero. |
| `rg-changed` | **cambiato dal reparto** | Fondo giallo chiaro, filetto da 2 px, e sotto `rg-changed__was`: «era <del>180</del>». Vedi [changed](changed.md). |
| `rg-floor-card__value--empty` | **vuoto** | Il DS disegna un trattino grigio al posto del numero; l'unità resta. L'app scrive «vuoto» in testo nascosto. |

| Elemento | Cosa porta |
| --- | --- |
| `rg-floor-card__head` | **La testa** (1.60.0): titoletto, lato e bottone. Sul tablet una riga sola, alta 56, il bottone a destra; al telefono il titoletto sopra il lato (medio, alto 36) e il bottone (alto 44) a destra di tutti e due. Senza lato, una riga. |
| `rg-floor-card__title` | «Pressata 1», «Sabbiatura»: maiuscolo 16 (`<h2>`). Il lato non sta qui. |
| `rg-floor-card__side` | Il **lato del pezzo**, grande, subito sotto il titolo: un [`rg-side-mark`](side-mark.md) (davanti pieno, dietro vuoto, davanti e dietro tutti e due). Facoltativo: solo dove la lavorazione ha un lato. |
| `rg-floor-card__change` | **Il bottone nella testa** (1.60.0), su un `rg-button`: `rg-button--secondary` «Cambia», o `rg-button--primary` «Scrivi i valori» sulla `--todo`. Stretto, a destra; 56 sul tablet, 44 al telefono. Prende il posto del bottone a tutta larghezza sotto i valori (80 px a card). |
| `rg-floor-card__alert` | Solo in `--todo`: icona `avviso` + la frase. |
| `rg-floor-card__values` | Il `<dl>` dei valori: tre colonne, anche al telefono (da 1.60.0; prima due). |
| `rg-floor-card__value` | Un valore: `<div>` con `<dt>` e `<dd>`. |
| `rg-floor-card__label` | Il `<dt>`, «temperatura»: 16, grigio, **sotto** il numero (lo mette sotto il CSS, il lettore lo legge prima). |
| `rg-floor-card__number` | Il `<dd>`: mono 36 grassetto (28 al telefono), cifre tabulari. |
| `rg-floor-card__unit` | Dentro il numero: «°C», mono 20 (14 al telefono), grigio. |
| `rg-floor-card__actions` | I bottoni **sotto**: in modifica «Annulla» 1/3 e «Salva» 2/3, alti 64. Per «Cambia» di una card da leggere, da 1.60.0 si usa `__change` nella testa (il bottone largo sotto funziona ancora, ma costa 80 px). |
| `rg-floor-card__form` | In `--editing`: il `<form>`. |
| `rg-floor-card__fields` | La griglia dei `rg-field` (tre colonne, due al telefono); dentro, `rg-input`/`rg-select` alti 64 col testo a 20 e l'etichetta a 16. |

## Uso e limiti

- **Il valore si scrive con la sua unità** (regole §8): sempre `rg-floor-card__unit`, anche quando è vuoto.
- **Il numero è come lo scrive la scheda** («0,6», virgola): l'app non arrotonda.
- **Cambiato e vuoto non si sommano**: un valore che il reparto ha **svuotato** è cambiato, e si scrive «era
  <del>180</del>» con il trattino al posto del numero (le due classi insieme).
- **In modifica** i campi numerici sono `rg-input rg-input--numeric` (mono, a destra) con `inputmode="decimal"`;
  l'unità va nel [campo con unità](forms.md) (`rg-field-with-unit`); le scelte sono `rg-select` o, da 1.66.0, se
  le opzioni sono 2 o 3, [`rg-floor-choice`](floor-choice.md) (bottoni grandi, riga intera). «Salva» è
  l'ultimo, a destra, come «Fatta» nella barra.
- **Una card in modifica per volta**: il filetto da 2 px dice quale. La barra delle azioni in fondo resta;
  cosa fa «Fatta» con una card aperta lo decide l'app.
- **Al telefono** (≤ 680 px, da 1.60.0): a 12 dai bordi, tre valori per riga col numero a 28 e unità ed etichetta a
  14, il lato medio. Misurato a 375 px: la card con lato e tre valori da 377 a 160 px; con un valore cambiato da
  404 a 179; la `--todo` da 454 a 221.
- **Il disegno della pressa** (una `rg-floor-card` col [`rg-bed-layout`](bed-layout.md)) si può richiudere: vedi
  [floor-fold](floor-fold.md).
- **Non è `rg-key-value`**: quello è dato denso a 14 px per l'ufficio. Questa è la stessa informazione per chi
  la legge in piedi.

## Struttura

```html
<section class="rg-floor-card" aria-labelledby="pressata-1 pressata-1-lato">
  <div class="rg-floor-card__head">
    <h2 class="rg-floor-card__title" id="pressata-1">Pressata 1</h2>
    <p class="rg-floor-card__side rg-side-mark rg-side-mark--davanti" id="pressata-1-lato">Davanti</p>
    <a class="rg-button rg-button--secondary rg-floor-card__change" href="?cambia=pressata-1#pressata-1" aria-describedby="pressata-1">Cambia</a>
  </div>
  <dl class="rg-floor-card__values">
    <div class="rg-floor-card__value">
      <dt class="rg-floor-card__label">temperatura</dt>
      <dd class="rg-floor-card__number">155<span class="rg-floor-card__unit">°C</span></dd>
    </div>
    <div class="rg-floor-card__value">
      <dt class="rg-floor-card__label">pressione</dt>
      <dd class="rg-floor-card__number">0,6<span class="rg-floor-card__unit">bar</span></dd>
    </div>
    <div class="rg-floor-card__value rg-changed">
      <dt class="rg-floor-card__label">tempo</dt>
      <dd class="rg-floor-card__number">200<span class="rg-floor-card__unit">s</span></dd>
      <dd class="rg-changed__was">era <del>180</del></dd>
    </div>
  </dl>
</section>
```

Da compilare:

```html
<section class="rg-floor-card rg-floor-card--todo" aria-labelledby="pressata-2 pressata-2-lato">
  <div class="rg-floor-card__head">
    <h2 class="rg-floor-card__title" id="pressata-2">Pressata 2</h2>
    <p class="rg-floor-card__side rg-side-mark rg-side-mark--dietro" id="pressata-2-lato">Dietro</p>
    <a class="rg-button rg-button--primary rg-floor-card__change" href="?cambia=pressata-2#pressata-2" aria-describedby="pressata-2">Scrivi i valori</a>
  </div>
  <p class="rg-floor-card__alert"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-avviso"></use></svg>La scheda non ha i valori: scrivili tu.</p>
  <dl class="rg-floor-card__values">
    <div class="rg-floor-card__value rg-floor-card__value--empty">
      <dt class="rg-floor-card__label">temperatura</dt>
      <dd class="rg-floor-card__number"><span class="rg-u-visually-hidden">vuoto</span><span class="rg-floor-card__unit">°C</span></dd>
    </div>
    <!-- pressione, tempo … -->
  </dl>
</section>
```

In modifica:

```html
<section class="rg-floor-card rg-floor-card--editing" aria-labelledby="pressata-2 pressata-2-lato">
  <div class="rg-floor-card__head">
    <h2 class="rg-floor-card__title" id="pressata-2">Pressata 2</h2>
    <p class="rg-floor-card__side rg-side-mark rg-side-mark--dietro" id="pressata-2-lato">Dietro</p>
  </div>
  <form class="rg-floor-card__form" method="post" action="/reparto/fasi/88/righe/2">
    <div class="rg-floor-card__fields">
      <div class="rg-field">
        <label class="rg-field__label" for="p2-temp">temperatura</label>
        <div class="rg-field-with-unit"><input class="rg-input rg-input--numeric" id="p2-temp" name="temperatura" inputmode="decimal"><span>°C</span></div>
      </div>
      <!-- pressione, tempo … -->
      <div class="rg-field">
        <label class="rg-field__label" for="p2-lato">lato</label>
        <select class="rg-select" id="p2-lato" name="lato"><option>davanti</option><option selected>dietro</option></select>
      </div>
    </div>
    <div class="rg-floor-card__actions">
      <a class="rg-button rg-button--secondary" href="?">Annulla</a>
      <button class="rg-button rg-button--primary" type="submit">Salva</button>
    </div>
  </form>
</section>
```
