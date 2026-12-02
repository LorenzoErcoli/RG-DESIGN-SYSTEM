# Floor runs (i fili a intervalli di stop) — proposta 1.63.0

## Scopo

Sul [tablet di reparto](floor.md), nel ricamo, **gli stop della macchina raggruppati per filo sopra**: una
riga per ogni tratto di stop consecutivi con lo stesso filo («1 – 8 · 689/30 CF MARRONE»). 31 stop diventano
~10 righe. Lorenzo, 01/12: il ricamatore corregge **stop per stop**, quindi:

- **ogni riga si apre** e mostra i suoi stop, uno per sotto-riga («21 · ago 75 · vel. 850»);
- **ogni stop si apre** a sua volta e mostra i suoi valori (Filo sopra, Filo sotto, Tipologia ago, Velocità,
  Punto morto inf., Punti), con «Cambia».

Tutto con `<details>`: niente script. Filetto **nero** del riquadro: si cambia qui.

## Varianti

Nessuna. Due forme della riga, dette dal markup:

| Forma | Cosa c'è dentro il `<details>` |
| --- | --- |
| **tratto di più stop** («1 – 8») | `__stoplist`: una sotto-riga per stop, ognuna un `<details>` che si apre sui valori. |
| **uno stop solo** («23») | Direttamente `__detail`: i valori e «Cambia». Un tocco, non due. |

| Elemento | Cosa porta |
| --- | --- |
| `rg-floor-runs` | Il riquadro, `<section>` col titolo (anche nascosto: «Fili e stop · 31 stop»). |
| `rg-floor-runs__head` | La riga delle colonne, «Stop · Filo sopra», maiuscolo 14 (12 al telefono). `aria-hidden`: le parole stanno già, nascoste, in ogni riga. |
| `rg-floor-runs__list` | L'`<ol>` dei tratti; filetto grigio fra uno e l'altro. |
| `rg-floor-runs__group` | Il `<details>` di un tratto. |
| `rg-floor-runs__row` | **Il `<summary>`**, del tratto o dello stop: tre colonne, stop · filo (o riassunto) · segno + / −. Alto **56** sul tablet, **48** al telefono; tutta la riga si tocca. |
| `rg-floor-runs__stops` | «1 – 8», «23»: mono 20 grassetto (16 al telefono e nelle sotto-righe). Davanti, nascosto, «Stop ». |
| `rg-floor-runs__thread` | Il filo: codice, nome del colore, segno del cambio. Sul tablet su una riga; **al telefono il nome va sotto il codice**. |
| `rg-floor-runs__code` | «689/30 CF», mono 20 (16 al telefono). Davanti, nascosto, «filo sopra ». |
| `rg-floor-runs__color` | «MARRONE», maiuscolo 14 grigio (12 al telefono). **Solo il nome**: nessun quadratino colorato. |
| `rg-floor-runs__mark` | Facoltativo, in fondo a `__thread` o a `__brief`: **«cambiato»**, il segno del [cambiato](changed.md) in piccolo (fondo chiaro, filetto, la parola). Sulla riga del tratto se **uno dei suoi stop** è cambiato dal reparto; sulla sotto-riga dello stop cambiato. |
| `rg-floor-runs__stoplist` | L'`<ol>` degli stop del tratto aperto, su fondo rientrante; il numero rientra di 16, il riassunto resta nella colonna del filo. |
| `rg-floor-runs__stop` | Il `<details>` di uno stop, con `id="stop-22"` (ci torna «Cambia»). |
| `rg-floor-runs__brief` | Il riassunto dello stop nella sotto-riga: «ago 75 · vel. 850», mono 16 (14 al telefono). |
| `rg-floor-runs__detail` | Dentro lo stop (o dentro un tratto di uno stop solo): la griglia dei valori e «Cambia», su fondo rientrante. |
| `rg-floor-runs__values` | Il `<dl>` dei valori: **tre colonne** sul tablet, **due** al telefono. |
| `rg-floor-runs__value` | Un valore, riquadretto bianco: `<div>` con `<dt>` sopra e `<dd>` sotto. Cambiato: `rg-changed` e «era …». |
| `rg-floor-runs__label` | Il `<dt>`: «Velocità», 14 grigio (12 al telefono). Sopra il numero: qui i valori sono sei e piccoli, si cercano per nome. |
| `rg-floor-runs__number` | Il `<dd>`: mono 20 grassetto (16 al telefono). |
| `rg-floor-runs__unit` | Dentro il numero: «p/min», mono 14 grigio. |
| `rg-floor-runs__change` | Su un `rg-button rg-button--secondary`: «Cambia», in fondo a destra, alto 56 (44 al telefono). |

