# Floor locked (scritto altrove, chiuso) — proposta 1.59.0

## Scopo

Sul [tablet di reparto](floor.md), i dati che questa fase **usa ma non scrive**: le **misure delle parti**,
che vengono dal ricamo. Chi pressa le deve vedere, non deve cambiarle per sbaglio. Bordo **tratteggiato**,
tutto in grigio, titolo maiuscolo piccolo («Misure delle parti · dal ricamo»), e un collegamento discreto
«Modifica» a destra: per cambiarle serve un gesto in più. Dentro, una tabellina nome / valore, valori mono
allineati a destra.

## Varianti

Nessuna.

| Elemento | Cosa porta |
| --- | --- |
| `rg-floor-locked` | Il riquadro tratteggiato, fondo bianco. |
| `rg-floor-locked__head` | Titolo a sinistra, «Modifica» a destra. |
| `rg-floor-locked__title` | `<h2>` maiuscolo 14, con la provenienza («· dal ricamo»). Un'icona davanti (`> .rg-icon`) è prevista. |
| `rg-floor-locked__edit` | Il collegamento «Modifica»: piccolo e grigio a vedersi, bersaglio alto 56. |
| `rg-floor-locked__table` | La `<table>`: `<th scope="row">` il nome, `<td>` il valore (mono, a destra, non va a capo). |

## Uso e limiti

- **Dire sempre da dove vengono** nel titolo («· dal ricamo»): è la ragione per cui sono chiusi.
- **Il lucchetto manca nel set** (rg-icons). Finché non c'è, il «chiuso» lo dicono il tratteggio, il grigio e
  il titolo; quando arriva, va come primo figlio di `rg-floor-locked__title`.
- **Tratteggio ≠ «da aggiungere».** Il bottone tratteggiato di [«Chi sei?»](floor-who.md) è un'altra cosa:
  lì è un bottone con ＋ e una frase, qui un riquadro con una tabella grigia.
- **Lungo l'elenco**: le prime 3–4 righe e poi «e altre 2 parti», senza valore. «Modifica» porta alla pagina
  completa.
- **Fondo bianco**, non il rientrante: sul fondo di pagina una superficie rientrante non si posa (regole §6).
- **Che si richiude** (da 1.60.0): lo stesso riquadro su un `<details class="rg-floor-locked rg-floor-fold">`,
  col titolo nel `<summary>` e «Modifica» **in fondo** al contenuto (un collegamento non va dentro il
  `<summary>`). Parte chiuso al telefono e sul tablet verticale, aperto da 1024 px. Vedi [floor-fold](floor-fold.md).

## Struttura

```html
<section class="rg-floor-locked" aria-labelledby="misure">
  <div class="rg-floor-locked__head">
    <h2 class="rg-floor-locked__title" id="misure">Misure delle parti · dal ricamo</h2>
    <a class="rg-floor-locked__edit" href="/reparto/prodotti/441/misure" aria-describedby="misure">Modifica</a>
  </div>
  <table class="rg-floor-locked__table">
    <tbody>
      <tr><th scope="row">DAVANTI - DIETRO</th><td>46,7 × 85,4 cm</td></tr>
      <tr><th scope="row">LATO · 2 pezzi</th><td>19,8 × 34,4 cm</td></tr>
      <tr><th scope="row">e altre 2 parti</th><td></td></tr>
    </tbody>
  </table>
</section>
```
