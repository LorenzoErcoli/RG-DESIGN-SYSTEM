# Fasi del gruppo e pannello di fase (`rg-phase-switch` / `rg-phase-panel`)

## Scopo

La pagina di una **fase**. Se la fase è la **principale** di un gruppo di fasi collegate, da quella
pagina si compilano anche le collegate («Pressatura iniziale», «Forno finale», «Sabbiatura e
soffiatura finale»), e la pagina ha **due livelli**:

1. **Quale fase** del gruppo si compila: `rg-phase-switch`, linguette attaccate al pannello, sotto
   una graffa con la didascalia «Fasi del gruppo».
2. **Quale sezione** di quella fase: le `rg-tabs` di sempre, **dentro** il pannello `rg-phase-panel`.

Una fase **senza gruppo** usa lo stesso `rg-phase-panel`, senza linguette. La pagina di una fase ha
una forma sola; il gruppo aggiunge solo le linguette.

Dalla 1.17.0 il pannello è **il blocco della fase**. La sua testa porta il numero, la parola «Fase» e
il nome; le tab di sezione si attaccano sotto la testa, e il contorno chiude tutto. La testata della
pagina, sopra, si comprime e parla della parte. Vedi *La testa titolata (1.17.0)*.

Aggiunto in v1.16.0, rivisto prima del rilascio.

### Perché la prima forma è stata scartata

La prima proposta era una striscia di segmenti rigati sopra una testa «Stai compilando». Provata in
`rg-product-platform`, il responsabile l'ha giudicata così: *«questa testata con 2 cose strane che
non si capisce se sono fasi o altro non va bene»* e *«lo sfondo grigio è uguale al colore degli
hover, e quindi non si capisce niente»*. Due difetti veri:

- **I segmenti non dicevano che cosa erano, né che si potessero scegliere.** Erano due riquadri
  generici con dentro un numero.
- **Normale, hover e scelta si distinguevano di un grigio chiaro su un fondo grigio chiaro.**

La testa «Stai compilando» aggiungeva inoltre un livello di intestazione in una pagina che ne aveva
già troppi, e ripeteva il numero della fase.

### La forma attuale

- **Linguette attaccate al pannello.** La fase scelta è una linguetta bianca a bordo nero che si
  fonde con il pannello sotto, quindi il contenuto è evidentemente suo. Le altre fasi stanno
  dietro, solo contorno, sul fondo della pagina. È il raccoglitore: la forma dice da sola sia «si
  sceglie» sia «questo contenuto appartiene a quella».
- **Il fondo è il segno della scelta, e di nient'altro.** L'hover porta bordo e testo al nero e
  sottolinea il titolo; non cambia mai il fondo.
- **La graffa dell'elenco, ruotata.** Sopra le linguette c'è una quota da disegno tecnico: filo nero
  con i due capi, didascalia sul filo, dente che scende sulla principale. È lo stesso segno di
  [`rg-steps--grouped`](steps.md#gruppo-di-fasi-collegate-rg-steps--grouped), quindi chi arriva
  dall'elenco lo riconosce. La didascalia dice a parole che quelle linguette sono fasi.
- **Un pannello, niente section card dentro.** Le sezioni sono tab dentro il pannello e il loro
  contenuto sta direttamente sotto. Una `rg-section-card` per sezione sarebbe una superficie sollevata
  dentro un'altra, vietata dalle regole §6, e ripeterebbe come titolo l'etichetta della tab accesa.

### La testa titolata (1.17.0)

Provata la 1.16 nella pagina del ricamo, il giudizio è stato: *«la testata della fase non è chiara
per niente. […] Ricamo normale va sotto e va fatto capire che è una fase e deve avere qualche cosa
che mette insieme il titolo con quello che c'è sotto. E anche riferimento alla fase, il numero per
esempio di fase è scomparso»*. Il nome della fase stava nella testata della pagina, lontano dalle sue
tab, e il numero compariva solo se la parte aveva più fasi.

La forma:

1. **Testata della pagina compressa sulla parte** (`rg-page-header--compact`): percorso e una riga
   «Parte [pastiglia] DAVANTI · BOOK TOTE». Il filetto d'identità della parte sta qui.
2. **Blocco della fase** (`rg-phase-panel`), con la testa che fa da titolo:
   - `__num`: il numero, invertito, lo stesso segno di `rg-step__num` a fase aperta e della
     linguetta scelta, e lo stesso numero (la posizione nella sequenza della parte);
   - `__kind`: «Fase 2 di 4», più la relazione se c'è («Principale · con la 3»);
   - `__title`: il nome;
   - a destra lo stato e il reparto; sotto, su una riga intera, il riepilogo (`__meta`).
3. **Le tab di sezione attaccate sotto la testa** (`rg-phase-panel__sections` sulla `rg-tabs`):
   corrono da bordo a bordo, e la testa perde il suo filetto.
4. **Il contorno nero chiude** testa, tab, contenuto e piede. È la «cosa che mette insieme il titolo con
   quello che c'è sotto»: una regione comune, non un segno in più.
5. **Nel piede** i gesti sulla fase, «Elimina fase» compreso, anche per il ricamo.

**In un gruppo non cambia disegno:** stesso blocco, con le linguette sopra. Il titolo sta sia sulla
linguetta sia nella testa, ed è voluto: la linguetta è il comando per scegliere, la testa è il titolo
di ciò che si compila. Rivede la regola 1.16 «il titolo non si ripete nel pannello».

**Scartata: la linguetta unica.** Si era valutato di dare una linguetta anche alla fase da sola, come
titolo attaccato al pannello: nessuna ripetizione, e lo stesso segno del gruppo. Ma una linguetta sola
si legge come una scelta senza alternative, e il suo titolo a 14 px non regge da titolo della pagina.

**Intestazioni.** Un solo `<h1>` per pagina:
- **pagina di una fase**: il `__title` del blocco è `<h1>`, e la testata compressa non ha titoli;
- **pagina di un gruppo**: un `<h1 class="rg-u-visually-hidden">` nella testata compressa («Fasi del
  gruppo di Pressatura, parte DAVANTI»), e ogni `__title` è `<h2>`.

In entrambi i casi il titolo porta il numero in un prefisso nascosto alla vista («Fase 2: »), perché
`__num` e `__kind` stanno fuori dall'intestazione.

### Perché non `rg-tabs`, non `rg-segmented`

- `rg-tabs` è il secondo livello. Usarla anche per il primo è il difetto da cui il componente nasce.
- `rg-segmented` sceglie fra poche opzioni brevi con `aria-pressed` e un target compatto. Una fase
  ha numero, ruolo e titolo, e pilota un pannello: serve un tablist.

## Varianti

**Fasi del gruppo**

| Classe | Ruolo |
| --- | --- |
| `rg-phase-switch` | Contenitore: didascalia + linguette. Posa sul fondo di pagina. |
| `rg-phase-switch__caption` | Didascalia sul filo della graffa: «Fasi del gruppo · si salvano insieme». Etichetta il tablist (`id` + `aria-labelledby`). |
| `rg-phase-switch__tabs` | Il `role="tablist"`. Il DS ci disegna sopra la graffa. |
| `rg-phase-switch__item` | Linguetta-fase: `<button role="tab">`. Scelta con `aria-selected="true"` (o `is-active`). |
| `rg-phase-switch__item--principal` | Linguetta della principale: il DS disegna il dente dalla graffa al suo numero. |
| `rg-phase-switch__num` | Numero di posizione nella sequenza della parte. |
| `rg-phase-switch__title` | Titolo della fase. **Proposta 1.21.0**: figlio diretto della linguetta (senza `__text`), senza tessera del reparto, con il ruolo nascosto alla vista in coda (`Pressatura<span class="rg-u-visually-hidden">, principale</span>`). |
| `rg-phase-switch__aside` | Un solo badge: `rg-badge--count` con il **numero nudo** e «da compilare» nascosto alla vista, o `rg-badge--unresolved` («1 errore», a parole). Fase completa: niente. |
| `rg-phase-switch__text` | **Superato sulla linguetta dalla proposta 1.21.0.** Colonna di ruolo e titolo. Resta nel CSS. |
| `rg-phase-switch__role` | **Superato sulla linguetta dalla proposta 1.21.0** (il ruolo sta nella testa del pannello, `__kind`). «Principale», «Collegata · dopo la 2». Resta nel CSS. |

Variabile: `--rg-phase-switch-ground`, il fondo dietro la didascalia (default
`--rg-color-background`). Si imposta solo se la striscia posa su un'altra superficie.

**Pannello di fase**

| Classe | Ruolo |
| --- | --- |
| `rg-phase-panel` | La fase. Con le linguette è anche il `role="tabpanel"` (`rg-phase-panel rg-tabpanel`). |
| `rg-phase-panel__head` | Testa del blocco. Dalla 1.62.0 a righe intere, in quest'ordine: titolo (`__heading`, che dalla 1.65.0 porta in fondo la tendina «Azioni», `__menu`), avvisi (`__gestures`, solo se ce n'è uno), titoletto (`__purpose`), riepilogo (`__summary`), documento (`__document`). Vedi *La tendina nell'angolo (1.65.0)*. |
| `rg-phase-panel__heading` | (1.17.0) Numero, etichetta e nome; dalla 1.65.0, in fondo, la tendina `__menu`. |
| `rg-phase-panel__num` | (1.17.0) Il numero della fase, invertito come `rg-step__num` a fase aperta. `aria-hidden`: il numero lo dice il titolo. |
| `rg-phase-panel__name` | (1.17.0) Colonna di etichetta e nome. |
| `rg-phase-panel__menu` | **1.65.0.** Lo **slot della tendina «Azioni»** nell'angolo in alto a destra della testa. Va sul `<details class="rg-action-menu rg-action-menu--caret">`, **ultimo figlio di `__heading`**, dopo `__name`; niente wrapper. Spinta a destra, sulla riga del titolo, col centro del bottone sul centro del numero; alta 40 (44 al tocco); la lista si apre sotto, allineata a destra. Sotto i 680 px va a capo su una riga sua, a destra, sotto il titolo. Vedi *La tendina nell'angolo (1.65.0)*. |
| `rg-scope-band` | **1.31.0.** La **fascia d'ambito**: primo figlio del blocco, **sopra** `__department`, quando la fase vale per tutto il prodotto e non per una parte. Campitura piena nel colore d'ambito (ambra dalla 1.32.0, parola in nero), da bordo a bordo, filetto nero forte sotto. Vedi [scope](scope.md). |
| `rg-phase-panel__department` | **Proposta 1.21.0.** La **riga del reparto**: primo figlio del blocco, prima di `__head`. `rg-dept-label` con tessera e la parola «Reparto» (`rg-dept-label__kind`): «Reparto Ricamo», «Reparto da assegnare». Chiusa da un filetto neutro rientrato. Vedi *Il reparto in una riga sua*. |
| `rg-phase-panel__kind` | (1.17.0) «Fase 2 di 4» e la relazione: «Principale · con la 3». **Dalla proposta 1.43.0 non porta più lo scopo**, che si ripeteva dal campo che lo scrive. Forma precedente: «Fase 2 di 4», poi lo scopo e la relazione: «Principale · con la 3», «Collegata · dopo la 2». Sempre, anche con una fase sola. Nella 1.20.0 il primo elemento era il reparto (`rg-dept-label`): **superato dalla proposta 1.21.0**, il reparto va in `__department`. |
| `rg-phase-panel__title` | (1.17.0) Il nome della fase: `<h1>` se la pagina mostra una fase, `<h2>` in un gruppo. |
| `rg-phase-panel__purpose` | **Proposta 1.43.0.** Il **titoletto della fase**: la zona in cui si *scrive* il pezzo di nome che non viene dal catalogo. Quinta zona della testa, fra la riga del titolo e `__summary`, sul filo del titolo. Contiene un `rg-field` (dentro la form unica della pagina) oppure una `<form>` propria. Vedi *Il titoletto della fase*. |
| `rg-phase-panel__meta` | Riepilogo della fase: `12 materiali` · `48 stop` · `9 fili` · `dati dal PDF caricato su questa fase`. Senza testa titolata (forma 1.16) è posizione e relazione. |
| `rg-phase-panel__status` | Stato del costo (`rg-badge`) e timbro di reparto. |
| `rg-phase-panel__band` | (1.19.0) Sulla `rg-dept-band`, con `--quiet`: la **fascia del reparto**, primo figlio del blocco, da bordo a bordo, alta 48 px, etichetta a sinistra sul filo del numero. **A schermo superata dalla 1.20.0**; dalla proposta 1.21.0 il reparto va in `__department`. |
| `rg-phase-panel__dept` | **Superato dalla 1.19.0** (usare `__band`). Il timbro del reparto dentro la testa. |
| `rg-phase-panel__body` | Tab di sezione e contenuto. |
| `rg-phase-panel__sections` | (1.17.0) Sulla `rg-tabs` delle sezioni, **primo figlio** di `__body`: le tab si attaccano sotto la testa, da bordo a bordo. |
| `rg-phase-panel__intro` | (1.17.0) Prima riga di una sezione: didascalia (`<p>`) a sinistra, azioni della sezione a destra. Prende il posto della testa di `rg-section-card`. |
| `rg-phase-panel__actions` | (1.17.0) Le azioni della sezione, dentro `__intro`: al massimo una primaria. |
| `rg-phase-panel__subsection` | (1.17.0) Un blocco dentro una sezione (per esempio «Materiali non riconosciuti» sopra la «Sequenza stop»): due consecutivi sono divisi da un filetto. |
| `rg-phase-panel__gestures` | (1.18.0; **riga sua dalla 1.62.0**; **solo avvisi dalla 1.65.0**) La riga sotto il titolo e sul suo filo, a sinistra. Dalla 1.65.0 porta **solo gli avvisi** sulla fase, oggi «Fasi doppie nelle altre parti · N» (`<a class="rg-button rg-button--secondary">`), e si scrive solo quando un avviso c'è: la tendina «Azioni» sta nell'angolo (`__menu`). Dalla 1.62.0 alla 1.64.0 portava anche la tendina (`rg-action-menu--start --caret`), a sinistra: quel markup continua a funzionare. Fino alla 1.61.0 i gesti erano bottoni in alto a destra, nella riga del titolo. |
| `rg-phase-panel__summary` | (1.18.0) Riepilogo (`__meta`) a sinistra e stato (`__status`) a destra, su una riga. |
| `rg-phase-panel__document` | (1.18.0) La zona del documento della fase ([`rg-document`](document.md)), sotto il riepilogo e sopra le tab. |
| `rg-phase-panel__foot` | **Superato dalla 1.18.0** (usare `__gestures`). Gesti sulla fase in fondo al blocco. |
| `rg-phase-panel__scope` | A sinistra nel piede: «Azioni sulla fase 3», cioè a chi si applicano i bottoni. |

