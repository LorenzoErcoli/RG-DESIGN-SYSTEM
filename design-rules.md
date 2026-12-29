# Regole di design RG

## 1. Principi generali

L'interfaccia RG è uno strumento di laboratorio: precisa, leggibile e calma. Deve mostrare la complessità senza spettacolarizzarla. La struttura deriva da griglia, tipografia, spaziatura e linee. Ogni elemento deve avere una funzione verificabile.

Ordine delle priorità: comprensione → accuratezza → efficienza → identità → decorazione.

## 2. Cosa evitare

- Dashboard SaaS composte da card uniformi e KPI sovradimensionati.
- Colori vivaci usati come scorciatoia gerarchica.
- Gradienti, glow, ombre profonde, vetro, illustrazioni casuali.
- Pillole ovunque, radius eccessivi, icone senza label.
- Testi tutti maiuscoli in paragrafi o tabelle dense.
- Informazioni tecniche prive di unità, origine o precisione.
- Azioni distruttive vicine all'azione primaria senza separazione.

## 3. Tipografia

- **AGNext**: H1–H3, navigazione, label principali, numeri hero e firme identitarie. Usare con misura; non per lunghi paragrafi.
- **GT America Standard**: corpo, note, descrizioni, contenuto editoriale e help text.
- **GT America Mono**: codici articolo, ID, versioni, timestamp, consumi, quantità, misure, log, debug e dati tabellari.
- Applicare cifre tabulari ai valori confrontabili. Non simulare un font ufficiale con tracking estremo.
- Gerarchia consigliata: display 48/52, H1 36/40, H2 28/34, H3 20/26, body 16/24, small 14/20, technical 13/18.

### Il peso è una proprietà della classe, non dell'elemento

Ogni classe di titolo **dichiara il proprio peso**. Un titolo che non lo dichiara lo eredita dallo
user-agent: su `<h2>` esce 700, su `<p>` esce 400, e lo stesso ruolo si legge in due modi diversi.

Due livelli, e due soltanto:

| Livello | Chi | Peso |
| --- | --- | --- |
| **Pagina / sezione** — intesta una schermata o un blocco di primo ordine | `.rg-h1`, `.rg-h2`, `.rg-section-header__title` | `--rg-weight-heading` (700) |
| **Contenitore** — intesta una card, un tab, un gruppo, una finestra dentro la pagina | `.rg-h3`, `.rg-card__title`, `.rg-section-card__title`, `.rg-param-section__title`, `.rg-modal__title`, `.rg-drawer__title`, `.rg-change-sheet__title` | `--rg-weight-subheading` (600, dalla 1.61.0) |

Il corpo del testo è 16 px (`--rg-font-size-md`); 14 px è lo *small*, non il corpo. Restano a 14,
per dichiarazione propria, tutto ciò che non è testo corrente: **controlli** (campi, bottoni,
toggle, trigger), **navigazione** (voci di sidebar e di topbar) e **dato denso** (celle di tabella,
righe-record, coppie chiave-valore).

Il peso non è mai l'unico segnale di gerarchia: il corpo (36 / 28 / 20), la superficie e la linea
devono reggere la gerarchia da soli.

