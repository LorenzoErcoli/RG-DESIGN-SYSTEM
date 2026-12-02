# Floor setting (riga corta da cambiare) — proposta 1.59.0

## Scopo

Sul [tablet di reparto](floor.md), un valore **a parole** che chi lavora può cambiare con un tocco: lo
**scopo** della pressatura («rimozione garze»), il **tipo di pressa** («a cassetto»). Etichetta piccola
maiuscola, valore in grassetto, bottone «Cambia» a destra. Filetto **nero**: si cambia qui.

## Varianti

Nessuna.

| Elemento | Cosa porta |
| --- | --- |
| `rg-floor-setting__note` | (1.60.0) Facoltativa, dentro `__value` dopo il valore: da dove viene, «calcolato» o «scritto a mano», tondo grigio 16 (14 al telefono). Una parola, non un colore. |
| `rg-floor-settings` | (Dentro un [`rg-floor-fold`](floor-fold.md) la riga sta da sola, senza bordo e con un filetto sopra.) La griglia: due colonne, **anche al telefono** (da 1.60.0). Al telefono, e nella colonna stretta del tablet orizzontale (`rg-floor__context`), l'etichetta e «Cambia» (alto 44 al telefono) stanno sulla prima riga e il valore sotto, a tutta larghezza: stesso markup. |
| `rg-floor-setting` | Una riga: riquadro bianco col filetto nero. |
| `rg-floor-setting__label` | «Scopo», maiuscolo piccolo. |
| `rg-floor-setting__value` | «rimozione garze», 20 grassetto. |
| `rg-floor-setting__change` | Sul `rg-button rg-button--secondary`: «Cambia», alto 56. |

## Uso e limiti

- **Non per l'ambito** («Questi valori valgono per»): da 1.66.0 è [`rg-floor-scope`](floor-scope.md), in fondo.
- **Solo valori brevi, a parole.** Un numero con l'unità sta in una [riga della scheda](floor-card.md).
- **«Cambia» apre la scelta** (una pagina o un pannello con le opzioni grandi), non un `<select>` in riga: al
  dito una tendina nativa con dieci voci è peggio di dieci bottoni.
- **Il bottone dice di che cosa**: `aria-describedby` verso l'etichetta, così il lettore di schermo legge
  «Cambia, Scopo» e non cinque «Cambia» uguali.
- **Il valore cambiato dal reparto** prende [rg-changed](changed.md) sulla riga e la riga «era …» sotto il
  valore, come nella card.

## Struttura

```html
<div class="rg-floor-settings">
  <div class="rg-floor-setting">
    <p class="rg-floor-setting__label" id="set-scopo">Scopo</p>
    <p class="rg-floor-setting__value">rimozione garze</p>
    <a class="rg-button rg-button--secondary rg-floor-setting__change" href="/reparto/fasi/88/scopo" aria-describedby="set-scopo">Cambia</a>
  </div>
  <div class="rg-floor-setting">
    <p class="rg-floor-setting__label" id="set-pressa">Pressa</p>
    <p class="rg-floor-setting__value">a cassetto</p>
    <a class="rg-button rg-button--secondary rg-floor-setting__change" href="/reparto/fasi/88/pressa" aria-describedby="set-pressa">Cambia</a>
  </div>
</div>
```
