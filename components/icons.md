# Icons (set di icone)

## Scopo

Un solo set di icone geometriche, **servito in locale** (la piattaforma gira in intranet, niente CDN),
per sostituire i caratteri Unicode e le emoji che oggi fanno da icona nel testo dei bottoni
(🔗 ✎ ⟳ ↓ ← → ✕ ✓ ⚑ ⚠ ⓘ). Un carattere cambia disegno a ogni font e a ogni sistema operativo, e le
emoji portano un colore proprio: nessuno dei due regge le regole del DS.

Il set è **disegno proprio RG** (v1.17.0) e non contiene codice di terzi: nessuna licenza esterna.
Le regole di disegno sono in [`icons/README.md`](../icons/README.md).

## Varianti

| Classe | Misura | Tratto reale | Quando |
| --- | --- | --- | --- |
| `rg-icon` | 16 px | 1 px | dentro un bottone col testo (14 px), in una voce di menu |
| `rg-icon--md` | 20 px | 1,25 px | bottone a sola icona (`rg-icon-button--full`), testo a 16 px |
| `rg-icon--lg` | 24 px | 1,5 px | stato vuoto, vetrina |

Dentro `rg-icon-button--full` e `rg-button--large` l'icona prende da sola i 20 px.

## Nomi disponibili

Il nome è l'**azione**, non la figura.

| Nome | Figura | Per (bottoni di oggi nella piattaforma) | Sostituisce |
| --- | --- | --- | --- |
| `modifica` | matita | Modifica, Compila scheda | ✎ |
| `elimina` | cestino | Elimina, Elimina fase / parte / proto, Rimuovi | |
| `apri` | chevron a destra | Apri, vai al dettaglio (stessa scheda) | › |
| `apri-esterno` | riquadro con freccia | Visualizza scheda, PDF caricato (nuova scheda) | |
| `aggiungi` | più | + Aggiungi parte / fase / materiale, + Nuovo prodotto | + |
| `chiudi` | croce | Chiudi, chiusura di modale | ✕ × |
| `salva` | dischetto | Salva | |
| `indietro` / `avanti` | frecce | ← Prec / Succ → | ← → |
| `sposta-su` / `sposta-giu` | freccia in su / in giù, senza base | Sposta in su / in giù una riga della sequenza delle operazioni (1.20.0) | ↑ ↓ accanto a una riga (il ↓ di «Scarica» resta `scarica`) |
| `trascina` | sei puntini, due colonne da tre | la maniglia `rg-step__handle` di una lista trascinabile, `rg-steps--sortable` (1.68.0) | ⠿ ⋮⋮ |
| `scarica` | freccia sulla base | ↓ Scarica, ↓ Scarica PDF, ↓ Esporta Excel, ↓ PDF | ↓ |
| `carica` | freccia dalla base | Carica, Carica un altro…, Carica PDF scheda macchina… | |
| `stampa` | stampante | Stampa | |
| `documento` | foglio | Scheda | |
| `fascicolo` | fogli sovrapposti | Schede di reparto | |
| `cartella` | cartella con la linguetta | la cartella compatta di un elenco, `rg-folder-grid--compact` (proposta 1.56.0) | il disegno pieno scritto nel template della pagina Prodotti |
| `etichetta` | cartellino | Etichette | |
| `costo` | euro | Costi | |
| `materiali` | rotolo che si svolge e cono di filo | Consumi materiali: filati, materiali consumati, esploso per ordinare rotoli e coni (1.29.0) | |
| `collega` / `scollega` | catena / catena aperta | Parti collegate, Collega, Scollega | 🔗 |
| `copia` | due riquadri | Copia parti | |
| `nuova-versione` | due riquadri con più | Nuovo proto | |
| `ruota` | freccia circolare oraria | Ruota taglio | ⟳ |
| `ricarica` | due frecce circolari | Ricarica e rileggi | |
| `ripristina` | freccia di ritorno | Torna alla prima lettura | ↺ |
| `filtro` / `togli-filtri` | imbuto / imbuto con croce | Filtra / × Rimuovi filtri, × Reset | × |
| `ordina` | frecce su e giù | Ordina | |
| `cerca` | lente | Cerca; lo stesso tracciato è la lente di `rg-search` (1.56.0), disegnata dal CSS senza markup | |
| `avviso` | triangolo con punto esclamativo | avvisi, conteggi di anomalie | ⚠ |
| `errore` | cerchio con croce | errori | |
| `conferma` | spunta | conferma, completato | ✓ |
| `segnala` | bandiera | Segnala | ⚑ |
| `immagine` | cornice con monte | Scegli un'immagine…, Togli immagine | |
| `informazione` | cerchio con i | note informative | ⓘ |
| `inizia` | triangolo verso destra | Inizia ricamo, Riprendi (tablet di reparto, 1.64.0) | ▶ |
| `pausa` | due stanghette | Pausa (tablet di reparto, 1.64.0) | ❚❚ |
| `altro` | tre punti | trigger del menu «Altre azioni» | ⋯ |