**Stati della linguetta.**

| Stato | Come si vede |
| --- | --- |
| default | Solo contorno intermedio, testo secondario, numero su casella chiara. |
| `:hover` | Contorno e testo neri, titolo sottolineato. |
| `:focus-visible` | Contorno di focus nero, interno. |
| scelta | Fondo bianco, contorno nero, numero invertito, attaccata al pannello. |

La scelta ha quindi quattro segnali, e nessuno è un colore.

**Errore su una fase non visibile.** Il form è unico, quindi un salvataggio può fallire su una fase
che non si sta guardando. Quella linguetta porta `rg-badge--unresolved` («1 errore») in `__aside`,
e il server riapre la prima fase con errori.

**Vuoto.** Una fase senza parametri a catalogo mostra `rg-empty` in `__body`. Non si toglie dalla
striscia.

## Uso e limiti

- **Linguette solo nella pagina di una principale con almeno una collegata.** La loro presenza è il
  segnale che il gruppo esiste. Ci vanno tutte le fasi del gruppo, principale compresa, nell'ordine
  della sequenza e coi suoi numeri.
- **Il titolo della fase sta nella testa del blocco, sempre** (dalla 1.17.0): numero, «Fase N di M»,
  nome. In un gruppo sta anche sulla linguetta: lì è il comando, qui il titolo.
- **La testata della pagina parla della parte** (`rg-page-header--compact`): percorso e riga «Parte ·
  prodotto». Niente titolo visibile, niente azioni sulla fase.
- **Il numero c'è sempre**, anche con una fase sola («Fase 1 di 1»). È la posizione nella sequenza
  della parte: lo stesso numero di `rg-step__num` nell'elenco e di `rg-phase-switch__num` sulla
  linguetta.
- **Il riepilogo della fase** (materiali · stop · fili · origine dei dati) sta in `__meta`, nella
  testa: testo, non una fila di badge. I badge restano per gli stati.
- **Nessuna `rg-section-card` nel blocco.** La testa di una sezione è la sua tab accesa: la sezione
  comincia con `__intro` (didascalia e azioni), e i blocchi interni sono `__subsection`.
  `rg-file-card`, `rg-table`, `rg-alert` e `rg-disclosure--boxed` restano ammessi: sono oggetti con un
  bordo, non superfici di sezione. Il menu delle operazioni sta **dentro la sezione che contiene le
  operazioni**, in coda alle righe, come `rg-disclosure--boxed`.
- **Il filetto della parte (`rg-part-edge`) sta sulla testata compressa, mai sul blocco.** Il blocco
  si riconosce dal contorno nero e dal numero; il colore d'identità è della parte, non della fase.