## Uso e limiti

- **Aperto o chiuso lo decide la pagina** (attributo `open`); il DS non chiude niente da solo. Di norma tutto
  chiuso; in modifica (`?cambia=stop-22`) la pagina apre il tratto e lo stop e porta lì la pagina con
  `#stop-22`. Un tratto con un cambio **resta chiuso**: «cambiato» nella riga basta a trovarlo.
- **In modifica**: dentro `__detail` la pagina mette una [`rg-floor-card--editing`](floor-card.md) **al posto**
  della griglia e del «Cambia» (il DS le stringe il padding: 12, 8 al telefono). I campi: `rg-input` per i fili,
  `rg-select` per la tipologia d'ago, `rg-field-with-unit` per la velocità. «Annulla» torna a `#stop-22`.
- **Il colore del filo è solo il nome.** La tinta non l'abbiamo: un quadratino inventato direbbe un colore che
  nessuno ha misurato (regole §10, «mai riconoscimento solo cromatico»; qui nemmeno il campione).
- **Il riassunto dello stop** (`__brief`) dice i due valori che cambiano più spesso da uno stop all'altro: ago e
  velocità. Lo scrive l'app; se un valore è cambiato, mostra quello nuovo.
- **«cambiato» non è un pallino giallo**: il solo giallo pieno del DS resta quello di
  [rg-change-notice](change-notice.md). Qui il segno è lo stesso del valore cambiato, in piccolo, con la parola.
- **Il lettore di schermo** legge il `<summary>` come un bottone: «Stop 1 – 8, filo sopra 689/30 CF, MARRONE,
  compresso». Per questo le due parole nascoste dentro le celle: la riga delle colonne è `aria-hidden`.
- **Al telefono** le colonne vanno a capo: il nome del colore sotto il codice, i valori in due colonne; nessuna
  riga sotto 48. Misurato con `examples/rg-floor-ricamo.html` (31 stop, 10 righe, aperti il tratto 21 – 22 e lo
  stop 22): il riquadro è alto 847 px a 375, 975 a 820 e a 1180 (colonna di destra, 646); tutto chiuso, 10 righe
  sono ~610 px sul tablet e ~515 al telefono.
- **Non è una tabella**: una riga che si apre non può stare in un `<table>`. Le colonne si allineano perché la
  prima ha una larghezza fissa (96 px, 72 al telefono); un tratto con numeri a tre cifre («100 – 120») va a capo
  dentro la sua cella invece di uscirne.

## Struttura

Un tratto di più stop, aperto, con lo stop 22 aperto e la velocità cambiata:

