# Floor neighbors (prima / dopo) — proposta 1.59.0

## Scopo

Sul [tablet di reparto](floor.md), le due fasi **accanto** a quella che si sta facendo: quella di **prima**
(«Ricamo · non segnata») e quella di **dopo** («Sabbiatura e soffiatura»). Si leggono, non si cambiano qui:
filetto **grigio**. Sotto un riquadro, facoltativa, una **nota** in colore d'avviso («Con «Fatta» la segni
fatta anche lei»).

## Varianti

Nessuna.

| Elemento | Cosa porta |
| --- | --- |
| `rg-floor-neighbors` | I due riquadri affiancati, anche al telefono (da 1.60.0). |
| `rg-floor-neighbors__item` | Un riquadro: `<div>`, oppure `<a>` se porta a quella fase (nero all'hover, fuoco globale). |
| `rg-floor-neighbors__label` | «Prima» / «Dopo», maiuscolo piccolo. |
| `rg-floor-neighbors__name` | La fase e il suo stato, 20 px. |
| `rg-floor-neighbors__note` | Facoltativa: una frase in `--rg-color-warning` (6,4:1 sul bianco). |

## Uso e limiti

- **La nota è una frase, non un colore**: deve dire da sola cosa succede. Una riga, due al massimo.
- **Senza una fase prima o dopo** il riquadro resta e lo dice: «È la prima fase», «È l'ultima fase». I due
  riquadri restano sempre due, così «Prima» sta sempre a sinistra.
- **Al telefono** (≤ 680 px) restano **affiancati** e compatti (da 1.60.0): etichetta a 12, nome a 16, nota a 14. Uno sotto l'altro costavano 188–212 px per due righe da leggere; affiancati 118.

## Struttura

```html
<div class="rg-floor-neighbors">
  <div class="rg-floor-neighbors__item">
    <p class="rg-floor-neighbors__label">Prima</p>
    <p class="rg-floor-neighbors__name">Ricamo · non segnata</p>
    <p class="rg-floor-neighbors__note">Con «Fatta» la segni fatta anche lei</p>
  </div>
  <div class="rg-floor-neighbors__item">
    <p class="rg-floor-neighbors__label">Dopo</p>
    <p class="rg-floor-neighbors__name">Sabbiatura e soffiatura</p>
  </div>
</div>
```
