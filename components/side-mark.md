# Side mark (il lato del pezzo) — proposta 1.59.0

## Scopo

«Rendi ben evidente DAVANTI o DIETRO» (Lorenzo, 01/12). In pressatura e in sabbiatura il **lato** è
l'informazione che conta di più: si pressa davanti, poi dietro, o tutti e due. Prima stava solo nel
titoletto piccolo della card. `rg-side-mark` lo dice da un metro e **anche senza leggere**, per **figura**:

- **Davanti = pieno**: rettangolo nero, parola bianca.
- **Dietro = vuoto**: contorno nero spesso (3 px), fondo bianco, parola nera.
- **Davanti e dietro** = i due segni affiancati, nell'ordine del lavoro, con «e» in mezzo.

Niente colore: non è il giallo del [cambiato](changed.md) né uno stato. Pieno contro vuoto è nero contro
bianco, quindi regge anche la fotocopia e la scala di grigi.

## Varianti

| Classe | Cosa |
| --- | --- |
| `rg-side-mark rg-side-mark--davanti` | Pieno. Testo: «Davanti». |
| `rg-side-mark rg-side-mark--dietro` | Vuoto. Testo: «Dietro». |
| `rg-side-mark rg-side-mark--entrambi` | Due `rg-side-mark__part` (il primo pieno, il secondo vuoto) con `rg-side-mark__and` («e») in mezzo. |
| `rg-side-mark--small` | La misura piccola: alto 24, parola a 12, contorno 2 px. Si aggiunge a una delle tre. |

| Misura | Altezza | Parola | Dove |
| --- | --- | --- | --- |
| grande (base) | 56 (48 al telefono; **36** nella testa della card, `rg-floor-card__head`, da 1.60.0) | 28 grassetto maiuscolo (20 al telefono; **16** nella testa della card) | la card del tablet, con `rg-floor-card__side` |
| `--small` | 24 | 12 grassetto maiuscolo | la colonna dei nomi di [rg-change-sheet](change-sheet.md), accanto a un nome |

## Uso e limiti

- **Nella card del tablet** il segno sta **in testa**: titoletto piccolo sopra («Pressata 1», «Sabbiatura»), poi
  il lato con `rg-floor-card__side`, poi l'avviso o i valori. Il titolo della sezione li comprende tutti e due:
  `aria-labelledby="id-titolo id-lato"`.
- **Nel foglio dei cambi** va **dentro** `rg-change-sheet__name`, dopo il nome: scende su una riga sua.
- **L'ordine di «davanti e dietro» è fisso**: davanti per primo (pieno), dietro per secondo (vuoto). Se il
  lavoro va al contrario, lo dice il titolo o la nota, non il segno.
- **La parola c'è sempre**: la figura serve a riconoscere da lontano, la parola a leggere da vicino e al
  lettore di schermo.
- **Non è una pastiglia di parte** ([part-mark](part-mark.md), tonda e colorata per posizione) né un timbro
  d'ambito ([scope](scope.md), campitura ambra): è un rettangolo in bianco e nero.
- **Con i colori forzati** il pieno resta pieno (`forced-color-adjust: none` solo sul pieno): è lui la differenza.
- Vale per ogni lavorazione che ha un lato del pezzo: oggi pressatura e sabbiatura.

## Struttura

```html
<p class="rg-side-mark rg-side-mark--davanti">Davanti</p>
<p class="rg-side-mark rg-side-mark--dietro">Dietro</p>
<p class="rg-side-mark rg-side-mark--entrambi"><span class="rg-side-mark__part">Davanti</span> <span class="rg-side-mark__and">e</span> <span class="rg-side-mark__part">Dietro</span></p>
```

Nella card del tablet:

```html
<section class="rg-floor-card" aria-labelledby="p2 p2-lato">
  <h2 class="rg-floor-card__title" id="p2">Pressata 2</h2>
  <p class="rg-floor-card__side rg-side-mark rg-side-mark--dietro" id="p2-lato">Dietro</p>
  <dl class="rg-floor-card__values">…</dl>
  <div class="rg-floor-card__actions">…</div>
</section>
```

Nel foglio dei cambi:

```html
<p class="rg-change-sheet__name">Pressata 2 <span class="rg-side-mark rg-side-mark--small rg-side-mark--dietro">Dietro</span></p>
```