**Inizia e pausa (1.64.0).** Chieste dal ricamo sul [tablet di reparto](floor.md) (1.63.0), entrate in 1.64.0
(«sì, aggiungi le icone», Lorenzo, 02/12). `inizia` è un triangolo **di solo contorno**, `pausa` sono **due
stanghette di contorno** (rettangoli da 3,5 × 15): lo stesso tratto da 1,5 del set, nessun riempimento, alte
uguali (4,5–19,5) così stanno in pari nella barra. «Riprendi» prende `inizia` (il gesto è lo stesso: si torna a
ricamare), non una freccia di `ripristina`. «Fine ricamo» usa `conferma` (è la «Fatta» del ricamo), non un
quadrato di «stop».

**Chiesto e non ancora nel set (proposta 1.59.0).** Il **lucchetto** (dati scritti altrove,
[rg-floor-locked](floor-locked.md)): finché non entra, il blocco chiuso lo dicono tratteggio e grigio, nessun
carattere al posto dell'icona.

**Frecce vicine, da non scambiare.** `sposta-su`/`sposta-giu` sono le frecce di `indietro`/`avanti`
ruotate: asta intera e punta aperta, **nessuna base**. `scarica` e `carica` hanno la base (il file che
arriva o parte), `ordina` ha due frecce affiancate (l'ordine di una colonna, non di una riga).
Riordinare una riga è sempre la coppia su/giù, mai `ordina`.

**Trascina (1.68.0).** La presa della [lista trascinabile](steps.md#fasi-che-si-aprono-dalla-riga-e-si-trascinano-1680):
sei punti pieni in due colonne da tre, lo stesso punto di `altro` (diametro 3 sulla griglia 24, sotto il
limite dei riempimenti ammessi), in verticale perché la riga si muove in su e in giù. **Non è un bottone**:
sta in `rg-step__handle`, che è `aria-hidden` e fuori dal Tab, e non ha nome accessibile di proposito — la
stessa mossa, da tastiera e per lo screen reader, la fanno `sposta-su` / `sposta-giu`, che accanto alla
maniglia ci sono sempre. Mai al posto delle frecce, mai da sola.

## Uso e limiti

- **Nessuna icona senza nome accessibile.** L'`<svg>` ha **sempre** `aria-hidden="true"` e
  `focusable="false"`; il nome sta sul controllo: il testo del bottone, oppure il suggerimento
  ([tooltip](tooltip.md)) collegato con `aria-labelledby`.
- **Quando sola icona, quando icona + testo, quando solo testo**: la regola è in
  [buttons](buttons.md#icona-testo-o-entrambi).
- **Il colore lo decide il contesto** (`currentColor`). Un'icona non ha un colore proprio, e non
  segnala uno stato da sola: `avviso` accanto a «3 anomalie», mai al posto del testo.
- **Niente caratteri al posto delle icone** nei bottoni. Restano ammessi i segni che il DS genera da
  sé (il `+`/`−` di disclosure e step, il chevron di `rg-list-row--link`) e il marcatore di campo
  `rg-field__mark` (€), che è un carattere di testo per scelta.
- **Servirla in locale.** Lo sprite è `icons/rg-icons.svg`. In FastAPI si aggiunge un mount accanto
  a quello degli stili (vedi [integration/fastapi.md](../integration/fastapi.md)):
  `app.mount("/ds/icons", StaticFiles(directory=DS_DIR / "icons"))`.
- `<use>` verso un file esterno funziona solo dalla **stessa origine** via http: la vetrina va aperta
  da un server (`npx serve` nella radice del DS), non con doppio clic sul file.

## Struttura

```html
<svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-scarica"></use></svg>
```

Dentro un bottone col testo:

```html
<a class="rg-button rg-button--secondary" href="/products/12/sheet.pdf">
  <svg class="rg-icon" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-scarica"></use></svg>
  Scarica PDF
</a>
```

Macro Jinja consigliata (vive nell'app, non nel DS):

```jinja
{% macro icona(nome, misura='') -%}
  {%- set classi = 'rg-icon rg-icon--' ~ misura if misura else 'rg-icon' -%}
  <svg class="{{ classi }}" aria-hidden="true" focusable="false"><use href="/ds/icons/rg-icons.svg#rg-icon-{{ nome }}"></use></svg>
{%- endmacro %}
```