**Perché il contenitore è a 600 (1.61.0).** Fino alla 1.60.0 era a `--rg-weight-medium`
(500), e qui stava scritto come limite noto: il 500 richiede un medium reale, e senza i font
ufficiali caricati il fallback (Arial) non ce l'ha e lo arrotonda a 400. Nella RG Product Suite,
che non carica AGNext, i titoli di contenitore uscivano così come testo corrente («la scritta
Pantografo deve essere un po' più visibile», Lorenzo, 01/12). Il 600 sta sopra la soglia: sul
fallback il browser prende il Bold di Arial, con un AGNext completo il semibold. Il prezzo è
dichiarato: sul fallback H2 (700) e H3 (600) escono entrambi Bold, e fra loro distingue solo il
corpo — che è quello che la regola sopra chiede comunque.

Il 500 (`--rg-weight-medium`) resta per ciò che **non è un titolo di contenitore**: label, controlli,
voci di navigazione, righe-record (`rg-list-row__title`), segni, e i titoli del foglio stampato
(`rg-worksheet-block__title`, `__phase`). Questi ultimi restano a 500 per una ragione di carta, non
di gerarchia: sul foglio sono già maiuscoli, a 20 e sopra un filetto, e un grassetto allarga la riga
— una testa che va a capo cambia la pagina. Si portano a 600 solo con una misura di stampa
([verify-checklist §11](agent/verify-checklist.md)).

## 4. Colore

Nero e bianco sono fondamento e contrasto. I grigi semantici derivano dalla scala neutra e servono per bordi, testo secondario e superfici tecniche.

Le palette stagionali:

- possono apparire in badge, grafici, highlight, stati secondari e contenuti editoriali;
- non definiscono bottoni primari, navigazione globale, focus o testo fondamentale;
- non devono essere l'unico segnale di stato;
- vanno referenziate tramite alias semantici, non HEX sparsi.

La palette Perugino in `tokens.json` è provvisoria fino alla campionatura della fonte ufficiale.

La palette **categoriale** (`--rg-color-category-1` … `-7`) distingue categorie *pari-ordinate* — i reparti di produzione, le serie di un grafico, i layer di un file importato — dove non esiste né gerarchia né significato. Prima della 1.14.0 non c'era: chi doveva distinguere sette cose trovava quattro stati, che un significato ce l'hanno, e tre accenti stagionali, e finiva per inventare HEX.

- Non definisce stato, azione primaria, navigazione o focus.
- Non è **mai** l'unico segnale: chi la usa affianca sempre un nome scritto e una trama o una figura. Vedi [dept-band](components/dept-band.md), che è l'applicazione di riferimento.
- Non introduce colori nuovi nel brand: sono alias di valori già in palette. L'alias serve a dichiarare che lì il valore vale come **categoria**, non come significato.

Conseguenza da conoscere prima di usarla: `category-3`, `-4` e `-5` **sono** `danger`, `warning` e `success`. Categorie e stati non si mescolano nella stessa vista senza una ragione dichiarata, altrimenti lo stesso rosso dice due cose diverse a due metri di distanza.

La palette si ferma a sette, e non è una svista: una categoria in più chiede **un segno in più** — una trama, una figura — non un colore in più. Oltre il settimo colore la distinzione non regge né in scala di grigi né in fotocopia, ed è lì che queste cose vengono lette davvero.

### Il colore d'ambito (dalla 1.31.0)

`--rg-color-scope` è il colore più forte del sistema e vale per **un ruolo solo**: dire che una cosa
**non è come le altre della vista** perché appartiene a un altro oggetto — oggi, la fase che vale per
tutto il prodotto e non per una parte ([scope](components/scope.md)).

Dalla 1.32.0 il valore è **ambra** (`#f59e0b`) con il testo **nero**; nella 1.31.0 era un rosso
proprio (`#b3261e`) con il testo bianco. Il nome del token non è cambiato e non cambierà per un
colore: dice il **ruolo**, non la tinta. Chi consuma il DS non ha toccato una classe.

- **Non è uno stato.** Non dice «errore», non dice «attenzione, qualcosa non va»: dice
  un'appartenenza. Per questo non riusa `--rg-color-warning`, che nella stessa pagina è già l'avviso
  dei moduli **e** `--rg-color-category-4`, cioè il reparto Strass; e per la stessa ragione non
  riusava `--rg-color-danger` quando era rosso. Lo stesso valore con tre significati a due metri di
  distanza è ciò che questo capitolo vieta. La richiesta che ha portato all'ambra diceva «un colore
  di allerta»: la parola è quella, la cosa no, e il token resta fuori dagli stati.
- **Mai** azione primaria, navigazione, focus, testo corrente, bordo di un campo, badge di stato.
- **Mai da solo**: va sempre con la parola scritta, la campitura piena e un segno nero non cromatico.
  È l'unico colore del DS che riempie una superficie, e quella campitura è metà del messaggio.
- **Il testo sopra è nero, e non è una scelta di gusto.** Nero su ambra = 9,78:1; bianco su ambra =
  2,15:1, sotto qualunque soglia. Chi cambiasse il valore di `--rg-color-scope` deve ricalcolare
  `--rg-color-scope-text` insieme: i due token sono una coppia, non due decisioni.
- **Su carta il colore non è il segnale portante, ed è dichiarato.** In scala di grigi l'ambra sta al
  ~65% di luminanza: un blocco chiaro, dove il rosso stava al ~26%. La fascia resta riconoscibile
  perché è l'unica **campitura uniforme** del foglio — tutte e sette le trame dei reparti sono righe
  su bianco — e perché il filetto nero forte e il maiuscoletto nero non dipendono dal colore. È il
  caso esemplare della regola: quando il colore si indebolisce, il messaggio deve reggere lo stesso.
- **Vicinanze da verificare prima di aggiungere un caldo.** `--rg-color-accent-sand` (cioè
  `--rg-color-category-6`) è a 2° di tinta dall'ambra e allo stesso grigio (61% contro 65%): in
  fotocopia i due toni non si distinguono. Oggi non si confondono perché la sabbia compare come
  trama o come pastiglia tonda e l'ambra come rettangolo pieno col contorno nero — la distanza la
  fa la **figura**. Un terzo caldo pieno nella stessa vista romperebbe questo equilibrio.
- È un'eccezione dichiarata al §2 («colori vivaci come scorciatoia gerarchica»), chiesta dal reparto
  e limitata a un componente: se servisse per una seconda cosa, la domanda da farsi è se quella
  seconda cosa sia davvero un ambito.

### Il colore del gemellaggio (dalla 1.42.0)

`--rg-color-twin` è il **secondo valore dello stesso asse**: la fase resta di questa parte, ma i suoi
**parametri** sono tenuti uguali alla stessa fase su altre parti — e i **tempi per pezzo** no
([twin](components/twin.md)). Tutti i vincoli di `--rg-color-scope` valgono identici: un ruolo solo,
mai azione/navigazione/focus/testo/stato, mai da solo, testo nero in coppia col colore.

- **È verde, ma non uno dei due verdi che c'erano.** `--rg-color-success` è lo stato «conforme» **e**
  `--rg-color-category-5` (reparto Finissaggio); `--rg-color-accent-sage` è `--rg-color-category-7`
  (Incollature) **e** l'identità della quarta parte. Oltre all'argomento dei tre significati, ce n'è
  uno peggiore e decisivo: nel pannello della fase i parametri portano il proprio stato di
  validazione, e una fascia verde che dice «parametri uguali» verrebbe letta «parametri **validati**».
- **La campitura piena resta il segno di questo asse, e solo suo.** Dalla 1.42.0 l'asse ha due valori
  marcati: il colore dice quale, la **figura** li separa dove convivono (il timbro del gemellaggio
  porta un segno di uguale fatto di due filetti neri, quello d'ambito no), perché in fotocopia il
  verde sta al 75% di grigio e l'ambra al 69% e sei punti non bastano. Nessuno **stato** riempie
  ancora una superficie: alert, badge e campi in errore restano filetti e parole su bianco.
- **Il fatto più debole porta il colore più debole**: saturazione 59% contro il 96% dell'ambra,
  filetto hairline sotto la fascia dove l'ambito ha il filetto forte. Se le due fasce urlassero
  uguale, «questa si conta una volta» verrebbe appiattito da «i parametri sono uguali».
- **Non arriva sulla carta, per decisione.** Due fogli gemelli vanno lavorati **tutti e due**, mentre
  il segno d'ambito sul foglio dice l'opposto: un timbro somigliante accanto invita l'inferenza
  sbagliata. Il gemellaggio è un fatto d'ufficio e vive a schermo.

### Il colore del cambiato (proposta 1.59.0)

`--rg-color-changed` dice **«questo valore l'ha cambiato il reparto, e l'ufficio non l'ha ancora
guardato»** ([changed](components/changed.md)). Nasce col tablet di reparto: chi lavora corregge la scheda e
ha ragione, il valore è già sulla scheda, e l'ufficio deve solo **vederlo**.

- **Un valore solo.** Il fondo (`--rg-color-changed-fill`, 25% nel bianco) e il filetto
  (`--rg-color-changed-edge`, 65% nel nero) sono **derivati** in `tokens.css`: il giallo del tablet e quello del
  foglio dell'ufficio non possono divergere, perché vengono dalla stessa riga e dalla stessa classe.
- **Non è uno stato d'errore né un avviso**, e per questo non riusa `--rg-color-warning` (avviso dei moduli
  **e** reparto Strass). Non è nemmeno un ambito: non riusa `--rg-color-scope`, che vale per un ruolo solo.
- **Mai pieno su una superficie.** Il giallo è a 10° di tinta dall'ambra dell'ambito: i due si separano per
  **figura** — l'ambito è la campitura piena col contorno nero, il cambiato un fondo chiaro con un filetto e
  la parola «era …». L'unico giallo pieno è il pallino da 12 px di `rg-change-notice`, tondo e col filetto.
- **Mai da solo**: la riga «era <del>180</del>» (o «era vuoto») è obbligatoria. In bianco e nero il fondo va a
  bianco; restano il filetto scuro (3,4:1 sul fondo) e la parola.
- **Mai testo, mai linea in giallo pieno** (1,7:1 sul bianco). Il testo sul fondo è `--rg-color-text-label`
  (12,9:1).
- **Segno da schermo**: sul foglio stampato il cambio non si segna.

### Il colore dell'accoppiato (1.67.0)

`--rg-color-laminated` dice **di che tipo è un materiale**: un accoppiato, nato da un'accoppiatura in
calandra (sigla ACC). Vale per un segno solo, [`rg-badge--laminated`](components/badges.md#laccoppiato-rg-badge--laminated-1670),
uguale nella tendina dei materiali, in tabella e sul foglio.

- **È una categoria, non uno stato né un'appartenenza.** Non dice «va bene» o «attenzione», e non dice
  «vale per tutto il prodotto»: dice «questo materiale è un accoppiato».
- **Viola (#6d28d9) perché è l'unica tinta libera.** Ambra = ambito, i verdi sono gemella, conforme e
  salvia, il giallo è il cambiato, nero, blu, sabbia, salvia, verde, bruno e rosso sono le parti, il
  powder blue è il pallino dei fili. 63° di tinta dal blu più vicino.
- **Colore su parola e filetto, mai pieno sotto un testo**: 7,10:1 sul bianco, 5,82:1 sul fondo al 12%
  del badge; nero sul viola farebbe 2,96:1. Il badge non diventa una campitura: l'ambito resta l'unica.
- **Mai da solo**: c'è sempre la parola «ACC».
- **Segno da schermo.** Su carta (foglio e `@media print`) il badge è nero su bianco col filetto nero: il
  bordo esce da qualunque stampante e regge la fotocopia, il colore non serve.

### Il colore del modello (1.69.0)

`--rg-color-follow` dice **«questa fase, in questa variante colore, viene dal modello»**: fasi, tempi,
parametri e stop si cambiano nel modello, il colore tiene i suoi fili e i suoi materiali
([follow](components/follow.md)). È il **terzo segno di ruolo**, con la stessa grammatica di ambito e
gemellaggio (fascia + timbro), e un asse suo: le fasce si impilano, ambito → uguale → modello → reparto.

- **Un ruolo solo**, come `--rg-color-scope` e `--rg-color-twin`: mai azione, navigazione, focus, testo,
  stato. Testo nero in coppia col colore (12,60:1).
- **Azzurro chiaro e saturo (#7dd3fc, 199°, S 95%, L 74%).** È nella famiglia del powder blue dei fili
  (`--rg-color-accent-blue`, 203°) e del blu `info` (200°): se ne allontana per **saturazione e luce**
  (S 21% e L 32%), e per **figura** — il powder blue è un pallino tondo o una tinta al 12–40% (righe
  selezionate, piano dei pezzi), `info` un filetto scuro su bianco; qui una campitura piena col
  contorno nero.
- **Mai da solo**: la parola, e il **ramo** — un angolo di due filetti neri, sinistra e sotto. In
  fotocopia azzurro, verde e ambra sono quasi lo stesso grigio (L\* 81, 78, 72): a separare i tre timbri
  è la figura (niente, uguale, ramo).
- **L'unico segno di ruolo con un link**, e solo nella fascia: «Apri la fase nel modello», nero e
  sottolineato, alto 40 px (44 al tocco). Il timbro non è mai interattivo.
- **Segno da schermo**: niente `print-color-adjust`, non va sul foglio di reparto.

### Identità delle parti (dalla 1.17.0)

Le parti di un prodotto (DAVANTI, DIETRO, LATO, FONDO, MANICO…) sono oggetti pari-ordinati: la
seconda applicazione della palette categoriale, dopo i reparti. Vedi [part-mark](components/part-mark.md).

- **Il colore d'identità si assegna per posizione**, non per nome: la piattaforma passa l'indice
  della parte nel prodotto (1-based, ordine stabile), il DS decide colore e lettera.
- **Sempre accanto al nome scritto**, e sempre con un segno non cromatico: il **numero d'ordine**,
  leggibile in scala di grigi. Il numero della parte sta in una pastiglia **tonda** e colorata; il
  numero della fase in un **quadrato nero**. Figura, misura e colore diversi, più la parola «Parte»
  accanto dove c'è spazio: i due numeri convivono nella stessa pagina senza confondersi.
- **Mai gerarchia, mai stato.** La parte A non è più importante della B, e una pastiglia rossa non
  dice «errore». Le prime quattro parti usano i colori che **non** coincidono con uno stato (nero,
  blu, sabbia, salvia); `success`, `warning` e `danger` arrivano solo dalla quinta parte in poi.
- Dove la vista è governata dagli stati (revisione, anomalie), l'identità va in grigio
  (`rg-part--quiet`): restano lettera e nome.

## 5. Spazio e griglia

Usare la scala 4–8–12–16–24–32–48–64–96. Il ritmo ordinario è 8 px; 24–32 px separano gruppi, 48–96 px separano sezioni editoriali. Layout desktop su 12 colonne, tablet 8, mobile 4. Il contenuto tecnico può essere denso, ma non compresso sotto la soglia di scansione.

### Lo spazio in cui si scrive a mano (dalla 1.38.0)

C'è una misura che **non segue la densità della vista**: quella di uno spazio che verrà riempito a
penna. La densità si decide guardando il contenuto; questa si decide guardando **la mano**.

| Cosa | Misura minima | Dove |
| --- | --- | --- |
| riga su cui si scrive una parola o un numero | **32 px** (~8,5 mm) | `rg-fill-field` |
| nota di più parole | **48 px** (~12,7 mm) | `rg-fill-field--tall` |
| riga di una tabella da compilare, chiusa su quattro lati | **40 px** (~10,6 mm) | `rg-table--hand` |

- **Un campo troppo corto non è un difetto di stile: è un dato che non viene scritto.** In reparto,
  una riga in cui la grafia non entra resta vuota — e l'informazione si perde alla fonte.
- **La compattazione non arriva qui.** Quando una pagina non basta, lo spazio si toglie dove *non* si
  scrive: interlinee, distacchi, testate. Mai dalle righe da riempire.
- **Dentro una griglia chiusa serve un passo in più** rispetto alla riga aperta: sulla riga aperta la
  mano può sbordare, dentro una cella no.
- La misura resta un **minimo**, non un'altezza fissa: un valore già stampato che va a capo fa
  crescere il campo invece di uscirne.
- **Un'eccezione dichiarata, una sola (proposta 1.54.0).** Quando l'app ha misurato che un foglio
  sfora la facciata **di poco**, il gradino 2 dei [gradini di stampa](components/print-fit.md) porta
  la riga di tabella a **32 px** e la nota a **40**, e non oltre: dopo aver tolto tutta l'aria dove
  non si scrive, e prima di rimpicciolire il dato stampato — che ai gradini 3 e 4 scala, mentre lo
  spazio della mano no. È la scelta fra una riga più stretta sotto la sua fase e una riga comoda su
  una facciata che in reparto non gira nessuno (Lorenzo, 2026-11-16). Fuori da quel gradino la
  tabella qui sopra vale com'è.

### Distanza delle azioni dal bordo

Un'azione non tocca mai il bordo del contenitore che la ospita. Vale per un bottone, un link-bottone,
un campo, un toggle, e anche per il fondo di hover di una riga cliccabile. È **bordo** ogni limite
visibile: un filetto, un contorno, oppure un cambio di superficie (il bianco sul fondo di pagina).

| Contenitore | Distanza minima fra bordo e controllo | Token |
| --- | --- | --- |
| riga densa: `rg-list-row`, riga di `rg-file-card`, cella di `rg-table` | 12 px | `--rg-space-3` |
| barra: `rg-toolbar`, `rg-action-bar`, piede di `rg-phase-panel` | 16 px ai lati | `--rg-space-4` |
| contenitore di contenuto: corpo di `rg-section-card`, `rg-parameter-group`, corpo di `rg-phase-panel` | 24 px | `--rg-space-6` |

- **Il minimo assoluto è 12 px**, su ogni lato. Sotto, il bottone si legge come parte del bordo.
- **Senza bordo laterale non c'è distanza da rispettare, c'è un allineamento.** Su una superficie
  aperta (la colonna di pagina, una `rg-toolbar--open`) le azioni stanno sul filo sinistro dei campi
  e del testo ([forms](components/forms.md)).
- **Un contenitore senza padding lo dichiara, e passa la regola al contenuto.** Il corpo di
  `rg-section-card--flush` porta le linee ai bordi, non le azioni: ciò che non è una tabella va in
  `rg-section-card__inset`.
- Una distanza non si ottiene con margini inline sul bottone: la dà il contenitore.

## 6. Linee, superfici, radius e ombre

- Separatore standard: 1 px neutro; **intermedio: 1 px `--rg-color-border-medium`**; forte: 1 px nero.
- Usare linee per mostrare struttura, non per incorniciare ogni elemento.
- Radius standard 4 px, compatto 2 px, ampio 8 px solo per contenitori speciali.
- Ombre assenti nelle superfici ordinarie; ombra minima solo per elementi sovrapposti.

### Quale superficie a quale profondità

La profondità è **dichiarata**, non lasciata all'abitudine di chi scrive la regola. Tre gradini:

| Gradino | Token | Cos'è | Chi la usa |
| --- | --- | --- | --- |
| **Fondo** | `--rg-color-background` (neutral-50) | Terreno della pagina. **Non è una superficie di lettura**: non ci si appoggia testo o dati direttamente. | `body`, `rg-appshell__main`, `rg-workspace__stage` |
| **Sollevata** | `--rg-color-surface-raised` (bianco) | Dove vive il contenuto e dove sta il chrome che governa la pagina. | `rg-card`, `rg-section-card`, `rg-list-row`, `rg-table`, corpo di `rg-modal`, `rg-topbar--app`, `rg-sidebar`, pannello e canvas di `rg-workspace` |
| **Rientrante** | `--rg-color-surface` (neutral-100) | Ciò che, **dentro** una superficie sollevata, deve leggersi come secondario o tecnico. | testa/piede di `rg-modal`, riga di dettaglio di `rg-table`, testa di `rg-disclosure--boxed`, `rg-filter-group`, `rg-code`, `rg-inspector` |

Conseguenze operative:

- Una superficie aperta e rigata (`rg-consumption-row`, `rg-materials-row`, `rg-steps`,
  `rg-disclosure`) si posa **su una superficie sollevata**, non sul fondo: i suoi hover chiari
  presuppongono il bianco sotto.
- Non si scavalcano gradini: nessuna superficie rientrante direttamente sul fondo, nessuna
  sollevata dentro un'altra sollevata senza un motivo dichiarato (annidare card resta vietato).
- La **linea** segue la stessa scala: filetto neutro per le divisioni interne, intermedio per il
  contorno di un contenitore generico, **nero solo per l'enfasi o per uno stato**.
- L'**enfasi** (`rg-card--emphasis`, `rg-section-card--emphasis`) dice quale contenitore è il
  soggetto della vista. **Una sola per vista**: se tutto è enfatizzato, niente lo è.

## 7. Tono visivo

Il tono è editoriale-tecnico: titoli netti, descrizioni concise, dettagli materiali visibili. Le fotografie o texture tessili, quando presenti, devono essere documentarie e non decorative. Le icone sono geometriche, coerenti e accompagnate da testo quando l'azione non è universale. Dalla 1.17.0 il set è uno solo, `icons/rg-icons.svg`, servito in locale ([icons](components/icons.md)): nessuna icona senza nome accessibile, e mai un carattere Unicode o un'emoji al posto di un'icona. Quando sola icona, quando icona + testo e quando solo testo è scritto in [buttons](components/buttons.md#icona-testo-o-entrambi).

## 8. Interfacce tecniche

- Separare input, risultato calcolato e dato validato.
- Mostrare unità accanto al valore e non solo nell'intestazione quando c'è rischio di ambiguità.
- Conservare precisione originale; arrotondamenti solo in presentazione.
- Esporre stato del calcolo, timestamp e provenienza.
- Log e debug sono mono, selezionabili e filtrabili; non dominano il task principale.
- Loading, vuoto, errore, warning e sola lettura devono avere testi espliciti.

## 9. Schermate editoriali

- Consentire maggiore respiro, immagini ampie e accenti stagionali controllati.
- Mantenere una colonna di lettura di circa 65–75 caratteri.
- Usare didascalie, metadati e crediti strutturati.
- Non sacrificare la navigabilità per una composizione da copertina.

## 10. Dati di ricamo e materiali

- **Materiali e fili**: nome leggibile + codice tecnico + lotto/variante quando disponibile.
- **Consumi**: valore, unità, metodo di stima, tolleranza e versione del calcolo.
- **Operazioni**: ordine, dipendenze, macchina/tecnica, parametri e stato.
- **Colori filo**: campione accompagnato da codice e descrizione; mai riconoscimento solo cromatico.
- **Revisioni**: autore, data, motivazione e differenza rispetto alla versione precedente.
- **Dati incerti**: distinguere `stimato`, `rilevato`, `importato`, `validato`.

## 11. Accessibilità e comportamento

Target interattivi minimi 40×40 px; **44×44 su dispositivi touch** (`pointer: coarse`), dove anche i campi di testo salgono a 16 px perché iOS non ingrandisca la pagina al tocco (1.30.0, [forms](components/forms.md#touch-campi-a-16-px-e-bersagli-da-44-130)). Sul **tablet di reparto** (proposta 1.59.0, [floor](components/floor.md)) si lavora in piedi, col dito e di fretta: lì i bersagli sono di **un centimetro**, 56–64 px, e la barra delle azioni 76. Una casella o un pallino con la sua parola (`rg-choice`) è alto 24 px col mouse, eccezione dichiarata per tabelle e righe fitte (proposta 1.71.0, [choice](components/choice.md)). Focus visibile nero/bianco ad alto contrasto. Contrasto testo conforme almeno a WCAG AA. Ordine di tabulazione coerente con l'ordine visivo. Animazioni brevi e funzionali, disattivabili con `prefers-reduced-motion`.

## 12. Eccezioni

Ogni eccezione deve indicare problema, ambito, durata e responsabile. Se ricorre in almeno due prodotti, valutare un nuovo componente o pattern; non duplicare workaround.

