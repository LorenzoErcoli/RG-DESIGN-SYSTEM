# Floor choice (una scelta a bottoni grandi) — proposta 1.66.0

## Scopo

Sul [tablet di reparto](floor.md), dentro `rg-floor-card__fields` di una [card in modifica](floor-card.md), una
scelta fra **2 o 3 opzioni** a bottoni grandi al posto della tendina: «Automatica | Manuale». Con la tendina
servono due tocchi e le opzioni non si vedono; così ne serve uno.

## Varianti

Nessuna classe. Gli stati li dà il radio nativo:

| Stato | Segno |
| --- | --- |
| non scelta | Bianca, filetto nero, **tondo vuoto**. |
| **scelta** (`:checked`) | **Nera piena**, testo bianco, **anello pieno** al posto del tondo vuoto: il segno resta anche senza colore. |
| nessuna scelta | Nessun radio `checked`: tutte bianche. |
| fuoco da tastiera | Contorno nero da 2 px, staccato di 2, su tutta l'opzione. |
| disabilitata (`disabled` sul radio) | Fondo e testo grigi. |

| Elemento | Cosa porta |
| --- | --- |
| `rg-floor-choice` | Il `<fieldset>`: tutta la riga della griglia (`grid-column: 1 / -1`). |
| `<legend>` | Il nome del campo, come l'etichetta dei campi vicini (16). Senza classe. |
| `rg-floor-choice__options` | La fila delle opzioni. |
| `rg-floor-choice__option` | Il `<label>` con dentro `<input type="radio">` e uno `<span>`: alto 64 come gli input, testo 20 grassetto (16 al telefono). |

## Uso e limiti

- **Due o tre opzioni, di una o due parole.** Da quattro in su resta `rg-select`.
- **Prima o dopo i campi a colonna, non in mezzo**: prende una riga intera e lascerebbe un buco nella griglia.
- **Le opzioni sono larghe uguali** finché le parole ci stanno intere; se no vanno a capo (al telefono tre
  opzioni stanno di solito 2 + 1). Nessuna parola si spezza.
- **Un radio non si deseleziona.** Se «vuoto» deve restare un valore possibile, o è una delle tre opzioni, o si
  usa `rg-select` con la voce vuota.
- **Niente script.** Tab entra nel gruppo, le frecce scelgono, il valore parte col form.
- **Il peso non è un segno**: tutte le opzioni sono in grassetto, altrimenti scegliendone una cambierebbero di
  larghezza e di riga.
- Richiede `:has()`, come il resto della famiglia.
- **Non è** [`rg-segmented`](forms.md) (34 px, la vista di una pagina) **né** [`rg-choice`](forms.md) (il radio
  d'ufficio da 16 px).

## Struttura

```html
<fieldset class="rg-floor-choice">
  <legend>Sabbiatura</legend>
  <div class="rg-floor-choice__options">
    <label class="rg-floor-choice__option"><input type="radio" name="sabbiatura" value="automatica" checked><span>Automatica</span></label>
    <label class="rg-floor-choice__option"><input type="radio" name="sabbiatura" value="manuale"><span>Manuale</span></label>
  </div>
</fieldset>
```
