# Css & Bootstrap 
  <p align="center">
    <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white"  height=60/>
    <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white"  height=60/>
  </p>


Questo documento raccoglie una selezione di articoli tecnici originariamente pubblicati nel blog personale [alnao.it](https://www.alnao.it), sono qui proposti in formato Markdown per renderli facilmente consultabili. Tutti i codici sorgente e le informazioni presenti in questo repository sono frutto di un attento e paziente lavoro di sviluppo da parte di [AlNao](https://www.alnao.it), che si è impegnato a verificarne la correttezza nella massima misura possibile.


## Indice
- [Css3](#Introduzione-a-Css3)
  - [Cos'è CSS e come si usa](#Cosè-CSS-e-come-si-usa)
  - [Cosa è il Responsive web design](#Il-Responsive-web-design)
  - [Come gestire dispositivi mobili con Media queries e viewport](#Come-gestire-dispositivi-mobili-con-Media-queries-e-viewport)
  - [Come creare una pagina responsive](#Come-creare-una-pagina-responsive)
  - [Come gestire il layout con il box modeling](#Come-gestire-il-layout-con-il-box-modeling)
  - [Come impaginare con Flexbox](#Come-impaginare-con-Flexbox)
  - [Come impaginare con CSS Grid](#Come-impaginare-con-CSS-Grid)
  - [Come gestire pseudo-classi e pseudo-elementi](#Come-gestire-pseudo-classi-e-pseudo-elementi)
  - [Come gestire il posizionamento con sticky e float](#Come-gestire-il-posizionamento-con-sticky-e-float)
  - [Come gestire le dimensioni e le posizioni degli oggetti](#Come-gestire-le-dimensioni-e-le-posizioni-degli-oggetti)
  - [Come creare Liste e DataList con CSS](#Come-creare-Liste-e-DataList-con-CSS)
  - [Come gestire inserimento di valori in form](#Come-gestire-inserimento-di-valori-in-form)
  - [Come gestire trasformazioni e transizioni con animazioni](#Come-gestire-trasformazioni-e-transizioni-con-animazioni)
  - [Come personalizzare fogli di stile con le variabili](#Come-personalizzare-fogli-di-stile-con-le-variabili)
  - [Le novità del CSS moderno](#Le-novità-del-CSS-moderno)
  - [Come gestire il tema chiaro e scuro](#Come-gestire-il-tema-chiaro-e-scuro)
  - [Come rendere accessibile una pagina](#Come-rendere-accessibile-una-pagina)
- [Tool e librerie](#Tool-e-librerie)
  - [Bootstrap](#Bootstrap) 
    - [Pagina base con Bootstrap](#Pagina-base-con-Bootstrap)
  - [Boxicons](#boxicons)
- [Esempi di Css3](#Esempi-di-css3)
  - [Tooltip](#Tooltip)
  - [Loader](#Loader)
  - [Datepicker](#Datepicker)
  - [Login responsive](#Login-responsive)
  - [Broadcast](#Broadcast)
  - [WebSocket-Chat](#WebSocket-Chat)


# Introduzione a Css3

In questa pagina sono raggruppati tutti gli articoli riguardo a Css3 e Bootstrap. 


Non si tratta di un manuale o di documentazione ma di un elenco di esempi di codice o mini-guide, si rimanda alla documentazione ufficiale di Css3 e la documentazione ufficiale di Bootstrap per maggiori dettagli e approfondimenti.


Per la lettura di questi articoli è necessario avere una base completa di HTML mentre, tranne in qualche raro caso, non è necessario avere basi di programmazione Javascript anche se è indispensabile e inevitabile per la gestione dei casi più complessi.


Lo sviluppo di stili e siti è possibile con qualsiasi editor di testo anche se è consigliato l'uso di ambiente di sviluppo (IDE) come Visual Studio Code di Microsoft o WebStorm di JetBrains, che offrono il completamento automatico delle proprietà CSS e l'anteprima dei colori. Il riferimento più completo e aggiornato per tutte le proprietà CSS è la documentazione [MDN Web Docs](https://developer.mozilla.org/it/docs/Web/CSS) curata da Mozilla, mentre le specifiche ufficiali sono pubblicate dal [W3C](https://www.w3.org/Style/CSS/).


## Cos'è CSS e come si usa

**CSS** (Cascading Style Sheets, cioè *fogli di stile a cascata*) è il linguaggio che definisce l'aspetto grafico delle pagine web: mentre l'HTML descrive la struttura e il contenuto di una pagina (titoli, paragrafi, immagini, tabelle), il CSS descrive come questi elementi devono essere visualizzati (colori, caratteri, dimensioni, posizioni, animazioni). Separare il contenuto dalla presentazione permette di cambiare completamente l'aspetto di un sito modificando un solo file, senza toccare le pagine HTML.

La storia del linguaggio è passata per alcune tappe fondamentali:
- **CSS1** (1996): la prima versione, con le proprietà base per caratteri, colori, margini e allineamenti
- **CSS2** (1998) e **CSS2.1** (2011): introducono il posizionamento degli elementi (`position`), i media types per la stampa e gli schermi, gli pseudo-elementi `:before` e `:after` e la gestione delle tabelle
- **CSS3** (dal 2011 in poi): invece di una singola specifica, il linguaggio viene diviso in **moduli** indipendenti (selettori, colori, sfondi e bordi, media queries, flexbox, grid, animazioni, ecc.), ciascuno con il proprio livello di maturità; tra le novità più importanti ci sono le media queries, gli angoli arrotondati (`border-radius`), le ombre, i gradienti, le trasformazioni, le animazioni, le variabili, il Flexbox e il CSS Grid

Da notare che **non esiste un CSS4**: dopo CSS3 ogni modulo evolve in maniera indipendente con i propri livelli (per esempio *Selectors Level 4* o *Media Queries Level 5*) e il W3C pubblica periodicamente un'istantanea dello stato del linguaggio; per questo motivo oggi si parla semplicemente di "CSS moderno". Tra le funzionalità più recenti, ormai supportate da tutti i browser principali, ci sono le container queries, il selettore `:has()`, il nesting nativo delle regole e i livelli di cascata (`@layer`), descritti nella sezione dedicata al CSS moderno. Per verificare se una funzionalità è supportata dai browser si possono consultare il sito [Can I use](https://caniuse.com/) e l'indicazione **Baseline** presente nelle pagine di MDN, che segnala le funzionalità disponibili in tutti i browser principali.

Una regola CSS è composta da un **selettore**, che indica a quali elementi applicare lo stile, e da un blocco di **dichiarazioni**, ciascuna composta da una proprietà e un valore:
```css
/* selettore { proprietà: valore; } */
h1 {
  color: darkblue;
  font-size: 2rem;
}
.evidenziato { background-color: yellow; }   /* tutti gli elementi con class="evidenziato" */
#menu { margin: 0; }                         /* l'elemento con id="menu" */
nav a { text-decoration: none; }             /* i link contenuti in un elemento nav */
```
Gli stili possono essere inseriti in una pagina in tre modi:
- in un file esterno, collegato nella sezione `head` della pagina con il tag `link`: è il metodo consigliato perché lo stesso file può essere usato da tutte le pagine del sito
  ```html
  <link rel="stylesheet" href="stile.css">
  ```
- nella pagina stessa, all'interno del tag `style`
  ```html
  <style>
    h1 { color: darkblue; }
  </style>
  ```
- direttamente nel singolo elemento con l'attributo `style` (detto stile *inline*), da usare il meno possibile perché mescola contenuto e presentazione
  ```html
  <h1 style="color: darkblue;">Titolo</h1>
  ```

La parola *cascata* nel nome indica il meccanismo con cui il browser decide quale regola applicare quando più regole assegnano valori diversi alla stessa proprietà dello stesso elemento:
- **specificità**: vince la regola con il selettore più specifico, gli stili inline prevalgono sugli id, gli id (`#menu`) sulle classi (`.voce`), le classi sui nomi dei tag (`li`)
- **ordine**: a parità di specificità vince la regola scritta per ultima
- **importanza**: le dichiarazioni con `!important` prevalgono su tutte le altre, da usare solo in casi eccezionali perché rende il codice difficile da gestire
- **ereditarietà**: alcune proprietà, come il colore e il tipo di carattere, vengono ereditate dagli elementi contenuti se non sono definite esplicitamente

Lo strumento più utile per studiare e correggere il CSS sono gli **strumenti per sviluppatori** dei browser (tasto F12 in Chrome, Firefox ed Edge): con il comando "Ispeziona" su un elemento della pagina si vedono tutte le regole applicate, quelle sovrascritte, il box model con margini e padding, ed è possibile modificare i valori in tempo reale per provare le modifiche prima di riportarle nel file. Inoltre la **modalità responsive** (in Chrome con la combinazione di tasti `Ctrl+Shift+M`, in Firefox `Ctrl+Shift+M`) permette di simulare lo schermo di smartphone e tablet di diverse dimensioni, molto utile per provare i breakpoint descritti nei prossimi articoli senza bisogno di un dispositivo fisico.


## Il Responsive web design

Con responsive web design (a volte abbreviato con la sigla RWD) si descrive la tecnologia di sviluppo web per la creazione di siti web in grado di auto-adattarsi al dispositivo con il quale vengono caricati i contenuti del sito, lo scopo finale è quello di avere un unico sito web che si "disegna" a seconda del dispositivo dell'utente senza dover avere versioni diverse a seconda del dispositivo. Basta pensare al grande problema dei dispositivi mobili e alle varie tecnologie esistenti: senza responsive bisognerebbe creare diverse versioni dello stesso codice per smartphone, tablet e computer di ogni dimensione, senza contare altri dispositivi come le smart-television.


Responsive vuole imporre uno standard di sviluppo basato interamente su HTML5 e CSS, senza bisogno di Javascript per la gestione del layout, il vantaggio di questo standard è che, ad oggi, tutti i browser sono compatibili con questi standard e ormai è diventato uno standard universalmente usato.


La filosofia base di responsive è quella di usare stili diversi a seconda del dispositivo, quindi il browser caricherà CSS diversi a seconda delle caratteristiche che esso ottiene dalla finestra del programma in esecuzione (o dalla app), questa filosofia obbliga il programmatore ad ideare una griglia formata a blocchi che si spostano e si posizionano a seconda dello spazio a disposizione nel monitor (o schermo) dell'utente: ovviamente un pc ha uno schermo più largo dove ci stanno più blocchi rispetto ad un cellulare dove a fatica viene visualizzato un blocco solo, in tutto questo ovviamente testi, immagini e qualsiasi altro componente devono essere necessariamente flessibili e non avere una larghezza fissa. Tipicamente le soglie usate sono 576 pixel, 768 pixel, 992 pixel e 1200 pixel per distinguere rispettivamente cellulari, tablet, schermi piccoli (come i notebook) e schermi grandi: sono le stesse soglie usate dalla libreria Bootstrap, che nella versione 5 aggiunge anche la soglia di 1400 pixel per gli schermi molto grandi. Oggi è consigliato l'approccio **mobile first**: si scrivono prima gli stili per gli schermi piccoli e poi, con le media queries `min-width`, si aggiungono le modifiche per gli schermi più grandi.


Attraverso i CSS si possono studiare vari modi per modificare il posizionamento degli elementi e ordinarli a seconda delle proprie esigenze, questo perché i siti Responsive richiedono che gli elementi siano dimensionati nei fogli di stile tramite percentuali (oppure em) e non con unità assolute come pixel o punti. La complessità della tecnologia Responsive è il trovare il giusto compromesso tra contenuti e esigenze dei dispositivi mobile, perché con Responsive bisogna sempre fare un compromesso tra le possibili grandi dimensioni di un contenuto (come un testo molto lungo, immagini di grandi dimensioni o video) e i dispositivi mobili dove lo spazio a disposizione è limitato e non sempre è possibile visualizzare tutto una sola schermata.


Per realizzare un sito con Responsive ed avere un buon risultato bisogna prima di tutto aver presente quale risultato si vuole ottenere tenendo presente dei limiti e delle caratteristiche delle tecnologie che andremo ad usare, usando HTML e CSS si possono superare i problemi grazie a Responsive e ai breakpoint. Un **breakpoint** (letteralmente *punto di rottura*) è una larghezza dello schermo oltre la quale il layout della pagina cambia: per esempio sotto i 768 pixel i blocchi vengono disposti uno sotto l'altro mentre sopra vengono affiancati, i breakpoint si definiscono con le media queries descritte nel prossimo articolo.


Un semplice esempio di codice con alcuni breakpoint è:
```html
<!DOCTYPE html><html>
  <head>
    <title>www.alnao.it</title>
    <style type="text/css">
    .breakpoint { background: blue;}
    @media screen and (min-width: 480px) {
      .breakpoint { background: green; }
    }
    @media screen and (min-width: 768px) {
      .breakpoint { background: yellow; }
    }
    @media screen and (min-width: 1024px) {
      .breakpoint { background: red; }
    }
    </style>
  </head>
  <body>
    <span>Contenuto precedente</span>
    <div class="breakpoint">Responsive web design e i suoi breakpoint</div>
    <span>Contenuto successivo</span>
  </body>
</html>
```


In questo semplice esempio l'elemento con classe breakpoint cambia colore di sfondo a seconda della larghezza della finestra: blu sotto i 480 pixel, verde da 480 pixel, giallo da 768 pixel e rosso da 1024 pixel; ciascuna di queste larghezze è un breakpoint, definito grazie alle media queries introdotte nel prossimo articolo. Ridimensionando la finestra del browser si vede il colore cambiare in tempo reale.


## Come gestire dispositivi mobili con Media queries e viewport


Il comportamento di tutti i browser è adattare in maniera automatica le dimensioni della area di visualizzazione per posizionare al meglio gli elementi di una pagina web, tuttavia se questo avviene in uno schermo piccolo come quello di smartphone, il testo e le immagini sono talmente piccoli che necessitano di essere ingranditi con il tocco delle dita o azioni simili. Usando una semplice pagina di esempio, il browser di un dispositivo mobile può visualizzare la pagina in due modi differenti: senza indicazioni particolari il browser simula uno schermo largo circa 980 pixel e rimpicciolisce tutta la pagina per farla stare nello schermo (con testi minuscoli e illeggibili), mentre con la configurazione corretta la pagina viene disegnata alla larghezza reale dello schermo e i testi hanno una dimensione leggibile.


Tale comportamento è dovuto alla importante differenza di risoluzione degli schermi, su uno smartphone può arrivare a 320 px mentre su monitor desktop può essere anche più di 2000 px. Nel momento in cui si voglia creare un sito adattivo per tutti i dispositivi bisogna evitare effetti grafici indesiderati e studiare il comportamento del viewport. Tecnicamente si può modificare il comportamento di default, spesso indesiderato, inserendo un tag meta nel codice HTML della pagina:
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
per la gestione del viewport, aggiungendo questo tag alle pagine, i browser dei visitatori non avranno il comportamento indesiderato dello zoom. Maggiori dettagli si possono trovare nella [documentazione di MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Viewport_meta_tag).


Le media queries sono una tecnica introdotta con CSS3 per la gestione dei contenuti se questo è visualizzato da dispositivi con differenti dimensioni, prima di questa tecnica era necessario caricare diversi elementi a seconda della dimensione dello schermo del visitatore. La sintassi base è l'uso della parola chiave @media seguita dall'indicazione di quale proprietà selezionare, all'interno delle parentesi graffe si indicano le classi css che devono essere applicate solo ai visitatori che soddisfano la regola:
```css
@media screen and (min-width: 480px) {
.example { background: green; }
}
@media screen and (min-width: 768px) {
.example { background: yellow; }
}
@media screen and (min-width: 1024px) {
.example { background: red; }
}
```
in questo semplice esempio gli oggetti di classe example avranno sfondo verde nei dispositivi piccoli, giallo nei dispositivi medi e rossi per i dispositivi di grandi dimensioni. E' possibile usare le media queries anche nel tag link per importare o meno css specifici:
```html
<link rel="stylesheet" media="screen and (color)" href="colore.css" />
```


I possibili tipi di media (media types) messi a disposizione da tutti i browser sono:

- all: il CSS si applica a tutti i dispositivi di visualizzazione
- screen: qualsiasi schermo, di computer, tablet, smartphone e televisori
- print: pagina stampata e anteprima di stampa

nelle vecchie versioni della specifica erano previsti anche i tipi projection, speech, braille, embossed, handheld, tty e tv, oggi *deprecati*: i browser li ignorano e le differenze tra i dispositivi si gestiscono con le caratteristiche (media features) descritte di seguito.

Oltre alla larghezza, le media queries permettono di verificare molte altre caratteristiche del dispositivo e delle preferenze dell'utente, le più utili sono:
- `orientation: portrait` oppure `landscape`: orientamento verticale o orizzontale dello schermo
- `prefers-color-scheme: dark` oppure `light`: tema scuro o chiaro scelto dall'utente nelle impostazioni del sistema operativo
- `prefers-reduced-motion: reduce`: l'utente ha chiesto di ridurre le animazioni, per esempio per problemi di vertigini
- `hover: hover` e `pointer: fine`: il dispositivo ha un mouse preciso, mentre con `hover: none` e `pointer: coarse` si riconoscono gli schermi touch

per esempio:
```css
@media (prefers-color-scheme: dark) {
  body { background: #121212; color: #eeeeee; }
}
@media (hover: none) {
  .tooltip .tooltiptext { display: none; } /* su touch non esiste il passaggio del mouse */
}
```
Nelle versioni recenti della specifica (Media Queries Level 4), supportate da tutti i browser moderni, è possibile scrivere le condizioni sulle dimensioni con gli operatori matematici, una sintassi più leggibile della classica `min-width` / `max-width`:
```css
@media (width >= 768px) { ... }                  /* equivale a (min-width: 768px) */
@media (480px <= width < 1024px) { ... }         /* intervallo di larghezze */
```



E' possibile inoltre combinare le condizioni e sommarle anche se è una tecnica poco usata in quanto le media queries, come tutte le proprietà CSS, hanno il principio dell'ereditarietà e della sequenzialità: viene sempre applicata l'ultima caratteristica impostata in ordine di caricamento.
```css
BODY{ 
  background: yellow;
}
@media screen and (min-width: 400px) and (max-width: 1024px) { 
  BODY{ 
   background: red;
  }
}
```


A chi non ha mai usato le media queries si lascia come esempio la possibilità di caricare una pagina con media queries con un browser di un desktop molto largo e poi ridimensionare la finestra, si noterà che le classi cambiano senza il ri-caricamento dell'intera pagina ma le classi sono applicate "run-time". Questa tecnica è usata spesso anche per mostrare e nascondere elementi a seconda della larghezza della pagina, per esempio nei dispositivi piccoli è possibile nascondere un elemento con:
```css
@media only screen and (max-width: 600px) {
  div.example {
    display: none;
  }
}
```
Una guida completa e dettagliata delle Media Queries è disponibile nella [documentazione di MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries/Using_media_queries).


## Come creare una pagina responsive


Usando il Responsive Design con il sistema a Box scegliendo la tecnica delle media-queries, per creare una pagina di esempio a blocchi con il classico schema:
- versione internet: più righe con il primo box largo tutta la pagina, nelle successive righe i blocchi sono affiancati dove possibile
- versione tablet: i blocchi rimangono affiancati
- versione mobile: i blocchi sono uno sotto l'altro senza nessun affiancamento


Un esempio di codice che implementa questa logica con la tecnica storica degli elementi fluttuanti (`float`), usata per anni prima dell'arrivo di Flexbox e Grid e ancora utile per capire il funzionamento di molti siti esistenti:
```html
<!DOCTYPE html>
<html>
 <head>
  <style>
   DIV { box-sizing: border-box;}
   body{ margin:0; padding:0; background-color:lightgreen; }
   .griglia{margin: 0px auto; background-color:lightblue; 
     padding: 25px;}
   .grid{float: left; padding-left: 25px;position: relative;
     width: 100%;}
   .elemento{height:100px; background-color:gold;}
   .riga{margin-left: -25px;}
   @media only screen and (min-width: 480px) and (max-width: 599px) {
    .elem1{width: 100%;}
    .elem2{width: 100%;}
    .elem4{width: 100%;}
   }
   @media only screen and (min-width: 600px) and (max-width: 1024px) {
    .elem1{width: 100%;}
    .elem2{width: 100%;}
    .elem4{width: 50%;}
   }
   @media only screen and (min-width: 1025px) {
    .griglia{width: 1040px;}
    .elem1{width: 100%;}
    .elem2{width: 50%;}
    .elem4{width: 25%;}
   }
   .riga:before, .riga:after{content: " "; display: table;}
   .riga:after, .griglia:after{ clear: both;}
  </style>
 </head>
 <body>
  <div class="griglia">
    <div class="riga">
      <div class="grid elem1">
        <p class="elemento">1 int, 1 tablet, 1 mobile</p>
      </div>
    </div>
    <div class="riga">
      <div class="grid elem2">
        <p class="elemento">1/2 int, 1 tablet, 1 mobile</p>
      </div>
      <div class="grid elem2">
        <p class="elemento">1/2 int, 1 tablet, 1 mobile</p>
      </div>
    </div>
    <div class="riga">
      <div class="grid elem4">
        <p class="elemento">1/4 int, 1/2 tablet, 1 mobile</p>
      </div>
      <div class="grid elem4">
        <p class="elemento">1/4 int, 1/2 tablet, 1 mobile</p>
      </div>
      <div class="grid elem4">
        <p class="elemento">1/4 int, 1/2 tablet, 1 mobile</p>
      </div>
      <div class="grid elem4">
        <p class="elemento">1/4 int, 1/2 tablet, 1 mobile</p>
      </div>
    </div>
    <div class="riga"> <div class="grid elem1">footer</div></div>
  </div>
 </body>
</html>
```
In questo esempio non è stato usato il tag <TABLE>, che è pensato per i dati tabellari e non per l'impaginazione e che difficilmente si adatta con le media-queries, quindi sono usati dei tag <DIV> ai quali è stata impostata una caratteristica molto importante:
```css
DIV { box-sizing: border-box;}
```
per poi poter usare le percentuali sulle larghezze: di default la larghezza (width) di un elemento HTML (non solo i tag DIV) indica solo l'area del contenuto, mentre il padding e il bordo vengono sommati a parte; con questa proprietà il padding e il bordo vengono compresi nella larghezza e nell'altezza definite nei CSS e si evitano sorprese: per esempio con due elementi al 50% e un po' di bordo, senza questa proprietà il secondo elemento andrebbe a capo in quanto il bordo del primo elemento porterebbe la larghezza oltre il 50% e non ci sarebbe abbastanza spazio. Da notare che i margini (margin) restano sempre esterni e non vengono mai compresi nella larghezza, per maggiori dettagli si rimanda alla [documentazione di MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/box-sizing). Molti progetti moderni applicano questa proprietà a tutti gli elementi della pagina con la regola `*, *::before, *::after { box-sizing: border-box; }`.


Successivamente sono stati impostati margini del BODY per evitare di perdere spazio:
```css
BODY{ margin:0; padding:0; background-color:lightgreen; }
```
La classe griglia vuole essere solo un contenitore di righe, in poche parole sarebbe il <table> della nostra struttura, non sarebbe necessario ma è sempre buona norma mettere un div contenitore per poter aggiungere impostazioni che, altrimenti, sarebbero complicate da mettere nei vari elementi della struttura, in questo esempio abbiamo definito un colore e un padding, la larghezza non è indispensabile perché se non specificata il tag DIV si "prende" tutto lo spazio che trova. La classe riga è la definizione delle caratteristiche "orizzontali" del gruppo di elementi, si può pensare come un <TR> ma con una caratteristica diversa: questo non contiene un numero fisso di elementi. La classe grid è la più interessante dell'esempio perché definisce che ogni elemento della griglia è fluttuante e indica che la posizione deve essere relativa (di solito è il default ma meglio ridefinirlo per evitare brutte sorprese), questo è semplicemente il contenuto di ogni elemento della griglia e in questo esempio abbiamo definito un aspetto grafico: altezza e colore per poter identificare ogni box, da non confondere il contenuto con l'elemento fluttuante: sempre meglio fare due tag per evitare conflitti tra le proprietà e i tag.


Le successive classi sono definite con le media queries e cioè pezzi di css condizionati ad alcune caratteristiche, in questo caso ci sono definiti tre blocchi dove sono definite le stesse classi ma con valori percentuali diversi, il primo per il mobile (minimo 480 e massimo 599), il secondo per tablet (minimo 600 massimo 1024) e il terzo per i browser internet (con monitor con più di 1024 pixel):
```css
@media only screen and (min-width: 480px) and (max-width: 599px) {
...
}
@media only screen and (min-width: 600px) and (max-width: 1024px) {
...
}
@media only screen and (min-width: 1025px) {
.griglia{width: 1040px;}
...
}
```


Le ultime due righe dello stile sono le più complicate da spiegare e un occhio esperto potrebbe essere infastidito, perché sono la definizione di due condizioni sulle righe, indispensabili per evitare i problemi con gli elementi fluttuanti, la prima riga aggiunge prima e dopo un elemento di classe riga uno spazio e indica che i figli di elemento devono essere disposti a tabella, per maggiori dettagli vi consiglio di studiare la [documentazione di MDN](https://developer.mozilla.org/en-US/docs/Glossary/Clearfix):
```css
.riga:before, .riga:after{content: " "; display: table;}
.riga:after, .griglia:after{ clear: both;}
```
La seconda classe invece è fondamentale, perché impone che alla fine di ogni riga (e alla fine della griglia) non ci siano altri elementi fluttuanti, con il valore both si indica al browser che non ci deve essere altro a sinistra e a destra dell'elemento quindi il browser sarà costretto a posizionare gli elementi successivi sotto; questa tecnica, detta *clearfix*, è stata per anni indispensabile per chi voleva sviluppare uno stile responsivo con gli elementi fluttuanti.


Oggi lo stesso risultato si ottiene in maniera molto più semplice con il **CSS Grid**, descritto nella sezione dedicata, senza elementi fluttuanti, senza clearfix e senza margini negativi: la griglia calcola da sola le colonne e gli spazi tra i blocchi. La stessa pagina dell'esempio precedente può essere scritta con:
```html
<!DOCTYPE html>
<html>
 <head>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
   *, *::before, *::after { box-sizing: border-box; }
   body { margin: 0; background-color: lightgreen; }
   .griglia {
     max-width: 1040px;
     margin: 0 auto;
     padding: 25px;
     background-color: lightblue;
     display: grid;
     grid-template-columns: repeat(4, 1fr); /* 4 colonne di uguale larghezza */
     gap: 25px;                             /* spazio tra righe e colonne */
   }
   .elemento { height: 100px; margin: 0; background-color: gold; }
   .elem1 { grid-column: span 4; }          /* occupa 4 colonne */
   .elem2 { grid-column: span 2; }          /* occupa 2 colonne */
   .elem4 { grid-column: span 1; }          /* occupa 1 colonna */
   @media (width < 1025px) {                /* tablet: 2 colonne */
     .griglia { grid-template-columns: repeat(2, 1fr); }
     .elem1, .elem2 { grid-column: span 2; }
   }
   @media (width < 600px) {                 /* mobile: 1 colonna */
     .griglia { grid-template-columns: 1fr; }
     .elem1, .elem2, .elem4 { grid-column: span 1; }
   }
  </style>
 </head>
 <body>
  <div class="griglia">
    <p class="elemento elem1">1 int, 1 tablet, 1 mobile</p>
    <p class="elemento elem2">1/2 int, 1 tablet, 1 mobile</p>
    <p class="elemento elem2">1/2 int, 1 tablet, 1 mobile</p>
    <p class="elemento elem4">1/4 int, 1/2 tablet, 1 mobile</p>
    <p class="elemento elem4">1/4 int, 1/2 tablet, 1 mobile</p>
    <p class="elemento elem4">1/4 int, 1/2 tablet, 1 mobile</p>
    <p class="elemento elem4">1/4 int, 1/2 tablet, 1 mobile</p>
    <p class="elemento elem1">footer</p>
  </div>
 </body>
</html>
```
da notare che non servono più i div per le righe: è la griglia stessa che va a capo quando le colonne di una riga sono esaurite.


## Come gestire il layout con il box modeling


In fase di studio del layout di un sito bisogna considerare la struttura a blocchi dei siti responsive: non è possibile incastrare le componenti senza allineamenti e bisogna evitare di creare strutture a tetris, cioè blocchi di dimensioni diverse incastrati tra loro in modo irregolare, che potrebbero anche essere impossibili con tecnologie HTML e non possono essere facilmente adattate ai dispositivi mobili.


Durante lo studio e la progettazione di un sito responsive bisogna sempre tenere conto che gli oggetti dovranno essere visualizzati anche sui dispositivi mobili come gli smartphone e su monitor molto grandi quindi nel disegno di un sito non si può pensare di inserire un oggetto statico ma bisogna sempre pensare alla sua rappresentazione grafica sui diversi dispositivi, allo stesso tempo bisogna cercare di non limitare troppo il “canale” internet, trovare un compromesso è possibile usando il box-modeling e lo studio degli elementi flessibili, in questo articolo sarà introdotto il primo concetto mentre il secondo è descritto nelle sezioni dedicate a Flexbox e CSS Grid.


Il concetto di box-modeling è uno dei punti più importanti dei fogli di stile CSS e ogni designer deve conoscere molto bene questi concetti: fin dalla prima versione dell'HTML e dei CSS ogni programmatore è sempre afflitto da dove e come posizionare gli oggetti HTML rispetto agli altri, infatti per box-modeling si intende definire le posizioni e le distanze tra i vari oggetti usando le varie proprietà di altezza, larghezza, margine, bordi e padding. Fin dalla versione 2 di CSS si è definito uno standard sui box e non è variata molto nella versione 3: ogni elemento ha un margine, un bordo, un padding, larghezza e altezza che vengono definite con proprietà specifiche:
- le proprietà di larghezza e altezza (width e height) impostano le dimensioni di elementi esclusi padding, margini e bordi che vengono sommati a posteriori. Per rendere CSS più flessibile possibile è possibile modificare l'impostazione della somma delle larghezze usando la proprietà box-sizing che può assumere due valori:
  - content-box: il valore di larghezza fa riferimento all'area del contenuto (valore di default)
  - border-box: il valore di larghezza fa riferimento al box nella sua interezza, comprendendo anche il padding e il bordo (ma non il margine, che resta sempre esterno).


Quindi, per esempio:
```css
#divProva{
  width:100px; 
  padding:2px; 
  border: 1px solid black; 
  box-sizing:border-box;
}
```
la larghezza di 100 pixel comprende anche bordi e padding.


Una delle proprietà più interessanti fin dalla prima versione di CSS è la proprietà `display` che gestisce la grande differenza che di default si trova tra i tag DIV e SPAN: il tag SPAN infatti ha come valore di default `display: inline` mentre per il tag DIV (e molti altri) il valore di default è `display: block`. Semplificando i comportamenti della proprietà: un elemento SPAN (o qualsiasi elemento con `display: inline`) si prende meno spazio possibile e si posiziona sulla stessa riga del testo che lo circonda, mentre un elemento DIV (o qualsiasi elemento con `display: block`) si prende tutto lo spazio disponibile sulla riga, a meno che non sia indicata una larghezza con la proprietà width, e va sempre a capo.


Un semplice esempio del diverso comportamento tra queste proprietà e tra i tag DIV vs SPAN:
```html
<span style="background-color:red;">primo span</span>
<span style="background-color:blue;color:white;">secondo span</span>
```
mentre usando il tag DIV (o il tag P) il risultato è:
```html
<div style="background-color:red;">primo div</div>
<div style="background-color:blue;color:white;">secondo div</div>
```


Il valore inline ha un grande difetto: non interpreta le proprietà larghezza (width) e altezza (height) ma le assegna in base al contenuto dell'oggetto: se abbiamo un link il cui contenuto occupa 100px in larghezza, anche impostando una larghezza maggiore, lo spazio occupato dall'elemento con inline sarà sempre di 100 pixel, questo problema può risultare scomodo negli elementi grafici dove le aree visibili o cliccabili sono maggiori di quella effettivamente occupata dal testo ma può invece essere sfruttata per evitare che certi tag aumentino le dimensioni senza controllo.


Gli elementi di tipo blocco hanno sempre la proprietà display con valore block. Sono, ad esempio, i paragrafi e tutti i tag di heading (h1, h2, h3, …), questi elementi assumono le dimensioni impostate nel CSS se specificate e, salvo utilizzo della proprietà float, non accettano altri oggetti sulla stessa riga prendendo tutto lo spazio a disposizione. Esiste anche un valore intermedio, `display: inline-block`, con il quale l'elemento si posiziona sulla riga come un elemento inline ma accetta larghezza, altezza, margini e padding come un elemento block: è molto usato per bottoni, icone e voci di menu affiancate. Per affiancare più blocchi in passato si usavano gli elementi fluttuanti (`float`), mentre oggi si usano i valori `display: flex` e `display: grid`, descritti nelle sezioni dedicate a Flexbox e CSS Grid.


Con le proprietà flexbox sono state introdotte alcune nuove caratteristiche per creare strutture di layout non lineari come previsto normalmente da CSS, senza le quali al programmatore rimaneva solo l'uso della proprietà float. Questa è stata pensata per rendere semplice la gestione di elementi interni ad un elemento contenitore e per risolvere le varie problematiche legate alla centratura degli elementi rispetto agli assi verticali e orizzontali. Per usare queste proprietà bisogna tenere conto di due aspetti costruttivi:
- un elemento contenitore che contiene gli elementi flessibili indicato con la proprietà ```display:flex```
- gli elementi flessibili dove non bisogna dedicare nessuna proprietà specifica.
- All'elemento padre si deve poi aggiungere la proprietà addizionale per indicare l'allineamento verticale con la proprietà ```align-items: center;```
- Agli elementi figli è possibile poi aggiungere delle caratteristiche ulteriore: modificare l'allineamento dello specifico elemento con la proprietà ```align-self``` e modificare l'ordine di visualizzazione con la proprietà ```order```


Un esempio pratico è:
```html
<div style="display:flex;align-items: center;">
  <div style="background-color:red;">rosso</div>
  <div style="background-color:yellow;">giallo<br /> a capo</div>
  <div style="background-color:green;text-align:center;">verde</div>
  <div style="background-color:gold;order:-2;">oro con ordine</div>
  <div style="background-color:lightblue;align-self:flex-start;">azzurro</div>
</div>
```


## Come impaginare con Flexbox

Il **Flexbox** (Flexible Box Layout) è il sistema di impaginazione pensato per disporre gli elementi lungo **una sola direzione**, in riga oppure in colonna: è la scelta ideale per barre di navigazione, gruppi di bottoni, card affiancate e per centrare un elemento sia in orizzontale sia in verticale, operazione che prima richiedeva trucchi complicati. Il sistema si basa su un elemento contenitore con la proprietà `display: flex` e sui suoi figli diretti, che diventano automaticamente elementi flessibili.

Le principali proprietà del contenitore sono:
- `flex-direction`: la direzione dell'asse principale, `row` (in riga, il valore di default) oppure `column` (in colonna)
- `justify-content`: l'allineamento degli elementi lungo l'asse principale, con i valori `flex-start`, `center`, `flex-end`, `space-between` (spazio uguale tra gli elementi), `space-around` e `space-evenly`
- `align-items`: l'allineamento degli elementi lungo l'asse perpendicolare, con i valori `stretch` (il default, gli elementi si allungano), `flex-start`, `center`, `flex-end` e `baseline`
- `flex-wrap`: con il valore `wrap` gli elementi che non ci stanno vanno a capo su una nuova riga invece di restringersi
- `gap`: lo spazio tra gli elementi, senza bisogno di usare i margini

Le principali proprietà degli elementi figli sono:
- `flex-grow`: quanto l'elemento può allargarsi per occupare lo spazio libero (0 = non si allarga)
- `flex-shrink`: quanto l'elemento può restringersi se lo spazio non basta
- `flex-basis`: la dimensione di partenza dell'elemento prima di allargarsi o restringersi
- `flex`: forma abbreviata delle tre precedenti, per esempio `flex: 1` indica che tutti gli elementi si dividono lo spazio in parti uguali
- `align-self` e `order`: l'allineamento e l'ordine di visualizzazione del singolo elemento

Un esempio pratico è una barra di navigazione con il logo a sinistra e i link a destra, che su schermi piccoli dispone i link in colonna:
```html
<style>
  .barra {
    display: flex;
    justify-content: space-between;  /* logo a sinistra, menu a destra */
    align-items: center;             /* centrati in verticale */
    gap: 1rem;
    padding: 0.5rem 1rem;
    background: #2F4858;
    color: white;
  }
  .barra ul {
    display: flex;
    gap: 1rem;
    margin: 0;
    padding: 0;
    list-style: none;
  }
  .barra a { color: white; text-decoration: none; }
  @media (width < 600px) {
    .barra, .barra ul { flex-direction: column; }
  }
</style>
<nav class="barra">
  <strong>AlNao</strong>
  <ul>
    <li><a href="#">Home</a></li>
    <li><a href="#">Articoli</a></li>
    <li><a href="#">Contatti</a></li>
  </ul>
</nav>
```
mentre per centrare un elemento al centro della pagina bastano tre proprietà:
```css
.centrato {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}
```
Si rimanda alla [documentazione di MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Flexbox) per tutti i dettagli.


## Come impaginare con CSS Grid

Il **CSS Grid** (Grid Layout) è il sistema di impaginazione pensato per disporre gli elementi in **due direzioni** contemporaneamente, cioè in righe e colonne: mentre Flexbox è ideale per allineare gli elementi di un singolo componente, Grid è lo strumento giusto per definire la struttura complessiva di una pagina o di una galleria di elementi. È supportato da tutti i browser dal 2017 e ha reso inutili le vecchie tecniche basate su tabelle ed elementi fluttuanti.

Il sistema si basa su un contenitore con la proprietà `display: grid` nel quale si definiscono le colonne e le righe:
- `grid-template-columns` e `grid-template-rows`: la dimensione di ogni colonna e di ogni riga, con qualsiasi unità di misura e con la nuova unità `fr` (*fraction*), che indica una parte dello spazio disponibile; per esempio `1fr 2fr` crea due colonne di cui la seconda è larga il doppio della prima
- `repeat()`: ripete una dimensione, per esempio `repeat(3, 1fr)` crea tre colonne uguali
- `minmax()`: indica una dimensione minima e massima, per esempio `minmax(200px, 1fr)`
- `gap`: lo spazio tra righe e colonne
- `grid-column` e `grid-row`: nei figli, indicano su quante colonne o righe si estende l'elemento, per esempio `grid-column: span 2`

La combinazione più famosa è la griglia responsive **senza media queries**, nella quale il browser calcola da solo quante colonne di almeno 200 pixel possono stare nello spazio disponibile:
```css
.galleria {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem;
}
```
con questa sola regola le card di una galleria si dispongono su quattro colonne su un monitor, due su un tablet e una sola su uno smartphone.

Per le strutture di pagina è molto comoda la proprietà `grid-template-areas`, che permette di "disegnare" il layout assegnando un nome ad ogni zona e di ridisegnarlo facilmente con le media queries:
```html
<style>
  .pagina {
    display: grid;
    grid-template-columns: 200px 1fr;
    grid-template-rows: auto 1fr auto;
    grid-template-areas:
      "header header"
      "menu   contenuto"
      "footer footer";
    min-height: 100vh;
    gap: 1rem;
  }
  header { grid-area: header; background: lightblue; }
  nav    { grid-area: menu; background: lightgreen; }
  main   { grid-area: contenuto; background: lightyellow; }
  footer { grid-area: footer; background: lightgray; }
  @media (width < 768px) {
    .pagina {
      grid-template-columns: 1fr;
      grid-template-areas: "header" "menu" "contenuto" "footer";
    }
  }
</style>
<div class="pagina">
  <header>Intestazione</header>
  <nav>Menu</nav>
  <main>Contenuto principale</main>
  <footer>Footer</footer>
</div>
```
Si rimanda alla [documentazione di MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Grids) per tutti i dettagli, mentre il sito [CSS-Tricks](https://css-tricks.com/snippets/css/complete-guide-grid/) mette a disposizione una guida illustrata molto chiara sia per Grid sia per Flexbox.


## Come gestire pseudo classi e pseudo elementi


Le classi CSS vengono assegnate in maniera fissa agli elementi di una pagina, mentre le pseudo-classi permettono di modificare l'aspetto di un elemento a seconda del suo stato o della sua posizione nella pagina, la sintassi prevede di indicare dopo il selettore, con i due-punti, il nome della pseudo-classe. Uno dei semplici utilizzi di questa tecnica è il cambiare colore di un link quando il mouse passa sopra, questo comportamento può essere regolato con l'uso della pseudo-classe "hover"
```css
a { color: blue; }
a:hover { color: #FF00FF; }
```
L'elenco completo di tutte le pseudo-classi è disponibile nella [documentazione di MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Pseudo-classes) ma bisogna ricordare che non tutte le pseudo-classi sono disponibili in tutti i browser.


I più comuni e più usati sono:

- ```:empty``` usato per modificare l'aspetto di elementi vuoti
- ```:focus :disabled :enabled :checked :invalid :read-only``` usati per determinare lo stato di un input e modificarne l'aspetto e il comportamento
- ```:focus-visible``` come `:focus` ma attivo solo quando l'elemento è selezionato con la tastiera e non con il click del mouse, ideale per mostrare il bordo di selezione solo a chi naviga con la tastiera
- ```:focus-within``` attivo su un elemento quando uno qualsiasi dei suoi figli ha il focus, per esempio per evidenziare un intero form mentre l'utente compila un campo
- ```:first-child :last-child :last-of-type``` usato per modificare l'aspetto del primo o dell'ultimo figlio di un elemento
- ```:is() :where() :not()``` usati per modificare l'aspetto di elementi con caratteristiche specifiche condizionali (`:where()` funziona come `:is()` ma ha specificità zero, quindi è facile da sovrascrivere)
- ```:has()``` seleziona un elemento in base ai suoi figli o agli elementi che lo seguono, descritto nella sezione dedicata al CSS moderno
- ```:nth-child() :nth-last-child() :nth-last-of-type() :nth-of-type()``` usato per modificare l'aspetto degli elementi di un gruppo
- ```:only-child``` usato per modificare l'aspetto di un oggetto se unico figlio del suo contenitore
- ```:root``` usato per modificare l'aspetto dell'oggetto principale, spesso usato per identificare il tag HTML radice di un documento


In particolare il gruppo dei nth è usato per gestire i gruppi di figli come righe di una tabella, elementi di una lista o semplici elementi dentro ad un altro elemento, un uso semplice è selezionare gli elementi in base alla posizione, per esempio volendo colorare il quarto elemento:
```css
tr:nth-child(4) td {background-color: red}
```
questa tecnica è usata per distinguere poi elementi alla posizione pari da quelli alla posizione dispari, con due sintassi equivalenti:
```css
/* righe pari: le due regole sono equivalenti */
tr:nth-child(even) { background-color: #eeeeee; }
tr:nth-child(2n)   { background-color: #eeeeee; }
/* righe dispari: le due regole sono equivalenti */
tr:nth-child(odd)  { background-color: white; }
tr:nth-child(2n+1) { background-color: white; }
```
Ed è possibile selezionare un elemento partendo dal fondo , per esempio per colorare di giallo il penultimo elemento di un gruppo
```css
tr:nth-last-child(2) td { background-color: yellow}
```


La pseudo-classe target consente di selezionare un elemento della pagina che corrisponde ad un indirizzo: data una pagina con delle ancore al proprio interno, la pseudo-classe E:target ci consente di assegnare uno stile all'elemento di destinazione nel momento in cui è selezionato. Un esempio per comprenderne il funzionamento partendo dal codice dove al click di un link viene evidenziato in rosso il blocco sottostante:
```html
<style>
  div:target {color:Red;}
</style>
<ul>
  <li><a href="#div1">Div1</a></li>
  <li><a href="#div2">Div2</a></li>
  <li><a href="#div3">Div3</a></li>
  <li><a href="#div4">Div4</a></li>
</ul>
<div id="div1"><p>Testo1 ....</p></div>
<div id="div2"><p>Testo2 ...</p></div>
<div id="div3"><p>Testo3...</p></div>
<div id="div4"><p>Testo4 .... </p></div>
```


Con le pseudo-classi logiche è possibile creare delle mini-condizioni con gli operatori is e not, per esempio è possibile usare not in combinazione con altri pseudo-classi, per esempio:
```css
input:not(:disabled){color: black;}
```
per modificare l'aspetto di elemento che non hanno determinate caratteristiche. Ma è possibile usare la stessa tecnica per creare logiche sulle classi, cioè selezionare elementi che non hanno determinate classi:
```css
div{color:white;}
div:not(.white) {color: black}
```


Gli pseudo-elementi sono un'altra tecnica che prevede l'uso di parole chiave per modificare l'aspetto di parti di un elemento, rispetto alle pseudo classi che modificano tutto l'elemento, da CSS3 gli pseudo-elementi si differenziano dalle pseudo-classi perché si usano due caratteri di due punti :: invece che uno solo (per mantenere la retro-compatibilità con il codice esistente, i browser accettano anche la vecchia sintassi con un solo carattere per `:before`, `:after`, `:first-letter` e `:first-line`), i più comuni sono:
```css
::before        /* contenuto inserito all'inizio dell'elemento */
::after         /* contenuto inserito alla fine dell'elemento */
::first-letter  /* la prima lettera del testo */
::first-line    /* la prima riga del testo */
::marker        /* il pallino o il numero degli elementi di una lista */
::placeholder   /* il testo di suggerimento dei campi input */
::selection     /* il testo selezionato dall'utente */
```
Gli pseudo-elementi sono supportati da tutti i principali browser. I primi due permettono di creare elementi all'inizio o alla fine del contenuto di un elemento, per esempio:
```css
#element::before {
  content: "";
  display: block;
  width: 100px;
  height: 100px;
}
```
```html
<div id="element">ciao</div>
```
Questo semplice esempio, all'interno del div e prima del testo "ciao", aggiunge un elemento vuoto ma di larghezza e altezza come indicato nella classe, bisogna però sempre ricordarsi di mettere la proprietà content anche se vuota in quanto omettendola il browser non crea nessun elemento. Inoltre bisogna sempre ricordare che l'elemento inserito con questa tecnica è di default un elemento in-line, per dare un volume all'elemento talvolta è necessario definirlo esplicitamente come un elemento a livello di blocco (con display:block). L'uso di before e after è anche condizionato dal fatto che il contenuto che viene inserito attraverso i CSS sarà un contenuto figlio dell'elemento, posizionato prima oppure dopo di qualsiasi altro contenuto in quell'elemento; mentre si sviluppa con questi pseudo-elementi bisogna considerare che non sono "reali" perché non fanno parte del documento DOM, quindi non bisogna mai utilizzare gli pseudo-elementi per generare contenuti dinamicamente o che siano fondamentali per l’usabilità o l’accessibilità delle pagine, perché per esempio non possono essere selezionati e non sempre vengono letti dai programmi di sintesi vocale. Personalmente li evito se posso.


## Come gestire il posizionamento con sticky e float


La principale proprietà per posizionare un elemento in una posizione fissa è sticky, questa è studiata per fissare elementi in una determinata posizione che rimarrà fissa anche in caso di scroll dall'utente e ridimensionamento.


Il principale uso di questa tecnica è la creazione di barre fisse in alto ad una pagina o in posizione finale come footer. La documentazione ufficiale è ricca di esempi che si possono riassumere con una sola classe:
```css
div.sticky {
  position: sticky;
  top: 0;
}
```


Un elemento con questo tipo di classe è una alternativa al posizionamento relative e fixed ma dipende solo dalla posizione della scrollbar: si comporta come un elemento normale finché non raggiunge la posizione indicata (in questo esempio il bordo superiore della finestra, `top: 0`) e da quel momento resta fissato allo schermo, ma solo finché è visibile il suo contenitore. Oggi la proprietà è supportata da tutti i browser, in passato Safari richiedeva la proprietà con il prefisso `-webkit-sticky` mentre il vecchio Internet Explorer non la supportava. Da notare che sticky non funziona se uno degli elementi contenitori ha la proprietà `overflow: hidden`.


Fin dalla prima versione di CSS, la proprietà float è stata una delle più usate per la creazione di layout e parti di pagine, anche se era nata per far scorrere il testo attorno alle immagini e non per costruire layout: con questa proprietà è possibile posizionare elementi nella pagina non in maniera "sequenziale" come vorrebbe lo standard HTML, d'ora in avanti in questo articolo parleremo di elementi fluttuanti come qualsiasi tag con la proprietà float impostata con il valore `left` o `right`, per ogni dubbio rimando sempre alla [documentazione di MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/float). Oggi per costruire i layout si usano Flexbox e CSS Grid, mentre float rimane utile per il suo scopo originale: far scorrere il testo attorno ad un'immagine.


La prima caratteristica degli elementi fluttuanti è che sono impostati come block-level, in poche parole questo significa che sono elementi blocco indipendenti da quello che gli sta attorno e che hanno una propria larghezza e una propria altezza che viene calcolata automaticamente dal contenuto, la caratteristica principale è che il contenitore dell'elemento non si adatta a questa altezza automaticamente; per esempio nel codice
```html
<div style="background:lightgreen;">
  <div style="float:right; width:100px; height:150px; background:gold;">fluttuante</div>
  testo del contenitore
</div>
<div style="background:lightblue;">elemento successivo</div>
```
il contenitore verde non si auto-adatta all'altezza dell'elemento giallo fluttuante che contiene, che quindi "esce" dal contenitore, e l'elemento blu (che è il successivo) si posiziona dove trova posto, cioè accanto all'elemento fluttuante, questo perché (come dice la parola stessa) il fluttuare crea spazi che i browser provano a riempire, per evitare questo si deve usare la proprietà clear che vedremo in seguito. Uno dei problemi più grandi degli elementi fluttuanti è che si auto-adattano in larghezza quindi può capitare di perderne il controllo, conviene sempre impostare la larghezza dell'elemento fluttuante oppure, ancora meglio, impostare la larghezza del contenuto dell'elemento, poi il fluttuante si adatta alla larghezza.


Il problema più grave che affligge grafici e programmatori web è che gli elementi fluttuanti, tendono ad uscire dal contenitore e che gli elementi successivi possono posizionarsi in posizioni non volute, per risolvere questo problema negli anni sono state create molte ipotesi e filosofie, la più comune prima dello standard CSS3 era creare dei tag div che fungessero da "interruzione di float", un elemento invisibile che divide gli elementi evitando sovrapposizioni indesiderate. Per fare questo bastava creare una classe:
```html
<div style="clear:both"> </div>
```
con questo stile si indica che questo div non deve avere elementi fluttuanti a destra e a sinistra (con il valore `left` o `right` si blocca un solo lato), quindi qualsiasi elemento successivo viene disegnato come se nulla ci fosse sopra. Questo ha però un grande difetto: inserire nelle pagine HTML un tag vuoto in tutti i punti, quindi il controllo degli elementi fluttuanti non è fatto via CSS ma via HTML, cosa chiaramente non positiva per i grafici. Da notare che questo div (essendo vuoto) non è visibile e non crea danni alla struttura grafica della pagina. Negli anni poi ci sono stati molti tentativi di sistemare la cosa in maniera più elegante, la tecnica più diffusa è detta **clearfix** e usa lo pseudo-elemento `::after`: al contenitore che ha un figlio fluttuante basta aggiungere la classe
```css
.clearfix::after {
  content: "";
  clear: both;
  display: table;
}
```
che aggiunge alla fine del contenitore un elemento vuoto con la proprietà clear, in questo modo il contenitore si allunga fino a comprendere l'elemento fluttuante e qualsiasi tag successivo si posiziona dopo come se "nulla fosse". Nel CSS moderno lo stesso risultato si ottiene con una sola proprietà, senza pseudo-elementi, applicata al contenitore:
```css
.contenitore {
  display: flow-root;
}
```
il valore `flow-root` indica al browser che il contenitore deve racchiudere completamente i propri figli fluttuanti, ed è supportato da tutti i browser moderni.


## Come gestire le dimensioni e le posizioni degli oggetti


La gestione delle dimensioni degli oggetti è sempre stata un argomento molto delicato in HTML e in CSS, in particolare nelle pagine pensate per essere responsive dove gli oggetti si ridimensionino in base al dispositivo e allo spazio a disposizione. Oltre alle proprietà base di larghezza (width) e altezza (height), fin dalla versione 2 di CSS sono a disposizione quattro proprietà:

- min-width larghezza minima dell’elemento
- min-height altezza minima dell’elemento
- max-width larghezza massima dell’elemento
- max-height altezza massima dell’elemento


Tutti e quattro i valori assumono valori in pixel, em, percentuale o qualunque altra unità di misura. Queste permettono di non impostare un valore fisso ma di impostare un range, i browser cercano più spazio possibile ma, se lo spazio non è sufficiente, riducono in maniera automatica le dimensioni. Un'altra tecnica per impostare le dimensioni in maniera dinamica, introdotta con CSS3, è l'uso delle funzioni `min()`, `max()`, `clamp()` e `calc()`, per esempio:
```css
.classe{
  width: max(50%,100px);
}
```
permette di impostare una larghezza della metà (50%) rispetto al contenitore a meno che 100 pixel siano un valore maggiore. Altro metodo molto interessante è clamp che permette di definire tre parametri: un minimo, un predefinito e un massimo, il browser poi calcolerà quale valore usare, alcuni esempi di sistemi statici o combinati con altre funzioni di CSS:
```css
/* Static values */
.c1{  width: clamp(200px, 40%, 400px); }
.c2{  width: clamp(20rem, 30vw, 70rem); }
.c3{  width: clamp(10vw, 20em, 100vw); }
/* Calculated values */
.c4{  width: clamp(min(10vw, 20rem), 300px, max(90vw, 55rem)); }
.c5{  width: clamp(100px, calc(30% / 2rem + 10px), 900px); }
```
un uso molto comune di clamp è la dimensione dei caratteri **fluida**, che cresce con la larghezza dello schermo ma senza superare un minimo e un massimo, per esempio `h1 { font-size: clamp(1.5rem, 4vw, 3rem); }`. Si rimanda alla [documentazione di MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp) per maggiori dettagli ed altri esempi.


Le versioni recenti di CSS introducono anche le **proprietà logiche** come ```inline-size``` e ```block-size```, che definiscono le dimensioni di un elemento rispetto alla direzione di scrittura invece che rispetto allo schermo: nelle lingue scritte da sinistra a destra, come l'italiano, `inline-size` corrisponde alla larghezza e `block-size` all'altezza, mentre nelle lingue scritte in verticale (come il giapponese tradizionale) i due valori si scambiano automaticamente. Allo stesso modo esistono `margin-inline`, `padding-block`, `inset-inline-start` e simili, molto utili nei siti tradotti in lingue con direzioni di scrittura diverse (come l'arabo, scritto da destra a sinistra), si rimanda alla [documentazione di MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_logical_properties_and_values) per maggiori dettagli.


Le proprietà CSS gestiscono le misure assolute come pixel (px), inches (in), points (pt), millimetri (mm), picas (pc) ma offrono anche la possibilità di utilizzare unità relative alla dimensione del carattere dell'elemento genitore (em), alla dimensione del carattere dell'elemento radice `html` (rem, *root em*) e alla viewport del dispositivo (vw/vh, dove 1vw è l'1% della larghezza della finestra). Provando queste unità di misura in un semplice esempio:
```html
<div>
  <p>ciao em</p>
</div>
<p>ciao rem</p>
  <label>ciao vw</label>
```
```css
html{
  font-size: 20px;
}
div{
  font-size: 30px;
}
div > p{
  font-size: 2em;
}
p{
  font-size: 2rem;
}
label{
  font-size: 10vw;
}
```
Il paragrafo contenuto nel div avrà un font-size finale di 60px, cioè 2 volte il font-size definito nel div genitore (la regola `div > p` è più specifica della regola `p` e quindi prevale). Il secondo paragrafo avrà una grandezza finale di 40px: 2 volte la dimensione definita nell'elemento radice `html`, indipendentemente da dove si trova il paragrafo nella pagina. La label sarà pari al 10% della larghezza della finestra, modificando le dimensioni del browser vedremo infatti l'altezza del carattere variare coerentemente. In generale è consigliato usare `rem` per le dimensioni dei caratteri e degli spazi, perché rispetta la dimensione del carattere scelta dall'utente nelle impostazioni del browser.

Sui dispositivi mobili l'unità `vh` può dare problemi perché le barre del browser compaiono e scompaiono durante lo scorrimento della pagina, per questo motivo le versioni recenti di CSS hanno introdotto le unità `svh` (altezza della finestra con le barre visibili, la più piccola), `lvh` (altezza con le barre nascoste, la più grande) e `dvh` (altezza dinamica, che si aggiorna in tempo reale): per esempio per un elemento a tutto schermo è consigliato `min-height: 100dvh` invece di `100vh`.


Oltre alle dimensioni di un oggetto bisogna sempre ricordare che è necessario controllarne il posizionamento rispetto al contenitore (detto anche parent), la proprietà `position` prevede questi valori:

- static: il valore di default che posiziona gli elementi in sequenza con il "normal flow". Non è possibile modificare la posizione nemmeno con l'uso di top, left, right e bottom.
- relative: l'oggetto viene posizionato come se fosse statico con in aggiunta uno spostamento basato sui valori di top, left, right e bottom, lo spazio originale dell'elemento resta comunque occupato.
- absolute: l'oggetto viene tolto dal flusso normale della pagina e posizionato con top, left, right e bottom rispetto al primo antenato che ha una posizione diversa da static (tipicamente un contenitore con `position: relative`) oppure, se non esiste, rispetto alla pagina; l'ordine di sovrapposizione con gli altri elementi si gestisce con la proprietà z-index
- fixed: come absolute ma la posizione è calcolata rispetto alla finestra del browser (la viewport), quindi l'elemento resta fermo anche quando la pagina scorre
- sticky: tecnica descritta nell'articolo "Come gestire il posizionamento con sticky e float"


Un'altra proprietà molto comoda introdotta nelle recenti versioni di CSS è `inset`, che è la forma abbreviata di top, right, bottom e left (con la stessa logica di margin e padding): per esempio `inset: 0` equivale a `top: 0; right: 0; bottom: 0; left: 0` ed è il modo più rapido per far occupare ad un elemento posizionato tutto lo spazio del contenitore, mentre `inset: 10px 20px` imposta 10 pixel in alto e in basso e 20 pixel a destra e a sinistra, si rimanda alla [documentazione di MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/inset) per maggiori dettagli.


Volendo combinare queste tecniche per creare un footer di una pagina, impostando un elemento figlio del tag body con la proprietà fixed e impostando il valore di bottom a zero così da posizionare l'elemento in fondo alla pagina, un esempio dove il footer non è fluttuante (cioè non ha un float impostato) è:
```html
<style>
.footer {
  position: fixed;
  left: 0;
  bottom: 0;
  width: 100%;
  background-color: red;
  color: white;
  text-align: center;
}
</style>
...
<div class="footer">
  <p>Footer</p>
</div>
```


## Come creare Liste e DataList con CSS


In HTML esistono due tipi di liste: quelle puntate, dette unordered list definite con il tag UL, e quelle numerate, dette ordered list definite con il tag OL. All'interno dei tag lista è possibile inserire gli elementi come list-item definite con il tag LI che può essere usato solo all'interno dei tag di tipo lista. Questi sono diventati uno standard per la visualizzazione di liste di elementi, come menu, elenchi di link e sequenze di card, mentre il tag TABLE resta lo strumento corretto per i dati in formato tabellare (righe e colonne di valori) e non va usato per impaginare la pagina.


Nella [documentazione di MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/list-style) esiste una sezione specifica per la personalizzazione delle liste e degli item presenti. La più semplice personalizzazione è il tipo di marker con la possibilità anche di impostare una immagine:
```css
ul.circle { list-style-type: circle; }
ul.square { list-style-type: square; }
ol.roman { list-style-type: upper-roman; }
ol.alpha { list-style-type: lower-alpha; }
ul.image { list-style-image: url('sqpurple.gif'); }
```
Per la posizione del marker sono possibili due valori: interno ed esterno
```css
ul.a { list-style-position: outside; }
ul.b { list-style-position: inside; }
```
Nella programmazione recente è molto usata la tecnica di usare i tag lista senza elementi grafici rimuovendo il marker e azzerando tutti i margini:
```css
ul {
  list-style-type: none;
  margin: 0;
  padding: 0;
}
```
Questa tecnica è molto usata per la gestione di menu e qualsiasi lista comprese anche le visualizzazioni nelle app, per esempio combinandola con Flexbox per creare un menu orizzontale come quello descritto nella sezione dedicata. Nel CSS moderno è inoltre possibile personalizzare direttamente il pallino o il numero di ogni elemento con lo pseudo-elemento `::marker`, per esempio cambiandone il colore o sostituendolo con un simbolo:
```css
li::marker { color: red; }
ul.spunte li::marker { content: "✓ "; }
```


Concetto diverso è l'uso del DataList, nonostante il nome assonante riguarda un argomento diverso: il tag datalist offre la possibilità di definire un elenco di valori presentati come suggerimenti di un campo di testo ma, a differenza del tag select, permette all'utente di inserire anche un valore non compreso nella lista: mentre l'utente scrive, il browser mostra sotto il campo i valori della lista che corrispondono al testo inserito.


La sintassi HTML è particolare in quanto il tag input permette una proprietà list:
```html
<label for="browser">Choose your browser from the list:</label>
<input list="browsers" name="browser" id="browser">
<datalist id="browsers">
  <option value="Edge">
  <option value="Firefox">
  <option value="Chrome">
  <option value="Opera">
  <option value="Safari">
</datalist>
```
La documentazione ufficiale descrive una sola personalizzazione grafica: solo la visibilità può essere gestita tramite CSS, tutti gli altri aspetti grafici della lista dei suggerimenti sono gestiti dai browser, speriamo in futuro venga evoluta e vengano introdotte tecniche per una maggior personalizzazione.


## Come gestire inserimento di valori in form


Fin dalla prima versione di HTML, i programmatori hanno avuto a disposizione alcuni tag per permettere agli utenti di inserire dati o di effettuare scelte e/o selezioni: si fa sempre riferimento ai tag INPUT e SELECT per costruire pagine dinamiche con l'inserimento dei dati da inviare ad un server grazie al tag FORM e alle potenzialità del protocollo HTTP.


Con le varie versioni di HTML si sono aggiunte molte nuove possibilità di utilizzo dei tag input tramite nuovi attributi, mentre il CSS permette di personalizzarne l'aspetto. Fin dalle prime versioni di HTML sono disponibili gli attributi:

- type il tipo di input, per esempio "text" o "checkbox"
- name il nome dell'elemento all'interno del form con l'eventuale nome del parametro inviato al server
- value il valore iniziale del campo
- readonly il campo è di sola lettura
- disabled il campo è disabilitato
- size la grandezza dell'input in caratteri
- maxlength la lunghezza massima in caratteri


Mentre dalla versione 5 di HTML sono disponibili diversi nuovi attributi per i tag INPUT:
- autocomplete indica al browser di visualizzare o meno all'utente la finestrella per l'autocomplete, se non specificato vale di default "on" quindi viene mostrato, valore alternativo autocomplete="off"
- autofocus indica al browser di attivare l'input al caricamento della pagina tramite il focus
- form è possibile posizionare l'input fuori dal tag form e indicare tramite questa proprietà a quale/quali form questo tag appartiene
- formaction nei tag input di tipo submit indica una action alternativa a quella definita nel tag form
- formenctype nei tag input di tipo submit indica una codifica (enctype) alternativa a quella definita nel tag form, per esempio con il valore "multipart/form-data"
- formmethod nei tag input di tipo submit indica una method alternativa a quella definita nel tag form, per esempio formmethod="post"
- formnovalidate nei tag input di tipo submit indica se non eseguire le validazioni "client" al submit
- formtarget nei tag input di tipo submit indica un target alternativo a quella definita nel tag form, per esempio formtarget="_blank"
- height and width definisce le dimensioni di un input di tipo image
- list se si definisce un dominio di valori tramite il tag datalist è possibile agganciare la lista ad un input di tipo text
- min and max nei tag input di tipo number e date è possibile definire un massimo ed un minimo valore
- multiple nei tag input di tipo file è possibile indicare se si possono selezionare più file
- pattern (regexp) nei tag input di tipo text indica una regola di inserimento espressa in regexp, per esempio pattern="[A-Za-z]{3}"
- placeholder indica un testo da visualizzare di "sfondo" quando il campo è vuoto, non fa parte del valore dell'input
- required indica se, in fase di validazione, l'input deve essere valorizzato
- step nei tag input di tipo number, indica il modulo di valorizzazione, per esempio se step="3" i valori possibili sono: -3, 0, 3, 6, ...


In particolare form e input sono evoluti in modo che il browser possa validare in maniera semplice i dati inseriti dall'utente senza la necessità di usare Javascript, per esempio per il tag form sono disponibili queste nuove proprietà: 
- autocomplete indica se tutti i tag all'interno del form ereditano la proprietà autocomplete, di default vale "on" quindi gli autocomplete sono attivati
- novalidate indica al browser di non eseguire la validazione "client" del form al momento del submit


Un esempio di validazione e gestione degli errori di un tag input è:
```html
<input type="text" id="username" name="username"
  placeholder="Inserire l'username" 
  oninvalid="this.setCustomValidity('Username non valido')"
  oninput="setCustomValidity('')"
  autocomplete="off" 
  autofocus
  required
/>
```


In questo esempio dove è stato definito anche la proprietà oninvalid per visualizzare un messaggio di errore personalizzato quando la validazione va in errore. Per personalizzare l'aspetto grafico con CSS dei form e degli input ci sono moltissime possibilità, esistono infatti molti siti specializzati che mettono a disposizione esempi come [freefrontend](https://freefrontend.com/css-forms/) mentre la [documentazione di MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms) mette a disposizione alcuni esempi di input e form.

Il CSS mette a disposizione alcune pseudo-classi e proprietà specifiche per i campi dei form:
- `:invalid` e `:valid` per modificare l'aspetto dei campi in base alla validazione, e le più recenti `:user-invalid` e `:user-valid` che si attivano solo dopo che l'utente ha modificato il campo, evitando di mostrare un campo in rosso prima ancora che l'utente abbia scritto qualcosa
- `:required`, `:optional`, `:placeholder-shown` e `:disabled` per lo stato dei campi
- `accent-color` per cambiare con una sola proprietà il colore di checkbox, radio button, slider e barre di avanzamento
- `appearance: none` per eliminare lo stile predefinito del browser e disegnare completamente un campo

per esempio:
```css
input:user-invalid { border: 2px solid red; }
input:user-valid   { border: 2px solid green; }
form { accent-color: #2F4858; }
```


## Come gestire trasformazioni e transizioni con animazioni


Le trasformazioni e le transizioni sono delle tecniche introdotte con la terza versione di CSS che permettono di creare dinamicità in pagine che altrimenti risulterebbero statiche. Queste tecniche sono state studiate per poter permettere la definizione di animazioni senza l’ausilio di alcun linguaggio di scripting e senza conoscenze evolute di programmazione.


Secondo lo standard esistono tre tipi di tecniche che possono essere applicate:
- trasformazioni (`transform`): permettono di ruotare, spostare, ingrandire o deformare un elemento, solo dal punto di vista grafico, senza modificare lo spazio che occupa nella pagina e quindi senza spostare gli altri elementi
- transizioni (`transition`): permettono di rendere graduale il passaggio di una proprietà da un valore ad un altro, per esempio quando cambia lo stato di un elemento al passaggio del mouse, invece di un cambiamento istantaneo
- animazioni (`animation`): permettono di creare sequenze di modifiche che variano nel tempo, definite con dei fotogrammi chiave (`@keyframes`), che possono partire automaticamente e ripetersi all'infinito


Le trasformazioni permettono di modificare l'aspetto geometrico di un elemento (da non confondere con la proprietà `text-transform`, che non c'entra con le trasformazioni e serve solo a trasformare il testo in maiuscolo o minuscolo, per esempio `text-transform: uppercase`). Il linguaggio CSS prevede la proprietà specifica "transform" che permette di ruotare, deformare, spostare e scalare elementi indicando il valore di rotazione o dimensionamento:
```css
div.a {
  transform: rotate(20deg);
}
div.b {
  transform: skewY(20deg);
}
div.c {
  transform: scaleY(1.5);
}
```
Nelle versioni recenti di CSS sono disponibili anche le proprietà separate `rotate`, `scale` e `translate`, più semplici da combinare, per esempio `rotate: 20deg; scale: 1.5;`. Inoltre è prevista una ulteriore proprietà che permette di definire il comportamento della trasformazione degli elementi figli indicando se si tratta di un tipo piatto (`flat`) o tridimensionale (`preserve-3d`).
```css
transform-style: flat|preserve-3d|initial|inherit;
```
Tutti i browser moderni supportano queste trasformazioni senza bisogno di prefissi, si rimanda alla [documentazione di MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/transform) per tutti i dettagli di questa proprietà.


Le transizioni permettono di rendere graduale il cambiamento di una o più proprietà, indicando quale proprietà animare, la durata, la curva di velocità e un eventuale ritardo, la sintassi prevista è:
```css
transition: property duration timing-function delay|initial|inherit;
```
per esempio volendo modificare in maniera dinamica la larghezza di un elemento al passaggio del mouse si definiscono due regole:
```css
div.trans {
  width: 100px;
  transition: width 2s;
}
  div.trans:hover {
  width: 300px;
}
```
Un altro esempio molto usato è la transizione grafica di un input al momento del focus sull'elemento: evidenziare un elemento input quando l'utente lo seleziona:
```css
input[type="text"] {
  width: 100px;
  transition: width .35s ease-in-out;
}
input[type="text"]:focus {
  width: 250px;
}
```
Anche in questo caso è consigliato consultare la [documentazione di MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/transition) per tutti i dettagli. Da notare che le transizioni più fluide sono quelle sulle proprietà `transform` e `opacity`, che il browser può calcolare con la scheda video, mentre animare larghezze, margini e posizioni costringe il browser a ricalcolare l'impaginazione ad ogni fotogramma.


Le animazioni sono un tema sempre molto scottante in quanto abbelliscono molto un sito ma lo rendono anche molto pesante ed è sempre difficile trovare un equilibrio. Il linguaggio permette di definire le animazioni degli elementi con la proprietà che definisce il comportamento principale:
```css
.c1{ animation: name duration timing-function delay iteration-count direction fill-mode play-state; }
```
che ha molti valori necessari nella definizione:

- animation-name: specifica il nome dei keyframe
- animation-duration: specifica quanti secondi deve durare la animazione
- animation-timing-function: specifica la velocità di esecuzione
- animation-delay: specifica quando delay/ritardo deve esserci
- animation-iteration-count: specifica quante volte la animazione deve essere eseguita
- animation-direction: specifica la direzione
- animation-fill-mode: specifica il comportamento dell'elemento prima e dopo l'animazione
- animation-play-state: specifica se l'animazione è attiva o meno

L'esempio più semplice è muovere un elemento in maniera continua definendo nella sua animazione i keyframe di partenza e di arrivo:
```css
div.anima {
  position: relative; /* indispensabile: la proprietà left funziona solo sugli elementi posizionati */
  animation: mymove 5s infinite;
}
@keyframes mymove {
  from {left: 0px;}
  to {left: 200px;}
}
```
Anche in questo si rimanda sempre alla [documentazione di MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/animation) per tutti i dettagli, questa tecnica permette di creare casi d'uso più complessi come il carosello dei loghi presente nel blog [alnao.it](https://www.alnao.it), realizzabile combinando le animazioni con un piccolo Javascript, per esempio con un effetto di dissolvenza:
```css
div.logo {
  width: 100px;
  height: 100px;
  background: red;
  position: relative;
  animation: fading 10s infinite;
}
@keyframes fading{
  0%{opacity:0}
  50%{opacity:1}
  100%{opacity:0}
}
```
Una cosa interessante e molto usata è usare la tecnica delle animazioni per creare effetti che creano ombre e sfondi al testo, per esempio per creare un effetto Neon colorato ad un titolo:
```css
.glow {
  font-size: 80px;
  color: #fff;
  text-align: center;
  animation: glow 1s ease-in-out infinite alternate;
}
@keyframes glow {
  from {
    text-shadow: 0 0 10px #fff, 0 0 20px #fff, 0 0 30px #e60073, 0 0 40px #e60073, 0 0 50px #e60073, 0 0 60px #e60073, 0 0 70px #e60073;
  }
  to {
    text-shadow: 0 0 20px #fff, 0 0 30px #ff4da6, 0 0 40px #ff4da6, 0 0 50px #ff4da6, 0 0 60px #ff4da6, 0 0 70px #ff4da6, 0 0 80px #ff4da6;
  }
}
```
Anche in questo caso si rimanda alla documentazione ufficiale per tutti i dettagli.

Per rispetto degli utenti che soffrono di vertigini, emicrania o disturbi dell'attenzione e che hanno attivato nel sistema operativo l'opzione per ridurre le animazioni, è buona norma disattivare o ridurre le animazioni con la media query `prefers-reduced-motion`:
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```


## Come personalizzare fogli di stile con le variabili


Da diversi anni il CSS supporta nativamente le **variabili**, chiamate ufficialmente *custom properties* (proprietà personalizzate): si definiscono con un nome che inizia con due trattini e si usano con la funzione `var()`. Tipicamente le variabili globali si definiscono nella pseudo-classe `:root`, cioè l'elemento radice della pagina, in modo che siano disponibili in tutti gli elementi:
```css
:root {
  --colore-primario: #2F4858;
  --colore-testo: darkblue;
  --spazio: 1rem;
}
body {
  color: var(--colore-testo);
  padding: var(--spazio);
}
.bottone {
  background-color: var(--colore-primario);
  padding: calc(var(--spazio) / 2) var(--spazio);
  border: 1px solid var(--colore-bordo, gray);   /* gray è il valore di riserva se la variabile non è definita */
}
```
A differenza delle variabili dei pre-processori, le variabili CSS esistono nel browser durante la visualizzazione della pagina: possono essere ridefinite all'interno di un singolo elemento (e valgono per tutti i suoi figli), modificate dalle media queries e anche modificate da Javascript con il comando `document.documentElement.style.setProperty('--colore-primario', 'red')`. Grazie a questa caratteristica sono lo strumento ideale per gestire i temi chiaro e scuro di un sito, come descritto nella sezione dedicata al CSS moderno, e sono usate anche dalla libreria Bootstrap 5 per la personalizzazione dei componenti (con il prefisso `--bs-`).


**Sass** è il più famoso pre-processore per il linguaggio CSS, permette di definire temi e variabili all'interno di un progetto web in modo da rendere il CSS più semplice da sviluppare. Purtroppo il file originale non può essere usato direttamente nei siti ma deve essere tradotto in files CSS per essere usato dalle pagine HTML, a volte la fase di traduzione è impropriamente detta compilazione. Questa tecnica viene usata moltissimo nei siti di grandi dimensioni nei quali sono presenti tanti stili e classi che, inevitabilmente, usano gli stessi valori. L'esempio più classico è la definizione di un colore specifico e l'uso di questo colore non solo nei testi ma anche in bordi e altri componenti grafici del sito.


Con l'arrivo delle variabili e del nesting nativi nel CSS molti progetti non hanno più bisogno di un pre-processore, ma Sass resta molto usato perché offre funzionalità aggiuntive come le funzioni, i cicli, i mixin e la suddivisione del codice in moduli, ed è usato anche per personalizzare il codice sorgente di Bootstrap. Per usare questa tecnica è necessario usare un "compilatore", il pacchetto ufficiale è **Dart Sass**, disponibile tramite NPM e installabile con il semplice comando
```bash
npm install -g sass
```
E poi sarà possibile usare il traduttore con il comando
```bash
sass --watch style.scss style.css
```
Si rimanda alla documentazione ufficiale per tutti i dettagli riguardo ai comandi disponibili e alla sintassi prevista. Inoltre sono consigliati alcuni plugin per gli IDE, questi eseguono la traduzione in tempo reale sollevando il programmatore del click per la compilazione, il più comune è "Live Sass Compiler" per Visual Studio Code, maggiori dettagli sono disponibili al sito ufficiale.


Un semplice esempio è la definizione di alcune variabili:
```css
/* Define standard variables and values for website */
$bgcolor: lightblue;
$textcolor: darkblue;
$fontsize: 18px;
/* Use the variables */
body {
  background-color: $bgcolor;
  color: $textcolor;
  font-size: $fontsize;
}
```
E dopo la conversione, il foglio di stile CSS generato è:
```css
body {
  background-color: lightblue;
  color: darkblue;
  font-size: 18px;
}
```


Questa tecnica permette anche di generare stili annidati (in passato vietati dal linguaggio CSS, oggi supportati anche nativamente dai browser come descritto nella sezione dedicata al CSS moderno), per esempio è possibile annidare i tag:
```css
$textcolorSecondary: yellow;
.content{
  background-color: $bgcolor;
  color: $textcolor;
  a{
    color: $textcolorSecondary;
  }
}
```
E il risultato della traduzione è:
```css
.content {
  background-color: lightblue;
  color: darkblue;
}
.content a {
  color: yellow;
}
```


Questa tecnica è studiata per la gestione di siti di grandi dimensioni che necessitano di tanti files ed è stato previsto anche il comando di importazione di file. Nelle versioni recenti di Sass il comando consigliato è `@use`, che carica un file come modulo con un proprio spazio dei nomi, per esempio:
```css
@use 'button';
.pannello { color: button.$colore; }
```
funziona se il file si chiama
```bash
_button.scss
```
dove il carattere `_` iniziale indica un file parziale, cioè un file che non viene compilato da solo ma solo importato da altri file. Il vecchio comando `@import` di Sass è *deprecato* dalla versione 1.80 e verrà rimosso nella versione 3 di Dart Sass, è quindi consigliato convertire i progetti esistenti con lo strumento ufficiale `sass-migrator`. Da non confondere con la regola `@import` del CSS standard, che importa un foglio di stile esterno ed è ancora valida anche se è consigliato usare più tag `link` per motivi di prestazioni, per esempio:
```css
@import url("theme.css");
@import url("https://fonts.googleapis.com/css2?family=Roboto&display=swap");
@import url("landscape.css") screen and (orientation: landscape);
```
Si rimanda alla [documentazione ufficiale di Sass](https://sass-lang.com/documentation/) anche per i dettagli riguardo ad altre funzionalità previste come la gestione delle funzioni e delle condizioni.


I moduli CSS permettono di dividere i CSS nei siti single page, l'obiettivo è proprio evitare di aver un unico foglio di stile per un unico progetto single-page compilato ed evitare di avere namespace (o altre tecniche custom) con files divisi in più file ma importati sempre a livello globale. Usando la libreria React, se i componenti sono divisi in file jsx diversi e se i componenti importano un css specifico, questo comunque alla fine risulterà importato a livello globale creando possibili contrasti ed errori se presenti classi con lo stesso nome. La soluzione al problema è usare i moduli che la libreria e il compilatore mette a disposizione. Il primo passo è creare un file css con il nome xxxx.module.css dove il suffisso "module" nel nome file è obbligatorio. Per esempio il file sottocomponente.module.css potrebbe essere:
```css
.sfondoRosso { background-color:red}
```
Nei file che hanno la necessità di usare questa classe devono importare il file module con il tipo:
```
import css from './xxxx.module.css';
```
e poi usare la classe con la sintassi
```html
<div className={css.sfondoRosso}> ... </div>
```
Da questo semplice esempio si capisce subito che il riferimento alla classe non è puro ma la libreria "compila" il file Css creandone un nome univoco aggiungendo un hash per ogni classe, in questo modo se in un progetto sono presenti più classi con lo stesso nome ma su file diversi questi vengono "compilati" con nomi diversi grazie ad un hash univoco. Questa funzionalità è disponibile in tutti gli strumenti di compilazione più usati per i progetti React, come Vite e Next.js.


Attivare la libreria Sass in un progetto React è molto più semplice di quanto possa sembrare: è come se avessero pensato tutta la libreria in modo che possa funzionare perfettamente in simbiosi. Prima di tutto bisogna installare la libreria nel progetto come dipendenza di sviluppo:
```bash
npm install --save-dev sass
```
Dopo di che basta creare un file con estensione "scss", in questo file si può giocare a piacimento, per esempio definire una variabile base e poi usarla nel file
```css
$primaryColor: white;
...
.sidebar-brand-icon {
color: $primaryColor;
}
```
Nel file principale del progetto (`main.jsx` nei progetti creati con Vite, `index.js` nei vecchi progetti creati con create-react-app, comunque nel file javascript e non nella pagina html) è necessario importare il modulo scss con la semplice riga:
```
import './index.scss';
```
Ovviamente questo è un esempio che semplifica molto l'uso di SASS nelle librerie javascript, si rimanda alla documentazione ufficiale per tutti i dettagli.


## Le novità del CSS moderno

Negli ultimi anni il linguaggio CSS si è evoluto molto velocemente e molte funzionalità che in passato richiedevano Javascript o un pre-processore come Sass sono oggi disponibili nativamente in tutti i browser principali (Chrome, Edge, Firefox e Safari). Si riportano le più importanti, per verificarne il supporto si può sempre consultare il sito [Can I use](https://caniuse.com/).

Le **container queries** sono l'evoluzione delle media queries: invece di adattare un elemento alla larghezza della finestra, lo adattano alla larghezza del suo contenitore. In questo modo lo stesso componente (per esempio una card) può essere disposto in orizzontale quando si trova in una colonna larga e in verticale quando si trova in una colonna stretta, indipendentemente dalle dimensioni dello schermo:
```css
.contenitore-card {
  container-type: inline-size;   /* il contenitore diventa un riferimento per le query */
}
.card {
  display: flex;
  flex-direction: column;
}
@container (width > 400px) {
  .card { flex-direction: row; }  /* card orizzontale se il contenitore è largo più di 400px */
}
```

La pseudo-classe **`:has()`**, chiamata anche *selettore genitore*, permette per la prima volta di selezionare un elemento in base a quello che contiene, cosa che in passato era possibile solo con Javascript:
```css
/* le card che contengono un'immagine hanno un bordo */
.card:has(img) { border: 1px solid gray; }
/* evidenzia il form se contiene un campo non valido */
form:has(input:user-invalid) { border-left: 4px solid red; }
/* le etichette dei checkbox selezionati diventano in grassetto */
label:has(input:checked) { font-weight: bold; }
```

Il **nesting** nativo permette di scrivere le regole annidate direttamente nel CSS, come nei pre-processori, dove il carattere `&` indica l'elemento genitore:
```css
.menu {
  background: #2F4858;
  a {
    color: white;
    &:hover { text-decoration: underline; }
  }
  @media (width < 600px) {
    font-size: 0.9rem;
  }
}
```

I **livelli di cascata** (`@layer`) permettono di organizzare il CSS in livelli con una priorità esplicita, indipendentemente dalla specificità dei selettori: le regole di un livello dichiarato dopo vincono sempre su quelle dei livelli precedenti. È molto utile per gestire gli stili di una libreria esterna (come Bootstrap) insieme ai propri stili senza dover ricorrere a `!important`:
```css
@layer reset, libreria, componenti;
@import url("bootstrap.min.css") layer(libreria);
@layer componenti {
  .btn { border-radius: 0; }   /* vince sulla regola di Bootstrap anche se meno specifica */
}
```

Altre proprietà moderne molto utili sono:
- `aspect-ratio`: mantiene le proporzioni di un elemento, per esempio `aspect-ratio: 16 / 9` per un riquadro video, senza i vecchi trucchi con il padding
- `object-fit`: indica come un'immagine riempie il suo riquadro, con `object-fit: cover` l'immagine riempie tutto lo spazio ritagliando i bordi senza deformarsi
- `gap`: lo spazio tra gli elementi, utilizzabile sia con Grid sia con Flexbox
- `color-mix()`: miscela due colori, per esempio `color-mix(in srgb, var(--colore-primario) 80%, white)` per ottenere una tonalità più chiara
- `scroll-behavior: smooth`: rende fluido lo scorrimento della pagina quando si clicca su un link ad un'ancora interna
- `text-wrap: balance`: distribuisce in maniera equilibrata le parole dei titoli su più righe, evitando una parola sola sull'ultima riga


## Come gestire il tema chiaro e scuro

Tutti i sistemi operativi moderni permettono all'utente di scegliere un tema scuro, e i siti possono adattarsi automaticamente a questa preferenza con la media query `prefers-color-scheme`. Il metodo più semplice e ordinato è definire i colori con le variabili CSS e ridefinirle solo per il tema scuro:
```css
:root {
  --sfondo: #ffffff;
  --testo: #222222;
  --primario: #2F4858;
  color-scheme: light dark;   /* anche i controlli del browser (scrollbar, input) seguono il tema */
}
@media (prefers-color-scheme: dark) {
  :root {
    --sfondo: #121212;
    --testo: #eeeeee;
    --primario: #7FB3D5;
  }
}
body {
  background-color: var(--sfondo);
  color: var(--testo);
}
```
nelle versioni più recenti dei browser è disponibile anche la funzione `light-dark()`, che permette di indicare i due colori in una sola riga, per esempio `color: light-dark(#222222, #eeeeee);` (funziona insieme alla proprietà `color-scheme`).

La libreria Bootstrap, dalla versione 5.3, supporta nativamente il tema scuro tramite l'attributo `data-bs-theme`, che può essere impostato su tutta la pagina oppure su un singolo componente:
```html
<html lang="it" data-bs-theme="dark">          <!-- tutta la pagina con il tema scuro -->
...
<div class="card" data-bs-theme="light">...</div> <!-- un singolo componente con il tema chiaro -->
```
e con poche righe di Javascript è possibile seguire automaticamente la preferenza del sistema operativo:
```javascript
const scuro = window.matchMedia('(prefers-color-scheme: dark)').matches;
document.documentElement.setAttribute('data-bs-theme', scuro ? 'dark' : 'light');
```


## Come rendere accessibile una pagina

L'**accessibilità** è l'insieme delle tecniche che permettono a tutte le persone, comprese quelle con disabilità visive, motorie o cognitive, di usare un sito web; oltre ad essere un obbligo di legge per molti siti (in Europa con l'*European Accessibility Act*, in vigore dal 2025), un sito accessibile è più comodo per tutti gli utenti. Molte delle buone pratiche riguardano direttamente il CSS:
- **contrasto dei colori**: il testo deve avere un contrasto sufficiente rispetto allo sfondo (le linee guida WCAG indicano un rapporto di almeno 4.5:1 per il testo normale), da verificare con gli strumenti per sviluppatori del browser o con siti come il [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/); inoltre non bisogna mai affidare un'informazione solo al colore (per esempio un campo errato deve avere anche un messaggio, non solo il bordo rosso)
- **focus visibile**: chi naviga con la tastiera deve sempre vedere quale elemento è selezionato, quindi non bisogna mai eliminare il bordo di selezione con `outline: none` senza sostituirlo con uno stile alternativo, meglio personalizzarlo con la pseudo-classe `:focus-visible`
  ```css
  a:focus-visible, button:focus-visible {
    outline: 3px solid #ff9800;
    outline-offset: 2px;
  }
  ```
- **dimensioni relative**: usare `rem` per i caratteri permette all'utente di ingrandire il testo dalle impostazioni del browser, e la pagina deve rimanere utilizzabile con uno zoom al 200%
- **animazioni ridotte**: rispettare la preferenza `prefers-reduced-motion` come descritto nella sezione dedicata alle animazioni
- **testi nascosti per la sintesi vocale**: per fornire informazioni ai programmi di sintesi vocale senza mostrarle a video si usa una classe come la `visually-hidden` di Bootstrap, mentre le icone puramente decorative si nascondono con l'attributo `aria-hidden="true"`
- **ordine visivo e ordine del codice**: le proprietà `order` di Flexbox e il posizionamento di Grid cambiano solo l'ordine visivo, mentre la tastiera e la sintesi vocale seguono l'ordine del codice HTML, quindi i due ordini non devono essere troppo diversi

Per verificare l'accessibilità di una pagina sono disponibili lo strumento **Lighthouse**, integrato negli strumenti per sviluppatori di Chrome ed Edge, e l'estensione gratuita **WAVE** per tutti i browser.


# Tool e librerie 


## Bootstrap
**Bootstrap** è la libreria CSS più famosa e usata al mondo, nata nel 2011 all'interno di Twitter: mette a disposizione un sistema di griglia responsive, una serie di classi di utilità (per margini, colori, allineamenti, ecc.) e molti componenti già pronti come bottoni, form, menu, finestre modali, card e notifiche, permettendo di creare pagine moderne e responsive scrivendo pochissimo CSS. La versione attuale è la **5.3** (l'ultimo rilascio è la 5.3.9), che non richiede più la libreria jQuery, supporta il tema scuro e usa le variabili CSS native per la personalizzazione; è già disponibile in versione alpha la futura versione 6. Per la pagina iniziale di Bootstrap 5 vedere la [documentazione ufficiale](https://getbootstrap.com/docs/5.3/getting-started/introduction/).

```html
<!doctype html>
<html lang="it">
  <head>
    <!-- Required meta tags -->
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-yEPZ7jP9S0QKiUQ0m3jjsO4ProIW7wvR9gXkI7JOGa2XVsw53Yke2bsdkBbjmmiX" crossorigin="anonymous">
    <title>Hello, world!</title>
  </head>
  <body>
    <h1>Hello, world!</h1>

    <!-- Optional JavaScript -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/js/bootstrap.bundle.min.js" integrity="sha384-WyOxWvTyr1QaMPfiPJSv76iReVthorl5uWlFtZPyK0IEB0hGzo9y5Bp9mYanr8Bu" crossorigin="anonymous"></script>

  </body>
</html>
```
L'attributo `integrity` contiene l'impronta (hash) del file e permette al browser di verificare che il file scaricato dalla CDN non sia stato modificato: quando si cambia versione della libreria anche il valore di integrity va aggiornato, copiandolo dalla documentazione ufficiale. Oppure è possibile scaricare la libreria dalla pagina [download](https://getbootstrap.com/docs/5.3/getting-started/download/).


- Per i progetti **NPM** con un sistema di compilazione, la documentazione ufficiale mette a disposizione delle guide passo passo per i principali strumenti, la più semplice è quella per [Vite](https://getbootstrap.com/docs/5.3/getting-started/vite/); il vecchio repository di esempio `bootstrap-npm-starter` è stato archiviato e non è più aggiornato.


- Per i progetti **Angular**:
  - Comandi per la creazione del progetto
    ```bash
    npm install -g @angular/cli
    ng new progetto
    cd progetto
    ng generate component component-name
    ng serve
    ```
  - Comandi per l'import della libreria
    ```bash
    npm install bootstrap
    ```
  - Se ```css``` aggiungere il file della libreria nella sezione `styles` del file `angular.json`
    ```json
    "styles": [
      "node_modules/bootstrap/dist/css/bootstrap.min.css",
      "src/styles.css"
    ]
    ```
  - Se ```scss``` aggiungere nel file `src/styles.scss`
    ```css
    @import "bootstrap/scss/bootstrap";
    ```
  - Nel componente ```app.component.html``` aggiungere il codice di prova
    ```html
    <h1>Titolo </h1>
    <div class="text-success">Verde</div>
    <div class="btn btn-info">Bottone</div>
    ```
- Per i progetti **React**:
  - Comandi per la creazione del progetto con Vite (il vecchio comando `create-react-app` è deprecato dal 2025)
    ```bash
    npm create vite@latest react-app -- --template react
    cd react-app
    npm install
    npm run dev
    ```
  - Se ```css``` installazione di bootstrap
    ```bash
    npm install bootstrap
    ```
    Esempio di codice:
    ```javascript
    import './App.css';
    import "bootstrap/dist/css/bootstrap.min.css";
    function App() {
      return (
        <div className="App">
          <h1>Titolo </h1>
          <div className="text-success">Verde</div>
          <div className="btn btn-info">Bottone</div>
        </div>
      );
    }
    export default App;
    ```
  - Se ```scss``` installazione di bootstrap e del compilatore Sass (il vecchio pacchetto `node-sass` è deprecato)
    ```bash
    npm install bootstrap
    npm install --save-dev sass
    ```
    Esempio di codice nel file ```style.scss```:
    ```css
    @import "bootstrap/scss/bootstrap";
    ```
  - nota: Bootstrap 5.3 usa ancora internamente il vecchio comando `@import` di Sass, quindi durante la compilazione possono comparire degli avvisi di deprecazione, che si possono nascondere con l'opzione `--silence-deprecation=import` del compilatore; il passaggio al nuovo sistema di moduli `@use` è previsto con Bootstrap 6.

## Pagina base con Bootstrap
Per creare una pagina base si può usare il [template ufficiale](https://getbootstrap.com/docs/5.3/getting-started/introduction/)
```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Bootstrap demo</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-yEPZ7jP9S0QKiUQ0m3jjsO4ProIW7wvR9gXkI7JOGa2XVsw53Yke2bsdkBbjmmiX" crossorigin="anonymous">
  </head>
  <body>
    <h1>Hello, world!</h1>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/js/bootstrap.bundle.min.js" integrity="sha384-WyOxWvTyr1QaMPfiPJSv76iReVthorl5uWlFtZPyK0IEB0hGzo9y5Bp9mYanr8Bu" crossorigin="anonymous"></script>
  </body>
</html>
```
e si può personalizzare la pagina con diversi stili e componenti, per esempio:
```html
<!DOCTYPE html>
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gestione Dati Finanziari</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        :root {
            --bs-primary: #2F4858;
            --bs-primary-rgb: 47,72,88;
        }
        .btn-primary {
            --bs-btn-bg: #2F4858;
            --bs-btn-border-color: #2F4858;
            --bs-btn-hover-bg: #243847;
            --bs-btn-hover-border-color: #243847;
            --bs-btn-active-bg: #1a2936;
            --bs-btn-active-border-color: #1a2936;
        }
        .navbar, .card-header {
            background-color: var(--bs-primary) !important;
            color: white;
        }
        #loadingOverlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(255, 255, 255, 0.8);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 1000;
        }
        .spinner-border {
            width: 3rem;
            height: 3rem;
        }
    </style>
</head>
<body>
    <div id="loadingOverlay">
        <div class="spinner-border text-primary" role="status">
            <span class="visually-hidden">Caricamento...</span>
        </div>
    </div>

    <nav class="navbar navbar-dark bg-primary mb-4">
        <div class="container">
            <span class="navbar-brand mb-0 h1">Gestione Dati Finanziari</span>
        </div>
    </nav>

    <div class="container">
      <!-- Sezione 1: Form di inserimento -->
      <div class="card mb-4" id="formSection">
          <div class="card-header">
              <h5 class="mb-0">Form di Inserimento</h5>
          </div>
          <div class="card-body">
              <form id="insertForm" class="row g-3">
                  <div class="col-md-6">
                      <label for="importo" class="form-label">Importo</label>
                      <input type="number" class="form-control" id="importo" required>
                  </div>
                  <div class="col-md-6">
                      <label for="intestazionePratica" class="form-label">Intestazione pratica</label>
                      <input type="text" class="form-control" id="intestazionePratica">
                  </div>
                  <div class="col-12">
                      <label for="causale" class="form-label">Causale</label>
                      <input type="text" class="form-control" id="causale">
                  </div>
                  <div class="col-md-6">
                      <label for="tipoTassoCreditore" class="form-label">Tipo tasso</label>
                      <select id="tipoTassoCreditore" class="form-select" required>
                          <option value="Fisso">Fisso</option>
                          <option value="Variabile">Variabile</option>
                          <option value="BCE">BCE</option>
                      </select>
                  </div>
                  <div class="col-md-6">
                      <label for="tasso" class="form-label">Tasso (%)</label>
                      <input type="number" class="form-control" id="tasso" step="0.01" required>
                  </div>
                  <div class="col-12">
                      <button type="submit" class="btn btn-primary">Calcola</button>
                  </div>
              </form>
          </div>
      </div>

      <!-- Sezione 2: Risultati calcolo -->
      <div class="card mb-4" id="resultSection" style="display: none;">
          <div class="card-header">
              <h5 class="mb-0">Risultati Calcolo</h5>
          </div>
          <div class="card-body">
              <button id="backToForm" class="btn btn-primary mb-3">Torna al Form</button>
              <div id="inputSummary" class="mb-4"></div>
              <div class="table-responsive">
                  <table id="resultTable" class="table table-striped table-hover">
                      <thead>
                          <tr>
                              <th>Incrementale</th>
                              <th>Data da</th>
                              <th>Data a</th>
                              <th>Giorni periodo</th>
                              <th>Capitale</th>    
                              <th>Tasso</th>
                              <th>Interessi</th>
                              <th>Saldo</th>
                          </tr>
                      </thead>
                      <tbody></tbody>
                  </table>
              </div>
          </div>
      </div>
    </div>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/js/bootstrap.bundle.min.js"></script>
    <script>
        window.addEventListener('load', fetchData);
        async function fetchData() {
            try {
                // TODO: chiamata API
            } catch (error) {
                console.log(error);
            } finally {
                document.getElementById('loadingOverlay').style.display = 'none';
            }
        }
        document.getElementById('tipoTassoCreditore').addEventListener('change', function() {
            const tasso = document.getElementById('tasso');
            this.value === 'BCE' ? tasso.value="3" : tasso.value="";
            tasso.disabled = (this.value === 'BCE');
        });
        document.getElementById('insertForm').addEventListener('submit', function(e) {
            e.preventDefault();
            calcola();
        });
        function calcola(){
          const importo = parseFloat(document.getElementById('importo').value);
          const tasso = parseFloat(document.getElementById('tasso').value) / 100;
          const data=[{'incrementale':1, 'dataDa':'01/01/2024', 'dataA':'31/12/2024', 'giorniPeriodo':365, 
            'capitale':importo, 'tasso':tasso*100,'interessi':importo*tasso , 'saldo':importo*tasso+importo}]
          //TODO
          document.getElementById('formSection').style.display = 'none';
          document.getElementById('resultSection').style.display = 'block';
          renderResultTable(data);
        }
        function renderResultTable(data) {
            const tbody = document.querySelector('#resultTable tbody');
            tbody.innerHTML = '';
            data.forEach(row => {
                const tr = document.createElement('tr');
                ['incrementale', 'dataDa', 'dataA', 'giorniPeriodo', 'capitale','tasso', 'interessi', 'saldo'].forEach(key => {
                    const td = document.createElement('td');
                    td.textContent = row[key];
                    tr.appendChild(td);
                });
                tbody.appendChild(tr);
            });
        }
        document.getElementById('backToForm').addEventListener('click', function() {
            document.getElementById('formSection').style.display = 'block';
            document.getElementById('resultSection').style.display = 'none';
        });

    </script>
  </body>
</html>
```

In questo esempio il form è impaginato con la griglia di Bootstrap: la classe `row` crea una riga, le classi `col-md-6` dividono la riga in due colonne affiancate sugli schermi dalla dimensione media (768 pixel) in su, mentre sugli schermi più piccoli ogni campo occupa tutta la larghezza; la classe `g-3` imposta lo spazio tra le colonne. La griglia di Bootstrap si basa su 12 colonne e sui breakpoint `sm` (576px), `md` (768px), `lg` (992px), `xl` (1200px) e `xxl` (1400px), per esempio la classe `col-12 col-md-6 col-lg-4` indica un elemento a tutta larghezza su smartphone, a metà su tablet e ad un terzo sui monitor. Per approfondire si rimanda alla [documentazione della griglia](https://getbootstrap.com/docs/5.3/layout/grid/).

## Boxicons
Boxicons è una libreria open source di icone web che offre oltre 1500 icone vettoriali di alta qualità, disponibili in stile regular, solid e outline. Per utilizzarla basta includere il tag nel head del HTML 
```html
<link href='https://unpkg.com/boxicons@2.1.4/css/boxicons.min.css' rel='stylesheet'>
```
e poi inserire le icone con tag come 
```html
<i class='bx bx-home'></i>
```
oppure
```html
<i class='bx bxs-heart'></i>
```
Per esempio, per inserire un gruppo social:
```css
.social-icons a{
  display:inline-flex;
  padding:10px;
  border: 2px solid #999999;
  border-radius:8px;
  font-size:24px;
  color:#aaaaaa;
  text-decoration:none;
  margin:0 8px;
}
```
```html
<div class="social-icons">
  <a href="#" aria-label="Google"><i class='bx bxl-google' aria-hidden="true"></i></a>
  <a href="#" aria-label="Facebook"><i class='bx bxl-facebook' aria-hidden="true"></i></a>
  <a href="#" aria-label="GitHub"><i class='bx bxl-github' aria-hidden="true"></i></a>
  <a href="#" aria-label="LinkedIn"><i class='bx bxl-linkedin' aria-hidden="true"></i></a>
</div>
```
da notare gli attributi per l'accessibilità: le icone sono solo decorative e vengono nascoste ai programmi di sintesi vocale con `aria-hidden="true"`, mentre ogni link ha una descrizione testuale con l'attributo `aria-label`, altrimenti un utente non vedente sentirebbe solo "link" senza sapere dove porta.

E' possibile unire la libreria BoxIcons con Bootstrap usando entrambi i CSS messi a disposizione dalle librerie, per esempio:
```html
<!DOCTYPE html>
<html>
<head>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/css/bootstrap.min.css" rel="stylesheet">
    <link href="https://cdnjs.cloudflare.com/ajax/libs/boxicons/2.1.4/css/boxicons.min.css" rel="stylesheet">
    <style>
        .icon-card {
            transition: transform 0.2s;
        }
        .icon-card:hover {
            transform: translateY(-5px);
        }
        .bx {
            font-size: 2.5rem;
            color: #0d6efd;
        }
    </style>
</head>
<body class="bg-light">
    <div class="container py-5">
        <div class="text-center mb-5">
            <h1 class="display-4">Boxicons Demo</h1>
            <p class="lead text-muted">Una raccolta di icone moderne per il tuo sito web</p>
        </div>
        <div class="row g-4">
            <div class="col-sm-6 col-md-4">
                <div class="icon-card card h-100 shadow-sm text-center p-4">
                    <div class="card-body">
                        <i class="bx bxs-heart mb-3"></i>
                        <p class="card-text text-muted">bxs-heart</p>
                    </div>
                </div>
            </div>
            <div class="col-sm-6 col-md-4">
                <div class="icon-card card h-100 shadow-sm text-center p-4">
                    <div class="card-body">
                        <i class="bx bxs-star mb-3"></i>
                        <p class="card-text text-muted">bxs-star</p>
                    </div>
                </div>
            </div>
            <div class="col-sm-6 col-md-4">
                <div class="icon-card card h-100 shadow-sm text-center p-4">
                    <div class="card-body">
                        <i class="bx bxs-message mb-3"></i>
                        <p class="card-text text-muted">bxs-message</p>
                    </div>
                </div>
            </div>
            <div class="col-sm-6 col-md-4">
                <div class="icon-card card h-100 shadow-sm text-center p-4">
                    <div class="card-body">
                        <i class="bx bxs-user mb-3"></i>
                        <p class="card-text text-muted">bxs-user</p>
                    </div>
                </div>
            </div>
            <div class="col-sm-6 col-md-4">
                <div class="icon-card card h-100 shadow-sm text-center p-4">
                    <div class="card-body">
                        <i class="bx bxs-bell mb-3"></i>
                        <p class="card-text text-muted">bxs-bell</p>
                    </div>
                </div>
            </div>
            <div class="col-sm-6 col-md-4">
                <div class="icon-card card h-100 shadow-sm text-center p-4">
                    <div class="card-body">
                        <i class="bx bxs-bookmark mb-3"></i>
                        <p class="card-text text-muted">bxs-bookmark</p>
                    </div>
                </div>
            </div>
        </div>
    </div>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```


# Esempi di Css3


## Tooltip
```html
<!DOCTYPE html>
<html>
  <head>
    <style>
    .tooltip {
      position: relative;
      display: inline-block;
      border-bottom: 1px dotted black;
    }
    .tooltip .tooltiptext {
      visibility: hidden;
      width: 120px;
      background-color: #555;
      color: #fff;
      text-align: center;
      border-radius: 6px;
      padding: 5px 0;
      position: absolute;
      z-index: 1;
      bottom: 125%;
      left: 50%;
      margin-left: -60px;
      opacity: 0;
      transition: opacity 0.3s;
    }
    .tooltip .tooltiptext::after {
      content: "";
      position: absolute;
      top: 100%;
      left: 50%;
      margin-left: -5px;
      border-width: 5px;
      border-style: solid;
      border-color: #555 transparent transparent transparent;
    }
    .tooltip:hover .tooltiptext,
    .tooltip:focus-visible .tooltiptext {
      visibility: visible;
      opacity: 1;
    }
    </style>
  </head>
  <body style="text-align:center;">
    <h2>Tooltip</h2>
    <p>Passa con il mouse sopra al testo (oppure selezionalo con il tasto Tab):</p>
    <div class="tooltip" tabindex="0">Passa qui sopra
      <span class="tooltiptext">Testo del tooltip</span>
    </div>
  </body>
</html>
```

da notare che il tooltip compare sia al passaggio del mouse sia quando l'elemento viene selezionato con la tastiera (grazie all'attributo `tabindex="0"` e alla pseudo-classe `:focus-visible`), in questo modo è utilizzabile anche da chi non usa il mouse; sugli schermi touch, dove il passaggio del mouse non esiste, il tooltip compare al tocco dell'elemento.

## Loader
Nello sviluppo di pagine e siti che presentano elementi caricati con tecnologie asincrone è indispensabile usare i *loader* per indicare al visitatore che la pagina sta caricando sezioni e/o dati. Per creare elementi grafici *loader* esistono vari metodi che possono essere usate, la più usata e comune è l'uso di keyframes e animazioni di css per ruotare o animare elementi. Per esempio per ruotare una immagine statica 
```css
  .spin {
      animation: spin 2s linear infinite;
  }
  @keyframes spin {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
  }
```
Oppure per creare uno slider animato
```css
    .loaderNao{
    	font-size:64px;
    	font-weight:bold;
    	color:#bb86fc;
    	padding:14px;
      background: linear-gradient(currentColor 0 0) bottom left / 0% 3px no-repeat;
      animation: loaderNaoKey 3s linear infinite;
    }
    @keyframes loaderNaoKey {
      100% {
        background-size: 100% 3px;
      }
    }
```
Un esempio completo di diversi metodi di loader combinando bootstrap con le icone boxicons:
```html
<!DOCTYPE html>
<html>
<head>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/css/bootstrap.min.css" rel="stylesheet">
    <link href="https://cdnjs.cloudflare.com/ajax/libs/boxicons/2.1.4/css/boxicons.min.css" rel="stylesheet">
    <style>
        .loader {
            font-size: 2rem;
        }
        .spin {
            animation: spin 2s linear infinite;
        }
        .pulse {
            animation: pulse 1.5s ease-in-out infinite;
        }
        .bounce {
            animation: bounce 1s ease infinite;
        }
        .horizontal-loader {
            width: 100%;
            height: 4px;
            background-color: #e9ecef;
            position: relative;
            overflow: hidden;
        }
        .horizontal-loader::after {
            content: '';
            position: absolute;
            width: 40%;
            height: 100%;
            background-color: #0d6efd;
            animation: horizontalLoad 1.5s infinite ease-in-out;
        }
        .vertical-dots {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 0.5rem;
        }
        .dot {
            width: 8px;
            height: 8px;
            background-color: #0d6efd;
            border-radius: 50%;
            animation: dotBounce 0.8s infinite;
        }
        .dot:nth-child(2) { animation-delay: 0.2s; }
        .dot:nth-child(3) { animation-delay: 0.4s; }
        .horizontal-dots {
            display: flex;
            gap: 0.5rem;
            justify-content: center;
        }
        .horizontal-dot {
            width: 8px;
            height: 8px;
            background-color: #0d6efd;
            border-radius: 50%;
            animation: dotPulse 1s infinite;
        }
        .horizontal-dot:nth-child(2) { animation-delay: 0.2s; }
        .horizontal-dot:nth-child(3) { animation-delay: 0.4s; }
        @keyframes spin {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
        @keyframes pulse {
            0% { transform: scale(1); opacity: 1; }
            50% { transform: scale(1.3); opacity: 0.7; }
            100% { transform: scale(1); opacity: 1; }
        }
        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-20px); }
        }
        @keyframes horizontalLoad {
            0% { left: -40%; }
            100% { left: 100%; }
        }
        @keyframes dotBounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }
        @keyframes dotPulse {
            0%, 100% { transform: scale(1); opacity: 1; }
            50% { transform: scale(1.5); opacity: 0.5; }
        }
        .loaderNao{
          font-size:64px;
          font-weight:bold;
          color:#bb86fc;
          padding:14px;
            background: linear-gradient(currentColor 0 0) bottom left / 0% 3px no-repeat;
            animation: loaderNaoKey 3s linear infinite;
        }
        @keyframes loaderNaoKey {
          100% {
            background-size: 100% 3px;
          }
        }
        .loaderNao2{
          border:16px solid black;
          border-radius:50%;
          border-top: 16px solid lightgray;
          width: 5rem;
          height:5rem;
          padding:1px;
          animation: loaderNaoKey2 2s linear infinite;
        }
        @keyframes loaderNaoKey2 {
          0% { transform: rotate(0deg); }
          100% { transform: rotate(360deg); }
        }
    </style>
</head>
<body class="bg-light">
    <div class="container py-5">
        <h1 class="text-center mb-5">Loader Animati con Boxicons</h1>
        <div class="row g-4 justify-content-center">
            <!-- Loader con rotazione -->
            <div class="col-md-4">
                <div class="card h-100 shadow-sm">
                    <div class="card-body text-center p-5">
                        <i class="bx bx-loader loader spin text-primary mb-3"></i>
                        <h5 class="card-title">Loader Rotante</h5>
                        <p class="card-text text-muted">Animazione di rotazione continua</p>
                    </div>
                </div>
            </div>
            <!-- Loader con pulsazione -->
            <div class="col-md-4">
                <div class="card h-100 shadow-sm">
                    <div class="card-body text-center p-5">
                        <i class="bx bxs-circle loader pulse text-primary mb-3"></i>
                        <h5 class="card-title">Loader Pulsante</h5>
                        <p class="card-text text-muted">Effetto di pulsazione</p>
                    </div>
                </div>
            </div>
            <!-- Loader con rimbalzo -->
            <div class="col-md-4">
                <div class="card h-100 shadow-sm">
                    <div class="card-body text-center p-5">
                        <i class="bx bxs-square loader bounce text-primary mb-3"></i>
                        <h5 class="card-title">Loader Rimbalzante</h5>
                        <p class="card-text text-muted">Animazione di rimbalzo</p>
                    </div>
                </div>
            </div>
            <!-- Loader orizzontale -->
            <div class="col-md-6">
                <div class="card h-100 shadow-sm">
                    <div class="card-body p-5">
                        <div class="horizontal-loader mb-3"></div>
                        <h5 class="card-title text-center">Loader Orizzontale</h5>
                        <p class="card-text text-muted text-center">Barra di caricamento orizzontale</p>
                    </div>
                </div>
            </div>
            <!-- Loader verticale con punti -->
            <div class="col-md-3">
                <div class="card h-100 shadow-sm">
                    <div class="card-body text-center p-5">
                        <div class="vertical-dots mb-3">
                            <div class="dot"></div>
                            <div class="dot"></div>
                            <div class="dot"></div>
                        </div>
                        <h5 class="card-title">Loader Verticale</h5>
                        <p class="card-text text-muted">Punti rimbalzanti verticali</p>
                    </div>
                </div>
            </div>
            <!-- Loader orizzontale con punti -->
            <div class="col-md-3">
                <div class="card h-100 shadow-sm">
                    <div class="card-body text-center p-5">
                        <div class="horizontal-dots mb-3">
                            <div class="horizontal-dot"></div>
                            <div class="horizontal-dot"></div>
                            <div class="horizontal-dot"></div>
                        </div>
                        <h5 class="card-title">Loader Orizzontale Punti</h5>
                        <p class="card-text text-muted">Punti pulsanti orizzontali</p>
                    </div>
                </div>
            </div>
            <div class="col-md-10">
                <div class="card h-100 shadow-sm">
                    <div class="card-body text-center p-5">
                      <div class="loaderNao">Loading ...</div>
                    </div>
                </div>
            </div>
            <div class="col-md-2">
                <div class="card h-100 shadow-sm">
                    <div class="card-body text-center p-5">
                      <div class="loaderNao2"></div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</body>
</html>
```

## Datepicker
La gestione delle date rappresenta uno degli aspetti più frequenti nello sviluppo di applicazioni web moderne. Che si tratti di prenotazioni, pianificazione di eventi o selezione di periodi temporali, la necessità di fornire agli utenti strumenti intuitivi e funzionali per la scelta delle date è diventata una priorità nel design dell'esperienza utente. Le interfacce tradizionali spesso si limitano a semplici campi di input che richiedono la digitazione manuale delle date, approccio che può generare errori di formato e frustrazioni negli utenti. In risposta a questa problematica, l'integrazione di componenti datepicker all'interno di finestre modali offre una soluzione che combina accessibilità, controllo e validazione automatica.


L'implementazione di una modal dotata di datepicker jQuery UI rappresenta un equilibrio tra funzionalità avanzate e semplicità d'uso. Questa soluzione consente di sfruttare le capacità di localizzazione, validazione e personalizzazione offerte dalla libreria jQuery UI, mantenendo al contempo un'interfaccia pulita e non invasiva per l'utente finale. Nel presente articolo verrà analizzata una implementazione pratica che dimostra come integrare efficacemente questi componenti, evidenziando le scelte tecniche adottate e i benefici derivanti dall'utilizzo di questa architettura nell'ambito dello sviluppo web front-end.
Codice header:
```html
<!-- Bootstrap 5 CSS -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/css/bootstrap.min.css" rel="stylesheet">
<!-- jQuery e jQuery UI CSS/JS -->
<link rel="stylesheet" href="https://code.jquery.com/ui/1.14.2/themes/ui-lightness/jquery-ui.css">
<script src="https://code.jquery.com/jquery-4.0.0.min.js"></script>
<script src="https://code.jquery.com/ui/1.14.2/jquery-ui.min.js"></script>
<!-- Bootstrap 5 JS -->
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.9/dist/js/bootstrap.bundle.min.js"></script>
<!-- Localizzazione italiana per jQuery UI -->
<script src="https://cdn.jsdelivr.net/npm/jquery-ui@1.14.2/ui/i18n/datepicker-it.js"></script>
<style>
    .date-input-group input {
        transition: border-color 0.3s;
    }
    .date-input-group input:focus {
        outline: none;
        border-color: #0d6efd;
        box-shadow: 0 0 0 0.25rem rgba(13, 110, 253, 0.25);
    }
    .result-container {
        display: none;
    }
    .date-card {
        border-left: 4px solid #0d6efd;
    }
    /* Personalizzazione jQuery UI Datepicker */
    .ui-datepicker {
        font-size: 14px;
        border-radius: 8px;
        box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
        z-index: 9999;
    }
    .ui-datepicker-header {
        border-radius: 6px 6px 0 0;
    }
    /* Assicura che il datepicker sia sopra la modal di Bootstrap */
    .ui-datepicker {
        z-index: 1070 !important;
    }
</style>
```
Codice HTML:
```html
    <h1 class="display-5 mb-4">Modal con jQuery Datepicker e Bootstrap 5</h1>
    <p class="lead">Clicca il pulsante per aprire la modal e selezionare un periodo di date.</p>
    ...
    <button type="button" class="btn btn-success btn-lg" data-bs-toggle="modal" data-bs-target="#dateModal">
      Seleziona Periodo
    </button>
    ...

    <!-- Container per i risultati -->
    <div id="resultContainer" class="result-container mt-4">
        <div class="card">
            <div class="card-header bg-primary text-white">
                <h5 class="card-title mb-0">Periodo Selezionato</h5>
            </div>
            <div class="card-body">
                <div class="row">
                    <div class="col-md-6">
                        <div class="date-card bg-light p-3 rounded">
                            <strong class="d-block text-primary">Data di Inizio:</strong>
                            <span id="selectedStartDate" class="fs-6"></span>
                        </div>
                    </div>
                    <div class="col-md-6">
                        <div class="date-card bg-light p-3 rounded">
                            <strong class="d-block text-primary">Data di Fine:</strong>
                            <span id="selectedEndDate" class="fs-6"></span>
                        </div>
                    </div>
                </div>
                <div class="mt-3 p-2 bg-info bg-opacity-10 rounded">
                    <strong class="text-info">Durata:</strong> <span id="duration"></span>
                </div>
            </div>
        </div>
    </div>
    ...
    <div class="modal fade" id="dateModal" tabindex="-1" aria-labelledby="dateModalLabel" aria-hidden="true">
        <div class="modal-dialog modal-lg">
            <div class="modal-content">
                <div class="modal-header bg-primary text-white">
                    <h1 class="modal-title fs-5" id="dateModalLabel">Seleziona Periodo</h1>
                    <button type="button" class="btn-close btn-close-white" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>

                <div class="modal-body">
                    <div class="row g-3">
                        <div class="col-md-6">
                            <div class="date-input-group">
                                <label for="startDate" class="form-label fw-bold">Data di Inizio</label>
                                <input type="text" class="form-control form-control-lg" id="startDate" name="startDate" readonly placeholder="Seleziona data inizio">
                            </div>
                        </div>

                        <div class="col-md-6">
                            <div class="date-input-group">
                                <label for="endDate" class="form-label fw-bold">Data di Fine</label>
                                <input type="text" class="form-control form-control-lg" id="endDate" name="endDate" readonly placeholder="Seleziona data fine">
                            </div>
                        </div>
                    </div>
                </div>

                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Annulla</button>
                    <button type="button" class="btn btn-outline-secondary" onclick="clearDates()">Pulisci</button>
                    <button type="button" class="btn btn-primary" onclick="saveDates()">Conferma</button>
                </div>
            </div>
        </div>
    </div> 
```
Codice Javascript:
```javascript
$(document).ready(function() {
    // Configurazione globale per jQuery UI Datepicker in italiano
    $.datepicker.setDefaults($.datepicker.regional['it']);

    // Inizializzazione dei datepicker
    $("#startDate").datepicker({
        dateFormat: 'dd/mm/yy',
        minDate: 0, // Non permette date passate
        maxDate: '+2y', // Massimo 2 anni nel futuro
        showButtonPanel: true,
        changeMonth: true,
        changeYear: true,
        onSelect: function(selectedDate) {
            // Aggiorna la data minima per il campo "data di fine"
            var minDate = $(this).datepicker('getDate');
            $("#endDate").datepicker('option', 'minDate', minDate);

            // Se la data di fine è precedente a quella di inizio, la svuota
            var endDate = $("#endDate").datepicker('getDate');
            if (endDate && endDate < minDate) {
                $("#endDate").val('');
            }
        }
    });

    $("#endDate").datepicker({
        dateFormat: 'dd/mm/yy',
        minDate: 0,
        maxDate: '+2y',
        showButtonPanel: true,
        changeMonth: true,
        changeYear: true,
        onSelect: function(selectedDate) {
            // Aggiorna la data massima per il campo "data di inizio"
            var maxDate = $(this).datepicker('getDate');
            $("#startDate").datepicker('option', 'maxDate', maxDate);
        }
    });

    // Gestione eventi Bootstrap modal
    $('#dateModal').on('shown.bs.modal', function () {
        // Modal aperta - puoi aggiungere logica se necessario
    });

    $('#dateModal').on('hidden.bs.modal', function () {
        // Modal chiusa - puoi aggiungere logica se necessario
    });
});

// Funzione per pulire le date
function clearDates() {
    $('#startDate, #endDate').val('');
    // Reset delle opzioni min/max date
    $("#startDate").datepicker('option', {minDate: 0, maxDate: '+2y'});
    $("#endDate").datepicker('option', {minDate: 0, maxDate: '+2y'});
}

// Funzione per salvare le date
function saveDates() {
    const startDate = $('#startDate').val();
    const endDate = $('#endDate').val();

    if (!startDate || !endDate) {
        // Usa il toast di Bootstrap per gli avvisi
        showToast('Per favore seleziona entrambe le date', 'warning');
        return;
    }

    // Calcola la durata
    const start = $("#startDate").datepicker('getDate');
    const end = $("#endDate").datepicker('getDate');
    const diffTime = Math.abs(end - start);
    const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24)) + 1; // +1 per includere entrambi i giorni

    // Mostra i risultati
    $('#selectedStartDate').text(startDate);
    $('#selectedEndDate').text(endDate);
    $('#duration').text(diffDays + ' giorni');

    $('#resultContainer').slideDown(400);

    // Chiudi la modal usando Bootstrap
    var modal = bootstrap.Modal.getInstance(document.getElementById('dateModal'));
    modal.hide();

    // Scroll verso i risultati
    $('html, body').animate({
        scrollTop: $("#resultContainer").offset().top - 20
    }, 500);

}
```

- nota: le versioni indicate nell'header (Bootstrap 5.3.9, jQuery 4.0 e jQuery UI 1.14) sono le più recenti al momento della scrittura, conviene sempre verificare le ultime versioni disponibili nei siti ufficiali; il file della localizzazione italiana viene caricato dal pacchetto ufficiale di jQuery UI pubblicato su jsDelivr.

Da notare che oggi tutti i browser moderni mettono a disposizione un selettore di date nativo, senza bisogno di librerie esterne, con il tipo di input `date`: il calendario viene disegnato dal browser nella lingua del sistema operativo, sugli smartphone usa il selettore del sistema (molto comodo con il touch) e il valore restituito è sempre nel formato standard `AAAA-MM-GG`, indipendentemente da come viene visualizzato:
```html
<label for="dataInizio" class="form-label">Data inizio</label>
<input type="date" id="dataInizio" class="form-control" min="2024-01-01" max="2030-12-31" required>
```
gli attributi `min` e `max` limitano le date selezionabili, mentre esistono anche i tipi `datetime-local` (data e ora), `time` (solo ora) e `month` (mese e anno). Il limite del selettore nativo è che il suo aspetto grafico non è personalizzabile con il CSS, per questo motivo librerie come jQuery UI restano utili quando serve un calendario con una grafica coordinata con il resto del sito o con funzionalità particolari (come la disabilitazione dei giorni festivi).

## Login responsive
Creare una pagina di **login responsive** è fondamentale per garantire un'esperienza utente ottimale su tutti i dispositivi, dai desktop ai tablet agli smartphone, assicurando che gli utenti possano accedere facilmente al servizio indipendentemente dal dispositivo utilizzato. 


Sviluppare una pagina di login responsive può essere complesso perché richiede di bilanciare sicurezza, usabilità e design, gestendo contemporaneamente diversi breakpoint, dimensioni di schermo, metodi di input touch e considerazioni di accessibilità per utenti con disabilità.

Mantenere HTML e CSS separati è una best practice che migliora la manutenibilità del codice, facilita la collaborazione tra sviluppatori e designer, permette il riutilizzo degli stili su più pagine e rende più semplice modificare l'aspetto visuale senza toccare la struttura del contenuto.

```html
  <body>
    <div class="container">
      <div class="form-box login">
        <form action="">
          <h1>login</h1>
          <div class="input-box">
            <input type="text" placeholder="Username" required>
            <i class='bx bxs-user' ></i>
          </div>
          <div class="input-box">
            <input type="password" placeholder="Password" required>
            <i class='bx bx-lock-alt' ></i>
          </div>
          <div class="forgot-link">
            <a href="#">Forgot password</a>
          </div>
          <button type="submit" class="btn">Login</button>
          <p>or login with social platform</p>
          <div class="social-icons">
            <a href="#"><i class='bx bxl-google' ></i></a>
            <a href="#"><i class='bx bxl-facebook' ></i></a>
            <a href="#"><i class='bx bxl-github' ></i></a>
            <a href="#"><i class='bx bxl-linkedin' ></i></a>
          </div>
        </form>
      </div>
      <div class="form-box register">
        <form action="">
          <h1>Registration</h1>
          <div class="input-box">
            <input type="text" placeholder="Username" required>
            <i class='bx bxs-user' ></i>
          </div>
          <div class="input-box">
            <input type="email" placeholder="Email" required>
            <i class='bx bxs-envelope' ></i>
          </div>
          <div class="input-box">
            <input type="password" placeholder="Password" required>
            <i class='bx bx-lock-alt' ></i>
          </div>
          <button type="submit" class="btn">Register</button>
          <p>or register with social platform</p>
          <div class="social-icons">
            <a href="#"><i class='bx bxl-google' ></i></a>
            ...
        </form>
      </div>
      <div class="toggle-box">
        <div class="toggle-panel toggle-left">
          <h1>Ciao, benvenuto!</h1>
          <p>Don't have an account?</p>
          <button class="btn register-btn">Register</button>
        </div>
        <div class="toggle-panel toggle-right">
          <h1>Bentornato!</h1>
          <p>Already have an account?</p>
          <button class="btn login-btn">Login</button>
        </div>
      </div>
    </div>
    <script>
      const container=document.querySelector(".container");
      const registerBtn=document.querySelector(".register-btn");
      const loginBtn=document.querySelector(".login-btn");
      registerBtn.addEventListener('click', () => {
        container.classList.add('active');
      });
      loginBtn.addEventListener('click', () => {
        container.classList.remove('active');
      });
    </script>
  </body>
```
Ma è necessario rendere questo esempio graficamente accattivante, inevitabilmente bisogna anche gestire il comportamento responsivo della pagina con CSS e le media-queries, si riporta un esempio
```css
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;700&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing:border-box;
  font-family:'Poppins',sans-serif;
}
body{
  display:flex;
  justify-content:center;
  align-items:center;
  min-height:100vh;
  background:linear-gradient(to right, #e2e2e2 , #c9d6fa);
}
.container{
  position:relative;
  width:800px;
  height:500px;
  background: #ffffff;
  border-radius:30px;
  box-shadow: 0 0 30px rgba(0,0,0,.2);
  overflow: hidden;
  margin:20px;
}
.form-box{
  position:absolute;
  right:0px;
  width:50%;
  height:100%;
            /* background: seagreen;*/
  display:flex;
  align-items:center;
  color:#333333;
  text-align:center;
  padding:40px;
  z-index:1;
  transition:.6s ease-in-out 1.2s;
}
.container.active .form-box{
  right:50%;
}

form {
  width:100%;
}
.container h1 {
  font-size:36px;
  margin:-10px 0;
}
.input-box{
  position:relative;
  margin:30px 0;
}
.input-box input {
  width:100%;
  padding:13px 50px 13px 20px;
  background:#eeeeee;
  border-radius:8px;
  border:none;
  outline:none;
  font-size:16px;
  color:#333333;
  font-weight:500;
}
.input-box input::placeholder{
  color:#888888;
  font-weight:400;
}
.input-box i {
  position:absolute;
  right:20px;
  top:50%;
  transform: translateY(-50%);
  font-size:20px;
  color:#828282;
}
.forgot-link{
  margin: -15px 0 15px;
}
.forgot-link a {
  font-size:15px;
  color:#888888;
  text-decoration:none;
}
.btn {
  width:100%;
  height:48px;
  background:#7494ec;
  border-radius:8px;
  box-shadow:0 0 10px rgba(0,0,0,.1);
  border:none;
  cursor:pointer;
  font-size:16px;
  color:#ffffff;
  font-weight:600;
}
.container p{
  font-size:14.5px;
  margin:15px 0;
}
.social-icons{
  display: flex;
  justify-content: center;;
}
.social-icons a{
  display:inline-flex;
  padding:10px;
  border: 2px solid #999999;
  border-radius:8px;
  font-size:24px;
  color:#aaaaaa;
  text-decoration:none;
  margin:0 8px;
}

.form-box.register{
  visibility: hidden;
}
.container.active .form-box.register{
  visibility: visible;
  z-index: 3;
}

.toggle-box{
  position:absolute;
  width:100%;
  height:100%;
}
.toggle-panel{
  position:absolute;
  width:50%;
  height:100%;
  color:white;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  z-index:2;
  transition: .6s ease-in-out;
}
.toggle-panel p{
  margin-bottom:20px;
}
.toggle-panel .btn{
  width:160px;
  height:46px;
  background: transparent;
  border:2px solid white;
  box-shadow:none;
}
.toggle-box::before{
  content:'';
  position:absolute;
  width:300%;
  height:100%;
  background: #4794ec;
  z-index:2;
  left:-250%;
  border-radius: 30px;/*ex 150px*/
  transition: 1.8s ease-in-out;
}
.toggle-panel.toggle-left{
  left:0;
  transition-delay: 1.2s;
}
.container.active .toggle-panel.toggle-left{
  left:-50%;
  transition-delay: .6s;
}
.container.active .toggle-panel.toggle-right{
  right:0;
  transition-delay: 1.2s;
}
.container.active .login{
  display: none;
}

.toggle-panel.toggle-right{
  right:-50%;
  transition-delay: .6s;
}
.container.active .toggle-box::before{
  left:50%;
}

@media screen and (max-width:650px){
  .container {
    height:calc(100vh - 40px);
  }
  .form-box{
    width:100%;
    height:70%;
    bottom:0;
  }
  .container.active .form-box{
    right:0;
    bottom:30%;
  }

  .toggle-box::before{
    left:0;
    width:100%;
    height:300%;
    top:-270%;
  }

  .container.active .toggle-box::before{
    top:70%;
    left:0;
  }

  .toggle-panel{
    width:100%;
    height:30%;

  }
  .toggle-panel.toggle-left{
    top:0;
  }
  .container.active .toggle-panel.toggle-left{
    left:0;
    top:-30%;
  }
  .toggle-panel.toggle-right{
    right:0;
    bottom:-30%;
  }
  .container.active .toggle-panel.toggle-right{
   bottom:0; 
  }
}

@media screen and (max-width:650px){
  .form-box{
    padding:20px;
  }
  .toggle-panel h1{
    font-size:30px;
  }
}
```


## Broadcast
Il Broadcast in JavaScript è implementato attraverso il [BroadcastChannel API](https://developer.mozilla.org/en-US/docs/Web/API/Broadcast_Channel_API), che permette la comunicazione tra diverse finestre, tab, iframe o worker che appartengono alla stessa origine (stesso dominio). È come un sistema di messaggistica che permette di inviare messaggi a tutti i "listener" interessati. Esempio preso spunto dal [video](https://www.youtube.com/watch?v=l-tJt0S4kgE).
Ecco un esempio pratico di utilizzo:
```html
<!DOCTYPE html>
<html lang="">
  <head>
    <meta charset="utf-8">
    <title></title>
    <style>
      .hidden{display: none;}
    </style>
  </head>
  <body>
    <header></header>
    <main>
      <div class="warning hidden" id="warning">
        <h2>Warning</h2>
        <p>Hai aperto la pagina in un'altra tab!</p>
      </div>
      <div id="whatsapp-container" class="whatsapp-container">
        <h2>Whatsapp</h2>
        <p>Questa è la pagina di whatsapp</p>
      </div>
    </main>
    <footer></footer>
    <script>
      const warningElement = document.getElementById('warning');
      const whatsappContainerElem= document.getElementById('whatsapp-container');
      const broadcast = new BroadcastChannel('whatsapp-tab');
      broadcast.postMessage("new-tab");
      console.log(" broadcast message sent")
      broadcast.onmessage = (event) => {
        console.log(" broadcast message received " + event.data);
        if(event.data === 'new-tab') {
          warningElement.classList.remove("hidden");
          whatsappContainerElem.classList.add("hidden");
        }
      }
    </script>
  </body>
</html>
```
## WebSocket-Chat
Il Broadcast Channel funziona solo tra finestre/tab dello stesso browser. Non può comunicare tra browser diversi (per esempio tra Chrome e Firefox) per motivi di sicurezza e privacy. Se hai bisogno di comunicare tra browser diversi, dovresti considerare alternative come WebSocket per comunicazione real-time attraverso un server. I comandi per installare un ws con node e npm:
```bash
mkdir websocket-server
cd websocket-server
npm init -y
npm install ws
node server.js
```
Il codice di esempio che implementa WebSocket potrebbe essere:
```javascript
const WebSocket = require('ws');
// Crea un server WebSocket sulla porta 8088
const wss = new WebSocket.Server({ port: 8088 });
// Tiene traccia dei client connessi e dei nomi utente
let connectedClients = new Set();
let activeUsernames = new Set();
// Gestisce le nuove connessioni
wss.on('connection', (ws, req) => {
    let username = null;
    // Gestisce i messaggi ricevuti
    ws.on('message', (message) => {
        try {
            const data = JSON.parse(message);
            // Gestisce il login
            if (data.type === 'login') {
                if (activeUsernames.has(data.username)) {
                    ws.send(JSON.stringify({
                        type: 'login_response',
                        success: false,
                        message: 'Username già in uso'
                    }));
                    return;
                }
                username = data.username;
                activeUsernames.add(username);
                connectedClients.add(ws);
                ws.send(JSON.stringify({
                    type: 'login_response',
                    success: true,
                    message: 'Login effettuato con successo'
                }));
                // Notifica tutti della nuova connessione
                broadcastMessage({
                    type: 'system',
                    message: `${username} è entrato nella chat`
                });
                console.log(`${username} si è connesso. Totale utenti: ${activeUsernames.size}`);
                return;
            }
            // Gestisce i messaggi normali
            if (username && data.type === 'message') {
                broadcastMessage({
                    type: 'message',
                    username: username,
                    message: data.message
                });
            }
        } catch (error) {
            console.error('Errore nella gestione del messaggio:', error);
        }
    });
    // Gestisce la disconnessione
    ws.on('close', () => {
        if (username) {
            activeUsernames.delete(username);
            connectedClients.delete(ws);
            
            broadcastMessage({
                type: 'system',
                message: `${username} ha lasciato la chat`
            });

            console.log(`${username} si è disconnesso. Totale utenti: ${activeUsernames.size}`);
        }
    });
    // Gestisce gli errori
    ws.on('error', (error) => {
        console.error('Errore WebSocket:', error);
        if (username) {
            activeUsernames.delete(username);
            connectedClients.delete(ws);
        }
    });
});
// Funzione per inviare messaggi a tutti i client
function broadcastMessage(message) {
    const messageString = JSON.stringify(message);
    connectedClients.forEach((client) => {
        if (client.readyState === WebSocket.OPEN) {
            client.send(messageString);
        }
    });
}
// Log quando il server si avvia
console.log('Server WebSocket in ascolto sulla porta 8088');
// Gestisce gli errori del server
wss.on('error', (error) => {
    console.error('Errore del server:', error);
});
// Pulizia alla chiusura del server
process.on('SIGTERM', () => {
    console.log('Chiusura del server...');
    wss.close(() => {
        console.log('Server chiuso');
        process.exit(0);
    });
});
```
Il client si collega al websocket con un metodo specifico (da notare che l'indirizzo `ws://` indica una connessione non cifrata, adatta solo per le prove in locale, mentre in produzione bisogna usare una connessione cifrata con l'indirizzo `wss://`, come per il protocollo https):
```javascript
// Connetti al WebSocket
function connectWebSocket() {
    ws = new WebSocket('ws://localhost:8088');
    ws.onopen = () => {
        login(username);
    };
    ws.onclose = () => {
        document.getElementById('statusText').textContent = 'Disconnesso';
        document.getElementById('statusText').classList.remove('text-green-200');
        disableChat();
        setTimeout(connectWebSocket, 3000);
    };
    ws.onerror = (error) => {
        console.error('WebSocket Error:', error);
        disableChat();
    };
    ws.onmessage = (event) => {
        const data = JSON.parse(event.data);
        switch(data.type) {
            case 'login_response':
                handleLoginResponse(data);
                break;
            case 'message':
                handleChatMessage(data);
                break;
            case 'system':
                addSystemMessage(data.message);
                break;
        }
    };
}
```


# &lt; AlNao /&gt;
Tutti i codici sorgente e le informazioni presenti in questo repository sono frutto di un attento e paziente lavoro di sviluppo da parte di AlNao, che si è impegnato a verificarne la correttezza nella misura massima possibile. Qualora parte del codice o dei contenuti sia stato tratto da fonti esterne, la relativa provenienza viene sempre citata, nel rispetto della trasparenza e della proprietà intellettuale. 


Alcuni contenuti e porzioni di codice presenti in questo repository sono stati realizzati anche grazie al supporto di strumenti di intelligenza artificiale, il cui contributo ha permesso di arricchire e velocizzare la produzione del materiale. Ogni informazione e frammento di codice è stato comunque attentamente verificato e validato, con l’obiettivo di garantire la massima qualità e affidabilità dei contenuti offerti. 


Per ulteriori dettagli, approfondimenti o richieste di chiarimento, si invita a consultare il sito [AlNao.it](https://www.alnao.it/).


## License
Made with ❤️ by <a href="https://www.alnao.it">AlNao</a>
&bull; 
Public projects 
<a href="https://www.gnu.org/licenses/gpl-3.0"  valign="middle"> <img src="https://img.shields.io/badge/License-GPL%20v3-blue?style=plastic" alt="GPL v3" valign="middle" /></a>
*Free Software!*


Il software è distribuito secondo i termini della GNU General Public License v3.0. L'uso, la modifica e la ridistribuzione sono consentiti, a condizione che ogni copia o lavoro derivato sia rilasciato con la stessa licenza. Il contenuto è fornito "così com'è", senza alcuna garanzia, esplicita o implicita.


The software is distributed under the terms of the GNU General Public License v3.0. Use, modification, and redistribution are permitted, provided that any copy or derivative work is released under the same license. The content is provided "as is", without any warranty, express or implied.
