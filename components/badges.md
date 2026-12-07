# Badges

## Scopo

Mostrare stato, classificazione o provenienza con ingombro ridotto.

## Varianti

| Classe | Asse | Significato |
| --- | --- | --- |
| `rg-badge--draft` | status | bozza, non ancora sottoposta |
| `rg-badge--review` | status | in revisione, in attesa di giudizio |
| `rg-badge--validated` | status | validato, riferimento buono |
| `rg-badge--archived` | status | archiviato, fuori dal flusso attivo (bordo tratteggiato) |
| `rg-badge--pending` | pipeline | in coda, non ancora elaborato (pallino vuoto) |
| `rg-badge--parsed` | pipeline | file interpretato, contenuto disponibile |
| `rg-badge--estimated` | source | valore stimato, non rilevato |
| `rg-badge--unresolved` | source | riferimento non risolto |
| `rg-badge--material` `--thread` `--operation` | category | tipo di record |
| `rg-badge--laminated` | category | materiale **accoppiato** («ACC»), con un colore suo (proposta 1.67.0, [sotto](#laccoppiato-rg-badge--laminated-proposta-1670)) |
| `rg-badge--season-sage` `--season-blue` | category | accento stagionale, mai su stato primario |
| `rg-badge--count` | forma | quantità breve; si compone con una variante semantica |

Non esistono `--in-review` né `--success`: il ciclo di vita ha un solo nome per stato.
`--draft`, `--archived` e `--pending` sono neutri di proposito — sono assenze di giudizio,
non giudizi, e non devono competere con validato/errore nella stessa riga.

### Segnalino «N proposte» (1.30.0)

Accanto al nome di una parte in una tabella, o accanto a una fase nel percorso, il numero di
[proposte di modifica](proposal.md) da decidere è `rg-badge rg-badge--review rg-badge--count`: `--review` vuol
dire proprio «in attesa di giudizio», `--count` è la forma breve di una quantità. Nessuna classe nuova. Con la
parola, non il solo numero: «2 proposte».

```html
<span class="rg-badge rg-badge--review rg-badge--count">2 proposte</span>
```

## Uso e limiti

Usare solo per metadati brevi, non per azioni o frasi. Il testo resta sempre presente: il colore
non basta. Nessuna variante si distingue dalle altre **solo** per colore: `--pending` ha il
pallino vuoto, `--archived` il bordo tratteggiato, `--count` nessun pallino. Il badge resta
sempre su superficie bianca con hairline: niente riempimenti pastello, che appiattirebbero la
gerarchia e romperebbero il contrasto. Palette stagionale ammessa per categorie e stati
secondari; errori e warning usano token semantici stabili. Evitare più di tre badge per riga.

## Struttura

Testo compatto, bordo 1 px, radius pill (radius compatto per category e count).

```html
<span class="rg-badge rg-badge--validated">Validato</span>
<span class="rg-badge rg-badge--estimated">Dato stimato</span>
<span class="rg-badge rg-badge--draft">Bozza</span>
<span class="rg-badge rg-badge--archived">Archiviato</span>
<span class="rg-badge rg-badge--pending">In attesa</span>
<span class="rg-badge rg-badge--parsed">Interpretato</span>
<span class="rg-badge rg-badge--count rg-badge--estimated">3 anomalie</span>
```

Il badge `--count` porta sempre l'unità o il sostantivo accanto al numero: `3 anomalie`, non `3`.


### L'accoppiato (`rg-badge--laminated`, proposta 1.67.0)

Un **accoppiato** è un materiale che nasce da un'accoppiatura in calandra (sigla **ACC**: «ACC
TOPAZIO RAMIE + TELINA»). Scegliendo il materiale di uno stop, «gli accoppiati devono comparire subito
e avere un colore diverso, nella tendina e sul foglio stampato; sul foglio in bianco e nero» (Lorenzo,
07/12).

È una variante di **categoria**, come `--material`, `--thread` e `--operation`: radius compatto,
pallino. A differenza di quelle porta il colore anche su **parola e filetto**, con un fondo chiaro al
12% (lo stesso gesto delle varianti stagionali): le altre categorie hanno il testo nero e si
distinguono solo dal pallino, questa deve saltare all'occhio fra decine di materiali.

- **Il colore è suo**: `--rg-color-laminated`, viola (#6d28d9). Non è l'ambra dell'ambito, nessuno dei
  verdi (gemella, conforme, salvia), non il giallo del cambiato, non uno dei colori delle parti, non il
  powder blue dei fili. Testo e filetto 7,10:1 sul bianco, 5,82:1 sul fondo: AA a 10 px.
- **La parola è sempre «ACC»**, e la scrive chi usa il badge — non un'altra («ACCOPP.», «Accoppiato»):
  la tendina, la tabella e il foglio dicono la stessa sigla. Il `title="Accoppiato"` la scioglie.
- **Mai da solo il colore**: in scala di grigi resta un riquadro con «ACC» dentro.
- **Non è uno stato** e non si riempie: non dice che il materiale va bene o male, dice di che tipo è.

**Lo stesso segno in tre posti, con la stessa classe:**

| Dove | Markup | Come esce |
| --- | --- | --- |
| nella tendina di `rg-lookup` | lo disegna il controller dal campo `segno` della riga: `<span class="rg-lookup__mark rg-badge rg-badge--laminated" title="Accoppiato">ACC</span>`, **primo** pezzo della riga ([lookup](lookup.md#il-segno-di-tipo-proposta-1670)) | viola |
| in una cella di `rg-table`, **prima** del nome | `<td><span class="rg-badge rg-badge--laminated" title="Accoppiato">ACC</span> TOPAZIO RAMIE + TELINA</td>` | viola |
| sul foglio stampato (dentro `rg-worksheet-block` o `rg-part-sheet`), e in **qualunque stampa** | lo stesso `<span>` della tabella | **nero su bianco, filetto nero**, senza pallino, dentro la riga di testo |

**Sul foglio non alza la riga.** Su carta il badge diventa `display: inline` con interlinea 0 e
nessun padding verticale: un elemento inline non cambia l'altezza della riga di testo col suo bordo, e
con interlinea 0 non la spinge nemmeno il font mono di ripiego. Il segno prende la prima riga di testo
della cella, o la divide con la prima parola del nome; la riga della tabella da scrivere a mano ha
posto per due righe di testo.

Misurato in Chrome, stampa A4, con le colonne del foglio del ricamo (Stop, N. ago, Fili, PMI, VEL,
Operazione, **Materiale 12ch**, Tem, Note) e il nome tagliato a 11 lettere come fa la piattaforma:

| Cella Materiale | Riga | Al gradino 2 di [print-fit](print-fit.md) |
| --- | --- | --- |
| TOPAZIO+TEL (senza segno) | 43 px | 35 px |
| [ACC] TOPAZIO+TEL | **43 px** | **35 px** |
| [ACC] CANVAS NERO | **43 px** | **35 px** |
| [ACC] ORGANZA+TER | 59 px | 49 px |

**Limite dichiarato**: un nome che **da solo** va già a capo a metà parola (ORGANZA+TER non sta in
12ch) col segno fa una riga di testo in più. Se capita spesso, la cura è nel nome stampato (vedi sotto,
la sigla doppia), non nel segno.

**Su carta il colore non c'è, per decisione.** Il filetto è un bordo, e i bordi escono da qualunque
stampante senza `print-color-adjust`; il negativo (bianco su nero) avrebbe chiesto
`print-color-adjust` e alla seconda fotocopia si chiude (regole §4, l'ambito). Il segno su carta è un
riquadro nero sottile con «ACC» dentro: lo distinguono la **parola** e la **figura** (un riquadro
piccolo *dentro* la cella, che non è né la cella né la casella vuota della spunta).

```html
<!-- tabella -->
<td><span class="rg-badge rg-badge--laminated" title="Accoppiato">ACC</span> TOPAZIO RAMIE + TELINA</td>
<!-- foglio: lo stesso markup, il DS lo porta a nero su bianco -->
<td><span class="rg-badge rg-badge--laminated" title="Accoppiato">ACC</span> TOPAZIO+TEL</td>
```

Se il nome comincia già con la sigla («ACC TOPAZIO…»), accanto al segno si scrive il nome **senza**
la sigla, altrimenti la cella dice «ACC ACC». Il nome salvato non cambia: è una scelta di
presentazione del prodotto.

### Quando il badge non basta: il timbro d'ambito (1.31.0)

Dire che una fase vale per **tutto il prodotto** e non per una parte non è classificare un record fra
i suoi pari: è dire che quella fase **non è come le altre** della pagina. Un `rg-badge` lì è troppo
timido — 20 px con filetto grigio, in una testa che ha già un numero nero da 32 e un titolo da 28 —
e soprattutto è ciò che il badge per contratto non può fare: riempirsi. Il segno è
[`rg-scope-mark` / `rg-scope-band`](scope.md): campitura piena nel colore d'ambito
(`--rg-color-scope`, ambra dalla 1.32.0, che non è il colore d'avviso), parola in **nero**, contorno
nero, quadro. Il timbro d'ambito e un `rg-badge--warning` non si confondono, ed è la ragione per cui
il badge non si riempie: il primo è una campitura, il secondo un filetto con le parole su bianco.
