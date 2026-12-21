# Sequenza di fasi (`rg-steps` / `rg-step`)

## Scopo

Elenco **ordinato** di fasi di un processo — le fasi di una lavorazione, i passi di un percorso
macchina, gli stadi di una revisione — dove ogni fase è un **contenitore**: ha un numero di
posizione, un titolo forte, parametri tecnici, un contenuto che si apre **in loco** (le sue
operazioni) e azioni proprie sempre visibili.

Aggiunto in v1.3.0. Nasce da un caso reale: l'elenco delle fasi nella scheda parte di
`rg-product-platform` era stato costruito con `rg-list-row--link` e risultava indistinguibile
da una tabella di dati — l'ordine non si leggeva, il titolo pesava quanto un metadato e la riga
navigabile, per contratto, non può portare azioni.

**Quando NON serve.** Se le voci non hanno un ordine significativo, se non contengono altro e se
non hanno azioni proprie, resta una lista: `rg-list-row` (inerte, con azioni inline) o
`rg-list-row--link` (naviga al dettaglio). Per una sezione collassabile di pagina — anagrafica,
allegati — c'è `rg-disclosure--boxed`, che non è un record e non ha azioni.

## Varianti e stati

| Classe | Quando |
| --- | --- |
| `rg-step` | Fase della sequenza. |
| `rg-step--danger` | Fase in stato irrisolto o incompleto: numero in `danger` con bordo forte. Va **sempre** accompagnata da un badge o da un testo che dica il problema: il colore non basta. |
| `rg-steps--grouped` | Sulla `<ol>`: la sequenza contiene almeno un gruppo di fasi collegate. Riserva la colonna della graffa su **tutte** le righe (v1.16.0). |
| `rg-step--group` | Fase che appartiene a un gruppo: il DS disegna la graffa a sinistra del numero. |
| `rg-step--group-start` / `rg-step--group-end` | Prima e ultima fase del gruppo: chiudono i capi della graffa. Si mettono sempre, anche su gruppi di due. |
| `rg-step--principal` | La fase principale del gruppo: il DS disegna il dente dalla graffa al suo numero. |
| `rg-step__role` | Ruolo nel gruppo, in testo, **sotto** il titolo e primo della riga dei segni (`rg-cluster`, dalla 1.57.2): «Principale», «Collegata · prima della 2», «Collegata · dopo la 2». |
| `rg-step__link` | Al posto di `rg-step__toggle` quando la fase **si apre nella sua pagina** invece che in loco: la riga è un `<a>`, stessa geometria, niente segno `+`/`−`, niente corpo (1.68.0, [sotto](#fasi-che-si-aprono-dalla-riga-e-si-trascinano-1680)). |
| `rg-steps--sortable` | Sulla `<ol>`: le fasi si riordinano **trascinandole** dalla maniglia `rg-step__handle`, per blocchi; le frecce su/giù restano (1.68.0, [sotto](#fasi-che-si-aprono-dalla-riga-e-si-trascinano-1680)). |

Stati: `aria-expanded="false|true"` sul toggle (collassata/espansa, con segno `+`/`−` e numero
invertito), `:hover`, `:focus-visible` sul toggle e su ogni azione. La fase senza contenuto mostra
`rg-empty` nel corpo; il caricamento del contenuto usa `rg-loading` nel corpo, non uno stato del
toggle.

## Struttura

```html
<ol class="rg-steps">
  <li class="rg-step">
    <div class="rg-step__head">
      <button class="rg-step__toggle" type="button" aria-expanded="true" aria-controls="fase-1-corpo" id="fase-1-toggle">
        <span class="rg-step__num">1</span>
        <span class="rg-step__headline">
          <span class="rg-step__title">Ricamo piatto</span>
          <span class="rg-step__meta"><span>Ricamo</span><span>densità 4.2 pt/mm</span><span>altezza 2.0 mm</span></span>
        </span>
        <span class="rg-step__aside"><span class="rg-badge rg-badge--count">4 operazioni</span></span>
      </button>
      <div class="rg-step__actions">
        <button class="rg-button rg-button--ghost" type="button">Modifica</button>
        <button class="rg-button rg-button--ghost rg-button--danger" type="button">Elimina</button>
      </div>
    </div>
    <div class="rg-step__body" id="fase-1-corpo" role="region" aria-labelledby="fase-1-toggle">
      <!-- operazioni della fase: rg-table, rg-list, rg-key-value… -->
    </div>
  </li>
</ol>
```

- `<ol>` non è decorativo: è l'ordine della sequenza per chi legge con la tastiera o con uno
  screen reader. Il numero visibile in `rg-step__num` resta nel markup perché è **un dato**
  (il numero di fase dell'archivio), non un contatore di presentazione: se la fase 3 viene
  eliminata, il numero mostrato è quello che dice il dominio.
- **Il blocco è rigato, non è un pannello.** Il DS mette un filetto forte nero sopra e sotto
  l'intera sequenza — così ha un inizio e una fine dichiarati — e un filetto neutro fra una fase
  e l'altra, da bordo a bordo: lo stesso idioma di `rg-table` (filetto forte in testa, filetti
  fra le righe). Niente bordo perimetrale e niente sfondo: sarebbe una card, e una sequenza non
  è una card. Non aggiungere `<hr>` né classi locali di separazione.
- Il filetto di separazione sta **in testa alla fase seguente**, non in coda alla precedente:
  è la stessa linea che chiude il corpo di una fase aperta. Senza, il contenuto espanso sfuma
  nella fase successiva proprio dove la struttura serve di più.
- Il **filo verticale** che unisce i numeri è generato dal DS (`::before` di `rg-step`): non
  disegnare linee, frecce o connettori nel markup. Attraversa il filetto di separazione, perché
  la sequenza continua da una fase all'altra.
- Il segno `+`/`−` è generato dal DS e segue `aria-expanded`, come nella disclosure: **non**
  aggiungere un chevron. Numero e segno non sono due indicatori della stessa cosa — il numero
  dice *dove sei nella sequenza*, il segno dice *se la fase è aperta* — e stanno ai due capi
  opposti del toggle proprio per non leggersi come un unico blocco.
- `rg-step__aside` è opzionale: contiene badge di sola lettura (conteggio operazioni, stato del
  dato). Mai controlli.
- **Il reparto nella meta** è `rg-dept-label` («REPARTO PRESSATURA E SOFFIATURA», maiuscolo dal CSS; proposta
  1.21.1): sta da solo, quindi con «Reparto» davanti. Vedi [dept-mark](dept-mark.md#uso-e-limiti).
- I parametri tecnici stanno in `rg-step__meta`, in mono, **con l'unità accanto al valore**
  (`densità 4.2 pt/mm`, non `4.2`). I separatori `·` li mette il CSS: nel markup solo `<span>`.
- Numero a 1–2 cifre: la casella è larga `--rg-space-8` e non cresce. Oltre le 99 fasi il
  problema non è il componente.

## Il nome prima di tutto (proposta 1.57.2)

*«Quando ci sono tante fasi e magari colori sopra associati si perde un po' il nome della fase,
servirebbe renderlo un po' più evidente»* (Lorenzo, 2026-11-26). Fino alla 1.57.1 ruolo di gruppo e
timbri stavano **sopra** il titolo: in un elenco con un timbro colorato su più righe l'occhio
scorreva i timbri e il nome scivolava sulla seconda riga, sotto la casella del numero.

L'ordine dei figli di `rg-step__headline` è questo, ed è il contratto:

1. `rg-step__title` — il nome, sulla riga del numero, in **bold** (prima medium): pesa più dei timbri;
2. **una** riga `rg-cluster` (quella di `rg-layout.css`) coi segni della riga, in quest'ordine:
   `rg-step__role`, `rg-scope-mark`, `rg-twin-mark`, `rg-follow-mark` ([follow](follow.md), proposta
   1.70.0). Si scrive solo se c'è almeno un segno;
3. `rg-step__meta`.

```html
<span class="rg-step__headline">
  <span class="rg-step__title">Sabbiatura e soffiatura finale</span>
  <span class="rg-cluster">
    <span class="rg-step__role">Collegata · dopo la 2</span>
    <span class="rg-twin-mark">Parametri uguali · dietro</span>
  </span>
  <span class="rg-step__meta"><span class="rg-dept-label"><span class="rg-dept-label__kind">Reparto</span> Pressatura e soffiatura</span><span>2 operazioni</span></span>
</span>
```

- **I timbri non cambiano**: stessa misura, stessa campitura, stesso contorno. Cambia solo il posto, e
  il peso del nome. Dentro `__headline` la riga dei segni è più stretta di un `rg-cluster` normale
  (4 px fra le righe, 8 fra i segni), come la meta.
- Il **nome accessibile** del toggle comincia dal nome: «3 Sabbiatura e soffiatura finale Collegata ·
  dopo la 2 PARAMETRI UGUALI · DIETRO Reparto Pressatura e soffiatura 2 operazioni».
- **Il markup vecchio regge** (timbro o ruolo figli diretti di `__headline`, sopra il titolo): il CSS
  li tiene alla loro larghezza come prima. È fuori contratto dalla 1.57.2, va portato all'ordine nuovo.
- **Al telefono** (sotto 680 px) il toggle va a capo: sulla prima riga numero, nome e segno `+`/`−`;
  sotto, i badge di `__aside` a tutta riga, allineati al nome; sotto ancora le azioni, come prima.
  Prima i badge restavano accanto al nome e lo stringevano a ~100 px: «RICAMO» si spezzava in
  «RICAM / O» e a 375 px la pagina diventava larga 410. Sopra i 680 px la riga non cambia.

## Perché non `<details>` / `<summary>`

Le azioni della fase stanno sulla riga di intestazione e devono essere sempre raggiungibili.
Dentro un `<summary>` sarebbero **controlli annidati in un controllo**: markup invalido,
attivazione ambigua col mouse, tastiera rotta. Fuori dal `<summary>` sarebbero contenuto
rivelabile, quindi nascoste a fase chiusa — cioè il contrario del requisito.

La struttura corretta non usa `<details>`: il toggle è un `<button>` e le azioni sono suoi
**fratelli** dentro `rg-step__head`. Il compromesso, dichiarato: lo stato non è più nativo, serve
un controller (tre righe, sotto) o il rendering lato server dei due attributi.

```js
document.addEventListener('click', (e) => {
  const t = e.target.closest('.rg-step__toggle'); if (!t) return;
  const open = t.getAttribute('aria-expanded') === 'true';
  t.setAttribute('aria-expanded', String(!open));
  document.getElementById(t.getAttribute('aria-controls')).hidden = open;
});
```

Server-side (Jinja, Streamlit, template Python): rendere `aria-expanded="true"` e omettere
`hidden` quando la fase è aperta, `aria-expanded="false"` e `hidden` quando è chiusa. Non
esistono altre fonti di verità dello stato: niente classe `is-open` locale.

## Tastiera e accessibilità

- Ordine di tabulazione per fase: **toggle → Modifica → Elimina → contenuto della fase** (solo se
  aperta, perché `hidden` toglie il corpo dal flusso e dalla tabulazione). Coincide con l'ordine
  visivo, da sinistra a destra e dall'alto in basso.
- `Invio` o `Spazio` sul toggle aprono e chiudono la fase; `Invio` o `Spazio` sulle azioni
  attivano solo l'azione. Nessuna sovrapposizione: sono tre controlli distinti e affiancati,
  non annidati.
- Il nome accessibile del toggle è il suo contenuto visibile: `"1 Ricamo piatto Ricamo densità
  4.2 pt/mm altezza 2.0 mm 4 operazioni"`. Verboso ma vero; non sostituirlo con un `aria-label`
  breve, che nasconderebbe i parametri a chi non vede la riga.
- Le azioni ripetono la fase nel proprio nome accessibile — `Modifica fase 1: Ricamo piatto` via
  `aria-label` — altrimenti una pagina con otto fasi ha sedici bottoni chiamati "Modifica" ed
  "Elimina". L'etichetta **visibile** resta il verbo.
- `aria-controls` sul toggle punta all'`id` del corpo; il corpo è un `role="region"` etichettato
  dal toggle (`aria-labelledby`), così chi naviga per regioni ritrova la fase.
- Target: toggle e azioni ≥ 40 px di altezza. Focus con contorno nero da 2 px, sul toggle in
  versione interna (`outline-offset` negativo) per non invadere le azioni accanto: la fase ha un
  padding verticale proprio, così il contorno di focus e lo sfondo di hover non vanno mai a
  filo del separatore e restano leggibili come segnali distinti dalla riga.
- Eliminare una fase è distruttivo: l'azione apre una conferma (`rg-modal`), non elimina al
  primo click.

## Uso e limiti

- Massimo una sequenza per schermata; se le sequenze sono due, il problema è la pagina.
- **Il titoletto della fase entra in `rg-step__title`** (proposta 1.43.0): il titolo della riga è il
  **nome composto**, nome di catalogo più titoletto separati da un trattino lungo fra due spazi
  — «Ricamo — base pannello», «Pressatura — ritiro materiale». È ciò che distingue due fasi dello
  stesso tipo sulla stessa parte, dove l'elenco diceva due volte «Ricamo». Non va in `rg-step__meta`:
  là vanno i dati della fase, e la riga si distingue dal titolo. Il titoletto **si scrive** nella
  pagina della fase, in [`rg-phase-panel__purpose`](phase-switch.md#il-titoletto-della-fase-proposta-1430):
  nell'elenco si legge e basta.
- Nel corpo va il contenuto della fase (operazioni in `rg-table` o `rg-list`, parametri in
  `rg-key-value`), non un'altra sequenza: `rg-step` **non si annida**. Per dire che più fasi
  vanno insieme c'è il gruppo (sotto), che resta una lista piatta.

## Gruppo di fasi collegate (`rg-steps--grouped`)

Aggiunto in v1.16.0. Una fase **principale** (una stampa, una pressatura) con 1–3 fasi
**collegate** subito prima e/o subito dopo («Pressatura iniziale», «Forno finale»). Il gruppo è
sempre contiguo, ha una sola principale e un solo livello. Ogni fase del gruppo resta una fase vera,
con il suo numero, il suo reparto e il suo foglio.

Prima c'era solo un badge in `__aside` («principale», «collegata a 2»), e le righe del gruppo erano
identiche alle altre: *«fuori è difficile capire se ci sono davvero fasi collegate o no»*.

### La forma: graffa, dente, ruolo

Tre segnali. Nessuno è di colore, e tutti reggono la fotocopia:

1. **Graffa**: un filo nero spesso nella colonna a sinistra dei numeri, con i due capi chiusi. Dice
   che quelle righe vanno insieme, e dove il gruppo comincia e finisce. Attraversa il filetto fra
   le fasi del gruppo, come il filo della sequenza attraversa quello fra le fasi.
2. **Dente**: un tratto dalla graffa al numero della principale, perché il gruppo «pende» dalla
   principale. Le collegate sopra il dente stanno **prima**, quelle sotto stanno **dopo**. La
   posizione rispetto alla principale si legge dalla figura.
3. **Ruolo**: `rg-step__role`, in testo sotto il titolo (dalla 1.57.2, nella riga dei segni). Entra
   nel nome accessibile del toggle ed è l'unico dei tre che resta se il CSS non arriva.

Il numero della principale **non** cambia bordo, perché il bordo forte è già il segno di
`rg-step--danger` e in fotocopia i due si confonderebbero.

### Perché non un'altra forma

- **Non un `<li>` di gruppo con dentro un `<ol>`.** Sarebbe l'annidamento che il contratto esclude,
  e romperebbe l'ordine per chi usa lo screen reader: la lista esterna annuncerebbe «voce 2 di 3»
  su una riga che mostra le fasi 2 e 3. Il filo della sequenza, poi, si spezzerebbe al confine del
  gruppo. Coinbase CDS e Backbase ammettono sotto-step, ma sconsigliano di andare oltre un livello.
  Qui il livello di annidamento è zero, e il livello del gruppo è uno per costruzione: la graffa non
  ha una forma per un gruppo nel gruppo.
- **Non una numerazione secondaria (2a, 2b).** In Katana MRP le operazioni legate stanno sotto lo
  stesso numero perché sono una sola operazione di routing. Qui ogni fase ha un numero di
  posizione che è **un dato**: il foglio stampato dice «fase 3 di 4». Chiamarla «2b» a schermo le
  darebbe due identificativi, e in reparto il foglio 3 non si ritroverebbe nell'elenco.
- **Non un'intestazione di gruppo come riga a sé.** Il raggruppamento di GOV.UK (*Complete multiple
  tasks*) mette un'intestazione sopra un gruppo di compiti. Ma in una `<ol>` ogni figlio è una
  voce, quindi una riga-intestazione diventerebbe una fase finta con un numero di posizione in più.
  L'intestazione c'è lo stesso: è il ruolo della principale, dove il dente la indica.
- **Non un fondo colorato sulle righe del gruppo.** Si perde in fotocopia, e l'hover chiaro della
  fase ci sparirebbe sopra.

### Struttura

Parte DAVANTI: 1 ricamo · 2 pressatura (principale) · 3 sabbiatura e soffiatura finale (collegata,
dopo la 2) · 4 stampa UV.

```html
<ol class="rg-steps rg-steps--grouped">
  <li class="rg-step">
    <div class="rg-step__head">
      <button class="rg-step__toggle" type="button" id="fase-1-toggle" aria-controls="fase-1" aria-expanded="false">
        <span class="rg-step__num">1</span>
        <span class="rg-step__headline">
          <span class="rg-step__title">Ricamo</span>
          <span class="rg-step__meta"><span class="rg-dept-label"><span class="rg-dept-label__kind">Reparto</span> Ricamo</span><span>4 operazioni</span></span>
        </span>
      </button>
      <div class="rg-step__actions"><a class="rg-button rg-button--ghost" href="…/fasi/1" aria-label="Apri fase 1: Ricamo">Apri</a></div>
    </div>
    <div class="rg-step__body" id="fase-1" role="region" aria-labelledby="fase-1-toggle" hidden>…</div>
  </li>

  <li class="rg-step rg-step--group rg-step--group-start rg-step--principal">
    <div class="rg-step__head">
      <button class="rg-step__toggle" type="button" id="fase-2-toggle" aria-controls="fase-2" aria-expanded="false">
        <span class="rg-step__num">2</span>
        <span class="rg-step__headline">
          <span class="rg-step__title">Pressatura</span>
          <span class="rg-cluster"><span class="rg-step__role">Principale</span></span>
          <span class="rg-step__meta"><span class="rg-dept-label"><span class="rg-dept-label__kind">Reparto</span> Pressatura e soffiatura</span><span>5 operazioni</span></span>
        </span>
        <span class="rg-step__aside"><span class="rg-badge rg-badge--count">6 da compilare</span></span>
      </button>
      <div class="rg-step__actions"><a class="rg-button rg-button--ghost" href="…/fasi/2" aria-label="Apri fase 2: Pressatura">Apri</a></div>
    </div>
    <div class="rg-step__body" id="fase-2" role="region" aria-labelledby="fase-2-toggle" hidden>…</div>
  </li>

  <li class="rg-step rg-step--group rg-step--group-end">
    <div class="rg-step__head">
      <button class="rg-step__toggle" type="button" id="fase-3-toggle" aria-controls="fase-3" aria-expanded="false">
        <span class="rg-step__num">3</span>
        <span class="rg-step__headline">
          <span class="rg-step__title">Sabbiatura e soffiatura finale</span>
          <span class="rg-cluster"><span class="rg-step__role">Collegata · dopo la 2</span></span>
          <span class="rg-step__meta"><span class="rg-dept-label"><span class="rg-dept-label__kind">Reparto</span> Pressatura e soffiatura</span><span>2 operazioni</span></span>
        </span>
        <span class="rg-step__aside"><span class="rg-badge rg-badge--count">7 da compilare</span></span>
      </button>
      <div class="rg-step__actions"><a class="rg-button rg-button--ghost" href="…/fasi/2?fase=3" aria-label="Apri fase 3: Sabbiatura e soffiatura finale, nella pagina della fase 2">Apri nella 2</a></div>
    </div>
    <div class="rg-step__body" id="fase-3" role="region" aria-labelledby="fase-3-toggle" hidden>…</div>
  </li>

  <li class="rg-step"><!-- 4 Stampa UV, senza classi di gruppo --></li>
</ol>
```

In un gruppo di tre o quattro fasi, quelle **in mezzo** hanno solo `rg-step--group`.

### Regole del gruppo

- **`rg-steps--grouped` va sulla lista, non sulle righe.** Riserva la colonna della graffa anche
  sulle fasi fuori gruppo, altrimenti i numeri non stanno in colonna e il filo si spezza. Se due
  parti dello stesso prodotto si guardano una dopo l'altra, conviene metterlo sempre, così i numeri
  non si spostano da una parte all'altra.
- **Capi espliciti.** `--group-start` e `--group-end` li rende il template, non li deduce il CSS: due
  gruppi possono essere adiacenti (2–3 e 4–5) e vanno visti come due gruppi.
- **Una sola `rg-step--principal` per gruppo**, e sempre anche `rg-step--group`.
- **Il ruolo si scrive in `rg-step__role`**, non in un badge dell'`__aside` e non ripetuto nella
  meta. Il badge «principale» e la riga «si compila dalla fase 2» vanno tolti: la stessa relazione
  detta tre volte sulla stessa riga è rumore. `__aside` resta per i conteggi.
- **Parole del ruolo**, sempre queste: «Principale»; «Collegata · prima della N»; «Collegata · dopo
  la N». Brevi: sono maiuscole.
- **La collegata annuncia dove porta.** La sua azione dice che si compila altrove: etichetta
  visibile «Apri nella 2», e nome accessibile completo. Il salto alla pagina della principale non
  deve essere una sorpresa. Arrivando, la pagina è già sulla collegata: vedi
  [phase-switch](phase-switch.md).
- Graffa e dente sono generati dal DS (`::after` della fase e `::before` della testa): **non**
  disegnarli nel markup.
- Tastiera e nomi accessibili non cambiano. Il nome del toggle guadagna il ruolo, dopo il nome
  (1.57.2): «3 Sabbiatura e soffiatura finale Collegata · dopo la 2 Pressatura e soffiatura 2
  operazioni 7 da compilare».
- Riordino: **maniglia più frecce, mai solo trascinamento** (1.68.0). Le frecce «sposta su / sposta
  giù» ci sono sempre e sono la via della tastiera e dello screen reader; il trascinamento si aggiunge
  con `rg-steps--sortable` e la maniglia, ed è un'altra via per la stessa mossa. Un gruppo si sposta
  intero. Vedi [sotto](#fasi-che-si-aprono-dalla-riga-e-si-trascinano-1680).
- Sequenza vuota: `rg-empty` con testo esplicito, mai un `<ol>` senza fasi.

## La fase gemella dentro l'elenco della parte (1.42.0)

Una fase può essere la **stessa fase** che sta anche su altre parti, tenuta uguale nei **parametri**
ma non nei **tempi per pezzo**. Nell'elenco, fino alla 1.41.0, non si vedeva affatto: il segno è
`rg-twin-mark` dentro `rg-step__headline`, e le parole sono in [twin](twin.md).

```html
<span class="rg-step__headline">
  <span class="rg-step__title">Taglio laser</span>
  <span class="rg-cluster"><span class="rg-twin-mark">Parametri uguali · dietro, fondo</span></span>
</span>
```

- **Solo il timbro: nessun modificatore di riga.** `rg-step--product` aggiunge i filetti forti perché
  stacca **l'eccezione**, e l'eccezione è una; le gemelle in una parte possono essere tre o quattro, e
  quattro righe listate di nero sono una griglia, non un segno.
- **Dopo `rg-step__title`, nella riga dei segni, dopo `rg-step__role`** (e dopo `rg-scope-mark`, se
  ci fosse), quando la riga sta anche in un gruppo: il ruolo dice dove sei nella sequenza di
  **questa** parte, il timbro dice cosa accade **fuori** dalla parte. Fino alla 1.57.1 stava sopra il
  titolo: vedi [il nome prima di tutto](#il-nome-prima-di-tutto-proposta-1572).
- **Timbro e graffa non si toccano**: la graffa di `rg-steps--grouped` occupa la colonna a sinistra
  dei numeri, il timbro sta dentro l'intestazione della riga. Una gemella può stare in un gruppo.
- «Collegata» e «gemella» **non sono la stessa cosa**: collegate sono fasi **diverse** di **questa**
  parte tenute in sequenza da una graffa; gemella è la **stessa** fase su **altre** parti.

## La fase di tutto il prodotto dentro l'elenco della parte (1.31.0)

Una fase può valere per **tutto il prodotto** invece che per una parte — il controllo qualità finale,
il montaggio. Quelle fasi si vedono dalla pagina di **ogni** parte, e ci stanno **al loro posto nella
sequenza**: non in fondo, non separate. Il segno e le parole sono in [scope](scope.md).

La prima stesura le metteva in coda, dopo uno stacco intitolato «Di tutto il prodotto». Giudizio dal
campo: *«qui mi scrivi troppe volte "di tutto il prodotto"; in più non va bene che sia separato: la
fase è dentro le altre ma è visibilmente diversa dalle altre»*. Quindi il segno deve reggere **da
solo**, sulla riga, senza niente che lo spieghi intorno.

| Classe | Cosa fa |
| --- | --- |
| `rg-step--product` | La riga della fase di tutto il prodotto: **filetti forti** sopra e sotto, al posto del filetto neutro che divide le fasi fra loro. |
| `rg-scope-mark` | Il **timbro** d'ambito dentro `rg-step__headline`, sotto il titolo nella riga dei segni (`rg-cluster`, dalla 1.57.2): l'unico dei due segni che entra nel nome accessibile del toggle. |
| `rg-steps__break` (+ `-title`, `-note`) | **Opzionale, non usato dalla piattaforma**: lo stacco intitolato, per un'app che voglia raggruppare le fasi di prodotto tutte in coda. |

### Due segni sulla riga, nessuno di solo colore

1. **Il timbro** (`rg-scope-mark`), sotto il titolo, nella riga dei segni accanto al ruolo di gruppo
   (`rg-step__role`; dalla 1.57.2, prima stava sopra il titolo). Campitura piena nel colore d'ambito (ambra dalla 1.32.0), parola in **nero**
   maiuscolo, contorno nero. In un elenco il timbro è piccolo e il contorno nero conta il doppio:
   è lui a dare al rettangolo un bordo definito quando la campitura è chiara.
2. **I filetti forti** sopra e sotto la riga. Fra due fasi il filetto è neutro; qui è nero e doppio,
   e la riga si stacca dalle vicine **restando in fila**, come la riga di totale di una tabella. Se
   la fase di prodotto è la prima della lista non aggiunge niente in cima: il blocco ha già il suo
   filetto forte.

**Il filo della sequenza la attraversa come tutte le altre**: la fase è dentro il percorso, non
accanto. (Nella prima stesura il filo si interrompeva — aveva senso finché quelle righe erano
un'appendice in coda.)

**Niente fondo sulla riga.** Si perderebbe in fotocopia e l'hover chiaro della fase ci sparirebbe
sopra: è la stessa ragione per cui il gruppo di fasi collegate non ha un fondo.

**Il numero non cambia figura.** La casella col bordo forte è già `rg-step--danger`, il nero pieno è
già la fase aperta: un terzo trattamento del numero si leggerebbe come uno stato.

**Le parole si scrivono una volta.** Sulla riga basta «Tutto il prodotto»: niente nota sotto il
titolo, niente ripetizione nella meta. La frase lunga — cosa comporta — sta nella fascia in testa
alla **pagina della fase**, dove si legge una volta sola.

### Struttura

Parte TOMAIA: 1 ricamo · 2 pressatura · **3 controllo qualità, di tutto il prodotto** · 4 incollature
finali. La terza riga sta in mezzo alle altre e si riconosce da sola.

```html
<ol class="rg-steps">
  <li class="rg-step">
    <div class="rg-step__head">
      <button class="rg-step__toggle" type="button" id="fase-1-toggle" aria-controls="fase-1" aria-expanded="false">
        <span class="rg-step__num">1</span>
        <span class="rg-step__headline">
          <span class="rg-step__title">Ricamo</span>
          <span class="rg-step__meta"><span class="rg-dept-label"><span class="rg-dept-label__kind">Reparto</span> Ricamo</span><span>4 operazioni</span></span>
        </span>
      </button>
      <div class="rg-step__actions"><a class="rg-button rg-button--ghost" href="…/fasi/1" aria-label="Apri fase 1: Ricamo">Apri</a></div>
    </div>
    <div class="rg-step__body" id="fase-1" role="region" aria-labelledby="fase-1-toggle" hidden>…</div>
  </li>

  <li class="rg-step"><!-- 2 Pressatura, fase della parte --></li>

  <li class="rg-step rg-step--product">
    <div class="rg-step__head">
      <button class="rg-step__toggle" type="button" id="fase-3-toggle" aria-controls="fase-3" aria-expanded="false">
        <span class="rg-step__num">3</span>
        <span class="rg-step__headline">
          <span class="rg-step__title">Controllo qualità</span>
          <span class="rg-cluster"><span class="rg-scope-mark">Tutto il prodotto</span></span>
          <span class="rg-step__meta"><span class="rg-dept-label"><span class="rg-dept-label__kind">Reparto</span> Finissaggio e Controllo Qualità</span><span>6 controlli</span></span>
        </span>
        <span class="rg-step__aside"><span class="rg-badge rg-badge--count">6 da compilare</span></span>
      </button>
      <div class="rg-step__actions"><a class="rg-button rg-button--ghost" href="…/prodotto/fasi/3" aria-label="Apri fase 3: Controllo qualità, di tutto il prodotto">Apri</a></div>
    </div>
    <div class="rg-step__body" id="fase-3" role="region" aria-labelledby="fase-3-toggle" hidden>…</div>
  </li>

  <li class="rg-step"><!-- 4 Incollature finali, fase della parte --></li>
</ol>
```

- Il timbro sta **dentro `rg-step__headline`**, nella riga dei segni dopo il titolo: entra nel nome
  accessibile del toggle («3 Controllo qualità TUTTO IL PRODOTTO Reparto Finissaggio…»). Non metterlo in `__aside`, che è per i
  conteggi, né in `__meta`, che è mono e grigia.
- **Niente `aria-hidden`** sul timbro: è informazione.
- L'azione porta alla **pagina della fase di prodotto**, non a una copia dentro la parte: la fase è
  una sola, e si compila una volta. Il nome accessibile lo dice.
- Due fasi di prodotto **consecutive** condividono il filetto forte che le separa: si leggono come
  due righe marcate in fila, non come un gruppo.
- Nella pagina **del prodotto**, dove quelle fasi sono la sequenza vera e non l'eccezione, sono
  `rg-step` normali: niente `--product`, niente timbro.

### Lo stacco intitolato (`rg-steps__break`), opzionale

Resta nel DS per l'elenco che **raggruppa** le fasi di prodotto in coda invece di tenerle in
sequenza: `<li class="rg-steps__break">` con `rg-steps__break-title` («Di tutto il prodotto») e
`rg-steps__break-note`. Filetto forte in cima, nessun numero, e il filo della sequenza si ferma sulla
riga precedente.

La 1.16.0 aveva escluso l'intestazione di gruppo come riga a sé — in una `<ol>` ogni figlio è una
voce, e una riga-intestazione sarebbe stata **una fase finta** con un numero di posizione in più. Lo
stacco resta ammesso solo perché non intesta fasi della parte: dice che da quel punto in giù
l'elenco parla di un altro oggetto. Usarlo per qualunque altro raggruppamento è fuori contratto.

## Fasi che si aprono dalla riga e si trascinano (1.68.0)

*«Nella parte, ogni fase si apre cliccando la riga, e le fasi si riordinano trascinandole, per blocchi,
anche al tocco; le frecce su/giù restano»* (Lorenzo, 2026-12-09). Due pezzi indipendenti, che la parte
della piattaforma usa insieme: la **riga che apre la pagina** (`rg-step__link`) e la **lista
trascinabile** (`rg-steps--sortable`). Tavola in vetrina: `#steps-sortable`.

### La riga che apre la pagina: `rg-step__link`

Un `<a>` al posto di `rg-step__toggle`, quando la fase non si apre in loco ma nella **sua pagina**.

| Cosa | Come |
| --- | --- |
| geometria | **la stessa del toggle**: padding 12/8, gap 16, casella del numero 32. Filo della sequenza, graffa e dente sono calcolati su quel padding e cadono dove cadevano |
| a riposo | nessuna sottolineatura (è una riga, non un link nel testo), testo nel colore corrente |
| al passaggio | fondo `surface` e **nome sottolineato**, come il toggle |
| focus | contorno nero da 2 px interno, come il toggle |
| cosa non ha | il segno `+`/`−`, il numero invertito, `aria-expanded`, `aria-controls`, `rg-step__body` |
| nome accessibile | il contenuto, come il toggle: «2 Pressatura Principale Reparto Pressatura e soffiatura 5 operazioni» |

Dentro il link vanno gli stessi figli del toggle (`__num`, `__headline`, `__aside`): sono tutti `<span>`,
quindi contenuto valido di un `<a>`. Controlli mai: restano in `rg-step__actions`, fratello del link.

**«Apri» resta nelle azioni, per scelta del proprietario.** La regola UX R14 (*una riga che apre una
pagina si comporta da link: non un bottone «Apri» in più e un nome cliccabile insieme*) lo sconsiglierebbe.
Lorenzo l'ha tenuto (09/12): chi è abituato al bottone lo ritrova al suo posto, e «Apri nella 2» dice
**dove** porta la collegata, cosa che la riga da sola non dice. Le due cose portano allo **stesso
indirizzo**; il nome accessibile di «Apri» resta quello completo («Apri fase 3: Sabbiatura e soffiatura
finale, nella pagina della fase 2»). Con la tastiera la fase ha quindi due fermate che portano allo
stesso posto: il prezzo dichiarato della scelta.

### La lista trascinabile: `rg-steps--sortable`

**Maniglia più frecce, mai solo trascinamento.** La maniglia è la via del mouse e del dito; le frecce
«sposta su / sposta giù» restano **sempre**, e sono la via della tastiera e dello screen reader.

| Classe / attributo | Dove | Chi lo scrive | Cosa |
| --- | --- | --- | --- |
| `rg-steps--sortable` | `<ol class="rg-steps">` | pagina | la lista si riordina trascinando |
| `rg-step__handle` | primo figlio del `<form>` di spostamento, **prima delle frecce**, in `rg-step__actions` | pagina | la maniglia: sei puntini (`rg-icon-trascina`), 40×40, 44 al tocco; `<span aria-hidden="true">`, fuori dal Tab |
| `rg-steps__status` | `<p role="status">` subito **dopo** la `<ol>` | pagina (se manca la crea il controller) | la frase del perché, quando non si può lasciare: a schermo in basso al centro della finestra, nera come il suggerimento; vuota non si vede |
| `data-blocco="N"` | ogni `li.rg-step` | pagina | indice del blocco, **0, 1, 2… nell'ordine della lista**. Le righe di uno stesso gruppo hanno lo **stesso** N, sono consecutive e si sollevano insieme |
| `data-da="A"`, `data-a="B"` | ogni `li.rg-step` (uguali su tutte le righe di un blocco) | pagina | i **confini** dove quel blocco si può lasciare. Confine k = prima del blocco k, da 0 a numero dei blocchi; ammesso se A ≤ k ≤ B. I due confini attorno al blocco stesso (k = N e k = N+1) sono «dov'era» e non contano |
| `data-perche-su`, `data-perche-giu` | ogni `li.rg-step` | pagina | la frase da dire quando si prova a lasciarlo **sopra** A o **sotto** B. Le stesse parole del suggerimento della freccia spenta |
| `is-sorting` | lista | controller | gesto in corso: mano chiusa, niente selezione di testo, le righe non reagiscono al passaggio |
| `is-dragging` | **tutte** le righe del blocco preso | controller | fondo bianco sopra le vicine, cornice nera forte attorno al **blocco** (fra due righe dello stesso gruppo resta il filetto), segue il puntatore; il filo della riga presa si spegne, graffa e dente viaggiano col gruppo |
| `is-drop-before` / `is-drop-after` | prima riga del blocco davanti a cui cadrebbe / ultima riga della lista | controller | la **linea d'inserimento**: nera, 4 px, da bordo a bordo, sul filetto fra le righe |
| `is-drop-blocked` | lista | controller | **qui non si può lasciare**: cursore di divieto, nessuna linea, e la frase in `rg-steps__status` |
| `aria-busy="true"` | lista | controller | lasciata: il form è partito, la pagina si ricarica; niente altri gesti |
| `--rg-steps-drag-y` | lista (stile in linea) | controller | di quanto il blocco preso è spostato dal suo posto |

**I numeri non cambiano durante il gesto**, e le altre righe non si spostano: il blocco preso si stacca
dal suo posto (che resta vuoto), la linea dice dove cadrebbe. La sequenza nuova la disegna il **server**
dopo l'invio. È voluto: il numero di fase è un dato (il foglio stampato dice «fase 3 di 5»), e un numero
che cambia sotto il dito si leggerebbe come già salvato.

### Il contratto col server

La maniglia sta **dentro il `<form>`** che già porta l'azione di spostamento (le frecce sono i suoi
bottoni `submit` con `name="verso"`). Al rilascio:

| Dove si lascia | Cosa fa il controller |
| --- | --- |
| a un confine ammesso, diverso da dov'era | aggiunge al form due campi nascosti, `verso` (`su` \| `giu`) e `passi` (quanti **blocchi** attraversa, ≥ 1), mette `aria-busy` e invia il form (`requestSubmit`, POST normale): la pagina si ricarica |
| dov'era | niente invio, tutto torna com'era |
| fuori dai confini | niente invio, tutto torna com'era (la frase è già stata detta) |
| `Esc`, perdita del puntatore, finestra che perde il fuoco | annulla: niente invio, tutto torna com'era |

Il conto dei passi: lasciato al confine k un blocco di indice b va **su** di `b − k` se k < b, **giù** di
`k − b − 1` se k > b + 1. Le frecce mandano `verso` **senza** `passi`: il server legge `passi` assente
come 1. Se un altro ascoltatore ferma l'invio (`preventDefault` sull'evento `submit`), il controller
rimette la lista com'era e toglie i due campi; lo stesso se la pagina torna dalla cache del browser.

### Perché qui il trascinamento sì, e in `rg-operation-row` no

[operation-row](operation-row.md) (1.20.0) esclude il trascinamento: non ha un
equivalente da tastiera se non lo si costruisce a parte, su una riga **piena di campi** si confonde con la
selezione del testo, e al tocco si scontra con lo scorrimento. Qui le tre ragioni cadono:

1. **La tastiera ha già la sua via**: le frecce, che restano. La maniglia è fuori dal Tab e `aria-hidden`;
   non c'è un secondo modo da tastiera da imparare.
2. **Le righe non hanno campi**: nome, segni, meta, badge. Niente testo da selezionare, niente valori
   da perdere a metà gesto.
3. **Il gesto parte solo dalla maniglia**, che è l'unico elemento con `touch-action: none`: il dito sul
   resto della riga scorre la pagina come sempre (e un tocco breve sulla riga la apre).

Il divieto di `rg-operation-row` resta valido per quelle righe.

### Tastiera e accessibilità

- **Tab per fase**: riga (link) → sposta su → sposta giù → Apri. La maniglia non c'è (`aria-hidden`,
  nessun `tabindex`): non è un controllo, è una presa.
- Le frecce spente dicono **perché** nel suggerimento; la stessa frase va in `data-perche-su` /
  `data-perche-giu`, così il divieto del trascinamento e la freccia spenta parlano con le stesse parole.
- `rg-steps__status` è `role="status"`: la frase del perché arriva anche a chi usa lo screen reader col
  mouse. Resta nell'albero anche vuota, perché una zona viva creata all'ultimo momento spesso non si legge.
- Target: la maniglia è 40×40, **44** su `pointer: coarse` (R40). Sotto i 680 px le azioni vanno a capo
  sotto il nome, maniglia per prima; se non stanno su una riga vanno a capo, non allargano la pagina.
- Nessuna animazione: il blocco segue il puntatore e basta. Niente da ridurre per
  `prefers-reduced-motion`.
- Vicino ai bordi della finestra (56 px) la pagina scorre da sola, più svelta quanto più si va verso il
  bordo; se la lista sta in un contenitore che scorre, scorre quello.

### Struttura

Una riga semplice e un gruppo di due (blocchi 0 e 1 di una lista con 4 blocchi, confini 0–4; il
controllo qualità in fondo non si può superare, quindi `data-a="3"`).

```html
<ol class="rg-steps rg-steps--grouped rg-steps--sortable" aria-label="Fasi della parte DAVANTI">
  <li class="rg-step" data-blocco="0" data-da="0" data-a="3"
      data-perche-su="È già la prima fase"
      data-perche-giu="Dopo il controllo qualità non va niente: è l’ultima fase di tutto il prodotto">
    <div class="rg-step__head">
      <a class="rg-step__link" href="/products/12/parts/3/fasi/0">
        <span class="rg-step__num">1</span>
        <span class="rg-step__headline">
          <span class="rg-step__title">Ricamo</span>
          <span class="rg-step__meta"><span class="rg-dept-label"><span class="rg-dept-label__kind">Reparto</span> Ricamo</span><span>48 stop</span></span>
        </span>
        <span class="rg-step__aside"><span class="rg-badge rg-badge--count">4 operazioni</span></span>
      </a>
      <div class="rg-step__actions">
        <form method="post" action="/products/12/parts/3/fila/0/sposta">
          <input type="hidden" name="uid_fase" value="…">
          <span class="rg-step__handle" aria-hidden="true"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-trascina"></use></svg></span>
          <span class="rg-tooltip">
            <button class="rg-icon-button rg-icon-button--full" type="submit" name="verso" value="su" disabled aria-disabled="true" aria-labelledby="su-0"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-sposta-su"></use></svg></button>
            <span class="rg-tooltip__text" role="tooltip" id="su-0">È già la prima fase: Ricamo</span>
          </span>
          <span class="rg-tooltip">
            <button class="rg-icon-button rg-icon-button--full" type="submit" name="verso" value="giu" aria-labelledby="giu-0"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-sposta-giu"></use></svg></button>
            <span class="rg-tooltip__text" role="tooltip" id="giu-0">Sposta giù: Ricamo</span>
          </span>
        </form>
        <a class="rg-button rg-button--ghost" href="/products/12/parts/3/fasi/0" aria-label="Apri fase 1: Ricamo">Apri</a>
      </div>
    </div>
  </li>

  <!-- Gruppo: due righe, STESSO data-blocco e stessi confini. Ciascuna ha la sua maniglia e il suo form:
       qualunque delle due si prenda, si solleva il gruppo intero. -->
  <li class="rg-step rg-step--group rg-step--group-start rg-step--principal"
      data-blocco="1" data-da="0" data-a="3" data-perche-su=""
      data-perche-giu="Dopo il controllo qualità non va niente: è l’ultima fase di tutto il prodotto">
    <div class="rg-step__head">
      <a class="rg-step__link" href="/products/12/parts/3/fasi/1">
        <span class="rg-step__num">2</span>
        <span class="rg-step__headline">
          <span class="rg-step__title">Pressatura</span>
          <span class="rg-cluster"><span class="rg-step__role">Principale</span></span>
          <span class="rg-step__meta"><span class="rg-dept-label"><span class="rg-dept-label__kind">Reparto</span> Pressatura e soffiatura</span><span>5 operazioni</span></span>
        </span>
      </a>
      <div class="rg-step__actions">
        <form method="post" action="/products/12/parts/3/fila/1/sposta">
          <input type="hidden" name="uid_fase" value="…">
          <span class="rg-step__handle" aria-hidden="true"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-trascina"></use></svg></span>
          <!-- frecce su/giù come sopra -->
        </form>
        <a class="rg-button rg-button--ghost" href="/products/12/parts/3/fasi/1" aria-label="Apri fase 2: Pressatura">Apri</a>
      </div>
    </div>
  </li>
  <li class="rg-step rg-step--group rg-step--group-end"
      data-blocco="1" data-da="0" data-a="3" data-perche-su=""
      data-perche-giu="Dopo il controllo qualità non va niente: è l’ultima fase di tutto il prodotto">
    <div class="rg-step__head">
      <a class="rg-step__link" href="/products/12/parts/3/fasi/1?fase=2">
        <span class="rg-step__num">3</span>
        <span class="rg-step__headline">
          <span class="rg-step__title">Sabbiatura e soffiatura finale</span>
          <span class="rg-cluster"><span class="rg-step__role">Collegata · dopo la 2</span></span>
          <span class="rg-step__meta"><span class="rg-dept-label"><span class="rg-dept-label__kind">Reparto</span> Pressatura e soffiatura</span><span>2 operazioni</span></span>
        </span>
      </a>
      <div class="rg-step__actions">
        <form method="post" action="/products/12/parts/3/fila/2/sposta">
          <input type="hidden" name="uid_fase" value="…">
          <span class="rg-step__handle" aria-hidden="true"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-trascina"></use></svg></span>
          <!-- frecce su/giù come sopra -->
        </form>
        <a class="rg-button rg-button--ghost" href="/products/12/parts/3/fasi/1?fase=2" aria-label="Apri fase 3: Sabbiatura e soffiatura finale, nella pagina della fase 2">Apri nella 2</a>
      </div>
    </div>
  </li>
  <!-- … blocchi 2 e 3 … -->
</ol>
<p class="rg-steps__status" role="status"></p>
```

- Il `<form>` dentro `rg-step__actions` **non fa scatola** (`display: contents` dal DS, 1.68.0): niente
  `style` nel markup.
- Una riga **senza** `data-blocco` (lo stacco `rg-steps__break`, per esempio) non si trascina e non conta
  fra i blocchi.
- Una fase che non può andare da nessuna parte ha `data-da="N" data-a="N+1"` (solo dov'era): la maniglia
  si prende lo stesso, e ovunque la si porti dice il perché.
- La lista che si apre in loco (`rg-step__toggle`) può essere anche `--sortable`: il contratto è lo stesso.

### Controller di riferimento

Il DS **non serve JavaScript**: come per [lookup](lookup.md#controller-di-riferimento), il controller di
riferimento sta qui e nella vetrina (`examples/rg-components-library.html`, lo stesso testo), e il prodotto
ne tiene **una copia** fra i suoi file statici (nella piattaforma: `static/js/rg-steps-sortable.js`,
caricato con `defer` dalle pagine che hanno una `rg-steps--sortable`). Delegato sul documento: si carica
una volta e vale per ogni lista, anche aggiunta dopo. Eventi del **puntatore** (mouse, dito, penna), non il
drag & drop di HTML, che al tocco non funziona. Nessuna dipendenza. La copia nel prodotto va **riportata
in pari** quando questo cambia.

```js
/* Controller di riferimento per .rg-steps--sortable (RG Design System 1.68.0).
   Nessuna dipendenza. Contratto completo: components/steps.md, «Fasi che si aprono dalla riga e si trascinano».
   Si carica una volta per pagina; delegato sul documento, vale per ogni lista. */
(function () {
  'use strict';
  var SOGLIA = 4;       // px di movimento prima che la riga si sollevi: un tocco sulla maniglia non fa niente
  var BORDO = 56;       // px dal bordo dell'area che scorre: dentro, la pagina scorre da sola
  var PASSO = 18;       // px per fotogramma, al massimo, quando il dito sta sul bordo
  var CAMPO = 'data-rg-steps-campo';
  var g = null;         // il gesto in corso

  function blocchi(lista) {           // righe consecutive con lo stesso data-blocco = un blocco
    var out = [], ultimo = null;
    Array.prototype.forEach.call(lista.children, function (li) {
      if (!li.classList.contains('rg-step') || !li.hasAttribute('data-blocco')) return;
      var n = li.getAttribute('data-blocco');
      if (n !== ultimo) { out.push([]); ultimo = n; }
      out[out.length - 1].push(li);
    });
    return out;
  }
  function numero(el, nome, prima) {
    var v = parseInt(el.getAttribute(nome), 10);
    return isNaN(v) ? prima : v;
  }
  function scorrevole(el) {           // chi scorre: il primo antenato con overflow, o la pagina
    for (var p = el.parentElement; p && p !== document.body; p = p.parentElement) {
      var o = getComputedStyle(p).overflowY;
      if ((o === 'auto' || o === 'scroll') && p.scrollHeight > p.clientHeight) return p;
    }
    return document.scrollingElement || document.documentElement;
  }
  function pagina(s) { return s === document.scrollingElement || s === document.documentElement; }
  function zona(lista) {              // la frase del perche: il fratello che segue, o se ne crea uno
    var z = lista.nextElementSibling;
    if (z && z.classList.contains('rg-steps__status')) return z;
    z = document.createElement('p');
    z.className = 'rg-steps__status';
    z.setAttribute('role', 'status');
    lista.insertAdjacentElement('afterend', z);
    return z;
  }
  function di(frase) { if (g.zona.textContent !== frase) g.zona.textContent = frase; }

  function pulisci(lista) {
    lista.classList.remove('is-sorting', 'is-drop-blocked');
    lista.removeAttribute('aria-busy');
    lista.style.removeProperty('--rg-steps-drag-y');
    lista.querySelectorAll('.is-dragging, .is-drop-before, .is-drop-after').forEach(function (li) {
      li.classList.remove('is-dragging', 'is-drop-before', 'is-drop-after');
    });
    lista.querySelectorAll('[' + CAMPO + ']').forEach(function (c) { c.remove(); });
    var z = lista.nextElementSibling;
    if (z && z.classList.contains('rg-steps__status')) z.textContent = '';
  }
  function annulla() {
    if (!g) return;
    cancelAnimationFrame(g.giro);
    try { g.maniglia.releasePointerCapture(g.id); } catch (err) { /* gia rilasciato */ }
    var lista = g.lista; g = null;
    pulisci(lista);
  }

  function parti() {
    g.partito = true;
    g.zona = zona(g.lista);
    g.lista.classList.add('is-sorting');
    g.blocchi[g.b].forEach(function (li) { li.classList.add('is-dragging'); });
    g.giro = requestAnimationFrame(scorri);
  }
  function offset() { return pagina(g.scorre) ? window.scrollY : g.scorre.scrollTop; }
  function aggiorna() {
    g.lista.style.setProperty('--rg-steps-drag-y', (g.y - g.y0 + offset() - g.s0) + 'px');
    var k = 0;                        // confine k = prima del blocco k: dopo l'ultimo blocco il cui mezzo sta sopra il dito
    g.blocchi.forEach(function (bl, i) {
      if (i === g.b) return;
      var su = bl[0].getBoundingClientRect().top;
      var giu = bl[bl.length - 1].getBoundingClientRect().bottom;
      if (g.y > (su + giu) / 2) k = i + 1;
    });
    if (k === g.b + 1) k = g.b;       // subito dopo se stesso = dov'era
    g.k = k;
    var fermo = k === g.b;
    var ammesso = fermo || (k >= g.da && k <= g.a);
    g.lista.querySelectorAll('.is-drop-before, .is-drop-after').forEach(function (li) {
      li.classList.remove('is-drop-before', 'is-drop-after');
    });
    g.lista.classList.toggle('is-drop-blocked', !ammesso);
    if (ammesso && !fermo) {
      if (k < g.blocchi.length) g.blocchi[k][0].classList.add('is-drop-before');
      else { var ult = g.blocchi[k - 1]; ult[ult.length - 1].classList.add('is-drop-after'); }
    }
    di(ammesso ? '' : (g.riga.getAttribute(k < g.b ? 'data-perche-su' : 'data-perche-giu') || ''));
  }
  function scorri() {                 // vicino ai bordi la pagina scorre da sola
    if (!g || !g.partito) return;
    var alto = 0, basso = window.innerHeight;
    if (!pagina(g.scorre)) {
      var r = g.scorre.getBoundingClientRect();
      alto = Math.max(alto, r.top); basso = Math.min(basso, r.bottom);
    }
    var v = 0;
    if (g.y < alto + BORDO) v = -Math.ceil(PASSO * Math.min(1, (alto + BORDO - g.y) / BORDO));
    else if (g.y > basso - BORDO) v = Math.ceil(PASSO * Math.min(1, (g.y - basso + BORDO) / BORDO));
    if (v) {
      if (pagina(g.scorre)) window.scrollBy(0, v); else g.scorre.scrollTop += v;
    }
    g.giro = requestAnimationFrame(scorri);
  }
  function campo(form, nome, valore) {
    var c = document.createElement('input');
    c.type = 'hidden'; c.name = nome; c.value = valore; c.setAttribute(CAMPO, '');
    form.appendChild(c);
  }

  document.addEventListener('pointerdown', function (e) {
    var maniglia = e.target.closest ? e.target.closest('.rg-step__handle') : null;
    if (!maniglia || g) return;
    if (e.pointerType === 'mouse' && e.button !== 0) return;
    var riga = maniglia.closest('.rg-step');
    var lista = riga && riga.parentElement;
    if (!lista || !lista.classList.contains('rg-steps--sortable') || lista.getAttribute('aria-busy') === 'true') return;
    var tutti = blocchi(lista), b = -1;
    tutti.forEach(function (bl, i) { if (bl.indexOf(riga) !== -1) b = i; });
    if (b < 0) return;
    e.preventDefault();
    try { maniglia.setPointerCapture(e.pointerId); } catch (err) { /* puntatore gia andato */ }
    var scorre = scorrevole(lista);
    g = {
      lista: lista, riga: riga, maniglia: maniglia, form: maniglia.closest('form'), id: e.pointerId,
      blocchi: tutti, b: b, k: b, da: numero(riga, 'data-da', 0), a: numero(riga, 'data-a', tutti.length),
      y0: e.clientY, y: e.clientY, scorre: scorre, s0: 0, partito: false, giro: 0, zona: null
    };
    g.s0 = offset();
  });
  document.addEventListener('pointermove', function (e) {
    if (!g || e.pointerId !== g.id) return;
    g.y = e.clientY;
    if (!g.partito) {
      if (Math.abs(g.y - g.y0) < SOGLIA) return;
      parti();
    }
    e.preventDefault();
    aggiorna();
  });
  document.addEventListener('pointerup', function (e) {
    if (!g || e.pointerId !== g.id) return;
    if (!g.partito) { g = null; return; }           // un tocco, non un gesto
    var k = g.k, b = g.b;
    if (k === b || k < g.da || k > g.a || !g.form) { annulla(); return; }   // dov'era o fuori dai confini
    cancelAnimationFrame(g.giro);
    var lista = g.lista, form = g.form;
    lista.classList.remove('is-sorting');
    lista.setAttribute('aria-busy', 'true');
    campo(form, 'verso', k < b ? 'su' : 'giu');
    campo(form, 'passi', String(k < b ? b - k : k - b - 1));
    g = null;
    if (form.requestSubmit) form.requestSubmit(); else form.submit();
  });
  document.addEventListener('pointercancel', function (e) { if (g && e.pointerId === g.id) annulla(); });
  document.addEventListener('lostpointercapture', function (e) { if (g && g.partito && e.pointerId === g.id) annulla(); });
  document.addEventListener('keydown', function (e) {
    if (g && e.key === 'Escape') { e.preventDefault(); annulla(); }
  });
  document.addEventListener('scroll', function () { if (g && g.partito) aggiorna(); }, true);
  document.addEventListener('contextmenu', function (e) {
    if (e.target.closest && e.target.closest('.rg-steps--sortable .rg-step__handle')) e.preventDefault();
  });
  window.addEventListener('blur', annulla);
  // Se un altro ascoltatore ferma l'invio (una conferma, un lucchetto), la lista torna com'era.
  window.addEventListener('submit', function (e) {
    var lista = e.target.closest && e.target.closest('.rg-steps--sortable[aria-busy="true"]');
    if (lista && e.defaultPrevented) pulisci(lista);
  });
  // Tornando indietro col browser la pagina puo riapparire dalla cache, ferma a meta.
  window.addEventListener('pageshow', function (e) {
    if (e.persisted) document.querySelectorAll('.rg-steps--sortable').forEach(pulisci);
  });
})();
```
