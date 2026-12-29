# Choice (scegliere) — casella, pallino, riquadri e interruttori

## Scopo

Rispondere a una domanda chiusa: una fra poche, sì o no, più voci da un elenco. Ogni domanda ha il **suo**
controllo, così si capisce che cosa si sta scegliendo prima di leggere. Dalla 1.71.0 (proposta): «questi bottoni
di selezione non mi fanno impazzire in generale» (Lorenzo, 29/12).

## Quale controllo per quale domanda

| La domanda | Il controllo |
| --- | --- |
| Una fra 2–4, con una spiegazione o conseguenze da confrontare | `rg-choice-card` |
| Una fra 2–4, parole corte, senza spiegazione | `rg-choice` col radio, in fila |
| Una fra tante | `rg-select`; se sono molte, con la ricerca ([`rg-lookup`](lookup.md)) |
| Sì o no che vale subito | `rg-toggle` |
| Sì o no dentro un modulo | `rg-toggle--row`: vale **quando si preme il bottone** |
| Più voci da un elenco, tabelle, righe fitte | `rg-choice` con la casella |
| Conferma di una conseguenza («sposta all'altro cliente») | `rg-choice` con la casella, mai un interruttore |
| Cambiare vista | [`rg-segmented`](forms.md#segmented-control-rg-segmented) |
| Tablet di reparto | [`rg-floor-choice`](floor-choice.md) |

**L'interruttore in un modulo vale quando si preme il bottone.** Fuori da un modulo un interruttore vale subito;
dentro no: niente si salva finché non si preme «Duplica la parte», «Salva», «Crea». Quindi:

- il modulo ha **sempre** il suo bottone, con il verbo di ciò che succede;
- nello stesso modulo **non si mescolano** interruttori che valgono subito e interruttori che aspettano;
- un interruttore che vale subito sta fuori dai moduli, e la pagina dice che ha salvato.

## Varianti

| Classe | Cosa è |
| --- | --- |
| `rg-choice` | Casella o pallino con la sua parola: 20 px, disegnati dal DS sul campo vero. |
| `rg-choice-cards` > `rg-choice-card` | Riquadri: una fra 2–4, ognuna con `__title` e il suo aiuto. Si tocca tutto il riquadro. |
| `rg-toggle` | [Interruttore](forms.md#toggle-rg-toggle) in linea. |
| `rg-toggle-list` > `rg-toggle rg-toggle--row` | Interruttori in riga: `__text` con `__title` e aiuto a sinistra, interruttore a destra. |

| Stato | `rg-choice` | `rg-choice-card` | `rg-toggle--row` |
| --- | --- | --- | --- |
| no | casella o tondo vuoto | bordo grigio, tondo vuoto | pomello a sinistra |
| sì | spunta, o anello pieno | bordo doppio nero, anello pieno | pomello a destra, pista nera |
| fuoco | contorno nero sul segno | contorno nero sul riquadro | contorno nero sulla pista |
| spento | testo grigio, segno chiaro | fondo e testo grigi | fondo e testo grigi |

## Uso e limiti

- **Il campo è sempre quello vero** (`radio`, `checkbox`): stessi `name` e `value`, Tab, frecce e Spazio del browser,
  nessuno script. Passare da `rg-choice` a un riquadro o a un interruttore non cambia ciò che arriva al server.
- **Una casella spenta (`disabled`) non parte col modulo**: per il server è un «no». Se lo spento deve valere
  «sì», serve un campo `hidden`.
- **Spento, col perché.** Il motivo sta nell'aiuto, visibile, collegato con `aria-describedby`: un campo spento non
  prende il fuoco, quindi il motivo non può stare in un tooltip. Se lo stato dipende da un'altra scelta, la pagina
  cambia insieme `disabled`, la spunta e la frase.
- **I riquadri stanno in un `<fieldset>` con `<legend>`**: è la domanda. Da cinque opzioni in su, `rg-select`.
- **`aria-labelledby` sul titolo e `aria-describedby` sull'aiuto**: senza, il nome del campo sarebbe tutto il testo
  del riquadro.
- **L'aiuto di `rg-choice`** è un `rg-field__help` subito dopo l'etichetta, dentro `rg-field`: rientra da solo sotto
  il testo. Un paragrafo `rg-small` sciolto resta a filo.
- **Bersagli.** Riquadri e righe superano i 40 px. `rg-choice` è alto 24 col mouse: è l'eccezione dichiarata per
  tabelle e righe fitte (WCAG 2.5.8 chiede 24). Al tocco (`pointer: coarse`) tutti salgono a 44, anche `rg-toggle`.
- **Un link nell'aiuto** di una riga o di un riquadro funziona come link e non sceglie.
- Le caselle dei filtri (`rg-filter__option`) restano quelle del browser: sono un altro componente.
- Richiede `:has()`, già usato nel DS.

## Struttura

Casella e pallino, in fila o con l'aiuto:

```html
<label class="rg-choice"><input type="checkbox" name="fase" value="12"> Pressatura</label>

<div class="rg-field">
  <label class="rg-choice"><input type="checkbox" name="sposta" value="1" aria-describedby="sposta-aiuto"> Sposta il numero all'altro cliente</label>
  <small class="rg-field__help" id="sposta-aiuto">Il prodotto di prima prende un numero nuovo.</small>
</div>
```

Una fra due, spiegata:

```html
<fieldset class="rg-form-row__group">
  <legend class="rg-form-row__legend">Fasi, tranne il ricamo</legend>
  <div class="rg-choice-cards">
    <label class="rg-choice-card">
      <span class="rg-choice-card__text">
        <span class="rg-choice-card__title" id="fasi-comune">Tutto il prodotto: una fase sola per le due parti</span>
        <small class="rg-field__help" id="fasi-comune-aiuto">Si scrive e si conta una volta sola.</small>
      </span>
      <input type="radio" name="fasi" value="comune" aria-labelledby="fasi-comune" aria-describedby="fasi-comune-aiuto" checked>
    </label>
    <label class="rg-choice-card">
      <span class="rg-choice-card__text">
        <span class="rg-choice-card__title" id="fasi-uguali">Parametri uguali: una fase per ogni parte, tenute uguali</span>
        <small class="rg-field__help" id="fasi-uguali-aiuto">Un parametro cambiato su una parte cambia anche sull'altra.</small>
      </span>
      <input type="radio" name="fasi" value="uguali" aria-labelledby="fasi-uguali" aria-describedby="fasi-uguali-aiuto">
    </label>
  </div>
</fieldset>
```

Sì o no, spiegato:

```html
<div class="rg-toggle-list">
  <label class="rg-toggle rg-toggle--row">
    <span class="rg-toggle__text">
      <span class="rg-toggle__title" id="scheda-nome">Porta anche la scheda con tutti i parametri</span>
      <small class="rg-field__help" id="scheda-aiuto">Senza, il ricamo arriva vuoto.</small>
    </span>
    <input type="checkbox" role="switch" name="scheda" value="1" aria-labelledby="scheda-nome" aria-describedby="scheda-aiuto" checked>
    <span class="rg-toggle__track"></span>
  </label>
</div>
```

Sì o no, spento col perché:

```html
<label class="rg-toggle rg-toggle--row">
  <span class="rg-toggle__text">
    <span class="rg-toggle__title" id="collega-nome">Collega il ricamo a quello di TOMAIA DX</span>
    <small class="rg-field__help" id="collega-aiuto">Senza la scheda il ricamo è vuoto e non si può collegare.</small>
  </span>
  <input type="checkbox" role="switch" name="collega" value="1" aria-labelledby="collega-nome" aria-describedby="collega-aiuto" disabled>
  <span class="rg-toggle__track"></span>
</label>
```
