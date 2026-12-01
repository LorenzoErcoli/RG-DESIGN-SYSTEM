# Floor who («Chi sei?») — proposta 1.59.0

## Scopo

La prima schermata del [tablet di reparto](floor.md), subito dopo il QR: **chi lavora**. I nomi di chi usa
quel tablet in bottoni grandi (due colonne, 88 px, nome a 28 grassetto); chi ha lavorato **per ultimo** è in
nero pieno. Sotto, un bottone tratteggiato «＋ Non ci sei? Scrivi il tuo nome» che apre un campo e
«Aggiungi». In fondo, una nota piccola.

Si torna qui toccando il nome nella barra in alto (`rg-floor__who`).

## Varianti

| Classe | Cosa |
| --- | --- |
| `rg-floor-who__name--current` (o `aria-current="true"`) | Chi ha lavorato per ultimo: nero pieno, testo bianco. |

| Elemento | Cosa porta |
| --- | --- |
| `rg-floor-who` | La sezione. |
| `rg-floor-who__title` | «Chi sei?», 36 grassetto (28 al telefono). |
| `rg-floor-who__names` | L'elenco (`<ul>`) dei nomi, due colonne anche al telefono. |
| `rg-floor-who__name` | Un nome: `<button type="submit" name="nome" value="…">` (o `<a>`), alto 88 (72 al telefono). |
| `rg-floor-who__add` | Il `<details>`: il suo `<summary>` è il bottone tratteggiato. |
| `rg-floor-who__new` | Il `<form>` che si apre: `rg-input` da 64 e `rg-button--primary` «Aggiungi» (uno sotto l'altro al telefono). |
| `rg-floor-who__note` | La nota piccola, grigia. |

## Uso e limiti

- **Il nero pieno è una figura, non una tinta**: si distingue anche in bianco e nero, e `aria-current` lo dice
  al lettore di schermo. Uno solo.
- **Il tratteggio dice «si aggiunge»**, come `rg-chip--add`. Non confonderlo col tratteggio di
  [rg-floor-locked](floor-locked.md), che sta su un riquadro di dati e dice «chiuso»: lì c'è una tabella
  grigia, qui una frase col segno ＋ (icona `aggiungi`).
- **Senza JavaScript**: i nomi sono bottoni di un `<form>`, «Aggiungi» manda il suo. Il `<details>` si apre da
  solo.
- **Il campo** ha l'etichetta (nascosta: la dice il bottone sopra), `autocapitalize="words"` e
  `autocomplete="off"`.
- **Ordine dei nomi**: lo decide l'app (l'ultimo che ha lavorato primo, poi gli altri). Oltre i 12 nomi il
  tablet è usato da troppi: meglio dividere per reparto che allungare l'elenco.

## Struttura

```html
<section class="rg-floor-who" aria-labelledby="chi-sei">
  <h1 class="rg-floor-who__title" id="chi-sei">Chi sei?</h1>
  <form method="post" action="/reparto/chi-sei">
    <ul class="rg-floor-who__names">
      <li><button class="rg-floor-who__name rg-floor-who__name--current" type="submit" name="nome" value="Marco" aria-current="true">Marco</button></li>
      <li><button class="rg-floor-who__name" type="submit" name="nome" value="Luca">Luca</button></li>
    </ul>
  </form>
  <details class="rg-floor-who__add">
    <summary><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-aggiungi"></use></svg>Non ci sei? Scrivi il tuo nome</summary>
    <form class="rg-floor-who__new" method="post" action="/reparto/chi-sei/nuovo">
      <label class="rg-u-visually-hidden" for="nome-nuovo">Il tuo nome</label>
      <input class="rg-input" id="nome-nuovo" name="nome" autocomplete="off" autocapitalize="words" placeholder="Il tuo nome">
      <button class="rg-button rg-button--primary" type="submit">Aggiungi</button>
    </form>
  </details>
  <p class="rg-floor-who__note">Il nome scritto qui resta nell'elenco di questo tablet. In nero chi ha lavorato per ultimo.</p>
</section>
```
