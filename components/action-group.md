# Action group (gruppo di azioni, menu, azioni in riga)

## Scopo

Mettere in fila azioni **affini** senza farne una fila di parole uguali. Il caso reale è la testata
del prodotto: nove bottoni testuali della stessa forma e dello stesso peso (Modifica · Scheda ·
Etichette · Schede di reparto · Nuovo proto · Copia parti · Costi · Elimina). L'occhio non trova
quello che cerca, e «Elimina» sta a un bottone di distanza da «Costi».

## Varianti

| Classe | Ruolo |
| --- | --- |
| `rg-action-group` | fila di azioni affini, `role="group"` + `aria-label` |
| `rg-action-group + rg-action-group` | secondo gruppo: filetto e spazio doppio; è dove sta l'azione distruttiva |
| `rg-icon-button--full` | bottone a sola icona da 40×40, la forma dei gruppi e delle righe |
| `rg-action-menu` + `__trigger`, `__list`, `__item` | menu «Altre azioni» su `<details>`, solo azioni secondarie |
| `rg-action-menu--start` | (1.62.0) la lista si apre allineata a **sinistra** del bottone (di norma a destra) |
| `rg-action-menu--caret` | (1.62.0) la freccia dopo la parola del bottone, disegnata dal DS; a tendina aperta si gira in su |
| `rg-action-menu__group`, `__heading`, `__sublist` | (1.62.0) un gruppo di voci col suo titoletto: `<li>` con un testo (`__heading`, con `id`) e una `<ul>` annidata con `aria-labelledby` |
| `rg-action-menu__separator` | (1.62.0) filetto prima del gruppo distruttivo: `<li aria-hidden="true">` |
| `rg-action-menu__item--danger` | (1.62.0) la voce di pericolo: rossa, con icona e testo, ultima |
| **tendina dei gesti** | (1.62.0) variante dichiarata: `--caret`, tutte le azioni di **un** oggetto a gruppi titolati, l'eliminazione in fondo. Dalla 1.65.0, nella testa della fase, sta nell'**angolo in alto a destra** (`rg-phase-panel__menu`) e si apre a destra, senza `--start`; dalla 1.62.0 alla 1.64.0 stava a sinistra, con `--start`. Vedi *La tendina dei gesti di un oggetto* |
| `rg-table__actions` | la cella delle azioni di una riga di tabella |

## Uso e limiti

- **Un gruppo è di azioni affini** e di pari peso: le azioni sul documento (Modifica, Scheda,
  Etichette, Costi). L'azione primaria non entra in un gruppo di icone: resta icona + testo.
- **L'azione distruttiva sta in un gruppo suo**, l'ultimo, separato dal filetto (§2 delle regole).
  In testata di pagina ha il testo («Elimina»). A sola icona dove si applica a **un solo oggetto
  a vista** e si ripete, con la conferma: in una riga di tabella. Nella testa del blocco della fase
  è stata a sola icona dalla 1.19.0 alla 1.61.0; **dalla 1.62.0 è l'ultima voce della tendina dei
  gesti** («Elimina la fase», con icona e testo, rossa, dopo il separatore): vedi sotto.
- **Menu «Altre azioni» solo per azioni secondarie e non distruttive**, di uso raro: Nuovo proto,
  Copia parti. Non ci vanno l'azione primaria, un'eliminazione o qualunque azione senza la quale la
  pagina non si usa (regola della disclosure: nessuna azione critica nascosta). Il trigger ha sempre
  icona + testo; le voci hanno icona + testo. Al massimo sei voci: oltre, le azioni non sono
  secondarie. **Eccezione dichiarata: la tendina dei gesti di un oggetto** (1.62.0), qui sotto, che ha
  regole sue.
- **Azioni ripetute in riga**: a sola icona con suggerimento, in `rg-table__actions`, nell'ordine
  apri → modifica → … → elimina (ultima, in un gruppo suo). Il nome della riga resta un link al
  dettaglio, così l'«apri» a icona non è l'unica via.
