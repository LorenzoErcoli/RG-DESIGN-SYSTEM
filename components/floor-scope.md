# Floor scope (per cosa valgono questi valori) — proposta 1.66.0

## Scopo

Sul [tablet di reparto](floor.md), **in fondo** alla schermata, dopo le card e dopo «Aggiungi pressata»: dice
se i valori della fase valgono **solo per la parte** o per **tutto il prodotto**, e porta il gesto per passare
da una cosa all'altra.

Fino alla 1.65.0 era una [riga da cambiare](floor-setting.md) uguale alle altre, in alto. Lorenzo, 02/12: «lo
metterei in fondo e lo renderei un po' più diverso, soprattutto se attivo». Non è un parametro della fase: è
una dichiarazione su **tutto quello che sta sopra**, e il blocco si vede così.

## Varianti

| Classe | Stato | Segno |
| --- | --- | --- |
| `rg-floor-scope` | **non attivo**: «Solo Tomaia» | Una **riga**, non un riquadro: niente fondo né contorno, un filetto nero da 2 px largo quanto la colonna e il doppio dell'aria sopra (32; 24 al telefono). Valore a 20. Il bottone a destra. |
| `rg-floor-scope--active` | **attivo**: «Tutto il prodotto» | **Blocco pieno nero**, testo bianco, valore a 36 (28 al telefono) con l'icona `conferma` in un **tondo bianco**. Il bottone, di solo contorno bianco, sotto il valore. |

| Elemento | Cosa porta |
| --- | --- |
| `rg-floor-scope` | Il blocco: `<section>` con `aria-labelledby` verso etichetta e valore. |
| `rg-floor-scope__label` | «Questi valori valgono per», maiuscolo 14 (12 al telefono). |
| `rg-floor-scope__value` | «Solo Tomaia», o l'icona `conferma` + «Tutto il prodotto». L'icona si scrive **solo** in `--active`. |
| `rg-floor-scope__note` | Facoltativa: una riga, 16 (14 al telefono), «Una fase sola con tutte le parti dentro». |
| `rg-floor-scope__action` | Facoltativa: la `<form>` (o un `<div>` con un link) che contiene **un** `rg-button`. La classe sta sul contenitore, non sul bottone. |

## Uso e limiti

- **Ultimo figlio di `rg-floor__work`**, dopo tutto il resto. In orizzontale (≥ 1024 px) è quindi in fondo alla
  colonna di destra, sotto le card; in verticale e al telefono è l'ultimo blocco della pagina.
- **Uno solo per schermata.**
- **Da cosa si distingue, attivo.** Da [`rg-side-mark--davanti`](side-mark.md) (nero pieno anche lui): quello è
  piccolo, maiuscolo, largo quanto la parola. Da «Fatta» nella barra in fondo: quella è un bottone in una barra
  bianca, testo centrato, icona senza tondo; qui il testo sta a sinistra, con l'etichetta sopra e la nota sotto,
  e il blocco è largo quanto la colonna.
- **Non si tocca il blocco, si tocca il bottone.** Il tondo è un segno, non una casella.
- **Il bottone** è un `rg-button rg-button--secondary`. Dentro `--active` il DS lo ridisegna di solo contorno
  bianco qualunque variante porti (bianco su nero 21:1; hover pieno bianco; fuoco **bianco**). Niente
  `rg-button--danger` qui dentro: perderebbe il rosso. Alto 56 sul tablet; al telefono 44 da spento e 48,
  largo quanto il blocco, da attivo.
- **Il bottone dice il valore che si prende** («Tutto il prodotto», «Solo Tomaia»), con `aria-describedby`
  verso l'etichetta.
- **Contrasti sul nero**: valore e bottone 21:1, etichetta e nota (`neutral-200`) 15,6:1.
- **Nomi lunghi.** Il valore va a capo fra le parole; il bottone, da spento, non supera metà riga.
- **Nero e non ambra.** In ufficio «tutto il prodotto» è [`rg-scope-band`](scope.md), ambra. Sul tablet vale la
  regola della famiglia (colore solo per ciò che è cambiato o manca) e l'ambra sta a 10° di tinta dal giallo del
  [cambiato](changed.md): nella stessa schermata sarebbero due gialli con due significati. Resta la stessa
  parola; la tinta la sostituisce la figura piena.
- **Misurato** con `examples/rg-floor-scope.html` in Chrome, con nota e bottone: spento 98 px a 375, 88 a 820,
  1024 e 1180; attivo 188 a 375, 196 a 820, 1024 e 1180 (128 a 1024 senza nota né bottone). Nessuno sforamento in
  larghezza, neanche a 320.

## Struttura

Attivo:

```html
<section class="rg-floor-scope rg-floor-scope--active" aria-labelledby="vale-per vale-per-valore">
  <p class="rg-floor-scope__label" id="vale-per">Questi valori valgono per</p>
  <p class="rg-floor-scope__value" id="vale-per-valore"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-conferma"></use></svg>Tutto il prodotto</p>
  <p class="rg-floor-scope__note">Una fase sola con tutte le parti dentro</p>
  <form class="rg-floor-scope__action" method="post" action="…">
    <button class="rg-button rg-button--secondary" type="submit" aria-describedby="vale-per">Solo Tomaia</button>
  </form>
</section>
```

Non attivo:

```html
<section class="rg-floor-scope" aria-labelledby="vale-per vale-per-valore">
  <p class="rg-floor-scope__label" id="vale-per">Questi valori valgono per</p>
  <p class="rg-floor-scope__value" id="vale-per-valore">Solo Tomaia</p>
  <form class="rg-floor-scope__action" method="post" action="…">
    <button class="rg-button rg-button--secondary" type="submit" aria-describedby="vale-per">Tutto il prodotto</button>
  </form>
</section>
```