- **I due numeri della pagina non si confondono**: la parte è una pastiglia **tonda** colorata da 20 px
  nella testata, la fase un **quadrato nero** da 32 px nella testa del blocco, con «Fase N di M»
  accanto (vedi [part-mark](part-mark.md#numeri-non-lettere-dalla-quarta-tappa-1170)).
- **Le azioni sul documento della fase stanno nella barra della scheda**, uguale in ogni sezione che la
  mostra (vedi *La barra della scheda*).
- **Il conteggio «da compilare» sta in due posti, e ciascuno dice una cosa diversa:** sulla
  linguetta vale per la fase intera, sulla tab di sezione per la sezione. Non si ripete in testa al
  contenuto. Dalla proposta 1.21.0 è un **numero nudo** in entrambi i posti, lo stesso segno: la cifra
  della linguetta è la somma di quelle delle sue tab. «da compilare» resta scritto per chi usa un
  lettore di schermo.
- **La linguetta porta numero, titolo e conteggio, e basta** (proposta 1.21.0). Il ruolo sta nella
  testa del pannello, il reparto nella riga `__department`.
- **Il reparto sta in una riga sua, in cima al blocco** (proposta 1.21.0), sempre con la parola
  «Reparto» davanti. Non nella riga «Fase N di M», non sulla linguetta.
- **L'istruzione sul costo (`€`) sta nella sezione che ha campi marcati**, subito sotto le tab, e i
  campi la richiamano con `aria-describedby`. Non va in testa alla pagina fra due filetti, dove
  diventa un livello di intestazione.
- **I gesti sulla fase stanno nella testa del suo blocco** (dalla 1.18.0), in una **tendina
  «Azioni»** (dalla 1.62.0) che dalla 1.65.0 sta **nell'angolo in alto a destra**, sulla riga del
  titolo (`__menu`); dalla 1.62.0 alla 1.64.0 stava in una riga sua sotto il titolo, a sinistra, e
  fino alla 1.61.0 i gesti erano bottoni in alto a destra. Non nella testata della pagina: in una
  pagina che mostra tre fasi non direbbe quale fase elimina. Non nel piede: in fondo a una pagina
  lunga non si trovano. Forma e gruppi in *La testa della fase: i gesti in una tendina (1.62.0)*,
  posto e misure in *La tendina nell'angolo (1.65.0)*. Sotto il titolo, in `__gestures`, restano
  solo gli avvisi.
- **Il salvataggio sta fuori dai pannelli:** salva tutte le fasi insieme, e dentro un pannello
  lascerebbe credere di salvare solo quello.
- **Timbro di reparto a schermo sempre `--quiet`.** La palette categoriale a schermo convive con i
  colori di stato, e `category-3` è `danger`.

## Struttura

> La forma di riferimento della testa del blocco e della linguetta è quella di
> [Il reparto in una riga sua e la linguetta essenziale (proposta 1.21.0)](#il-reparto-in-una-riga-sua-e-la-linguetta-essenziale-proposta-1210).
> Gli snippet qui sotto restano per il corpo del blocco e le sezioni appiattite; testa e linguette
> vanno lette con quella sezione.

Pagina di una principale con una collegata, aperta sulla collegata:

```html
<header class="rg-page-header rg-page-header--compact rg-part-edge rg-part--1">
  <nav class="rg-breadcrumb" aria-label="Percorso"><!-- … / parte / Pressatura --></nav>
  <p class="rg-page-header__context">Parte <span class="rg-part-mark rg-part-mark--small" aria-hidden="true"></span><strong>DAVANTI</strong> · <strong>TEST — Ciclo completo</strong></p>
  <h1 class="rg-u-visually-hidden">Fasi del gruppo di Pressatura, parte DAVANTI</h1>
</header>

<form method="post" action="…">
  <div class="rg-phase-switch">
    <p class="rg-phase-switch__caption" id="fasi-gruppo">Fasi del gruppo · si salvano insieme</p>
    <div class="rg-phase-switch__tabs" role="tablist" aria-labelledby="fasi-gruppo">
      <button class="rg-phase-switch__item rg-phase-switch__item--principal" type="button" role="tab"
              id="tab-fase-2" aria-controls="fase-2" aria-selected="false" tabindex="-1">
        <span class="rg-phase-switch__num">2</span>
        <span class="rg-phase-switch__text">
          <span class="rg-phase-switch__role">Principale</span>
          <span class="rg-phase-switch__title">Pressatura</span>
        </span>
        <span class="rg-phase-switch__aside"><span class="rg-badge rg-badge--count">6 da compilare</span></span>
      </button>
      <button class="rg-phase-switch__item" type="button" role="tab"
              id="tab-fase-3" aria-controls="fase-3" aria-selected="true" tabindex="0">
        <span class="rg-phase-switch__num">3</span>
        <span class="rg-phase-switch__text">
          <span class="rg-phase-switch__role">Collegata · dopo la 2</span>
          <span class="rg-phase-switch__title">Sabbiatura e soffiatura finale</span>
        </span>
        <span class="rg-phase-switch__aside"><span class="rg-badge rg-badge--count">7 da compilare</span></span>
      </button>
    </div>
  </div>

  <div class="rg-phase-panel rg-tabpanel" role="tabpanel" id="fase-2" aria-labelledby="tab-fase-2">
    <!-- come sotto -->
  </div>

  <div class="rg-phase-panel rg-tabpanel is-active" role="tabpanel" id="fase-3" aria-labelledby="tab-fase-3">
    <header class="rg-phase-panel__head">
      <div class="rg-phase-panel__heading">
        <span class="rg-phase-panel__num" aria-hidden="true">3</span>
        <div class="rg-phase-panel__name">
          <p class="rg-phase-panel__kind"><span>Fase 3 di 4</span><span>Collegata · dopo la 2</span></p>
          <h2 class="rg-phase-panel__title"><span class="rg-u-visually-hidden">Fase 3: </span>Sabbiatura e soffiatura finale</h2>
        </div>
      </div>
      <div class="rg-phase-panel__status">
        <span class="rg-badge rg-badge--pending">costo non calcolato</span>
        <p class="rg-dept-band rg-dept-band--pressatura rg-dept-band--quiet rg-phase-panel__dept">
          <span class="rg-dept-band__name">Pressatura e soffiatura</span>
        </p>
      </div>
    </header>

    <div class="rg-phase-panel__body">
      <div class="rg-tabs rg-phase-panel__sections" role="tablist" aria-label="Sezioni della fase 3: Sabbiatura e soffiatura finale">
        <button class="rg-tab is-active" type="button" role="tab" id="tab-3-base" aria-controls="sez-3-base" aria-selected="true">Informazioni generali <span class="rg-badge rg-badge--count">2</span></button>
        <button class="rg-tab" type="button" role="tab" id="tab-3-tecnica" aria-controls="sez-3-tecnica" aria-selected="false" tabindex="-1">Parametri tecnici <span class="rg-badge rg-badge--count">5</span></button>
      </div>

      <div class="rg-tabpanel is-active" role="tabpanel" id="sez-3-base" aria-labelledby="tab-3-base">
        <p class="rg-small rg-u-mb-4">Che lavoro è, e dove sta il file. Cambia a ogni commessa.</p>
        <div class="rg-cluster rg-cluster--end"><!-- rg-field --></div>
      </div>

      <div class="rg-tabpanel" role="tabpanel" id="sez-3-tecnica" aria-labelledby="tab-3-tecnica">
        <p class="rg-small rg-u-mb-4" id="nota-costo-3-tecnica">
          I campi <span class="rg-field__mark">€</span> entrano nel costo della fase.
          <span class="rg-field__mark">⇄</span> vale per tutte le passate insieme.
        </p>
        <ol class="rg-operation-list"><!-- rg-operation-row, campi con aria-describedby="nota-costo-3-tecnica" --></ol>
        <details class="rg-disclosure rg-disclosure--boxed rg-u-mt-6">
          <summary class="rg-disclosure__trigger">Operazioni della fase <span class="rg-small">2 di 3 scelte</span></summary>
          <div class="rg-disclosure__content"><!-- rg-choice --></div>
        </details>
      </div>
    </div>

    <footer class="rg-phase-panel__foot">
      <p class="rg-phase-panel__scope">Azioni sulla fase 3</p>
      <button class="rg-button rg-button--ghost" type="submit" formaction="…/scollega">Scollega</button>
      <button class="rg-button rg-button--ghost rg-button--danger" type="submit" formaction="…/delete">Elimina fase</button>
    </footer>
  </div>

  <div class="rg-cluster rg-u-mt-6">
    <button class="rg-button rg-button--primary" type="submit">Salva i valori</button>
    <span class="rg-small">Salva tutte le fasi del gruppo insieme. Un campo lasciato vuoto cancella il valore.</span>
  </div>
</form>
```

Pagina di una fase da sola, il ricamo: testata compressa, blocco con testa titolata, sezioni appiattite.

```html
<header class="rg-page-header rg-page-header--compact rg-part-edge rg-part--1">
  <nav class="rg-breadcrumb" aria-label="Percorso">
    <ol>
      <li><a href="/">Prodotti</a></li>
      <li><a href="/products/12">BOOK TOTE</a></li>
      <li><span class="rg-part-mark rg-part-mark--small" aria-hidden="true"></span><a href="/products/12/parts/3">1296 DAV RIW OBLIQUE - GRIS</a></li>
      <li><span class="rg-breadcrumb__current" aria-current="page">Ricamo normale</span></li>
    </ol>
  </nav>
  <p class="rg-page-header__context">Parte <span class="rg-part-mark rg-part-mark--small" aria-hidden="true"></span><strong>1296 DAV RIW OBLIQUE - GRIS</strong> · <strong>BOOK TOTE</strong></p>
</header>

<section class="rg-phase-panel" aria-labelledby="titolo-fase">
  <header class="rg-phase-panel__head">
    <div class="rg-phase-panel__heading">
      <span class="rg-phase-panel__num" aria-hidden="true">1</span>
      <div class="rg-phase-panel__name">
        <p class="rg-phase-panel__kind"><span>Fase 1 di 1</span></p>
        <h1 class="rg-phase-panel__title" id="titolo-fase"><span class="rg-u-visually-hidden">Fase 1: </span>Ricamo normale</h1>
      </div>
    </div>
    <div class="rg-phase-panel__status">
      <p class="rg-dept-band rg-dept-band--ricamo rg-dept-band--quiet rg-phase-panel__dept"><span class="rg-dept-band__name">Campionario Ricamo</span></p>
    </div>
    <p class="rg-phase-panel__meta"><span>12 materiali</span><span>48 stop</span><span>9 fili</span><span>dati dal PDF caricato su questa fase</span></p>
  </header>

  <div class="rg-phase-panel__body">
    <div class="rg-tabs rg-phase-panel__sections" role="tablist" aria-label="Sezioni della fase 1: Ricamo normale">
      <button class="rg-tab" type="button" role="tab" id="t-macchina" aria-controls="tab-macchina" aria-selected="false" tabindex="-1">Scheda macchina</button>
      <button class="rg-tab is-active" type="button" role="tab" id="t-sequenza" aria-controls="tab-sequenza" aria-selected="true">Sequenza stop <span class="rg-badge rg-badge--count">48</span></button>
      <button class="rg-tab" type="button" role="tab" id="t-filati" aria-controls="tab-filati" aria-selected="false" tabindex="-1">Consumi fili</button>
      <button class="rg-tab" type="button" role="tab" id="t-consumi" aria-controls="tab-consumi" aria-selected="false" tabindex="-1">Consumi materiali</button>
      <button class="rg-tab" type="button" role="tab" id="t-impostazioni" aria-controls="tab-impostazioni" aria-selected="false" tabindex="-1">Impostazioni</button>
    </div>

    <div class="rg-tabpanel" role="tabpanel" id="tab-macchina" aria-labelledby="t-macchina">
      <div class="rg-phase-panel__intro">
        <p>Il PDF della scheda popola la fase; qui il file, i dati del programma e le note tecniche.</p>
      </div>
      <article class="rg-file-card rg-file-card--loaded"><!-- invariata --></article>
    </div>

    <div class="rg-tabpanel is-active" role="tabpanel" id="tab-sequenza" aria-labelledby="t-sequenza">
      <section class="rg-phase-panel__subsection" aria-labelledby="sub-materiali">
        <div class="rg-section-header rg-section-header--sub">
          <h2 class="rg-h3" id="sub-materiali">Materiali non riconosciuti <span class="rg-badge rg-badge--unresolved">2</span></h2>
        </div>
        <p class="rg-small rg-u-mb-4">La scheda li nomina, il catalogo non li ha. Assegnali a un materiale di catalogo.</p>
        <div class="rg-table-wrap"><table class="rg-table rg-table--compact"><!-- … --></table></div>
      </section>
      <section class="rg-phase-panel__subsection" aria-labelledby="sub-stop">
        <div class="rg-phase-panel__intro">
          <p id="sub-stop">Tutti gli stop reali della scheda; apri una riga per fili, attributi e materiali.</p>
          <div class="rg-phase-panel__actions">
            <a class="rg-button rg-button--secondary" href="…/gruppo"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-collega"></use></svg>Parti collegate</a>
            <a class="rg-button rg-button--primary" href="…/compila"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-modifica"></use></svg>Compila scheda</a>
          </div>
        </div>
        <div class="rg-table-wrap"><table class="rg-table"><!-- stop --></table></div>
      </section>
    </div>

    <div class="rg-tabpanel" role="tabpanel" id="tab-impostazioni" aria-labelledby="t-impostazioni">
      <form method="post" action="…/impostazioni">
        <div class="rg-phase-panel__intro"><p>Override dei valori di costo di questa fase, applicati al salvataggio.</p></div>
        <fieldset class="rg-parameter-group"><!-- campi --></fieldset>
        <div class="rg-cluster rg-u-mt-6"><button class="rg-button rg-button--primary" type="submit">Salva impostazioni</button></div>
      </form>
    </div>
  </div>

  <footer class="rg-phase-panel__foot">
    <p class="rg-phase-panel__scope">Azioni sulla fase 1</p>
    <form class="rg-u-inline" method="post" action="…/delete">
      <button class="rg-button rg-button--ghost rg-button--danger" type="submit"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-elimina"></use></svg>Elimina fase</button>
    </form>
  </footer>
</section>
```

### Appiattire le sezioni (le tab del ricamo)

| Oggi | Nel blocco della fase |
| --- | --- |
| `<section class="rg-section-card">` intorno al contenuto della tab | niente: il contenuto sta diretto nel `rg-tabpanel` |
| `__header` + `__heading` + `__title` («Consumi fili») | niente: il titolo della sezione è la tab accesa |
| `__subtitle` | `<p>` dentro `rg-phase-panel__intro` |
| `__actions` (Parti collegate, Visualizza scheda, Scarica PDF, Compila scheda) | la **barra della scheda** (`rg-file-card--bar`), uguale in ogni sezione che la mostra; le azioni proprie della sola sezione restano in `rg-phase-panel__actions` dentro `__intro` |
| `__body` | niente: il suo contenuto va diretto |
| una seconda `rg-section-card` nella stessa tab («Materiali non riconosciuti») | `rg-phase-panel__subsection` con `rg-section-header rg-section-header--sub` e `<h2 class="rg-h3">` |
| `rg-section-card--flush` con una tabella | `rg-table-wrap` diretta |
| il bottone di salvataggio di un form nella testa (Impostazioni) | in fondo al form, in un `rg-cluster` (forms.md: il primario sotto l'ultimo campo) |
| `rg-file-card`, `rg-alert`, `rg-disclosure--boxed`, `rg-table` | invariati |

### La barra della scheda (1.17.0) — superata dalla 1.18.0

> Questa forma è **superata**: il documento sta una volta sola nella testa del blocco
> ([`rg-document`](document.md)), e i gesti sulla fase in `__gestures`. Vedi *I gesti sulla fase e il
> documento, in testa (1.18.0)*.

Le sezioni che lavorano sullo **stesso documento** (Scheda macchina, Sequenza stop) mostrano in cima
la stessa riga: [`rg-file-card--bar`](file-card.md#barra-della-scheda-rg-file-card--bar-dalla-1170).

- **Stessa riga, stessa posizione, stesse azioni**, con o senza PDF. Prima ogni sezione aveva la sua:
  *«la prima riga dei bottoni in scheda macchina deve essere uguale a quella di sequenza stop»*.
- **Sta sopra `__intro`**: prima le azioni sul documento, poi la didascalia della sezione, poi il
  contenuto.
- **Una sola primaria**: «Compila scheda» col PDF, «Carica la scheda» senza.
- **Le sezioni che non riguardano il documento** (Consumi fili, Consumi materiali, Impostazioni) **non
  la mostrano**: la barra dice «questa fase ha una scheda», non è una barra di pagina.
- **«Torna alla prima lettura» sta nel piede del blocco**, con gli altri gesti sulla fase: perde le
  modifiche, quindi non va in una riga che si ripete in più sezioni.
- La `rg-file-card` piena **sparisce** dalla sezione Scheda macchina: la barra porta nome, badge,
  azioni e la rivelazione delle opzioni di lettura.

### I gesti sulla fase e il documento, in testa (1.18.0)

Provata la 1.17.0 sul campo, il giudizio: *«l'hai portata in fondo con elimina, ma non va bene. […]
Sposta su le funzioni in fondo. Rimetti elimina fase, magari non con quelli ma in cima. E dove puoi
rimetti icone. In sequenza stop rimetti la possibilità di scrivere con il compilatore»*.

La testa del blocco ha ora quattro zone, in quest'ordine:

| Zona | Classe | Che cosa |
| --- | --- | --- |
| Titolo | `rg-phase-panel__heading` | numero, «Fase N di M», nome |
| **Gesti sulla fase** | `rg-phase-panel__gestures` | a destra del titolo: «Torna alla prima lettura», «Scollega» (nei gruppi), «Elimina fase». **Dalla 1.62.0 in una tendina «Azioni», sotto il titolo; dalla 1.65.0 la tendina torna nell'angolo in alto a destra (`__menu`), e `__gestures` porta solo gli avvisi** |
| Riepilogo | `rg-phase-panel__summary` | `__meta` a sinistra, `__status` (costo, reparto) a destra |
| **Documento** | `rg-phase-panel__document` | [`rg-document`](document.md): la scheda della fase, le sue azioni di lettura, il caricamento |

Regole:

- ~~**I gesti sulla fase stanno in alto a destra, nella riga del titolo.**~~ **Superato dalla
  1.62.0**: in alto a destra, centrati su un titolo alto tre righe, i gesti «sembravano volare», e
  toglievano larghezza al titolo. Ora stanno in una tendina (vedi *La testa della fase: i gesti in
  una tendina*), che **dalla 1.65.0 torna nell'angolo in alto a destra**: un bottone solo, sulla riga
  del titolo e non centrato sul blocco (vedi *La tendina nell'angolo*). Resta vero il resto: sono i gesti che cambiano o tolgono i dati
  della fase, si trovano senza scorrere, e stanno lontani dalle azioni sul documento.
- **Icona + testo per «Torna alla prima lettura» e «Scollega»**: sono azioni rare e rischiose, senza
  un segno universale. «Elimina fase» a sola icona dalla 1.19.0; **dalla 1.62.0 è l'ultima voce della
  tendina «Azioni»**, con icona e testo, rossa, dopo il separatore. Tutti hanno la conferma
  (`data-conferma`).
- **«Torna alla prima lettura» sta coi gesti sulla fase, non col documento.** Non tocca il PDF:
  riporta stop, fili e materiali a come erano stati letti, e perde le modifiche fatte a mano. È un
  gesto sui dati della fase, della stessa famiglia di «Elimina fase». Il rischio è scritto due volte:
  nel suggerimento (`aria-describedby`, «Si perdono le modifiche a stop, fili e materiali») e nella
  conferma.
- **Il documento sta una volta sola, nella testa** (`__document`), sotto il riepilogo e sopra le tab:
  si vede da ogni sezione, e i due stati (scheda presente, assente) hanno la stessa posizione. Le
  fasi senza documento non hanno la zona.
- **Il compilatore è l'azione primaria della sezione Sequenza stop**: «Apri il compilatore», icona e
  testo, nell'intro della sezione, con «Parti collegate» accanto come secondaria. È il gesto
  principale di quella sezione, e lì lo si cerca.
- **Il piede del blocco (`__foot`, `__scope`) è superato.** Non ha più contenuto: i suoi gesti sono
  saliti in testa. Resta nel CSS e non cambia aspetto, ma non va usato.
- **Nei gruppi** ogni blocco ha i suoi gesti nella sua testa («Scollega», «Elimina fase»): la testa è
  dentro il pannello della fase scelta, quindi il gesto dice da sé a quale fase si applica.

```html
<header class="rg-phase-panel__head">
  <div class="rg-phase-panel__heading"><!-- numero, «Fase 1 di 1», titolo --></div>

  <div class="rg-phase-panel__gestures" role="group" aria-label="Azioni sulla fase 1">
    <form class="rg-u-inline" method="post" action="…/ripristina" data-conferma="La fase torna a come il sistema aveva letto il PDF la prima volta: si perdono le modifiche a stop, fili, materiali e attributi. Il PDF caricato non cambia.">
      <span class="rg-tooltip rg-tooltip--below">
        <button class="rg-button rg-button--ghost" type="submit" aria-describedby="tip-prima-lettura"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-ripristina"></use></svg>Torna alla prima lettura</button>
        <span class="rg-tooltip__text" role="tooltip" id="tip-prima-lettura">Si perdono le modifiche a stop, fili e materiali</span>
      </span>
    </form>
    <form class="rg-u-inline" method="post" action="…/delete" data-conferma="Si elimina la fase con le sue operazioni e i valori scritti.">
      <button class="rg-button rg-button--ghost rg-button--danger" type="submit"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-elimina"></use></svg>Elimina fase</button>
    </form>
  </div>

  <div class="rg-phase-panel__summary">
    <p class="rg-phase-panel__meta"><span>12 materiali</span><span>48 stop</span><span>9 fili</span><span>dati dal PDF caricato su questa fase</span></p>
    <div class="rg-phase-panel__status"><!-- badge di costo, timbro di reparto --></div>
  </div>

  <div class="rg-phase-panel__document">
    <div class="rg-document"><!-- vedi components/document.md --></div>
  </div>
</header>
```

Intro della sezione Sequenza stop:

```html
<div class="rg-phase-panel__intro">
  <p>Tutti gli stop reali della scheda; apri una riga per fili, attributi e materiali.</p>
  <div class="rg-phase-panel__actions">
    <a class="rg-button rg-button--secondary" href="…/gruppo"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-collega"></use></svg>Parti collegate</a>
    <span class="rg-tooltip">
      <a class="rg-button rg-button--primary" href="…/compila" aria-describedby="tip-compilatore"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-modifica"></use></svg>Apri il compilatore</a>
      <span class="rg-tooltip__text" role="tooltip" id="tip-compilatore">Compila la scheda stop per stop, a schermo intero</span>
    </span>
  </div>
</div>
```

**Perché «Apri il compilatore».** Chi usa la pagina lo chiama così (*«la possibilità di scrivere con
il compilatore»*, *«compilare la scheda con il compilatore»*). L'etichetta nomina lo strumento e dice
che si apre altrove: la pagina cambia, è un `<a>`. «Compila scheda» diceva lo scopo, ma non che si
apre un editor a schermo intero. Lo scopo resta scritto nel suggerimento.

### La fascia del reparto e «Elimina fase» a icona (1.19.0)

Richiesta di chi usa la pagina: *«questa componente tutta lunga da destra a sinistra in testa a questa
scheda, sopra proprio il tipo di fase e di eliminare. Ovviamente che sta dentro la scheda stondata. E
con il pattern che ha una altezza e la label centrata alto basso e allineata a sinistra, tutto con lo
stesso padding. Eliminare usa icona come in dash del prodotto»*.

**La fascia del reparto** (`rg-phase-panel__band`, sulla `rg-dept-band`). *A schermo superata dalla 1.20.0: sotto le linguette si leggeva come il loro bordo. Vedi [Il reparto senza fascia](#il-reparto-senza-fascia-1200).*

- **È il primo figlio del blocco**, prima di `__head`: da bordo a bordo, dentro il contorno, con gli
  angoli alti arrotondati come il blocco. Sotto una linguetta attaccata (`rg-phase-switch`) l'angolo
  alto sinistro resta vivo, come quello del blocco.
- **Altezza fissa: 48 px** (`--rg-space-12`), filetto del reparto compreso. La trama riempie la fascia;
  le sette figure reggono l'altezza, perché o riempiono la banda o stanno sulla mezzeria. Nessuna è
  ancorata ai bordi: a 48 px un segno sul bordo, col contorno del blocco, si legge come una cornice.
- **L'etichetta (`__name`) è centrata in verticale e allineata a sinistra**, con lo stesso padding
  orizzontale della testa (24 px, 16 sotto i 680 px): il suo bordo sinistro cade sul filo del numero
  della fase.
- **A schermo è sempre `--quiet`**: la figura resta, il colore diventa grigio. La pagina della fase
  mostra badge di stato («costo non calcolato», «2 non risolti»), e `category-3/4/5` sono
  `danger`, `warning` e `success`. Una fascia rossa a tutta larghezza sopra un badge d'errore
  direbbe due cose con lo stesso rosso. Il colore pieno resta per la carta (`rg-worksheet-block`).
  Nota che questo **non** vale per `rg-scope-band`, che a schermo resta piena e colorata: non è un
  colore di categoria assegnato a uno dei sette reparti, è un valore che ha un ruolo solo in tutto il
  DS, e la fascia è una riga sola in testa al blocco invece che l'intestazione di ogni fase.
- **Reparto non assegnato**: la fascia c'è lo stesso, senza variante di reparto (filetto grigio,
  nessuna trama) e con l'etichetta «Reparto da assegnare». La testa del blocco ha la stessa altezza in
  ogni caso, e il dato mancante si legge come tale.
- **Nei gruppi** ogni blocco ha la sua fascia: le fasi di un gruppo possono stare in reparti diversi.
- Sostituisce il timbro in `__status` o in `__name` (`rg-phase-panel__dept`), che resta nel CSS.

> **Superato dalla 1.62.0**: «Elimina la fase» è l'ultima voce della tendina «Azioni», con icona e
> testo (`rg-action-menu__item--danger`), dopo il separatore. Accanto ad altri gesti un cestino senza
> bordo e senza parola non si leggeva come un bottone. La ragione resta qui sotto per storia.

**«Elimina fase» a sola icona**, come le azioni di riga della tabella delle parti:
`rg-icon-button rg-icon-button--full rg-icon-button--danger` con `rg-tooltip`, suggerimento
«Elimina la fase N». Rivede la regola 1.18.0 «icona + testo, mai sola icona» per questo solo gesto:

- **si applica a un solo oggetto dichiarato**, il blocco in cui sta: numero e nome sono a pochi
  centimetri;
- **il cestino è universale**, ed è lo stesso segno dell'eliminazione nelle righe del prodotto;
- **ha sempre la conferma**, che nomina la fase;
- **sta in un gruppo suo**, l'ultimo, separato dal filetto (`rg-action-group` + `rg-action-group`).

**«Torna alla prima lettura» e «Scollega» restano icona + testo.** Non hanno un segno universale: una
freccia di ritorno si legge come «annulla» o «ricarica», una catena spezzata come «scollega un link».
E cambiano i dati in un modo che non si indovina dall'icona: il primo perde le modifiche fatte a mano,
il secondo cambia la struttura del gruppo. Per azioni rare e con conseguenze non ovvie vale la regola
generale: icona + testo.

```html
<section class="rg-phase-panel" aria-labelledby="titolo-fase">
  <p class="rg-dept-band rg-dept-band--ricamo rg-dept-band--quiet rg-phase-panel__band"><span class="rg-dept-band__name">Campionario Ricamo</span></p>
  <header class="rg-phase-panel__head">
    <div class="rg-phase-panel__heading"><!-- numero, «Fase 1 di 6», titolo --></div>
    <div class="rg-phase-panel__gestures" role="group" aria-label="Azioni sulla fase 1">
      <div class="rg-action-group">
        <form class="rg-u-inline" method="post" action="…/ripristina" data-conferma="…">
          <span class="rg-tooltip rg-tooltip--below">
            <button class="rg-button rg-button--ghost" type="submit" aria-describedby="tip-prima-lettura"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-ripristina"></use></svg>Torna alla prima lettura</button>
            <span class="rg-tooltip__text" role="tooltip" id="tip-prima-lettura">Si perdono le modifiche a stop, fili e materiali</span>
          </span>
        </form>
      </div>
      <div class="rg-action-group">
        <form class="rg-u-inline" method="post" action="…/delete" data-conferma="Si elimina la fase 1, «Ricamo normale», con le sue operazioni e i valori scritti.">
          <span class="rg-tooltip rg-tooltip--below rg-tooltip--end">
            <button class="rg-icon-button rg-icon-button--full rg-icon-button--danger" type="submit" aria-labelledby="tip-elimina-fase-1"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-elimina"></use></svg></button>
            <span class="rg-tooltip__text" role="tooltip" id="tip-elimina-fase-1">Elimina la fase 1</span>
          </span>
        </form>
      </div>
    </div>
    <!-- __summary, __document come nella 1.18.0 -->
  </header>
  <!-- __body -->
</section>
```

Reparto non assegnato:

```html
<p class="rg-dept-band rg-dept-band--quiet rg-phase-panel__band"><span class="rg-dept-band__name">Reparto da assegnare</span></p>
```

### Il reparto senza fascia (1.20.0)

Prova a schermo sulla 1.19.0: la fascia grigia `__band`, subito sotto le linguette, **si legge come
il bordo delle linguette, non come «reparto»**; e il nome del reparto è già sulla linguetta.
Decisione: **a schermo la fascia sopra il blocco della fase si toglie**. Il reparto passa in due segni
piccoli, con la tessera [`rg-dept-mark`](dept-mark.md) — la figura della banda ridotta a 20 px:

- **sulla linguetta**, la tessera `--quiet` davanti al titolo, dentro `__title`. È sola (il nome del
  reparto non c'è), quindi porta `role="img"` e `aria-label="Reparto: <nome>"`, più `title` per il
  puntatore. Prende il colore del testo della linguetta: grigio dietro, nero sulla scelta e in hover;
- **nel blocco**, `rg-dept-label` (tessera + nome) come **primo elemento** di `__kind`:
  «[tessera] PRESSATURA E SOFFIATURA · FASE 2 DI 6 · RIMOZIONE GARZE · CON LA 3». Il nome è scritto,
  la tessera è `aria-hidden`. Il nome è in nero, il resto della riga resta nel colore d'etichetta.
- **reparto non assegnato**: tessera senza variante (vuota, bordo tratteggiato) e «Reparto da
  assegnare» come primo elemento di `__kind`.

**Il blocco senza fascia non ha un modificatore**, e non serve. La testa `__head` torna primo figlio
del blocco, col suo padding (16 sopra, 24 ai lati; 16 sotto i 680 px), come fino alla 1.18.0; l'unica
regola che la fascia aveva introdotto (l'angolo vivo sotto la linguetta) sta sulla `__band` e se ne va
con lei. Misurato: sotto le linguette il bordo nero del blocco, poi 16 px, poi la riga `__kind`; la
tessera sporge di 2 px sopra e sotto senza alzare la riga, e il numero della fase resta sul filo del
titolo. Il marcatore `rg-phase-panel__band` resta nel CSS per chi non ha ancora tolto la fascia.

**Sul foglio stampato non cambia nulla**: `rg-worksheet-block` con `rg-dept-band` a colori, `__name`
e `__note`.

```html
<div class="rg-phase-switch">
  <p class="rg-phase-switch__caption" id="fasi-gruppo">Fasi del gruppo · si salvano insieme</p>
  <div class="rg-phase-switch__tabs" role="tablist" aria-labelledby="fasi-gruppo">
    <button class="rg-phase-switch__item rg-phase-switch__item--principal" type="button" role="tab" id="tab-fase-2" aria-controls="fase-2" aria-selected="true" tabindex="0">
      <span class="rg-phase-switch__num">2</span>
      <span class="rg-phase-switch__text">
        <span class="rg-phase-switch__role">Principale</span>
        <span class="rg-phase-switch__title"><span class="rg-dept-mark rg-dept-mark--pressatura rg-dept-mark--quiet" role="img" aria-label="Reparto: Pressatura e soffiatura" title="Pressatura e soffiatura"></span>Rimozione garze</span>
      </span>
      <span class="rg-phase-switch__aside"><span class="rg-badge rg-badge--count">6 da compilare</span></span>
    </button>
    <!-- le altre linguette, ciascuna con la tessera del suo reparto -->
  </div>
</div>

<section class="rg-phase-panel rg-tabpanel is-active" role="tabpanel" id="fase-2" aria-labelledby="tab-fase-2">
  <header class="rg-phase-panel__head">
    <div class="rg-phase-panel__heading">
      <span class="rg-phase-panel__num" aria-hidden="true">2</span>
      <div class="rg-phase-panel__name">
        <p class="rg-phase-panel__kind">
          <span class="rg-dept-label"><span class="rg-dept-mark rg-dept-mark--pressatura rg-dept-mark--quiet" aria-hidden="true"></span>Pressatura e soffiatura</span>
          <span>Fase 2 di 6</span>
          <span>Rimozione garze · con la 3</span>
        </p>
        <h2 class="rg-phase-panel__title"><span class="rg-u-visually-hidden">Fase 2: </span>Rimozione garze</h2>
      </div>
    </div>
    <!-- __gestures, __summary, __document come nella 1.18.0 / 1.19.0 -->
  </header>
  <div class="rg-phase-panel__body"><!-- tab di sezione e contenuto --></div>
</section>
```

### Il reparto in una riga sua e la linguetta essenziale (proposta 1.21.0)

Giudizio sulla 1.20.0 a schermo: *«questa testata così non è chiara. hai tolto la fascia che metti
invece sulle schede. poi così è tutto attaccato reparto e fase. Per me va bene anche così non con la
fascia anche se forse mi sembrava più interessante, ma basta che non sia così attaccata una all'altra.
anche le tab sono un po' confusionarie così. troppe info. per il ricamo scriviamo Reparto Ricamo.
Forse lo metterei ovunque Reparto e quello che è»*.

Due difetti veri:

- **Il reparto era il primo pezzo della riga della fase.** «PRESSATURA E SOFFIATURA · FASE 2 DI 2 ·
  RIMOZIONE GARZE · CON LA 3»: quattro pezzi maiuscoli dello stesso corpo, divisi dallo stesso punto.
  Il reparto si leggeva come un attributo della fase, e il nome «Pressatura» della fase e quello del
  reparto si toccavano.
- **La linguetta diceva quattro cose**: numero, ruolo, tessera del reparto e titolo, più «10 da
  compilare». Due linguette, dieci informazioni, e tre ripetute nel pannello sotto.

**La testa: il reparto in una riga sua** (`rg-phase-panel__department`).

```
┌──────────────────────────────────────────────────────────────┐
│ [▦] REPARTO Pressatura e soffiatura                          │
│ ──────────────────────────────────────────────────────────── │  filetto neutro, rientrato
│ [2] FASE 2 DI 4 · RIMOZIONE GARZE · PRINCIPALE · CON LA 3    │
│     Pressatura                                   [gesti]     │
```

- **Primo figlio del blocco**, prima di `__head`. Una riga, alta 44 px (12 + 20 + 12).
- **Chiusa da un filetto neutro rientrato**, sul filo del contenuto (24 px dai bordi, 16 sotto i
  680 px). Non tocca il contorno del blocco: si legge come una divisione interna, non come il bordo
  delle linguette.
- **Tre differenze dalla riga della fase**, oltre al filetto: il nome è in tondo a 14 px (la riga della
  fase è maiuscola a 12), la parola «Reparto» è scritta davanti, e la tessera cade sul filo del numero
  della fase.
- **La parola «Reparto» sempre davanti** (`rg-dept-label__kind`): «Reparto Ricamo», «Reparto
  Pressatura e soffiatura», «Reparto da assegnare». Con uno spazio vero dopo la parola: si copia e si
  legge per intero. Il nome è quello che dà la piattaforma; per il ricamo, «Ricamo».
- **La tessera resta**, `--quiet`, in nero: è il ponte con la fascia del foglio stampato e con l'elenco.
  È `aria-hidden`, perché il nome è scritto. Dalla stessa proposta è un **ritaglio di trama** senza
  contorno, non un segno in un quadratino: la croce sola del ricamo si leggeva «chiudi» (vedi
  [dept-mark](dept-mark.md#le-sette-trame-proposta-1210)).
- **Nessun fondo, nessuna trama.** Sotto la linguetta scelta, che è bianca e si fonde col pannello, un
  fondo grigio si leggerebbe di nuovo come la base della linguetta.
- **Reparto non assegnato**: tessera senza variante (vuota, tratteggiata) e «Reparto da assegnare».
  La riga c'è sempre: la testa ha la stessa forma in ogni caso.
- **Nei gruppi** ogni pannello ha la sua riga: le fasi di un gruppo possono stare in reparti diversi.
- `__kind` torna a dire solo della fase: «Fase N di M», scopo, relazione.

Due forme scartate:

- **Etichetta a destra**, nella riga del titolo. Contende lo spazio ai gesti sulla fase («Scollega»,
  «Elimina»), e accanto a un bottone di eliminazione il nome del reparto sembra il bersaglio del gesto.
  Sotto i 680 px va a capo in un punto che non si decide.
- **Fascia bassa su fondo grigio**, 32 px in cima al blocco. È la forma che il giudizio trovava «forse più
  interessante», ma sotto la linguetta bianca il grigio si legge ancora come la sua base: lo stesso
  difetto della fascia 1.19, solo più basso. La riga col filetto rientrato tiene l'idea della fascia
  (una zona sua, da parte a parte) senza toccare il bordo.

**La linguetta essenziale.** Numero, titolo, conteggio.

| Prima (1.20.0) | Ora | Perché |
| --- | --- | --- |
| numero | numero | è il segno che lega linguetta, elenco e testa |
| ruolo «Principale», «Collegata · dopo la 2» | nascosto alla vista, in coda al titolo | il dente della graffa segna la principale; la relazione è scritta nella testa del pannello |
| tessera del reparto | niente | il reparto è nel pannello; principale e collegate sono spesso dello stesso reparto |
| titolo | titolo, centrato sul numero | |
| «10 da compilare» | `10`, con «da compilare» nascosto alla vista | lo stesso segno delle tab di sezione, e la somma delle loro cifre |
| «completa» | niente | nessun numero = niente da compilare |
| «1 errore» | «1 errore» | un errore resta a parole: non deve dipendere dal rosso |

Scartato: **il ruolo in piccolo solo sulla collegata.** Una linguetta con due righe accanto a una con
una sola ha altezze di testo diverse, e il ruolo sulla collegata ripete la relazione che il pannello
scrive per intero. Il dente basta a dire quale è la principale.

L'altezza della linguetta non cambia (12 + 32 + 12): graffa e dente restano dove sono.

Gruppo, pannello della principale:

```html
<div class="rg-phase-switch">
  <p class="rg-phase-switch__caption" id="fasi-gruppo">Fasi del gruppo · si salvano insieme</p>
  <div class="rg-phase-switch__tabs" role="tablist" aria-labelledby="fasi-gruppo">
    <button class="rg-phase-switch__item rg-phase-switch__item--principal" type="button" role="tab" id="tab-fase-2" aria-controls="fase-2" aria-selected="true" tabindex="0">
      <span class="rg-phase-switch__num">2</span>
      <span class="rg-phase-switch__title">Pressatura<span class="rg-u-visually-hidden">, principale</span></span>
      <span class="rg-phase-switch__aside"><span class="rg-badge rg-badge--count">6<span class="rg-u-visually-hidden"> da compilare</span></span></span>
    </button>
    <button class="rg-phase-switch__item" type="button" role="tab" id="tab-fase-3" aria-controls="fase-3" aria-selected="false" tabindex="-1">
      <span class="rg-phase-switch__num">3</span>
      <span class="rg-phase-switch__title">Sabbiatura<span class="rg-u-visually-hidden">, collegata</span></span>
      <span class="rg-phase-switch__aside"><span class="rg-badge rg-badge--count">7<span class="rg-u-visually-hidden"> da compilare</span></span></span>
    </button>
  </div>
</div>

<section class="rg-phase-panel rg-tabpanel is-active" role="tabpanel" id="fase-2" aria-labelledby="tab-fase-2">
  <p class="rg-phase-panel__department"><span class="rg-dept-label"><span class="rg-dept-mark rg-dept-mark--pressatura rg-dept-mark--quiet" aria-hidden="true"></span><span class="rg-dept-label__kind">Reparto</span> Pressatura e soffiatura</span></p>
  <header class="rg-phase-panel__head">
    <div class="rg-phase-panel__heading">
      <span class="rg-phase-panel__num" aria-hidden="true">2</span>
      <div class="rg-phase-panel__name">
        <p class="rg-phase-panel__kind"><span>Fase 2 di 4</span><span>rimozione garze</span><span>Principale · con la 3</span></p>
        <h2 class="rg-phase-panel__title"><span class="rg-u-visually-hidden">Fase 2: </span>Pressatura</h2>
      </div>
    </div>
    <!-- __gestures, __summary, __document come nella 1.18.0 / 1.19.0 -->
  </header>
  <div class="rg-phase-panel__body"><!-- tab di sezione («Informazioni generali 2», «Parametri tecnici 4») e contenuto --></div>
</section>
```

Fase da sola, il ricamo:

```html
<section class="rg-phase-panel" aria-labelledby="titolo-fase">
  <p class="rg-phase-panel__department"><span class="rg-dept-label"><span class="rg-dept-mark rg-dept-mark--ricamo rg-dept-mark--quiet" aria-hidden="true"></span><span class="rg-dept-label__kind">Reparto</span> Ricamo</span></p>
  <header class="rg-phase-panel__head">
    <div class="rg-phase-panel__heading">
      <span class="rg-phase-panel__num" aria-hidden="true">1</span>
      <div class="rg-phase-panel__name">
        <p class="rg-phase-panel__kind"><span>Fase 1 di 1</span></p>
        <h1 class="rg-phase-panel__title" id="titolo-fase"><span class="rg-u-visually-hidden">Fase 1: </span>Ricamo normale</h1>
      </div>
    </div>
    <!-- __gestures, __summary, __document -->
  </header>
  <div class="rg-phase-panel__body"><!-- … --></div>
</section>
```

Reparto non assegnato:

```html
<p class="rg-phase-panel__department"><span class="rg-dept-label"><span class="rg-dept-mark rg-dept-mark--quiet" aria-hidden="true"></span><span class="rg-dept-label__kind">Reparto</span> da assegnare</span></p>
```

**Che cosa è superato** (resta nel CSS, non cambia aspetto, non va usato nel markup nuovo):

- sulla linguetta: `__text`, `__role` visibile, la tessera `rg-dept-mark` dentro `__title`, le parole
  «da compilare» e «completa» nel badge;
- nel blocco: `rg-dept-label` come primo elemento di `__kind`.

**Migrazione in `rg-product-platform`**: nel pannello, spostare il `rg-dept-label` da `__kind` a un
`<p class="rg-phase-panel__department">` prima di `__head`, aggiungere
`<span class="rg-dept-label__kind">Reparto</span>` e uno spazio davanti al nome; sulla linguetta,
togliere `__text` e `__role`, portare `__title` diretto nella linguetta senza tessera, aggiungere il
ruolo nascosto, ridurre il badge al numero con «da compilare» nascosto, togliere «completa».

### Il titoletto della fase (proposta 1.43.0)

Richiesta dal campo: *«​un titoletto da aggiungere vicino al nome della fase, mi serve per poter
rapidamente vedere cosa fa la fase a livello più specifico — RICAMO “BASE PANNELLO”, PRESSATURA
“RITIRO MATERIALE”»*. Su una parte con due ricami l'elenco diceva due volte «Ricamo».

Il titoletto è **testo libero corto (massimo 40 caratteri)** che chi prepara la scheda aggiunge al
nome che viene dal catalogo. Non è un parametro: è **un pezzo del nome della fase**.

**Il nome composto è il nome della fase in tutte le viste che la leggono e basta**: la riga
dell'elenco (`rg-step__title`), la linguetta (`rg-phase-switch__title`), il percorso, il foglio
stampato. Il separatore è un **trattino lungo fra due spazi**: «Ricamo — base pannello». Non è
« · », che nel DS è il separatore **generato dal CSS** fra voci distinte di una riga di meta
(`__kind`, `__meta`, `rg-step__meta`): un punto scritto a mano dentro un titolo si leggerebbe come
quello, cioè come due informazioni invece di un nome.

**Nella testa del pannello il nome si scompone**, perché è l'unico posto in cui si scrive:

- `rg-phase-panel__title` porta il **nome di catalogo** («Ricamo normale», «Pressatura»);
- `rg-phase-panel__purpose` porta il **pezzo scritto a mano**, nel campo che lo modifica.

Due ragioni, e nessuna è di gusto. La prima: il titolo è lo stato **salvato**, il campo è lo stato
che si sta scrivendo; un `<h1>` che contiene il valore e un campo che lo contiene a 20 px di distanza
dicono la stessa cosa due volte, e appena si batte un tasto non la dicono più. La seconda: scomporre
dichiara **quale pezzo del nome si può cambiare** — nella testa l'informazione utile non è il nome
composto (chi è lì sa su quale fase sta), è la cucitura.

**Dov'è la zona.** La testa del blocco passa a cinque zone, in quest'ordine:

| Zona | Classe | Che cosa |
| --- | --- | --- |
| Titolo | `rg-phase-panel__heading` | numero, «Fase N di M», nome di catalogo |
| Gesti sulla fase | `rg-phase-panel__gestures` | a destra del titolo; **dalla 1.62.0 una tendina «Azioni» in una riga sua, fra il titolo e il titoletto; dalla 1.65.0 la tendina sta nell'angolo (`__menu`, dentro la riga del titolo) e qui restano solo gli avvisi** |
| **Titoletto** | `rg-phase-panel__purpose` | riga intera, sul filo del titolo: etichetta «Titoletto», campo, aiuto |
| Riepilogo | `rg-phase-panel__summary` | `__meta` a sinistra, `__status` a destra |
| Documento | `rg-phase-panel__document` | `rg-document` |

- **Riga intera, stesso rientro di `__meta` e `__summary`** (`calc(--rg-space-8 + --rg-space-3)`,
  cioè il numero più il suo stacco): il campo cade sul filo sinistro del titolo. Sotto i 680 px il
  rientro cade, come per le altre zone.
- **Il campo è largo 40 caratteri** (`calc(40ch + --rg-space-8)`, la stessa aritmetica di
  `rg-field--w*`) e si restringe con la testa: quaranta caratteri è il limite del valore, e un
  titoletto che si legge a metà non si rilegge.
- **Non è un terzo figlio di `__name`.** È la ragione per cui la proposta 1.21.0 scartò l'etichetta
  del reparto a destra: nella riga del titolo un campo contende lo spazio a `__gestures`, e sotto i
  680 px va a capo in un punto che non si decide. I due soli altri figli ammessi in `__name` sono
  `rg-scope-mark`, `rg-twin-mark` e `rg-follow-mark` (proposta 1.70.0), che sono timbri da 20 px, non
  controlli da 40.
- **Il valore si legge senza aprire niente**, perché è il valore del campo: leggere è il 95% degli
  usi, quindi niente `rg-disclosure`, chiuso o aperto.

**Due forme, perché ci sono due pagine.** La fase **generica** sta tutta in **una form sola**: lì il
titoletto è un campo di quella form e si salva con «Salva i valori». Il **ricamo** non ha una form
unica: lì `__purpose` è una `<form>` sua, con un bottone **secondario** suo. Il DS stila la zona, non
il salvataggio: la classe va sul contenitore che occupa la zona, qualunque elemento sia.

Dentro la form unica (fase generica, pagina di gruppo):

```html
<div class="rg-phase-panel__purpose">
  <label class="rg-field">
    <span class="rg-field__label">Titoletto</span>
    <input class="rg-input" type="text" name="fasi[2][titoletto]" value="ritiro materiale"
           maxlength="40" aria-describedby="aiuto-titoletto-2">
    <span class="rg-field__help" id="aiuto-titoletto-2">Si aggiunge a «Pressatura» nell'elenco e sul foglio. Massimo 40 caratteri.</span>
  </label>
</div>
```

Con una form sua (il ricamo):

```html
<form class="rg-phase-panel__purpose" method="post" action="…/titoletto">
  <label class="rg-field">
    <span class="rg-field__label">Titoletto</span>
    <input class="rg-input" type="text" name="titoletto" value="base pannello"
           maxlength="40" aria-describedby="aiuto-titoletto-1">
    <span class="rg-field__help" id="aiuto-titoletto-1">Si aggiunge a «Ricamo normale» nell'elenco e sul foglio. Massimo 40 caratteri.</span>
  </label>
  <div class="rg-cluster rg-u-mt-2"><button class="rg-button rg-button--secondary" type="submit">Salva il titoletto</button></div>
</form>
```

**Stati.**

| Stato | Come si vede |
| --- | --- |
| con valore | il valore nel campo; il nome composto si legge nell'elenco, sulla linguetta e sul foglio |
| vuoto | campo vuoto. **Nessun placeholder al posto dell'etichetta**: l'esempio sta nell'aiuto |
| sola lettura | `<input readonly>`: il DS lo dà già su fondo `neutral-50` con il filetto neutro |
| errore (oltre 40 caratteri, lato server) | `rg-field.is-error` + `aria-invalid="true"` e il problema **scritto** nell'aiuto |

- **`maxlength="40"` sul campo**, e il limite anche **scritto** nell'aiuto: un valore tagliato in
  silenzio è un dato perso.
- **L'aiuto nomina il nome di catalogo** («Si aggiunge a «Pressatura»…») e **non ripete il valore**:
  su una pagina di gruppo con tre pannelli ogni aiuto dice della sua fase, e nessuno diventa stantio
  mentre si scrive.
- **Niente `text-transform` sul campo.** Chi scrive deve vedere ciò che batte. Il maiuscolo del
  foglio lo mette il foglio: `rg-worksheet-block` lo dichiara per tutto il suo contenuto dalla
  1.34.0.
- **Su una pagina di gruppo ogni pannello ha la sua zona**, con `name` e `id` propri: la zona sta
  dentro il blocco, quindi dice da sé di quale fase è il titoletto.

**Sul foglio stampato non c'è nessun campo**: il titoletto è già dentro il nome della lavorazione
(`rg-worksheet-block__work`), che il foglio porta in maiuscolo da sé. Nulla cambia in
[worksheet-block](worksheet-block.md).

#### Il titoletto non è lo scopo, e lo scopo non si tocca

Nel pannello convivono **due** cose che si somigliano a parole e non si somigliano per niente nei
fatti. La prima stesura di questa proposta le aveva dichiarate la stessa cosa con due interfacce
diverse, e **sbagliava**: la correzione è arrivata da `rg-product-platform` prima del tag.

| | **Scopo** | **Titoletto** |
| --- | --- | --- |
| che cos'è | parametro di **catalogo**, a **scelta chiusa** | **testo libero**, massimo 40 caratteri |
| dove esiste | su **quattro sotto-tipi** (Pressatura, Forno, Applicazione DTF, Applicazione strass) | su **qualunque** fase |
| quanti valori | sei: rimozione garze, ritiro materiale, trasferimento, sublimazione, fissaggio, pressatura frange | infiniti: lo scrive chi prepara la scheda |
| chi lo legge | **il motore del costo** | nessun conto |
| dove si scrive | nella sezione che contiene i suoi parametri («Informazioni generali»), **e ci resta** | `rg-phase-panel__purpose`, nella testa |

**Lo scopo entra nel calcolo, e per questo non può uscire dalla sua sezione.** Nella piattaforma
`core.storage.stoffa.contesto()` riconosce da lì la sublimatica su stoffa, e il catalogo lo usa per
far nascere il ritiro materiale agganciato al taglio laser: toglierlo da «Informazioni generali» lo
renderebbe non scrivibile, e con esso un pezzo del costo. Il titoletto non entra in nessun conto.

**Convivono sulla stessa fase**, e si leggono come due cose diverse perché stanno in due posti
diversi: una pressatura può avere scopo «ritiro materiale» — che il costo legge — e titoletto
«quella del davanti», che nessuno calcola.

**Il numero che chiude la questione**: lo scopo esiste su quattro sotto-tipi, e l'archivio ha **263
ricami su 282 fasi**. Se il titoletto avesse sostituito lo scopo, i ricami — la quasi totalità delle
fasi — sarebbero rimasti senza l'uno e senza l'altro.

**La prova da applicare**, quando due campi sembrano lo stesso campo: **se un conto lo legge è un
parametro, e sta nella sezione dei suoi parametri; se nessun conto lo legge e serve a distinguere la
cosa, è nome, e sta nella testa.** È la regola §8 («separare input, risultato calcolato e dato
validato») applicata a una coppia che la parola comune nascondeva: nella prima stesura
l'identità era stata dedotta dal fatto che `__kind` scriveva «rimozione garze» accanto al titolo —
e lì la ripetizione c'era davvero, ma era fra `__kind` e il campo dello scopo, non fra lo scopo e il
titoletto.

**Che cosa è superato da questa proposta** (resta nel CSS e nei doc, non va usato nel markup nuovo):

- **lo «scopo» come voce di `__kind`** («Fase 2 di 4 · *rimozione garze* · Principale · con la 3»):
  lì era una **ripetizione** del campo che lo scrive, due righe più in basso. `__kind` torna a dire
  soltanto posizione e relazione. Il **campo** «Scopo» nella sezione «Informazioni generali» **non è
  superato**: è un'altra cosa, e resta dov'è.

**Misurato** (Chrome headless, pannello largo 1.132 px, testa con «Torna alla prima lettura» e
«Elimina fase» in `__gestures`, valore di 34 caratteri):

| Cosa | Valore |
| --- | --- |
| filo sinistro del titolo / del campo | 93 px / 93 px — **coincidono** |
| larghezza del campo | 388 px (40ch + 32) |
| altezza del campo | 41 px (≥ 40, regole §11) |
| fondo della testa / cima della striscia delle tab | 307 px / 307 px — **nessuna sovrapposizione** |
| filetto inferiore della testa | 0 px — la regola `:has(> __body > __sections:first-child)` vale ancora |
| altezza della zona | 111 px nella form unica, 160 px con la form sua (campo + bottone) |

A 420 px di larghezza il rientro cade e il campo scende a 338 px senza uscire dal pannello; il titolo
mantiene il suo rientro di 44 px, esattamente come fanno già `__meta` e `__summary`. La misura
dichiara la configurazione in cui è stata presa: una testa con tre gesti e un valore più lungo alza
la testa, non sposta i fili.

**I posti valutati e scartati**, con la ragione:

| Posto | Perché no |
| --- | --- |
| primo figlio di `__body`, prima di `rg-tabs rg-phase-panel__sections` | **si sovrappone**: `__sections` ha `margin: -24px -24px 24px` ed è disegnata per essere il **primo** figlio di `__body` e salire contro la testa. Qualunque blocco messo prima le finisce sotto per 24 px (misurato: `<details>` a 361–519 px, striscia a 495). In più la regola `:has(> __body > __sections:first-child)` che toglie il filetto alla testa smette di valere, e la testa si ritrova due linee. **Dentro `__body` non si mette niente prima delle tab.** |
| terzo figlio di `__name`, sotto `__title` | giusto di significato, ma contende lo spazio a `__gestures` nella riga del titolo e va a capo dove capita sotto i 680 px (è lo scarto della 1.21.0). `__purpose` prende lo stesso filo sinistro senza stare in quella riga |
| dentro `__gestures` | sono i gesti che cambiano o tolgono i **dati** della fase, a target 40, allineati a destra: un campo di testo lì dentro è un controllo di un'altra famiglia |
| dentro un `rg-tabpanel` | il titoletto è della **fase**, non di una sezione. Sulla pagina del ricamo (cinque tab) finirebbe in «Impostazioni», cioè nascosto, e per leggerlo bisognerebbe scegliere una sezione |
| fuori dal pannello, sopra | perde il legame con la fase: su una pagina di gruppo con tre pannelli non si capisce di quale fase sia |
| in un `rg-disclosure` chiuso, col valore nel trigger | leggere è il 95% degli usi: un valore che chiede un gesto per comparire è un valore che non si legge. E aperto, dentro `__body`, finisce sotto le tab |

### I gesti al telefono (proposta 1.58.1)

> **Rivista dalla 1.62.0.** `__gestures` non si stringe più accanto al titolo: è sempre una riga sua,
> e i gesti stanno in una tendina che al telefono si apre larga quanto la testa. Per chi ha ancora i
> gesti a gruppi di bottoni restano le regole di questa proposta: niente filetto fra i gruppi, 16 px
> fra un gruppo e l'altro, gruppi mai più larghi della testa. Vedi *La testa della fase: i gesti in
> una tendina (1.62.0)*.

Misurato nella piattaforma a 375 px: la pagina di una fase dentro un gruppo collegato era larga 473 px
e scorreva di lato. La causa era una sola: `__gestures` aveva `flex: none`, quindi era larga quanto il
suo contenuto. Con «Cambia le parti del gruppo» e «Riporta alla parte» (due `rg-button--ghost` con
icona, un `rg-action-group` di 367 px) e «Elimina» (un `rg-icon-button` in un gruppo suo) arrivava a
~440 px, in una testa larga ~310. I gruppi andavano già a capo (`rg-action-group` ha `flex-wrap`), ma
non potevano farlo, perché il loro contenitore non si stringeva.

**Sotto i 680 px**, solo lì:

- **`__gestures` si stringe fino alla larghezza della testa** (`flex: 0 1 auto; min-width: 0`).
  Quando i gesti ci stanno accanto al titolo restano lì come prima (per esempio la sola icona di
  «Elimina»). Quando non ci stanno scendono in una riga loro, larga quanto la testa, e i bottoni
  vanno a capo fra loro. Non si usa `flex: 1 1 100%`, perché manderebbe a capo anche la sola icona,
  che oggi sta accanto al titolo.
- **Ogni `rg-action-group` dentro `__gestures`** ha `min-width: 0; max-width: 100%`: non supera mai
  la riga.
- **Fra i gruppi non ci sono filetto né rientro**: si toglie il bordo sinistro di
  `rg-action-group + rg-action-group`, con il suo margine e il suo padding. Quando il secondo gruppo
  andava a capo, il filetto restava appeso a inizio riga, 8 px dentro, e non separava più niente. Al
  suo posto lo spazio: fra un gruppo e l'altro 16 px (`column-gap: --rg-space-4`) contro i 4 dentro
  un gruppo, oppure la riga nuova. «Elimina» resta lontana dagli altri gesti (regole §2). In più ha
  la conferma, l'icona di cestino e il colore di pericolo.

Misurato in Chrome sulla testa di una fase di gruppo con quei tre gesti, con i font di sistema:

| Larghezza | Prima | Dopo |
| --- | --- | --- |
| 375 px | pagina larga 493 px | **375 px**: «Cambia le parti del gruppo», «Riporta alla parte» ed «Elimina» su tre righe, allineati a sinistra, nessun filetto appeso |
| 640 px | 640 px, gruppi su una riga col filetto | 640 px, gruppi su una riga, 16 px fra loro, senza filetto |
| 1008 px | gesti a destra del titolo, filetto | **identica** |

Sopra i 680 px non cambia niente: `__gestures` resta `flex: none` e il filetto fra i gruppi resta.

### La testa della fase: i gesti in una tendina (1.62.0)

> **Rivista dalla 1.65.0 per il posto della tendina**: sta nell'angolo in alto a destra, ultimo figlio
> di `__heading` (`rg-phase-panel__menu`), senza `--start`. Le regole 1, 2, 3 e 6 qui sotto valgono per
> il markup 1.62.0–1.64.0, che continua a funzionare; contenuto, gruppi, voci, «Elimina la fase» e
> tastiera (regole 4 e 5) non cambiano. Vedi *La tendina nell'angolo (1.65.0)*.

Il giudizio sulla 1.59.0, su uno schermo di ~1150 px: *«quei bottoni sembra che volino e non si
capiscono nemmeno che sono cliccabili; alcune scritte si spezzano altre no, le altezze non sono
uguali»*. Le cause, tutte nella testa:

| Che cosa si vedeva | Causa |
| --- | --- |
| i gesti «volano» | `__head` aveva `align-items: center`: i gesti si centravano su un blocco alto tre righe («Fase N di M», titolo, titoletto) |
| non sembrano cliccabili | erano `rg-button--ghost`, senza bordo; «Elimina» un cestino senza parola |
| il titolo si spezza | `__gestures { flex: none }` accanto a `__heading { flex: 1 1 32ch }`: i gesti si prendevano la riga e il titolo andava a capo |
| altezze diverse | `<button>`, `<a>` e il `<summary>` dei menu a 41 px, il cestino a 40, i `--small` a 32 |
| un «·» a inizio riga | in `__kind` il punto era il `::before` della voce dopo: andava a capo con lei |

**Prima stesura, scartata.** Dieci bottoni `rg-button--secondary` in una riga sotto il titolo, a quattro
gruppi, «Elimina la fase» spinta a destra: a 1150 px erano tre righe di bottoni. **Decisione di
Lorenzo**: i gesti stanno **sempre a sinistra**, «Elimina la fase» compresa, in **una tendina
«Azioni»** sotto il titolo; fuori resta solo l'avviso delle fasi doppie.

**Le regole.**

1. **Titolo, poi gesti, poi titoletto, ognuno su una riga intera.** `__heading` e `__gestures` sono a
   riga intera (`flex: 1 1 100%`), e `__head` allinea in alto (`align-items: flex-start`). La riga dei
   gesti è rientrata sul filo del titolo, come `__meta`, `__summary` e `__purpose`
   (`calc(--rg-space-8 + --rg-space-3)`); sotto i 680 px il rientro cade. L'ordine visivo è quello del
   markup: `__heading`, `__gestures`, `__purpose`, `__summary`, `__document`.
2. **Nella riga dei gesti ci sono due cose, a sinistra**: la tendina
   (`rg-action-menu rg-action-menu--start rg-action-menu--caret`, bottone
   `rg-button rg-button--secondary rg-action-menu__trigger` con la parola «Azioni») e, **solo quando
   c'è**, l'avviso `<a class="rg-button rg-button--secondary">` con `rg-icon-avviso` e «Fasi doppie nelle
   altre parti · N». Tutti e due alti 40 (44 al tocco): dentro `__gestures` il DS porta ogni `rg-button`
   a quell'altezza, `<summary>` e `<a>` compresi.
3. **La tendina è la variante «tendina dei gesti» di `rg-action-menu`** (vedi
   [action-group](action-group.md#la-tendina-dei-gesti-di-un-oggetto-1620)): si apre allineata a
   sinistra (`--start`), la freccia la disegna il DS (`--caret`, niente «▾» nel testo), le voci stanno a
   gruppi con un titoletto, «Elimina la fase» è l'ultima, rossa, dopo un separatore.
4. **I gruppi, nell'ordine** (le parole sono ancora da confermare; la struttura no):

   | Titoletto | Voci |
   | --- | --- |
   | In questa parte | Collega a un'altra fase… · Togli dal gruppo · Aggiungi «…» |
   | Nelle altre parti | Tieni uguale a un'altra parte… *oppure* Scollega dalle parti · Per tutto il prodotto *oppure* Scegli le parti che ci passano · Tieni solo su questa parte |
   | Questa fase | Rileggi la scheda · Cambia tipo… |
   | *(separatore, nessun titoletto)* | Elimina la fase |

   Un gruppo senza voci non si scrive, col suo titoletto. Se nella tendina resta solo «Elimina la
   fase», il separatore non serve.
5. **Le voci sono `<button class="rg-action-menu__item">` dentro il `<form>` della fase**: di
   `type="submit"` con `formaction` e `data-conferma` per i gesti che agiscono subito, di
   `type="button"` con `aria-haspopup="dialog"` per quelli che **aprono una finestra** (`rg-modal`).
   Il testo di queste ultime finisce con «…». Niente secondo elenco dentro la tendina. Aprendo la
   finestra il controller chiude la tendina, e chiudendo la finestra rimette il focus sul bottone
   «Azioni».
6. **Al telefono** (sotto i 680 px) la lista si apre **larga quanto la testa**, subito sotto il bottone:
   dentro `__gestures` il menu smette di essere il riferimento della lista e lo diventa la riga dei
   gesti. Voci da 44 px, testo che va a capo invece di allargare la lista.

**«Fase N di M»: il punto in coda.** In `__kind` il separatore è ora la **coda** della voce prima
(`> *:not(:last-child)::after`), attaccato alla sua ultima parola senza spazio, quindi senza un punto
di rottura fra i due: il punto chiude una riga e non ne apre mai una. Ogni voce va a capo **intera**
finché ci sta, e si spezza dentro di sé solo se è più lunga della riga. Niente `nowrap` rigido. Nel
markup **non** si scrive il punto.

```html
<header class="rg-phase-panel__head">
  <div class="rg-phase-panel__heading">
    <span class="rg-phase-panel__num" aria-hidden="true">2</span>
    <div class="rg-phase-panel__name">
      <p class="rg-phase-panel__kind"><span>Fase 2 di 4</span><span>rimozione garze</span><span>Principale · con la 1 e la 3</span></p>
      <h2 class="rg-phase-panel__title"><span class="rg-u-visually-hidden">Fase 2: </span>Pressatura</h2>
    </div>
  </div>

  <div class="rg-phase-panel__gestures" role="group" aria-label="Azioni sulla fase 2">
    <details class="rg-action-menu rg-action-menu--start rg-action-menu--caret">
      <summary class="rg-button rg-button--secondary rg-action-menu__trigger">Azioni</summary>
      <ul class="rg-action-menu__list">
        <li class="rg-action-menu__group">
          <span class="rg-action-menu__heading" id="azioni-2-parte">In questa parte</span>
          <ul class="rg-action-menu__sublist" aria-labelledby="azioni-2-parte">
            <li><button class="rg-action-menu__item" type="button" aria-haspopup="dialog"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-collega"></use></svg>Collega a un'altra fase…</button></li>
            <li><button class="rg-action-menu__item" type="submit" formaction="…/scollega" data-conferma="…"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-scollega"></use></svg>Togli dal gruppo</button></li>
            <li><button class="rg-action-menu__item" type="submit" formaction="…/accanto"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-aggiungi"></use></svg>Aggiungi «Pulizia fili»</button></li>
          </ul>
        </li>
        <li class="rg-action-menu__group">
          <span class="rg-action-menu__heading" id="azioni-2-altre">Nelle altre parti</span>
          <ul class="rg-action-menu__sublist" aria-labelledby="azioni-2-altre">
            <li><button class="rg-action-menu__item" type="button" aria-haspopup="dialog"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-copia"></use></svg>Tieni uguale a un'altra parte…</button></li>
            <!-- oppure: <button class="rg-action-menu__item" type="submit" formaction="…" data-conferma="…">…Scollega dalle parti</button> -->
            <li><button class="rg-action-menu__item" type="button" aria-haspopup="dialog"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-collega"></use></svg>Per tutto il prodotto</button></li>
            <!-- oppure: Scegli le parti che ci passano -->
            <li><button class="rg-action-menu__item" type="submit" formaction="…/ambito" data-conferma="…"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-scollega"></use></svg>Tieni solo su questa parte</button></li>
          </ul>
        </li>
        <li class="rg-action-menu__group">
          <span class="rg-action-menu__heading" id="azioni-2-fase">Questa fase</span>
          <ul class="rg-action-menu__sublist" aria-labelledby="azioni-2-fase">
            <li><button class="rg-action-menu__item" type="submit" formaction="…/rileggi" data-conferma="…"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-ricarica"></use></svg>Rileggi la scheda</button></li>
            <li><button class="rg-action-menu__item" type="button" aria-haspopup="dialog"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-modifica"></use></svg>Cambia tipo…</button></li>
          </ul>
        </li>
        <li class="rg-action-menu__separator" aria-hidden="true"></li>
        <li><button class="rg-action-menu__item rg-action-menu__item--danger" type="submit" formaction="…/delete" data-conferma="Si elimina «Pressatura» con le sue operazioni e i valori scritti."><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-elimina"></use></svg>Elimina la fase</button></li>
      </ul>
    </details>
    <a class="rg-button rg-button--secondary" href="…/doppie"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-avviso"></use></svg>Fasi doppie nelle altre parti · 8</a>
  </div>

  <div class="rg-phase-panel__purpose"><!-- il titoletto --></div>
  <div class="rg-phase-panel__summary"><!-- __meta, __status --></div>
  <div class="rg-phase-panel__document"><!-- se c'è --></div>
</header>
```

Gli `id` dei titoletti portano il **numero della fase** (`azioni-2-parte`): in una pagina di gruppo c'è
una tendina per pannello. Le icone sono quelle del set, nessuna nuova (`collega`, `scollega`,
`aggiungi`, `copia`, `ricarica`, `modifica`, `elimina`, `avviso`). Pagina di prova senza CSS locale, con
la tendina aperta: [`examples/rg-phase-head.html`](../examples/rg-phase-head.html).

**L'avviso accanto alla tendina** resta un `rg-button--secondary` con l'icona d'avviso, senza uno stile
suo: è un collegamento a un'altra pagina, alto come la tendina e col bordo come lei. Non prende un
colore d'avviso: un giallo o un'ambra accanto ad «Azioni» peserebbe più del bottone che porta i gesti,
e l'avviso lo dicono già la parola, l'icona e il numero.

**Misurato** in Chrome sulla pagina di prova (tendina aperta, dieci voci, font di sistema, pointer fine):

| Larghezza | Risultato |
| --- | --- |
| 1150 px | pagina 1134 su 1134; titolo su una riga; «Azioni» (92×40) e l'avviso (246×40) sul filo del titolo (x 85); lista aperta **da x 85**, larga 245, 4 px sotto il bottone; titoletti alti 29, voci 40, icona 16×16 centrata sulla voce; separatore e «Elimina la fase» in fondo, in rosso; freccia girata in su a tendina aperta |
| 375 px | **pagina 375 su 375**; l'avviso va sotto «Azioni»; la lista va da x 33 a 342, **larga quanto la testa** (309), sopra l'avviso; voci da **44**; «Elimina la fase» ultima |
| Prima: CSS 1.59.0 con dieci bottoni nella testa | a 1150 px la pagina si allargava a **2027 px** |

### La tendina nell'angolo (1.65.0)

Decisione di Lorenzo del 02/12, sulla testa della 1.62.0: *«possiamo spostarle comunque nell'angolo
alto a destra?»*. La tendina «Azioni» lascia la riga `__gestures` e va **nell'angolo in alto a destra
della testa**, sulla riga del titolo. Contenuto, gruppi, voci, «Elimina la fase» in fondo e tastiera
sono quelli della 1.62.0; cambia solo il posto.

**Perché non torna il «volano» della 1.59.0.** Allora i gesti erano una fila di bottoni centrata su un
blocco alto tre righe, e si prendevano la larghezza del titolo. Qui c'è **un bottone solo** (92 px), che
sta **sulla riga del titolo** e non al centro del blocco; il titolo va a capo fra le parole.

**Lo slot: `rg-phase-panel__menu`.** È una classe in più sul `<details>` della tendina, che è
l'**ultimo figlio di `__heading`**, dopo `__name`. Niente wrapper: il `<details>` è già il riferimento
della sua lista (`position: relative`), e una scatola in più servirebbe solo a spostarlo.
(`rg-phase-panel__actions` esiste già e vuol dire un'altra cosa: le azioni di una sezione, in
`__intro`.)

| Che cosa | Come |
| --- | --- |
| dove | spinta a destra (`margin-inline-start: auto`), mai stretta (`flex: none`) |
| in verticale | sulla riga del titolo, come `__num`; **mai** `align-self: center`. Il **centro del bottone cade sul centro del numero**: `__num` scende di un'etichetta `__kind` + 4 ed è alto 32; il bottone è alto 40, quindi scende di 4 in meno (`margin-top` = l'altezza di `__kind`). Al tocco, alto 44, scende di altri 2. Se «Fase N di M» va su due righe il titolo scende e numero e bottone no, tutti e due: restano in pari fra loro (per il numero era già così) |
| altezza | 40, 44 su `pointer: coarse`: stesso padding (8) e interlinea (1,4) dei bottoni di `__gestures`. Un `rg-button` da solo sarebbe 41 |
| bottone | `rg-button rg-button--secondary rg-action-menu__trigger`, con `--caret` sul menu |
| la lista | si apre **sotto il bottone, allineata a destra** (`right: 0`, la regola generica di `rg-action-menu`) e cresce verso sinistra, dentro la testa. **Niente `--start`**: se è rimasto nel markup, nell'angolo il DS lo annulla. Al telefono vale il limite che c'è già (larga al massimo la finestra meno 32 px, voci che vanno a capo) |

Le regole della 1.62.0 per la tendina **dentro `__gestures`** sotto i 680 px (menu `position: static`,
lista da bordo a bordo della testa) **non** valgono nell'angolo: `__heading` non è un riferimento per
una lista, e non lo diventa.

**Sotto i 680 px la tendina va a capo, a destra.** `__heading` va a capo (`flex-wrap: wrap`), `__name`
prende tutta la riga accanto al numero, e la tendina scende su una riga sua, **sotto il titolo, spinta a
destra**, a 12 px dal titolo (il `gap` di `__heading`). Succede sempre, non solo con un titolo lungo:
il posto della tendina non dipende dal nome della fase. Senza la tendina non cambia niente. La ragione
è misurata (Chrome, Arial perché AGNext non è caricato, pagina con 16 px di margine, sui nomi di
catalogo delle fasi):

| A 375 px | Tendina nell'angolo | Tendina a capo (1.65.0) |
| --- | --- | --- |
| larghezza del titolo | 161 px | 265 px |
| «Ricamo normale» | due righe | una riga |
| «Pressatura + Sabbiatura» | tre righe, a capo fra le parole | due righe, a capo fra le parole |
| «Lavorazione esterna» | «Lavorazione» **spezzata a metà parola** (`overflow-wrap: anywhere`) | due righe, intera |
| «Applicazione DTF», «Applicazione strass» | «Applicazione» **spezzata** | una riga |
| «Stampa Muchcolours» | «Muchcolours» **spezzata**, tre righe | due righe, intera |
| «Fase 2 di 4 · Principale» | due righe: il numero non cade più sul titolo | una riga |

I due nomi dell'esempio, «Ricamo normale» e «Pressatura + Sabbiatura», a 375 px nell'angolo **non** si
spezzano a metà: a decidere sono gli altri nomi del catalogo.

A 360 px nell'angolo si spezza anche «sublimatica»; a 320 il titolo ha 106 px e si spezzano anche
«Pressatura» e «Sabbiatura». A capo (265, 250 e 210 px) **nessun nome di catalogo si spezza** a 375, 360
e 320. Sopra i 680 px (misurato a 681 e a 1150) il bottone sta nell'angolo, col centro sul centro del
numero, anche al tocco (alto 44, misurato a 1150), e la lista aperta resta dentro i
lati della testa.

**`__gestures` resta, solo per gli avvisi.** Oggi l'unico è «Fasi doppie nelle altre parti · N»
(`<a class="rg-button rg-button--secondary">` con `rg-icon-avviso`), e la piattaforma scrive la riga
**solo quando l'avviso c'è**. Resta come nella 1.62.0: riga sua sotto il titolo, a sinistra sul suo filo,
bottoni alti 40 (44 al tocco).

**Accessibilità.** Il bottone dice di quale fase sono le azioni: «Azioni» più un pezzo nascosto alla
vista, ` sulla fase 2` (`rg-u-visually-hidden`), perché il `role="group"` di `__gestures` che lo diceva
nella 1.62.0 non lo contiene più. Il pezzo nascosto non cambia la larghezza del bottone. Nel markup la
tendina viene dopo il titolo e prima degli avvisi: è anche l'ordine del Tab e del lettore di schermo.

```html
<header class="rg-phase-panel__head">
  <div class="rg-phase-panel__heading">
    <span class="rg-phase-panel__num" aria-hidden="true">2</span>
    <div class="rg-phase-panel__name">
      <p class="rg-phase-panel__kind"><span>Fase 2 di 4</span><span>rimozione garze</span><span>Principale · con la 1 e la 3</span></p>
      <h2 class="rg-phase-panel__title" id="titolo-fase-2"><span class="rg-u-visually-hidden">Fase 2: </span>Pressatura</h2>
    </div>
    <details class="rg-action-menu rg-action-menu--caret rg-phase-panel__menu">
      <summary class="rg-button rg-button--secondary rg-action-menu__trigger">Azioni<span class="rg-u-visually-hidden"> sulla fase 2</span></summary>
      <ul class="rg-action-menu__list">
        <!-- gruppi, separatore ed «Elimina la fase»: uguali alla 1.62.0 -->
      </ul>
    </details>
  </div>

  <!-- solo quando c'è un avviso -->
  <div class="rg-phase-panel__gestures" role="group" aria-label="Avvisi sulla fase 2">
    <a class="rg-button rg-button--secondary" href="…/doppie"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-avviso"></use></svg>Fasi doppie nelle altre parti · 8</a>
  </div>

  <div class="rg-phase-panel__purpose"><!-- il titoletto --></div>
  <div class="rg-phase-panel__summary"><!-- __meta, __status --></div>
  <div class="rg-phase-panel__document"><!-- se c'è --></div>
</header>
```

**Dalla 1.62.0 alla 1.65.0, nel markup:** il `<details>` esce da `__gestures` ed entra in fondo a
`__heading`; perde `rg-action-menu--start` e prende `rg-phase-panel__menu`; il `<summary>` prende
` sulla fase N` nascosto alla vista. Il `<ul>` non cambia. Se poi `__gestures` resta vuota, non si scrive.

**Compatibilità.** La tendina dentro `__gestures` (markup 1.62.0–1.64.0) continua a funzionare com'era:
nessuna regola tolta, e misurato col CSS 1.64.0 e con questo a 320, 375 e 1150 px le posizioni e le
misure della testa sono identiche. Pagina di prova, con la tendina aperta:
[`examples/rg-phase-head.html`](../examples/rg-phase-head.html).

## Tastiera e accessibilità




Due tablist ARIA, uno dentro l'altro: quello delle sezioni sta nel `tabpanel` della fase.

- **Tab** entra nelle linguette sulla scelta (roving tabindex: `tabindex="0"` sulla scelta, `-1`
  sulle altre). **Tab** di nuovo porta nel pannello: prima le tab di sezione, poi i campi.
- **Frecce destra / sinistra** (anche **giù / su**) passano alla linguetta vicina e la attivano;
  **Home / Fine** alla prima e all'ultima. L'attivazione è automatica, perché i pannelli sono già nel
  DOM.
- **Il tablist è `__tabs`**, etichettato dalla didascalia con `aria-labelledby`. La didascalia non sta
  dentro il tablist, perché un `role="tablist"` possiede solo tab.
- **Nome accessibile della linguetta = il suo contenuto**: «3 Collegata · dopo la 2 Sabbiatura e
  soffiatura finale 7 da compilare»; dalla 1.20.0 con il reparto dalla tessera, «3 Collegata · dopo
  la 2 Reparto: Pressatura e soffiatura Sabbiatura e soffiatura finale 7 da compilare». Dalla
  proposta 1.21.0, con ruolo e «da compilare» nascosti alla vista, Chrome calcola «3 Sabbiatura e
  soffiatura finale, collegata 7 da compilare». Non accorciarlo con `aria-label` sulla linguetta.
- **Il blocco ha un titolo visibile** (`__title`, dalla 1.17.0), con il numero in un prefisso nascosto
  alla vista («Fase 3: »): chi naviga per intestazioni trova la fase e il suo numero.
- **Target:** linguetta ≥ 40 px (in pratica 64). Nel piede i bottoni restano a 40 px, senza
  `--small`.

### Unico form

- **Fonte di verità:** `aria-selected` sulla linguetta o sulla tab; il pannello la segue con
  `is-active`.
- **Arrivo diretto su una collegata:** lo stato lo rende il server nell'HTML, non un click simulato
  al caricamento.
- **Dopo il salvataggio si torna sul pannello attivo:** il controller scrive fase e sezione in un
  campo nascosto, il server lo rilegge.

Controller di riferimento, valido per i due livelli:

```js
function rgSelectTab(tab) {
  tab.closest('[role="tablist"]').querySelectorAll(':scope > [role="tab"]').forEach((t) => {
    const on = t === tab;
    t.setAttribute('aria-selected', String(on));
    t.tabIndex = on ? 0 : -1;
    t.classList.toggle('is-active', on);
    document.getElementById(t.getAttribute('aria-controls'))?.classList.toggle('is-active', on);
  });
}
document.addEventListener('click', (e) => {
  const tab = e.target.closest('[role="tab"]'); if (tab) rgSelectTab(tab);
});
document.addEventListener('keydown', (e) => {
  const tab = e.target.closest('[role="tab"]'); if (!tab) return;
  const tabs = [...tab.closest('[role="tablist"]').querySelectorAll(':scope > [role="tab"]')];
  const i = tabs.indexOf(tab);
  const to = { ArrowRight: i + 1, ArrowDown: i + 1, ArrowLeft: i - 1, ArrowUp: i - 1, Home: 0, End: tabs.length - 1 }[e.key];
  if (to === undefined) return;
  e.preventDefault();
  const next = tabs[(to + tabs.length) % tabs.length];
  rgSelectTab(next); next.focus();
});
```

## Da non fare

- **Fasi collegate e sezioni nella stessa `rg-tabs`**, o linguette con l'aspetto di una tab.
- **Un fondo diverso in hover:** il fondo è il segno della scelta.
- **`rg-section-card` dentro `rg-phase-panel`**, o un titolo di sezione che ripete la tab accesa.
- **La fase senza numero**, o il nome della fase come titolo della testata della pagina: dalla 1.17.0 la
  testata parla della parte, il blocco della fase.
- **`rg-part-edge` sul blocco della fase**: il filetto colorato è della parte, e sta sulla testata.
- **La riga di riepilogo come fila di badge** fuori dal blocco: va in `__meta`, nella testa.
- **«Elimina fase» nella testata della pagina, fra le azioni del documento, o nel piede del blocco**:
  sta nella testa del blocco, in `__gestures`.
- **Una larghezza fissa o `flex: none` su `__gestures` o sui suoi gruppi sotto i 680 px** (dalla
  proposta 1.58.1): i gesti devono poter andare a capo nella testa, altrimenti la pagina scorre di lato.
- **I gesti sulla fase come fila di bottoni, accanto al titolo o spinti a destra** (dalla 1.62.0): stanno
  nella tendina «Azioni», che dalla 1.65.0 sta nell'angolo (`__menu`). Fuori dalla tendina solo l'avviso
  «Fasi doppie nelle altre parti · N», in `__gestures`.
- **La tendina nell'angolo con `--start`, centrata sul blocco, o in un wrapper** (dalla 1.65.0): niente
  `--start` (la lista uscirebbe a destra; nell'angolo il DS lo annulla comunque), niente
  `align-self: center` (è il «volano» della 1.59.0), e il `<details>` è figlio diretto di `__heading`.
- **Un secondo bottone accanto alla tendina, nella riga del titolo** (dalla 1.65.0): nell'angolo sta un
  bottone solo. Un avviso va in `__gestures`, sotto il titolo.
- **«Elimina la fase» fuori dalla tendina, a sola icona, o non in fondo** (dalla 1.62.0): è l'ultima voce,
  dopo `rg-action-menu__separator`, con `rg-action-menu__item--danger`, icona e testo, e la conferma.
- **Un secondo elenco dentro la tendina** per le voci con «…»: aprono una finestra (`rg-modal`).
- **«▾» scritto nel testo del bottone**: la freccia la disegna il DS (`rg-action-menu--caret`).
- **Un `rg-button--small` nella riga dei gesti, o un'altezza scritta a mano**: il DS la porta tutta a 40
  (44 al tocco).
- **Il punto «·» scritto nel markup di `__kind`**, fra una voce e l'altra: lo mette il DS in coda
  alla voce prima, e un punto scritto a mano tornerebbe a comparire a inizio riga.
- **Il compilatore fra sei bottoni uguali**: è la primaria della sezione Sequenza stop.
- **Il colore pieno del reparto a schermo** (`rg-dept-band` senza `--quiet`).
- **La fascia `__band` subito sotto le linguette** (dalla 1.20.0): si legge come il loro bordo. A schermo il reparto sta nella tessera.
- **La tessera del reparto sola e muta**: sulla linguetta ha `role="img"` e `aria-label`, nella riga `__kind` ha il nome accanto.
- **Il reparto attaccato alla fase** (dalla proposta 1.21.0): non va come primo pezzo di `__kind`, sta nella riga `__department`.
- **La riga del reparto con un fondo o con il filetto da bordo a bordo**: sotto la linguetta scelta si legge come la sua base.
- **Il ruolo, la tessera o «N da compilare» a parole sulla linguetta**: numero, titolo e un numero nudo bastano.
- **`<a href>` sulle linguette in un form unico:** la navigazione perderebbe i valori non salvati.
- **Qualunque cosa prima di `rg-phase-panel__sections` dentro `__body`**: la striscia delle tab ha i margini negativi ed è il primo figlio per contratto; ciò che le sta davanti le finisce sotto per 24 px.
- **Il titoletto in un `rg-tabpanel`, in `__gestures`, in un `rg-disclosure` o fuori dal pannello**: sta in `rg-phase-panel__purpose`, nella testa del blocco.
- **Il titoletto scritto due volte nella stessa testa** (dentro `__title` *e* nel campo, o nel campo *e* come voce di `__kind`).
- **Rinumerare le fasi dentro il gruppo, o usare 2a/2b.**

## Fonti

- NN/g, *Tabs, Used Right*: le tab di un controllo sono sorelle; non si mescolano tab di contenuto e
  di navigazione; la tab scelta deve distinguersi a colpo d'occhio e connettersi al suo contenuto.
- W3C ARIA APG, *Tabs Pattern*: roving tabindex, frecce, Home/Fine.
- GOV.UK Design System, *Complete multiple tasks*: i compiti correlati si raccolgono sotto
  un'intestazione di gruppo.
- Gestalt, *common region* e *connectedness*: ciò che condivide un contorno, o vi è attaccato, si
  legge come una cosa sola.
