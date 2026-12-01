# Floor fold (il riquadro che si richiude) — proposta 1.60.0

## Scopo

Sul [tablet di reparto](floor.md), al telefono il **disegno della pressa** (327 px) e le **misure chiuse** (254 px)
erano più di mezza schermata di cose che si guardano una volta per commessa. `rg-floor-fold` le fa
**richiudere**: da chiuse sono una riga sola (alta 48 al telefono, 56 sul tablet) col titolo, il **succo**
(«1 prodotto per pressata», «5 parti») e il segno + / − a destra.

Non è un componente con un bordo suo: si mette su un `<details>` che è **anche** una
[`rg-floor-card`](floor-card.md) (filetto nero) o una [`rg-floor-locked`](floor-locked.md) (tratteggio). Il
riquadro resta quello che era: si richiude e basta.

## Varianti

Nessuna variante; il riquadro è `rg-floor-card` o `rg-floor-locked`.

| Elemento | Cosa porta |
| --- | --- |
| `rg-floor-fold` | Sul `<details>`, insieme a `rg-floor-card` o `rg-floor-locked`. Toglie il padding sopra e sotto (lo porta il `<summary>`). |
| `rg-floor-fold__summary` | Il `<summary>`: il titolo (`rg-floor-card__title` o `rg-floor-locked__title`), sotto il succo, a destra + (chiuso) o − (aperto). Tutta la riga si tocca: 56 sul tablet, 48 al telefono. |
| `rg-floor-fold__hint` | Il succo, da leggere a riquadro chiuso: 16 grigio (14 al telefono). |
| `rg-floor-fold__content` | Tutto il resto: il disegno, la tabella, «Modifica» (in fondo, a destra). |

Il segno + / − è lo stesso di `rg-disclosure` e segue `[open]`; il lettore di schermo non lo legge (testo
alternativo vuoto) e dice da sé «espanso / compresso».

## Uso e limiti

- **La pagina lo scrive APERTO** (`open`). Senza script si vede tutto, come in 1.59.0: il modo di sbagliare è
  quello di prima, non un riquadro chiuso per sempre.
- **Dove partire chiuso lo decide il DS**, con la variabile `--rg-floor-fold-start` (`open` / `closed`):
  - al telefono (≤ 680 px) `closed` per tutti;
  - sotto 1024 px (telefono e tablet verticale) `closed` anche per le misure (`rg-floor-locked`): sul tablet
    verticale il disegno resta aperto, le misure si richiudono e le card arrivano prima;
  - **mai** per una `rg-floor-card--todo` (es. «DAVANTI non entra nella pressa») né per un riquadro con un
    valore [`rg-changed`](changed.md) dentro: restano aperti a ogni larghezza. Non si nasconde ciò che manca o
    è cambiato.
- **Lo script** — tre righe, subito dopo la schermata (nella piattaforma, in fondo a
  `templates/avanzamento_reparto.html`). Legge la variabile al caricamento e chiude quelli che il DS vuole
  chiusi; dopo, aperto o chiuso lo decide chi tocca (girare il tablet non li richiude):

  ```html
  <script>
  /* rg-floor-fold: chiude al caricamento i riquadri che il DS vuole chiusi a questa larghezza. */
  document.querySelectorAll("details.rg-floor-fold[open]").forEach(function (d) {
    if (getComputedStyle(d).getPropertyValue("--rg-floor-fold-start").trim() === "closed") { d.open = false; }
  });
  </script>
  ```

- **Niente link dentro il `<summary>`**: il `<summary>` è già un bottone. «Modifica» delle misure va in fondo a
  `__content` (il DS lo allinea a destra).
- **Il succo dice l'essenziale**: la resa («1 prodotto per pressata», «non ci sta intero: 2 pressate»), il
  numero di parti. Non ripete il titolo.
- **Solo per ciò che si guarda una volta**: disegno, misure chiuse. Le righe della scheda (le card coi valori)
  non si richiudono: sono il lavoro.
- In modifica (`?cambia=misure`) la pagina mette la `rg-floor-card--editing` come prima, non un `<details>`.

## Struttura

Il disegno della pressa:

```html
<details class="rg-floor-card rg-floor-fold" open>
  <summary class="rg-floor-fold__summary">
    <h2 class="rg-floor-card__title" id="piano-titolo">Il prodotto nella pressa · a cassetto</h2>
    <span class="rg-floor-fold__hint">1 prodotto per pressata</span>
  </summary>
  <div class="rg-floor-fold__content">
    <div class="rg-bed-layout"><svg class="rg-bed-layout__plan" viewBox="-1 -1 82 52" width="100%" role="img" aria-label="Piano 80 × 50 cm: 1 prodotto per pressata.">…</svg></div>
    <p class="rg-floor-card__label">Piano 80 × 50 cm · margine 2 cm · 1 prodotto per pressata</p>
  </div>
</details>
```

Con una parte che non entra (resta aperto: è `--todo`):

```html
<details class="rg-floor-card rg-floor-card--todo rg-floor-fold" open>
  <summary class="rg-floor-fold__summary">
    <h2 class="rg-floor-card__title" id="piano-titolo">Il prodotto nella pressa · a cassetto</h2>
    <span class="rg-floor-fold__hint">DAVANTI - DIETRO non entra</span>
  </summary>
  <div class="rg-floor-fold__content">
    <p class="rg-floor-card__alert"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-avviso"></use></svg>DAVANTI - DIETRO non entra nella pressa.</p>
    <div class="rg-bed-layout rg-bed-layout--over">…</div>
  </div>
</details>
```

Le misure chiuse:

```html
<details class="rg-floor-locked rg-floor-fold" open>
  <summary class="rg-floor-fold__summary">
    <h2 class="rg-floor-locked__title" id="misure">Misure delle parti · dal ricamo</h2>
    <span class="rg-floor-fold__hint">5 parti</span>
  </summary>
  <div class="rg-floor-fold__content">
    <div class="rg-table-wrap"><table class="rg-floor-locked__table"><tbody>
      <tr><th scope="row">DAVANTI - DIETRO</th><td>46,7 × 85,4 cm</td></tr>
      <!-- … -->
    </tbody></table></div>
    <a class="rg-floor-locked__edit" href="?cambia=misure#misure" aria-describedby="misure">Modifica</a>
  </div>
</details>
```

La pagina intera: `examples/rg-floor-pressatura.html`.