- **Distanza dai bordi** (design-rules §5): la cella ha 12 px, la barra 16, il pannello del menu 16
  ai lati delle voci. Le voci del menu non hanno fondo di hover, perché arriverebbe al bordo del
  pannello: l'hover sottolinea.
- Tastiera: i bottoni restano nella sequenza di Tab nativa, nessun *roving tabindex*. Il menu è una
  **disclosure** (`<details>`), non un `role="menu"`: si apre con Invio o Spazio, le voci si
  raggiungono con Tab. Il controller di riferimento chiude il menu con Escape e al click fuori.

## Struttura

Testata del prodotto: quattro azioni a icona, una con testo, due nel menu, l'eliminazione a parte.

```html
<div class="rg-page-header__actions">
  <div class="rg-action-group" role="group" aria-label="Azioni sul prodotto">
    <span class="rg-tooltip">
      <button class="rg-icon-button rg-icon-button--full" type="button" aria-labelledby="tip-modifica">
        <svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-modifica"></use></svg>
      </button>
      <span class="rg-tooltip__text" role="tooltip" id="tip-modifica">Modifica</span>
    </span>
    <span class="rg-tooltip">
      <a class="rg-icon-button rg-icon-button--full" href="/products/12/sheet" aria-labelledby="tip-scheda">
        <svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-documento"></use></svg>
      </a>
      <span class="rg-tooltip__text" role="tooltip" id="tip-scheda">Scheda</span>
    </span>
    <span class="rg-tooltip">
      <a class="rg-icon-button rg-icon-button--full" href="/products/12/etichette" target="_blank" rel="noopener" aria-labelledby="tip-etichette">
        <svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-etichetta"></use></svg>
      </a>
      <span class="rg-tooltip__text" role="tooltip" id="tip-etichette">Etichette (nuova scheda)</span>
    </span>
    <span class="rg-tooltip">
      <a class="rg-icon-button rg-icon-button--full" href="/products/12/costi" aria-labelledby="tip-costi">
        <svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-costo"></use></svg>
      </a>
      <span class="rg-tooltip__text" role="tooltip" id="tip-costi">Costi</span>
    </span>
  </div>
  <div class="rg-action-group">
    <a class="rg-button rg-button--secondary" href="/products/12/schede" target="_blank" rel="noopener">
      <svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-fascicolo"></use></svg>
      Schede di reparto
    </a>
    <details class="rg-action-menu">
      <summary class="rg-button rg-button--ghost rg-action-menu__trigger">
        <svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-altro"></use></svg>
        Altre azioni
      </summary>
      <ul class="rg-action-menu__list">
        <li><button class="rg-action-menu__item" type="button" onclick="protoApri()">
          <svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-nuova-versione"></use></svg>
          Nuovo proto</button></li>
        <li><button class="rg-action-menu__item" type="button" onclick="copiaApri()">
          <svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-copia"></use></svg>
          Copia parti</button></li>
      </ul>
    </details>
  </div>
  <div class="rg-action-group">
    <button class="rg-button rg-button--ghost rg-button--danger" type="submit">
      <svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-elimina"></use></svg>
      Elimina
    </button>
  </div>
</div>
```

### La tendina dei gesti di un oggetto (1.62.0)