```html
<section class="rg-floor-runs" aria-labelledby="fili-titolo">
  <h2 class="rg-u-visually-hidden" id="fili-titolo">Fili e stop · 31 stop</h2>
  <p class="rg-floor-runs__head" aria-hidden="true"><span>Stop</span><span>Filo sopra</span></p>
  <ol class="rg-floor-runs__list">
    <li>
      <details class="rg-floor-runs__group" open>
        <summary class="rg-floor-runs__row"><span class="rg-floor-runs__stops"><span class="rg-u-visually-hidden">Stop </span>21 – 22</span><span class="rg-floor-runs__thread"><span class="rg-floor-runs__code"><span class="rg-u-visually-hidden">filo sopra </span>689/30 CF</span><span class="rg-floor-runs__color">MARRONE</span><span class="rg-floor-runs__mark">cambiato</span></span></summary>
        <ol class="rg-floor-runs__stoplist">
          <li>
            <details class="rg-floor-runs__stop" id="stop-22" open>
              <summary class="rg-floor-runs__row"><span class="rg-floor-runs__stops" id="stop-22-n"><span class="rg-u-visually-hidden">Stop </span>22</span><span class="rg-floor-runs__brief">ago 70 · vel. 750<span class="rg-floor-runs__mark">cambiato</span></span></summary>
              <div class="rg-floor-runs__detail">
                <dl class="rg-floor-runs__values">
                  <div class="rg-floor-runs__value"><dt class="rg-floor-runs__label">Filo sopra</dt><dd class="rg-floor-runs__number">689/30 CF</dd></div>
                  <div class="rg-floor-runs__value"><dt class="rg-floor-runs__label">Filo sotto</dt><dd class="rg-floor-runs__number"><span aria-hidden="true">—</span><span class="rg-u-visually-hidden">vuoto</span></dd></div>
                  <div class="rg-floor-runs__value"><dt class="rg-floor-runs__label">Tipologia ago</dt><dd class="rg-floor-runs__number">70</dd></div>
                  <div class="rg-floor-runs__value rg-changed"><dt class="rg-floor-runs__label">Velocità</dt><dd class="rg-floor-runs__number">750<span class="rg-floor-runs__unit">p/min</span></dd><dd class="rg-changed__was">era <del>850</del></dd></div>
                  <div class="rg-floor-runs__value"><dt class="rg-floor-runs__label">Punto morto inf.</dt><dd class="rg-floor-runs__number">2,1</dd></div>
                  <div class="rg-floor-runs__value"><dt class="rg-floor-runs__label">Punti</dt><dd class="rg-floor-runs__number">21.296</dd></div>
                </dl>
                <a class="rg-button rg-button--secondary rg-floor-runs__change" href="?cambia=stop-22#stop-22" aria-describedby="stop-22-n">Cambia</a>
              </div>
            </details>
          </li>
          <!-- lo stop 21 … -->
        </ol>
      </details>
    </li>
  </ol>
</section>
```

Un tratto di uno stop solo (si apre direttamente sui valori):

```html
<li>
  <details class="rg-floor-runs__group" id="stop-23">
    <summary class="rg-floor-runs__row"><span class="rg-floor-runs__stops" id="stop-23-n"><span class="rg-u-visually-hidden">Stop </span>23</span><span class="rg-floor-runs__thread"><span class="rg-floor-runs__code"><span class="rg-u-visually-hidden">filo sopra </span>650/30 CF</span><span class="rg-floor-runs__color">NERO</span></span></summary>
    <div class="rg-floor-runs__detail">
      <dl class="rg-floor-runs__values">…i sei valori…</dl>
      <a class="rg-button rg-button--secondary rg-floor-runs__change" href="?cambia=stop-23#stop-23" aria-describedby="stop-23-n">Cambia</a>
    </div>
  </details>
</li>
```

Lo stop in modifica:

```html
<details class="rg-floor-runs__stop" id="stop-22" open>
  <summary class="rg-floor-runs__row">…come sopra…</summary>
  <div class="rg-floor-runs__detail">
    <section class="rg-floor-card rg-floor-card--editing" aria-labelledby="stop-22-n">
      <form class="rg-floor-card__form" method="post" action="/reparto/fasi/88/stop/22">
        <div class="rg-floor-card__fields">
          <div class="rg-field"><label class="rg-field__label" for="s22-sopra">filo sopra</label><input class="rg-input" id="s22-sopra" name="filo_sopra" value="689/30 CF"></div>
          <div class="rg-field"><label class="rg-field__label" for="s22-ago">tipologia ago</label><select class="rg-select" id="s22-ago" name="ago"><option selected>70</option><option>75</option><option>90</option></select></div>
          <div class="rg-field"><label class="rg-field__label" for="s22-vel">velocità</label><div class="rg-field-with-unit"><input class="rg-input rg-input--numeric" id="s22-vel" name="velocita" inputmode="decimal" value="750"><span>p/min</span></div></div>
          <!-- filo sotto, punto morto inf., punti … -->
        </div>
        <div class="rg-floor-card__actions">
          <a class="rg-button rg-button--secondary" href="?#stop-22">Annulla</a>
          <button class="rg-button rg-button--primary" type="submit">Salva</button>
        </div>
      </form>
    </section>
  </div>
</details>
```

La pagina intera: `examples/rg-floor-ricamo.html` (`?stato=cambia` per lo stop in modifica).
