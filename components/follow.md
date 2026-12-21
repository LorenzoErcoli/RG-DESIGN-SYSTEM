# La fase del modello (`rg-follow-band` / `rg-follow-mark`)

## Scopo

Dire che questa fase, in questa **variante colore**, **segue il modello**: fasi, tempi, parametri e
stop vengono dal modello e si cambiano lì; il colore tiene **i suoi fili e i suoi materiali**. Chi apre
la fase di un colore deve capire subito due cose: che lì non si cambiano i tempi, e **dove** si
cambiano.

Dalla 1.69.0. Nasce dai colori collegati della piattaforma: un modello
(es. `RG20260463-2P`) e i suoi colori (`GIRIGIOGRIGI`, `MARRONEMARRO`), che si riallineano al modello
a ogni salvataggio.

> «Funziona, vedo Modello di GIRIGIOGRIGI e MARRONEMARRO — a livello di interfaccia questa cosa è
> brutta, e poi quando apro le fasi dovrei vedere qualcosa. Usiamo un colore nuovo per indicare questa
> cosa, suggerisco un azzurro, stile la chip di tutto il prodotto.» (Lorenzo, 21/12)

È il **terzo segno di ruolo** del DS, con la stessa figura degli altri due:

| Segno | Cosa dice | Colore | Figura |
| --- | --- | --- | --- |
| [`rg-scope-band` / `rg-scope-mark`](scope.md) | la fase è **di tutto il prodotto**, si conta una volta | ambra `--rg-color-scope` | nessun segno; filetto **forte** sotto la fascia |
| [`rg-twin-band` / `rg-twin-mark`](twin.md) | la **stessa** fase su altre parti: parametri uguali, tempi no | verde `--rg-color-twin` | il segno di **uguale** (due filetti orizzontali) |
| `rg-follow-band` / `rg-follow-mark` | la fase di questo colore **viene dal modello** | azzurro `--rg-color-follow` | il **ramo** (un angolo di due filetti, sinistra e sotto) |