Variante **dichiarata** di `rg-action-menu`, nata nella testa del blocco della fase. Decisione di
Lorenzo: i gesti della fase (più di sei, quattro famiglie, un'eliminazione) stanno **tutti in una
tendina «Azioni»**; fuori resta solo un avviso. Il menu «Altre azioni» qui sopra non cambia: questa è
un'altra cosa, con regole sue. **Dove sta** (1.65.0, decisione di Lorenzo del 02/12: «possiamo spostarle
comunque nell'angolo alto a destra?»): nell'angolo in alto a destra della testa, sulla riga del titolo
(`rg-phase-panel__menu`, vedi [phase-switch](phase-switch.md#la-tendina-nellangolo-1650)). Dalla 1.62.0
alla 1.64.0 stava sotto il titolo e a sinistra, con `--start`: quella forma continua a funzionare.

| | Menu «Altre azioni» | Tendina dei gesti |
| --- | --- | --- |
| che cosa contiene | le azioni **rare** e secondarie di una pagina | **tutte** le azioni di **un** oggetto (la fase), che non sono il lavoro principale della pagina |
| quante voci | al massimo sei | quante ne servono, **a gruppi con un titoletto**; al massimo quattro gruppi |
| eliminazione | mai | **sì, una**: l'ultima voce, dopo il separatore, rossa |
| dove si apre | a destra (`right: 0`) | nell'angolo (1.65.0) **a destra**, come l'altro (`right: 0`, senza `--start`); nella riga dei gesti a sinistra (1.62.0–1.64.0) a **sinistra** del bottone (`--start`) |
| bottone | icona + testo («Altre azioni») | testo + **freccia del DS** (`--caret`): «Azioni» |

**Le regole della tendina dei gesti.**

- **Un oggetto solo.** Le voci agiscono sull'oggetto nella cui testa sta la tendina, e su nient'altro:
  è così che l'eliminazione può starci senza dire «di che cosa». Una tendina per oggetto: in una
  pagina con tre fasi, tre tendine, ognuna nella sua testa.
- **Gruppi con un titoletto**: `<li class="rg-action-menu__group">` con un `<span
  class="rg-action-menu__heading" id="…">` e una `<ul class="rg-action-menu__sublist"
  aria-labelledby="…">`. Il titoletto è un testo, non si clicca e non si tabula; dà il nome alla sua
  lista per il lettore di schermo («In questa parte, elenco, 3 elementi»). L'`id` è unico nella
  pagina: con più tendine porta il numero dell'oggetto (`azioni-2-parte`). Un gruppo vuoto non si
  scrive.
- **L'eliminazione in fondo, separata, rossa, mai muta**: `<li class="rg-action-menu__separator"
  aria-hidden="true">` e poi `<button class="rg-action-menu__item rg-action-menu__item--danger">` con
  l'icona del cestino e il testo che nomina l'oggetto («Elimina la fase»). **Sempre con la conferma**
  (`data-conferma`) che nomina l'oggetto. Il rosso non è l'unico segno: parola, cestino, filetto e
  posto in fondo dicono la stessa cosa.
- **Le voci con «…» aprono una finestra** (`rg-modal`), non un secondo elenco: `type="button"` e
  `aria-haspopup="dialog"`. Le altre agiscono subito: `type="submit"` con `formaction` e
  `data-conferma` quando cambiano dati. Le voci stanno dentro il `<form>` dell'oggetto.
- **Icone a tutte le voci o a nessuna**: icona del set a 16, centrata sulla riga dal `gap` della voce.
  Una voce senza icona in un gruppo con le icone fa partire il testo più a sinistra.
- **La freccia la disegna il DS** (`--caret`, due filetti ruotati, come `rg-floor__who`): niente «▾» o
  «⌄» nel testo del bottone, che il lettore di schermo leggerebbe.
- **Al telefono** la lista non esce mai dalla finestra (al massimo larga la finestra meno 32 px) e le
  voci vanno a capo invece di allargarla. Nell'angolo della testa della fase (1.65.0) la lista si apre
  sotto il bottone, allineata a destra, entro quel limite. Rimasta dentro `__gestures` (1.62.0–1.64.0)
  si apre larga quanto la testa, con voci da 44.
- **Stati**: voce a riposo, hover (sottolineata, nessun fondo), focus (contorno interno), disabilitata
  (`disabled` o `aria-disabled="true"`: grigio, niente sottolineatura; la ragione va scritta nella
  voce o accanto), tendina aperta (bordo nero sul bottone, freccia in su).
- **Tastiera**: resta una disclosure su `<details>` (non `role="menu"`): Invio o Spazio sul bottone
  apre, Tab scorre le voci, Escape chiude e rimette il focus sul bottone (controller qui sotto). Una
  voce che apre una finestra chiude la tendina; alla chiusura della finestra il focus torna su
  «Azioni».

```html
<details class="rg-action-menu rg-action-menu--start rg-action-menu--caret">
  <summary class="rg-button rg-button--secondary rg-action-menu__trigger">Azioni</summary>
  <ul class="rg-action-menu__list">
    <li class="rg-action-menu__group">
      <span class="rg-action-menu__heading" id="azioni-2-parte">In questa parte</span>
      <ul class="rg-action-menu__sublist" aria-labelledby="azioni-2-parte">
        <li><button class="rg-action-menu__item" type="button" aria-haspopup="dialog"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-collega"></use></svg>Collega a un'altra fase…</button></li>
        <li><button class="rg-action-menu__item" type="submit" formaction="…/scollega" data-conferma="…"><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-scollega"></use></svg>Togli dal gruppo</button></li>
      </ul>
    </li>
    <!-- altri gruppi -->
    <li class="rg-action-menu__separator" aria-hidden="true"></li>
    <li><button class="rg-action-menu__item rg-action-menu__item--danger" type="submit" formaction="…/delete" data-conferma="Si elimina «Pressatura» con le sue operazioni e i valori scritti."><svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-elimina"></use></svg>Elimina la fase</button></li>
  </ul>
</details>
```

Controller per la voce che apre una finestra (facoltativo, accanto a quello di Escape):

```js
document.addEventListener('click', e => {
  const voce = e.target.closest('.rg-action-menu__item[aria-haspopup="dialog"]');
  if (!voce) return;
  const menu = voce.closest('.rg-action-menu');
  menu.open = false;                       // la tendina si chiude
  // …apri la finestra; alla chiusura: menu.querySelector('summary').focus();
});
```

Il caso completo, coi quattro gruppi della fase, è in
[phase-switch](phase-switch.md#la-testa-della-fase-i-gesti-in-una-tendina-1620).

Riga delle parti (una per parte, `id` del record negli id dei suggerimenti):

```html
<td class="rg-table__actions">
  <div class="rg-action-group" role="group" aria-label="Azioni su DAVANTI">
    <span class="rg-tooltip">
      <a class="rg-icon-button rg-icon-button--full" href="/products/12/parts/3" aria-labelledby="tip-apri-3">
        <svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-apri"></use></svg>
      </a>
      <span class="rg-tooltip__text" role="tooltip" id="tip-apri-3">Apri DAVANTI</span>
    </span>
  </div>
  <div class="rg-action-group">
    <form class="rg-u-inline" method="post" action="/products/12/parts/3/delete" data-conferma="Si elimina DAVANTI con le sue fasi.">
      <span class="rg-tooltip rg-tooltip--end">
        <button class="rg-icon-button rg-icon-button--full rg-icon-button--danger" type="submit" aria-labelledby="tip-elimina-3">
          <svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-elimina"></use></svg>
        </button>
        <span class="rg-tooltip__text" role="tooltip" id="tip-elimina-3">Elimina DAVANTI</span>
      </span>
    </form>
  </div>
</td>
```

Il nome nel suggerimento di riga porta il **nome del record** («Apri DAVANTI»): letti in fila da uno
screen reader, venti «Apri» uguali non dicono quale riga si apre.

Controller di riferimento del menu, facoltativo (senza JS il `<details>` si apre e chiude comunque):

```js
document.addEventListener('keydown', e => {
  if (e.key !== 'Escape') return;
  document.querySelectorAll('.rg-action-menu[open]').forEach(m => { m.open = false; m.querySelector('summary').focus(); });
});
document.addEventListener('click', e => {
  document.querySelectorAll('.rg-action-menu[open]').forEach(m => { if (!m.contains(e.target)) m.open = false; });
});
```