Non è un valore dell'asse ambito/gemella, è un asse suo: una fase di tutto il prodotto, o una gemella,
può stare in un colore che segue il modello. Per questo le fasce **si impilano** (vedi
[Convivenza](#convivenza-con-le-altre-fasce)).

## Varianti

| Classe | Misura | Dove |
| --- | --- | --- |
| `rg-follow-band` | **fascia**, da bordo a bordo | in testa al blocco della fase a schermo (`rg-phase-panel`) |
| `rg-follow-mark` | **timbro** in linea | nella riga dell'elenco delle fasi (`rg-step__headline`), accanto ai chip in un `rg-cluster`, nel sottotitolo di `rg-section-card`, in `rg-phase-panel__name` dove la fascia non ci sta |
| `rg-follow-band--own` / `rg-follow-mark--own` | la variante **quieta**: «solo di questo colore» | dove fasi del modello e fasi proprie del colore convivono nella stessa vista |

| Elemento | Quando |
| --- | --- |
| `rg-follow-band__text` | La dichiarazione: «Fase del modello MARRONE-GRIGIO». Grassetto, maiuscolo dal CSS. |
| `rg-follow-band__note` | **Obbligatoria**: cosa si cambia dove. «Tempi, parametri e stop si cambiano lì · qui fili, materiali e i loro colori». Può finire con **un** link: «Apri la fase nel modello». |

**Stati.** La fascia e il timbro non hanno stati: non sono interattivi. L'unico elemento interattivo è
il link nella nota, con gli stati di un link: riposo (sottolineato, nero), passaggio (sottolineatura
da 2 px), focus (l'anello globale di `rg-core`, nero da 2 px: 12,60:1 sull'azzurro). Niente
disabilitato: se il modello non si può aprire (permessi), il link non si scrive e resta la nota.

### `--own`: solo di questo colore

La fase che **non segue** il modello: quella che il colore ha e il modello no, o quella che il
colore ha «reso solo sua» (staccata) e che il modello non cambia più. È il caso **quieto**, come
[`rg-scope-mark--part`](scope.md): niente campitura azzurra, niente ramo. Il timbro è bianco col
filetto medio; la fascia ha il fondo rientrante (`--rg-color-surface`) e il filetto medio sotto.

Si usa **solo dove le due cose convivono** — l'elenco delle fasi di un colore, dove quasi tutte seguono
il modello e una no. Altrove non si marca: marcare tutto equivale a non marcare niente.

## Il colore: `--rg-color-follow`

```
--rg-color-follow: #7dd3fc;  --rg-color-follow-text: var(--rg-color-black);
```

- **Azzurro chiaro e saturo**: tinta 199°, saturazione 95%, luce 74%.
- **Lontano dai due blu che c'erano per saturazione e luce, non per tinta.** Il powder blue
  `--rg-color-accent-blue` (`#aabcc7`, 203°) è un grigio-azzurro spento (S 21%) e compare come
  **pallino tondo** dei fili; `--rg-color-info` (`#36596b`, 200°) è un blu **scuro** (L 32%), lo stato
  informativo e il colore della seconda parte. Qui una **campitura rettangolare** chiara e piena col
  contorno nero: tinta piena **e** figura diverse.
- **Testo nero obbligatorio, e i due token sono una coppia**: nero su `#7dd3fc` = **12,60:1**, bianco =
  1,67:1. Chi cambia il primo ricalcola il secondo.
- **Un ruolo solo**, come `--rg-color-scope` e `--rg-color-twin`: **mai** azione, navigazione, focus,
  testo, stato. Il link della fascia è nero, non azzurro. **Mai da solo.**

### I tre segnali, e uno solo è il colore

1. **La parola**, contenuto del markup: resta anche senza CSS. Il maiuscoletto lo mette il CSS: nel
   markup si scrive in minuscolo.
2. **Il ramo**, generato dal DS: un angolo di due filetti neri da 2 px, a sinistra e sotto — la riga
   che in un albero di cartelle scende dal genitore e piega verso il figlio. È fatto di **bordi**, che
   si stampano anche dove la campitura cade. È ciò che separa i tre timbri **in fotocopia**, dove
   l'azzurro (L\* 81), il verde (78) e l'ambra (72) sono quasi lo stesso grigio: ambito senza segno,
   uguale con due filetti orizzontali, modello col ramo. **Non è l'icona `collega`**: quella dice
   un'azione («collega»), questo un'appartenenza.
3. **Il filetto sotto la fascia**, nero **hairline** come quello del gemellaggio: il fatto più forte
   della pagina resta l'ambito, che ha il filetto forte.

## Convivenza con le altre fasce

**Ordine dei figli di `rg-phase-panel`** — di chi è la fase, come è tenuta fra le parti, da dove viene,
chi la esegue:

1. `rg-scope-band` — ambito (se è di tutto il prodotto);
2. `rg-twin-band` — uguale (se è gemella);
3. `rg-follow-band` — modello (se il colore segue un modello);
4. `rg-dept-band.rg-phase-panel__band` **oppure** `rg-phase-panel__department` — reparto;
5. `rg-phase-panel__head`, poi `__body`, poi `__foot`.

- Gli **angoli alti** li prende solo il primo figlio; ciò che segue una fascia è **squadrato**.
- Dentro `rg-phase-panel` la fascia rientra di 24 px (`--rg-space-6`) come la testa, 16 sotto i 680 px:
  la parola cade sul filo del titolo.
- Fra una fascia e l'altra c'è solo il filetto di quella sopra: ambra → filetto forte → verde →
  hairline → azzurro → hairline → reparto.

## Uso e limiti

- **Si nomina il modello**, non questo colore: «Fase del modello MARRONE-GRIGIO» letto dalla fase del
  colore GRIGIO. Il timbro: «Segue il modello MARRONE-GRIGIO», o «Segue il modello» dove il nome è già
  in pagina.
- **La nota dice cosa si cambia dove**, ed è metà del significato: «Tempi, parametri e stop si
  cambiano lì · qui fili, materiali e i loro colori». Un segno che dicesse solo «del modello»
  lascerebbe credere che il colore non abbia niente di suo.
- **Il link è ammesso, e uno solo**: «Apri la fase nel modello», alla fine della nota. È un `<a>`
  semplice dentro `rg-follow-band__note` (nessuna classe): nero, sottolineato, alto 40 px (44 al tocco)
  senza padding sui lati. Con il link la fascia stringe il padding verticale da 8 a 4 px. Ambito e
  uguale restano **non interattivi**: lì non c'è un altro posto dove andare.
- **Il timbro non è mai un link.** Nella riga d'elenco sta dentro il toggle (`rg-step__toggle`), e un
  link dentro un bottone non si può: cliccabile è la riga.
- **Non si ripete.** Nella riga basta il timbro, nella testa del pannello basta la fascia. Con la
  fascia in testa, `rg-phase-panel__kind` non ripete «del modello».
- **Dove sta il timbro**:
  - nella riga d'elenco, in `rg-step__headline`, nella riga `rg-cluster` dei segni, **dopo**
    `rg-step__role`, `rg-scope-mark` e `rg-twin-mark`: prima ciò che accade nella parte, poi fra le
    parti, poi da dove viene la fase;
  - accanto ai chip, in un `rg-cluster`: il timbro (20 px) e il chip (32) si centrano sulla stessa
    riga; il timbro **non** è un chip e non si clicca;
  - nel sottotitolo di `rg-section-card` (`rg-section-card__subtitle`), in linea col testo: per dire
    che **tutta** la scheda (le fasi di un colore) viene dal modello. Lì è uno: non si ripete su ogni
    riga sotto, se non per marcare le eccezioni con `--own`.
- **Non è uno stato.** Non dice «bloccata» né «sola lettura»: i campi del colore (fili, materiali)
  restano modificabili e i campi del modello si mostrano come sola lettura con i mezzi di
  [forms](forms.md). La fascia spiega il perché, non lo sostituisce.
- **Accessibilità**: la fascia è un `<p>` fra i primi figli del blocco, quindi fra le prime cose
  lette. Il timbro dentro il toggle entra nel nome accessibile («3 Ricamo SEGUE IL MODELLO
  MARRONE-GRIGIO»): non nasconderlo con `aria-hidden`. Il ramo è un pseudo-elemento vuoto. Il link ha
  un testo che dice dove porta: non serve `aria-label`.

## Sul foglio stampato: no

Segno da **schermo**. Il reparto lavora la fase che ha davanti, da qualunque scheda venga: «segue il
modello» è un fatto d'ufficio, come il gemellaggio. `rg-follow-band` e `rg-follow-mark` **non** sono
nell'elenco `print-color-adjust: exact` di `rg-utilities.css`: se una pagina a schermo viene stampata,
la campitura cade e restano la parola e il ramo.

## Struttura

### 1. In testa al blocco della fase (a schermo)

```html
<article class="rg-phase-panel">
  <p class="rg-follow-band">
    <span class="rg-follow-band__text">Fase del modello marrone-grigio</span>
    <span class="rg-follow-band__note">Tempi, parametri e stop si cambiano lì · qui fili, materiali e i loro colori · <a href="/prodotti/RG20260463-2P/fasi/3">Apri la fase nel modello</a></span>
  </p>
  <p class="rg-phase-panel__department">
    <span class="rg-dept-label"><span class="rg-dept-mark rg-dept-mark--ricamo rg-dept-mark--quiet" aria-hidden="true"></span><span class="rg-dept-label__kind">Reparto</span> Ricamo</span>
  </p>
  <header class="rg-phase-panel__head">…</header>
  <div class="rg-phase-panel__body">…</div>
</article>
```

### 2. Le fasce impilate

```html
<article class="rg-phase-panel">
  <p class="rg-scope-band"><span class="rg-scope-band__text">Fase di tutto il prodotto</span><span class="rg-scope-band__note">Si compila una volta sola · nel costo conta una volta</span></p>
  <p class="rg-twin-band"><span class="rg-twin-band__text">Parametri uguali in dietro</span><span class="rg-twin-band__note">I tempi per pezzo sono di questa parte</span></p>
  <p class="rg-follow-band"><span class="rg-follow-band__text">Fase del modello marrone-grigio</span><span class="rg-follow-band__note">Tempi, parametri e stop si cambiano lì · qui fili, materiali e i loro colori · <a href="…">Apri la fase nel modello</a></span></p>
  <p class="rg-phase-panel__department">…</p>
  <header class="rg-phase-panel__head">…</header>
</article>
```

### 3. Solo di questo colore

```html
<p class="rg-follow-band rg-follow-band--own">
  <span class="rg-follow-band__text">Solo di questo colore</span>
  <span class="rg-follow-band__note">Il modello non ha questa fase · tempi e parametri si cambiano qui</span>
</p>
```

### 4. Il timbro nella riga dell'elenco

```html
<span class="rg-step__headline">
  <span class="rg-step__title">Ricamo</span>
  <span class="rg-cluster"><span class="rg-follow-mark">Segue il modello marrone-grigio</span></span>
  <span class="rg-step__meta">…</span>
</span>
```

Con altri segni: `<span class="rg-cluster"><span class="rg-step__role">…</span><span class="rg-twin-mark">…</span><span class="rg-follow-mark">…</span></span>`.
Per la fase propria del colore: `<span class="rg-follow-mark rg-follow-mark--own">Solo di questo colore</span>`.

### 5. Accanto ai chip, nel sottotitolo della scheda

```html
<div class="rg-cluster">
  <span class="rg-chip">Grigio</span>
  <span class="rg-follow-mark">Segue il modello marrone-grigio</span>
</div>

<header class="rg-section-card__header">
  <div class="rg-section-card__heading">
    <h2 class="rg-section-card__title">Fasi</h2>
    <p class="rg-section-card__subtitle">Colore GRIGIO <span class="rg-follow-mark">Segue il modello marrone-grigio</span></p>
  </div>
</header>
```

## Cosa deve fare l'app

- **Decidere una volta per colore** se segue un modello, e passarlo ai posti: fascia nel pannello della
  fase, timbro nell'elenco e nella testa della scheda.
- **Mantenere la promessa**: se la fascia dice «tempi, parametri e stop si cambiano lì», nel colore quei
  campi non si salvano (sola lettura), e il salvataggio del modello li riallinea.
- **Il link porta alla stessa fase nel modello**, non alla pagina del modello in generale.
- **`--own` solo per le fasi che non seguono il modello** (staccate, o che il modello non ha). Una
  fase del modello che nel colore ha solo fili diversi è ancora «del modello»: i fili sono già detti
  nella nota.
