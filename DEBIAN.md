# AlNao Debian Handbook
  <!--<img src="https://www.debian.org/Pics/debian-logo-1024x576.png" width="200"> -->
  <p align="center">
    <img src="https://img.shields.io/badge/Linux-BBCCEE?style=for-the-badge&logo=Linux&logoColor=black" height=60/>
    <img src="https://img.shields.io/badge/Debian-A81D33?style=for-the-badge&logo=Debian&logoColor=white" height=60/>
  </p>


Questo README raccoglie una selezione di articoli tecnici originariamente pubblicati nel blog personale [alnao.it](https://www.alnao.it), sono qui proposti in formato Markdown per renderli facilmente consultabili. Tutti i codici sorgente e le informazioni presenti in questo repository sono frutto di un attento e paziente lavoro di sviluppo da parte di [AlNao](https://www.alnao.it), che si è impegnato a verificarne la correttezza nella massima misura possibile.


In questa pagina sono elencati tutti gli articoli riguardo a **GNU Linux Debian** alla versione 13 chiamata **Trixie**. Tutti i dettagli su questa release sono disponibili nella [wiki ufficiale](https://www.debian.org/releases/trixie/) e nella [release notes](https://www.debian.org/releases/trixie/release-notes/index.it.html), la versione di riferimento è la 13.2 ma il documento è adatto anche a versioni precedenti di Debian fino alla *mitica* 3.1 Sarge.


# Indice
- [Introduzione](#Introduzione)
  - [Cosa, dove, come e perché](#Cosa-dove-come-e-perché)
- [Come installare Debian](#Come-installare-Debian)
- [Come gestire il sistema](#Come-gestire-il-sistema)
  - [Come gestire i file e le partizioni](#Come-gestire-i-file-e-le-partizioni)
    - [Gestione dei permessi](#Gestione-dei-permessi)
    - [Il mounting](#Il-mounting)
  - [Come gestire i pacchetti](#Come-gestire-i-pacchetti)
  - [Il pannello di controllo WebMin](#Il-pannello-di-controllo-WebMin)
- [Come gestire i desktop e le applicazioni](#Come-gestire-i-desktop-e-le-applicazioni)
  - [Gestione e installazione applicazioni](#Gestione-e-installazione-applicazioni)
  - [Editor di testo](#Editor-di-testo)
  - [Compressione ZIP e simili](#Compressione-ZIP-e-simili)
  - [Browser e mail](#Browser-e-mail)
  - [Applicazioni multimediali](#Applicazioni-multimediali)
  - [Dropbox](#Dropbox)
  - [Giochi e Steam](#Giochi-e-steam)
- [Come gestire i demoni di Debian](#Come-gestire-i-demoni-di-Debian)
  - [Sistema di stampa CUPS](#Sistema-di-stampa-CUPS)
  - [Condivisioni di rete con Samba](#Condivisioni-di-rete-con-Samba)
  - [I RunLevel](#I-RunLevel)
  - [Schedulazioni con Cron](#Schedulazioni-con-Cron)
  - [LAMP](#LAMP)
    - [Apache](#Apache)
    - [MySQL](#MySQL)
    - [Nginx](#Nginx)
  - [Database](#Database)
    - [PostgreSQL](#PostgreSQL)
    - [MongoDB](#MongoDB)
  - [Accesso e controllo remoto](#Accesso-e-Controllo-remoto)
  - [Monitoraggio e Logging](#Monitoraggio-e-Logging)
- [Programmazione in Debian](#Programmazione-in-Debian)
  - [Ambienti di sviluppo](#Ambienti-di-sviluppo)
  - [Bash & scripting](#Bash-e-scripting)
  - [C & C++](#C)
  - [Python](#Python)
  - [LaTeX](#LaTeX)
  - [Node e NPM](#Node-e-NPM)
  - [Java e Tomcat](#Java-e-Tomcat)
  - [GIT](#GIT)
    - [Jenkins](#Jenkins)
  - [Postman e Bruno](#Postman-e-Bruno)
  - [Docker](#Docker)
    - [Esempio con Pgadmin4](#Esempio-con-Pgadmin4)
    - [Configurazione di rete di Docker](#Configurazione-di-rete-di-Docker)
    - [Creazione ed avvio di una immagine](#Creazione-ed-avvio-di-una-immagine)
    - [Docker compose](#Docker-compose)
    - [Kubernetes](#Kubernetes)
    - [Minikube](#Minikube)
    - [Helm](#Helm)
    - [Portainer](#Portainer)
  - [Cloud](#Cloud)
      - [AWS](#AWS)
        - [Gestione EC2 con Debian](#Gestione-EC2-con-Debian)
        - [Creazione di un proxy con Ec2](#Creazione-di-un-proxy-con-Ec2)
        - [Montare un bucket S3 con Mountpoint](#Montare-un-bucket-S3-con-Mountpoint)
      - [Azure](#Azure)
      - [Terraform](#Terraform)
      - [Cloudflare WARP](#Cloudflare-WARP)
  - [Android](#Android)
  - [Blockchain](#Blockchain)
  - [Intelligenza artificiale](#Intelligenza-artificiale)
      - [LibreTranslate](#LibreTranslate)
      - [Llama e Ollama](#Llama-e-Ollama)
      - [GitHub copilot](#github-copilot)
      - [Assistenti AI da terminale](#Assistenti-AI-da-terminale)
- [I comandi della shell](#I-comandi-della-shell)
  - [Configurazione del Path e alias](#Configurazione-del-Path-e-alias)
  - [Operazioni su files](#Operazioni-su-files)
  - [Manipolazione video](#Manipolazione-video)
  - [Il bootloader GRUB](#Il-bootloader-GRUB)
  - [Gestione del cestino](#Gestione-del-cestino)
  - [Il comando Sudo](#Il-comando-Sudo)
  - [Comandi per il controllo del sistema](#Comandi-per-il-controllo-del-sistema)
  - [Configurazione di rete](#Configurazione-di-rete)
  - [Gestione dei backup](#Gestione-dei-backup)
  - [Gestione delle macchine virtuali](#Gestione-delle-macchine-virtuali)
  - [Notify e Zenity](#Notify-e-Zenity)
  - [Creazione di un demone](#Creazione-di-un-demone)
  - [Come preparare una chiavetta USB avviabile su e con Debian](#Come-preparare-una-chiavetta-USB-avviabile-su-e-con-Debian)
  - [Come recuperare una chiavetta USB corrotta](#Come-recuperare-una-chiavetta-USB-corrotta)

# Introduzione

Questo documento nasce dalla personale esigenza di avere un registro delle attività eseguite negli anni per la gestione dei sistemi GNU Linux e Debian, sia in ambito professionale sia in ambito personale. La necessità di riordinare il contenuto di grossi blocchi di appunti sparsi e raccolte di pagine web mi ha portato a scrivere un vero documento ordinato che negli anni si è evoluto visti i numerosi e frequenti aggiornamenti. 

Il documento è pensato come un vero e proprio “taccuino di bordo”: raccoglie procedure, trucchi, comandi e soluzioni ai problemi più comuni, frutto di esperienze personali e di una continua attività di aggiornamento. Non troverai slogan o confronti inutili con altri sistemi operativi, ma solo ciò che serve davvero per installare, configurare e mantenere Debian efficiente, sicuro e adatto alle tue esigenze, sia in ambito desktop che server.

Il documento viene aggiornato dal 2006, anno di scrittura della prima versione della *mitica* Debian 3.1 Sarge e ogni due anni riceve una revisione completa in corrispondenza dell'uscita della nuova versione del sistema operativo Debian. Questa revisione del documento fa riferimento alla versione 13 di Debian, le precedenti versioni erano in formato PDF disponibili nel sito web [alnao.it](https://www.alnao.it/). In maniera molto ambiziosa l'ho chiamato manuale, persino Handbook nelle vecchie versioni in lingua inglese. Le varie versioni sono sempre state pubblicate su blog o su documenti pubblici, seguendo lo spirito base del mondo Open-source e GNU Linux. Rispetto alle precedenti versioni, questa versione è scritta in formato MD. 

La redazione di questo documento è stata condotta nei ritagli di tempo libero, talvolta con il supporto di strumenti automatici e/o di intelligenze artificiali, sempre senza alcun fine di lucro. Nonostante l'impegno costante nel correggere errori di grammatica e battitura, nonché nel perseguire chiarezza espositiva e coerenza, è possibile che siano ancora presenti imprecisioni, refusi e/o ripetizioni. Si sottolinea il carattere amatoriale di questo manuale, che non ambisce a fornire una trattazione esaustiva o definitiva, ma piuttosto una guida pratica e orientativa. Le procedure e le informazioni riportate sono state verificate nella maggior parte dei casi, tuttavia possono esistere guide o documentazioni più dettagliate e specialistiche. Non si intende, pertanto, offrire una descrizione universalmente valida del metodo migliore per installare e configurare un sistema perfettamente funzionante, ma condividere un percorso di apprendimento e ottimizzazione maturato nel tempo.

Questo documento è stato concepito principalmente come guida di riferimento per attività di programmazione e sviluppo su sistemi GNU/Linux e Debian ma i contenuti sono strutturati in modo da risultare accessibili e utili anche a chi non possiede competenze specifiche di programmazione. Le procedure, i consigli e le spiegazioni tecniche sono *pensati* per accompagnare sia il professionista sia l’utente alle prime armi.

## Cosa, dove, come e perché
*Cosa*: La differenza tra ciò che è un sistema operativo e ciò che è un applicativo assume contorni talvolta chiari e meno chiari e sfumati: nei sistemi tradizionali, come Microsoft Windows o Apple macOS, si tende a tracciare una linea netta tra il cuore del sistema e i programmi accessori, nel mondo GNU Linux questa separazione si dissolve spesso con componenti che collaborano. Il *Kernel Linux*, può essere identificato come il sistema operativo ma molti componenti possono essere identificati come parti del sistema operativo nonostante siano pacchetti separati con nomi specifici. Grazie alla filosofia dei repository e dei mirror ufficiali, è possibile arricchire i sistemi con decine di migliaia di nuovi componenti senza mai dover ricorrere a fonti esterne di dubbia provenienza. In questo scenario, Debian si distingue per la ricchezza e la varietà del suo repertorio offrendo oltre 69.000 pacchetti e circa 10.000 programmi differenti.

*Dove*: L’installazione di GNU/Linux, e in particolare di Debian, non conosce confini rigidi: che si tratti di un personal computer di ultima generazione, di un notebook ormai prossimo alla pensione o di una workstation dedicata, la flessibilità del sistema consente di convivere pacificamente con altri sistemi operativi già presenti. Alcune distribuzioni permettono di condividere la stessa partizione tra più sistemi operativi installati. Le comunità e le aziende che curano le distribuzioni GNU/Linux mettono a disposizione supporti di installazione come DVD, immagini ISO e mirror web, consentendo di accedere rapidamente al sistema desiderato. Ogni distribuzione possiede le proprie peculiarità, ma il cuore pulsante, il Kernel Linux, rimane invariato, garantendo una base solida e affidabile su cui costruire qualsiasi esperienza d’uso. In questo manuale si è scelto di concentrare l’attenzione su Debian, ma molte delle indicazioni e dei suggerimenti qui raccolti possono essere utilmente applicati anche a distribuzioni derivate, come Ubuntu, mentre per altre distribuzioni le procedure potrebbero richiedere adattamenti consistenti.

*Come*: L’universo GNU/Linux, e in particolare in Debian, richiede una costante attenzione della differenza tra maiuscole e minuscole: la *case sensitivity* rappresenta una delle prime e più importanti lezioni che ogni utilizzatore deve imparare. Ogni carattere digitato, ogni percorso inserito, ogni nome di file o directory, assume un significato preciso e una minima disattenzione può condurre a risultati inattesi e/o ad errori.

Per garantire chiarezza espositiva, in questo documento vengono adottate convenzioni tipiche della documentazione tecnica moderna:
- Il simbolo `#` identifica i comandi da eseguire con privilegi di amministratore (root)
- Il simbolo `$` contraddistingue le istruzioni da impartire come utente privo di privilegi elevati.
- Lo stile `macchina di scrivere` viene riservato a tutto ciò che il sistema mostra a video, ai caratteri digitati dall’utente e ai nomi di file e directory, con particolare attenzione alla distinzione tra lettere maiuscole e minuscole.
- Il **grassetto** viene impiegato per evidenziare, al loro primo apparire, nomi di programmi o pacchetti di rilievo.
- Il *corsivo* sottolinea commenti personali, note di contesto o osservazioni non ufficiali.
- $\textcolor{orange}{\textsf{Testo in rosso/arancio}}$ o riquadri segnalano informazioni di particolare importanza o criticità che necessitano molta attenzione.

Si presuppone che il lettore disponga di una connessione Internet sufficientemente veloce per scaricare immagini ISO, aggiornamenti e pacchetti aggiuntivi, nonché di un supporto di memorizzazione adeguato (DVD o chiavetta USB) per la creazione dei supporti di installazione. L’adozione di questi standard, sebbene possa inizialmente apparire poco familiare, si rivelerà ben presto un prezioso alleato nella comprensione delle procedure e nell’interpretazione dei messaggi restituiti dal sistema.

*Perché*: La scelta di Debian, e più in generale di una distribuzione GNU/Linux, non è mai frutto del caso, ma il risultato di una riflessione ponderata sulle proprie esigenze, sulle aspettative di stabilità, sicurezza e libertà che si desiderano perseguire. Debian si distingue per la sua rigorosa suddivisione in rami di sviluppo: stable, testing e unstable; queste rappresentano le diverse fasi del ciclo di vita dei pacchetti software. Ogni pacchetto, prima di approdare nella versione stabile, attraversa un percorso di maturazione che ne garantisce l’affidabilità e la coerenza con l’intero ecosistema. 

Le versioni stabili di Debian, uniche a ricevere una numerazione ufficiale, sono celebrate con nomi ispirati ai personaggi del film **Toy Story**, mentre la versione unstable porta sempre il nome **Sid** (in omaggio al giovane bambino "distruttore" di giocattoli della saga). Questa tradizione, apparentemente giocosa, cela in realtà una filosofia di sviluppo improntata alla trasparenza, alla tracciabilità e alla partecipazione collettiva. Optare per Debian significa abbracciare un modello di aggiornamento continuo, in cui la sicurezza e la solidità del sistema sono il frutto di un processo collaborativo e di una comunità globale attenta e competente.

In definitiva, la domanda *perché scegliere Debian?* non ha un'unica risposta ma una combinazione di concetti come affidabilità, apertura e vastità dell’offerta software, unite a una documentazione ricca e a una comunità pronta a supportare sia il neofita sia l’esperto. Debian non è soltanto un sistema operativo: è un ambiente completo come punto di partenza per ogni percorso di crescita nel mondo dell’open source. 

# Come installare Debian

L’installazione di un sistema operativo è una delle fasi più delicate ma, grazie al programma grafico di installazione di Debian, risulta oggi piuttosto semplice e veloce. Questa guida, valida anche per alcune versioni precedenti e successive, riassume i passaggi principali per installare Debian 13 Trixie. Per maggiori dettagli è sempre possibile consultare la guida ufficiale sul sito Debian: [debian.org](https://www.debian.org).


Debian è un sistema operativo libero e gratuito, distribuito sotto **licenza GNU GPL**, ciò significa è possibile scaricare ed usare gratuitamente le immagini ISO dalla pagina specifica del sito [debian.org](https://www.debian.org/distrib/) scegliendo tra le immagini disponibili:
- Netinst (consigliata): ISO di piccole dimensioni che scarica i pacchetti necessari durante l’installazione. Necessita una connessione ad internet abbastanza veloce.
- DVD/USB completi: immagini ISO grandi con molti pacchetti già inclusi e la possibilità di scaricare gli aggiornamenti dai repository in un momento successivo all'installazione.
- È disponibile anche una versione Live di Debian, avviabile da DVD o USB senza la necessità di installazione. Con *avvio di una live* all'accensione del PC si riferisce all'esecuzione di un sistema operativo completo (come una distribuzione Linux o uno strumento di ripristino) direttamente da un supporto rimovibile, come una chiavetta USB o un DVD, senza doverlo installare sul disco rigido. Questo processo permette di utilizzare, testare o riparare il computer in un ambiente isolato e temporaneo, lasciando intatto il sistema operativo principale installato sulla macchina.

Le immagini scaricate sono nel formato standard ISO, trattandosi di immagini molto grandi possono essere scaricate anche tramite sistemi client di reti peer-to-peer come qBittorrent o KTorrent. I file torrent possono essere scaricati direttamente dal sito.

⚠️🔶 $\textcolor{orange}{\textsf{Nota importante}}$: scaricare Debian tramite il sito ufficiale o programmi come Torrent è legale, perché è software libero coperto da licenza *libera* GNU/GPL. È invece illegale scaricare tramite sistemi peer-to-peer contenuti coperti da copyright come film, musica e software proprietario. 🔶⚠️

Avviare una sessione live significa eseguire un sistema operativo, come il programma di installazione di Debian, direttamente da un supporto esterno, come una chiavetta USB o un DVD, senza doverlo prima installare sul disco rigido. Per farlo, è necessario preparare il supporto copiandovi l'immagine ISO (tramite software come Rufus o dd) e configurare il BIOS/UEFI del computer affinché, all'accensione, cerchi il sistema operativo prioritariamente sulla porta USB o nel lettore DVD anziché sul disco interno.

Il programma di installazione spesso chiamato con *installer* prevede alcune modalità:
All’avvio dell’installer vengono proposte diverse opzioni:
- Installazione grafica: scelta consigliata se non necessari particolari configurazioni
- Installazione testuale: per utenti esperti
- Installazione avanzata: con più opzioni di configurazione, solo per utenti super-esperti
- Accessibile / Dark contrast: versione grafica per ipovedenti
- Live: se disponibile nell’immagine scelta, permette di avviare la distribuzione live

L’installer di Debian guida l’utente con schermate chiare. I passaggi previsti in sequenza sono:
- Scelta della lingua e del tipo di tastiera: è consigliato usare il sistema in lingua italiana ma è possibile usare anche il sistema in lingua inglese, chi ha la tastiera con layout italiano (quello con le lettere accentate èòàù) deve selezionare la tastiera Italiana. In base alla lingua selezionata il sistema configura anche il fuso orario, nel caso di scelta di lingua con più fusi orari viene chiesta la posizione
- Carico dei media e di mount: in questo passo il sistema caricherà alcune informazioni dalla memoria, l'utente non deve inserire nulla e non deve interrompere il processo
- Configurazione del nome host e configurazione dominio di rete: due nomi simbolici se non presente una configurazione di rete particolare, nel caso di una rete con più computer è necessario inserire il nome simbolico della rete. La rete internet viene configurata automaticamente con valori di default, è prevista una modalità avanzata di configurazione dei dati di rete come indirizzo IP, Subnet, Gateway e DNS.
- Scelta della password di root: la password dell'utente amministratore del sistema
- Creazione utente: questo passo è obbligatorio e prevede l'inserimento di username e password di un primo utente che sarà usato per la prima login, sarà successivamente possibile creare altri utenti o modificare il primo creato
- Partizionamento dei dischi: l'utente deve selezionare il disco dove installare il sistema operativo con due possibilità:
  - Guidato: suggerita se si dispone di un sistema nuovo/vuoto si può usare l'opzione automatica che ottimizza lo spazio
  - Manuale: se si dispone di dischi con dei dati già presenti o altri sistemi operativi è consigliato usare la procedura manuale e bisogna selezionare il disco dove installare il sistema operativo (partizione indicata con `/` )
  - ⚠️🔶 $\textcolor{orange}{\textsf{Nota importante}}$: modificare le partizioni può causare perdita di dati, non a caso il programma di installazione chiede conferma più volte delle operazioni su disco. Eseguire un backup prima di procedere se sono presenti dati personali 🔶⚠️
- Configurazione del mirror di rete: automaticamente vengono attivati i repository ufficiali da internet per avere aggiornamenti dalla rete *scelta molto consigliata* e automaticamente viene configurato il sistema di statistiche di utilizzo
- Nel caso di live specifiche (come quella live-gnome consigliata) il sistema non chiede cosa installare, altrimenti viene proposta una sezione dove selezionare il software da installare, in questo caso bisogna installare un desktop manager (come GNOME, KDE/Plasma, Xfce) 
  - per snellire e velocizzare il processo di installazione, in questa fase è sconsigliato installare altro software (come demoni/server) ed è possibile installare tutto successivamente comunque è possibile farlo anche in questo passo
- Configurazione del bootloader: di default il sistema installa "GRUB"; se si sceglie GNOME, il display manager predefinito è "GDM". Se è stata usata la modalità grafica non avanzata l'utente non deve inserire nulla e aspettare che il sistema si riavvii da solo. Nella versione grafica base il sistema viene riavviato senza necessità di inserire altro.

Al primo riavvio dopo l'installazione, viene visualizzato il bootloader GRUB (configurato nell'ultimo passaggio del setup). Se è presente un solo sistema operativo, comparirà unicamente l'opzione per avviare Debian; se invece sono presenti più sistemi operativi, verrà mostrata una lista da cui è possibile scegliere quale avviare utilizzando le frecce della tastiera. In questo menu compaiono anche eventuali versioni precedenti del Kernel Linux, se installate. Una volta effettuata la selezione, il sistema carica il Kernel e i servizi necessari. Al termine compare la schermata grafica di login gestita da GDM (GNOME Display Manager): inserendo nome utente e password definiti in fase di installazione, si accede all'ambiente desktop GNOME (configurato di default). 

*Si consiglia ai nuovi utenti di esplorare i menu e l'interfaccia per familiarizzare con il nuovo sistema.*

Tutte le fasi e i dettagli del programma di installazione sono ben documentati nella guida disponibile nel sito ufficiale, per qualsiasi approfondimento si rimanda alle pagine ufficiali:
- Guida ufficiale Debian: [debian.org/releases](https://www.debian.org/releases/)
- FAQ Debian: [debian-faq](https://www.debian.org/doc/manuals/debian-faq/)
- Wiki Debian: [wiki.debian.org](https://wiki.debian.org/)



# Come gestire il sistema

La gestione di un sistema GNU Linux, in particolare di una distribuzione solida come Debian 13, richiede un equilibrio tra la manutenzione dei pacchetti e la comprensione dell'infrastruttura sottostante. Amministrare Debian significa padroneggiare strumenti come apt per gli aggiornamenti software, ma anche saper monitorare le risorse e configurare i servizi in modo che siano sicuri e performanti. In questa versione, Debian continua a privilegiare la stabilità, offrendo però un ambiente moderno che permette all'utente di avere il pieno controllo su ogni singolo file di configurazione, rendendo il sistema perfetto sia per l'uso desktop che per i server critici.

⚠️🔶 $\textcolor{orange}{\textsf{Nota importante}}$: alcune regole base di sicurezza valgono per tutto il documento: evitare di assegnare i permessi `777` (o `666`) a file e cartelle, perché permettono a qualsiasi utente e programma di modificarli; non scrivere mai password in chiaro dentro comandi e script, perché restano visibili nella cronologia della shell e nei file; aprire le porte del firewall solo alla propria rete locale o agli indirizzi IP necessari e mai a tutta la rete internet; eseguire come root solo i comandi che lo richiedono davvero. 🔶⚠️

Il **Kernel Linux** è il cuore pulsante di ogni sistema GNU Linux: non è un'applicazione, ma il software di base che funge da ponte tra l'hardware del computer e i programmi in esecuzione. Spesso viene paragonato ad un direttore d'orchestra che assegna il tempo della CPU ai processi, gestisce la memoria RAM per evitare conflitti e permette alle periferiche (mouse, dischi, schede video) di comunicare con il sistema operativo. Senza il kernel, il tuo software non avrebbe modo di *toccare* l'hardware; la sua efficienza determina direttamente la velocità e la stabilità dell'intera macchina.

La versione 6.12 è stata una pietra miliare per il mondo GNU Linux, essendo stata classificata come versione **LTS (Long Term Support)**. È il kernel con cui Debian 13 ha iniziato il suo ciclo di vita, garantendo un supporto esteso per anni. Questa versione ha introdotto miglioramenti fondamentali nello scheduler dei processi e nel supporto per i file system moderni, offrendo un ambiente estremamente collaudato. Per molti utenti Debian, restare sulla versione 6.12 significa scegliere la massima affidabilità possibile, con la certezza che ogni bug critico verrà corretto senza stravolgere il comportamento del sistema.

Tuttavia, aggiornare alla versione 6.18 (anch'essa una release stabile e moderna del 2025) è una scelta strategica per chi possiede hardware recente o cerca prestazioni pure. La nuova versione introduce ottimizzazioni significative nella gestione della rete e una nuova gestione della memoria chiamata "Sheaves", che riduce i colli di bottiglia sui processori con molti core. Se utilizzi CPU di ultima generazione (come Intel Lunar Lake o AMD Zen 5) o se hai bisogno di una gestione energetica più raffinata per i laptop, il passaggio alla 6.18 offre una marcia in più che la 6.12 non può garantire.

Per aggiornare il kernel su Debian, puoi utilizzare i repository backports o installare manualmente il pacchetto aggiornato tramite il pacchetto specifico `linux-image-6.18.5+deb13-amd64`. La bellezza di Linux è che puoi mantenere entrambe le versioni installate contemporaneamente: al termine dell'installazione di una nuova versione del Kernel Linux, il sistema aggiornerà automaticamente il menu di GRUB (la schermata che appare all'accensione), permettendoti di scegliere quale versione avviare quando il sistema viene avviato entrando nella sezione "Advanced options for Debian" e scegliendo manualmente la versione del kernel desiderata; in caso di problemi con il nuovo kernel, questa procedura permette di tornare istantaneamente a un sistema precedentemente funzionante.

## Come gestire i file e le partizioni

Dopo aver completato tutti i passi del programma di installazione, il sistema è già quasi completo: di default nell'installazione base è compreso almeno un gestore di Desktop che comprende le parti dell’ambiente grafico e una serie di applicativi che possono essere trovati sul menù principale. Risulta impossibile usare GNU Linux senza avere qualche base sistemistica e un po’ di manualità su file e cartelle come la gestione i diritti di lettura e scrittura su file e cartelle. 

Un concetto fondamentale da ricordare è che i sistemi GNU/Linux con Debian sono *case-sensitive*: fanno cioè distinzione tra lettere maiuscole e minuscole. Questa differenza è determinante sia per i comandi che per i nomi dei file; è quindi essenziale prestare sempre molta attenzione a come vengono scritti, *in questo documento ho provato ad essere il più attento e preciso possibile*.

Una nozione fondamentale che un utente di GNU Linux deve avere sempre presente è che tutto è un file cioè il Kernel Linux infatti vede e gestisce tutto come un file: le cartelle, le periferiche come le stampanti, memorie fisse e persino i processi in esecuzione sono interpretati come file che il FileSystem gestisce e amministra. 

A differenza di altri FileSystem, in GNU Linux le estensioni non sono rilevanti, spesso capiterà di trovare file con estensioni “strane” ad un utente non abituato a tale libertà: un esempio classico è il file `sources.list` che conterrà una lista di sorgenti come dice il nome e l'estensione: spesso infatti viene usata l’estensione per evidenziare se il file ha un contenuto specifico come liste o configurazioni. Esistono anche file senza estensione come il file `fstab`, per i sistemi basati su Unix e GNU Linux l’estensione di un file è solo una parte del nome. I file il cui nome inizia per `.` (punto) sono files nascosti, cioè i file manager nascondere questi tipi a meno di comandi specifici, questi nomi vengono usati dai programmi per creare cartelle e file di configurazioni ma di non dare la possibilità all'utente di modificarli *per errore*.

Lo standard per il file system usato in tutti i sistemi GNU Linux si chiama **FHS**, che impone delle direttive per l'organizzazione dell'albero delle directory nei sistemi: viene usato per la facilità del porting del software per GNU Linux e l'amministrare dei sistemi, dato che tutto si trova nel posto designato per qualsiasi distribuzione che usa questo standard. Per essere precisi, non c'è nessuna autorità che impone di uniformarsi a questo schema, ma è molto raro trovare distribuzioni di GNU Linux che non la rispettano. L'albero delle directory completo è concepito in modo che possa essere diviso in parti più piccole, ciascuna sulla sua partizione o nel suo disco se necessario, per ottimizzare i dischi e ridurre le dimensioni delle partizioni. L'albero delle directory è stato strutturato in modo che funzioni bene in una rete di sistemi condivisi su dispositivi a sola lettura come DVD o in rete NFS. La struttura del filesystem si basa su una radice che viene chiamata **cartella root** e viene sempre indicata con il carattere
```
/
```
questa cartella è specifica per ciascun sistema e rappresenta l'intero sistema: contiene tutti i file necessari per avviare il sistema e per portarlo ad uno stato tale da poter gestire tutte le altre memorie e tutti i dispositivi. Si può affermare, anche se in maniera un po' superficiale, che la root sostituisce quello che nei sistemi MS Windows è il "Risorse del computer", infatti in Linux non potete trovare i dischi (C,D,E, ecc..) ma si possono trovare le principali sottodirectory:

- ```/bin``` Contiene i programmi di sistema utilizzati sia dall'amministratore che dai normali utenti, come ad esempio: `ls` e `cat`
- ```/boot``` Contiene tutto quello che è necessario per eseguire il processo di boot del kernel, configurata in fase di installazione di GRUB
- ```/dev``` Contiene i riferimenti a tutti i dispositivi e le periferiche (Memorie, CdRom, stampanti, rete, ecc...)
- ```/etc``` Contiene i files di configurazione degli applicativi e i demoni presenti nel sistema
- ```/home``` Contiene le home directory degli utenti, le informazioni e i file di ogni utente
- ```/lib``` Contiene le librerie necessarie al boot del sistema e all'esecuzione dei programmi
- ```/mnt``` Inizialmente è vuota, come standard viene usata per effettuare il collegamento (mount) di tutte le unità di memoria presenti (hard disk, cdrom, memorie usb, ecc.. ), talvolta è possibile trovare anche la cartella /media che tipicamente viene usata solo per i dispositivi rimovibili (CdRom, Floppy, USB Disk)
- ```/opt``` Dovrebbe essere vuota inizialmente, in passato veniva usata per gli applicativi del sistema base, oggi viene usata da alcuni applicativi proprietari come Google chrome oppure i programmi di AWS
- ```/proc``` Contiene i riferimenti ai programmi in esecuzione (i processi in esecuzione vengono trattati come file)
- ```/root``` La home directory dell'utente root
- ```/sbin``` Contiene i programmi di sistema (system binaries) utilizzati dall'amministratore
- ```/srv``` Contiene alcuni file di servizio del sistema
- ```/sys``` Contiene dei file di sistema
- ```/tmp``` Memoria effimera (RAM) con files temporanei e si svuota ogni riavvio
- ```/usr``` Contiene le applicazioni (non di sistema) installate nel sistema
- ```/var``` Contiene vari files di sistema come i log e le cartelle di posta e altri contenitori applicativi

### Gestione dei permessi

Nei sistemi Unix e GNU Linux esistono tre tipi di diritti su un file: lettura,scrittura ed esecuzione rispettivamente identificati con le lettere `r`, `w` e `x`. Ogni file, quindi ogni cosa nel sistema, appartiene all'utente che ha creato quel file che ha sempre i tutti i diritti su quel file. Per visualizzare i diritti di un file o di una lista di files basta eseguire il comando nella shell:
```bash
$ ls -la
```
che elenca i diritti in una schermata simile a questa:
```
drwxr-xr-x 2 alnao alnao 4096 2 feb 14:09 DIR1
-rw------- 1 alnao alnao 2615 2 feb 16:28 file1
-rw-r--r-- 1 alnao alnao 1162966 2 feb 19:50 file2
-rwxr-xr-x 1 alnao alnao 1162966 2 feb 19:50 file3
```
la prima riga descrive una directory, la si può riconoscere dal fatto che la prima lettera è una `d`, i successivi tre caratteri sono indicati i diritti sull'utente che ha creato quel file, il secondo gruppo di tre si riferisce agli utenti dello stesso gruppo dell'utente creatore del file, mentre l'ultima tripletta descrive i diritti di tutti gli altri utenti. Se è presente la lettera significa che il diritto è attivo mentre se c'è il trattino vuol dire che il diritto che dovrebbe essere presente non è attivo. Da notare che l'**utente root** ha sempre tutte le autorizzazioni quindi riuscirà sempre a leggere e a scrivere su tutti i file e su tutte le cartelle. Per cambiare i diritti su un file si può usare il comando chmod. Da notare che il diritto `x` sostituisce l'estensione su altri sistemi: le estensioni non hanno significato e per capire se un file è eseguibile o meno bisogna osservare questo diritto in ogni singolo file.

Alcune delle configurazioni base devono essere eseguite da riga di comando che in informatica viene comunemente chiamata **shell** e, più in particolare, nei sistemi GNU Linux è disponibile il tipo chiamato **bash**, non bisogna fare confusione: con shell si intende una riga di comando *generica* mentre bash è l’interprete dei comandi, in questo manuale faremo sempre riferimento a bash e non verranno introdotte altre tipi di shell anche se in altri manuali potete trovare guide più complete di bash e di altri tipi di shell per GNU Linux. Tipicamente nei sistemi basati sul Kernel Linux sono disponibili più “canali”, cioè console virtuali, detti anche tty (abbreviazione di TeleTYpewriter): nelle vecchie versioni il server grafico si trovava nel settimo canale mentre i primi sei erano console testuali; nelle versioni recenti di Debian con il desktop GNOME il primo canale (tty1) è usato dalla schermata di login grafica (GDM), la sessione grafica dell'utente viene avviata nel secondo canale (tty2) mentre i canali dal terzo al sesto (da tty3 a tty6) sono console testuali dove è possibile effettuare la login da riga di comando, molto utili per intervenire sul sistema se il desktop non risponde. È possibile passare da un canale ad un altro con la sequenza di tasti `ALT + CTRL + F1` dove l’F1 è il numero del canale (ovviamente per il terzo canale si può usare F3). E' possibile verificare questo lanciando il comando
```
$ who -a
```
questo comando infatti visualizza la lista degli utenti collegati e varie informazioni tra cui il canale tty utilizzato.

### Il mounting

Una delle esigenze primarie di ogni utente è quello di poter accedere ai propri dati che sono salvati nei vari dischi, gli utenti di altri sistemi operativi sono abituati a identificare le memorie fisiche con delle lettere come C, D, E, ecc... mentre nei sistemi GNU Linux la gestione delle partizioni e delle periferiche di memoria è completamente diversa: la gestione viene chiamata *mounting* (in Italiano spesso viene tradotto con *montaggio*), nome che deriva dal comando **mount** che viene utilizzato per eseguire le configurazioni, infatti le memorie vengono viste dal Kernel Linux come un normale file dentro alla cartella /dev/ e, attraverso il comando mount, si possono collegare ad una cartella per permettere l’accesso al contenuto della memoria. I file che si trovano dentro alla cartella dev non rappresentano tutta la memoria fisica ma rappresentano una partizione: se in una memoria ci sono più partizioni significa che sono presenti più file che devono essere montati separatamente. Tipicamente questi file hanno il nome del tipo sda1, sda2, sdb1 dove la prima lettera del nome rappresenta il tipo (s=Sata o SCSI, nei vecchi sistemi si usava h per i dischi IDE come hda1), la seconda lettera è sempre d che significa DISK mentre la terza lettera è un incrementale se ci sono più dispositivi dello stesso tipo (se ci sono due hard disk il primo sarà “a” mentre il secondo sarà “b”), il numero finale rappresenta il numero della partizione all'interno della stessa memoria fisica. Nei computer recenti sono molto diffusi i dischi **NVMe** (le memorie SSD collegate direttamente alla scheda madre) che seguono una nomenclatura diversa: per esempio `nvme0n1p1` indica la prima partizione (`p1`) del primo disco (`n1`) collegato al primo controller NVMe (`nvme0`), mentre le schede di memoria SD vengono indicate con nomi del tipo `mmcblk0p1`.


Per poter recuperare l'elenco delle partizioni e la struttura delle memorie si può usare il programma gparted dal desktop da installare oppure con i comandi
```
# fdisk -l
$ lsblk -f
```
il comando `lsblk -f` mostra l'albero dei dischi e delle partizioni con il tipo di filesystem, l'etichetta, l'UUID e la cartella dove sono montate.
Questi programmi presentano l’elenco di tutte le partizioni e, se possibile, anche il tipo, con gparted è anche possibile modificare le partizione e formattarle. Nei desktop recenti, il mount risulta automatico, per esempio con un programma come Dolphin, l'elenco dei dispositivi sono elencati nelle finestre divisi per memorie fissi e i dispositivi mobili come le chiavette USB. Per poter eseguire il mount manualmente, bisogna disporre di una cartella vuota che sarà la destinazione dell’operazione di montaggio, come default viene usata una sotto-cartella di `/mnt`. Per esempio si può creare una cartella da un file manager oppure da riga di comando con le istruzioni:

```
# mkdir /mnt/Dati
```
da notare che, se non vengono assegnati i permessi, solo l’utente root potrebbe scrivere nella memoria montata. Ci sono due possibilità:
- versione consigliata: assegnare la cartella al proprio utente; per le partizioni GNU Linux (come ext4) il comando va eseguito dopo il primo mount, perché una volta montata la partizione valgono i permessi della partizione stessa e non quelli della cartella vuota:
  ```
  # chown nomeutente:nomeutente /mnt/Dati
  ```
  mentre per le partizioni Windows (FAT32, exFAT, NTFS), che non gestiscono i permessi, si usano le opzioni `uid`, `gid` oppure `umask` nel file `fstab` come mostrato più avanti
- versione rapida: assegnare tutti i permessi a tutti gli utenti del sistema, comodo su un PC personale usato da una sola persona ma sconsigliato sui sistemi con più utenti o sui server, perché qualsiasi utente e programma può modificare e cancellare i file:
  ```
  # chmod 777 /mnt/Dati
  ```

Il comando mount da riga di comandi prevede la sintassi:
```
# mount -t auto /dev/sda2 /mnt/Dati
```
con questa istruzione viene montata la partizione `sda2` sulla cartella Dati, come parametro mount ha bisogno anche di sapere il tipo di Filesystem della partizione (Fat32, Ext3, NTFS, ecc..) ma esiste anche il parametro "auto" che ci semplifica la vita lasciando al sistema il compito di selezionare quello corretto. Il problema del comando mount è che, allo spegnimento o riavvio del sistema, il montaggio NON verrà rieseguito automaticamente, il sistema mette a disposizione un file di configurazione per rendere definitive le operazioni di mount che vengono eseguite al primo accesso:
```
/etc/fstab
```
questo è un file storico dei sistemi GNU Linux e si trova sempre nello stesso posto fin delle prime versioni del sistema, da notare che questo file è sprovvisto di estensione e si trova nella cartella /etc, per modificare questo file da desktop si può avviare come utente root un editor con:
```
# gedit /etc/fstab
```
e si può vedere il contenuto del file che all'apparenza complicato ma basta sapere che ad ogni riga corrisponde una memoria montata, nel file infatti basta aggiungere una riga per ogni partizione, per esempio:
```
/dev/sdb3 /mnt/Dati ext4 user,suid,dev,rw,exec 0 0
```
dove nella riga sono elencati in ordine: la partizione sorgente, la cartella di destinazione (il punto di mount), il tipo di filesystem (è sconsigliato l'uso del valore auto), le opzioni di mount separate da virgola (nel nostro esempio `rw` indica che la partizione è in lettura e scrittura) e infine due numeri che indicano se eseguire il dump e l'ordine del controllo del filesystem all'avvio. Per le partizioni che non gestiscono i permessi (FAT32, exFAT, NTFS) si può aggiungere l'opzione `umask=000` per dare accesso a tutti gli utenti, per le partizioni di formato GNU Linux come ext4 non serve indicare l’umask. Per i dischi che potrebbero non essere collegati all'avvio (come i dischi esterni) è importante aggiungere l'opzione `nofail`: senza questa opzione, se il disco non è presente, il sistema si blocca all'avvio in modalità di emergenza.

Per le chiavette USB o memorie rimovibili si configura la riga:
```
/dev/sdd1 /mnt/Usb auto user,suid,dev,exec,umask=000,rw,noauto 0 0
```
Il parametro `noauto` indica che l'operazione di mount non deve essere eseguito automaticamente all'avvio del sistema ma deve essere eseguita manualmente quando la memoria esterna viene inserita. Per rendere effettive le modifiche del file di configurazione non è necessario riavviare il sistema, basta eseguire i comandi `systemctl daemon-reload` e `mount -a` che montano tutte le partizioni elencate nel file: in questo modo un eventuale errore nel file viene segnalato subito e non al successivo riavvio. Per definire le partizione nel file di configurazione è possibile mappare il riferimento dentro la cartella dev oppure è possibile usare il riferimento UUID, cioè il riferimento assoluto ID che il sistema assegna ad ogni partizione, per visualizzare i riferimenti nel proprio sistema si può usare il comando:
```
# blkid
```
e poi è possibile modificare il file fstab con la riga:
```
UUID=1234-5678 /mnt/Dati tipo parametri 0 0
```
questo metodo è consigliato rispetto all'uso del DEV in quanto alcuni sistemi posso cambiare riferimenti alla risorse ogni riavvio del sistema. Nelle ultime versioni di Debian questa operazione viene eseguita durante la fase di installazione e, una volta terminata l'installazione del sistema base, è possibile vedere il file già ben configurato con tutti i parametri. Da notare che i lettori DVD/CD possono essere configurati nella cartella `media` per separare le memorie fisse da quelle rimovibili tuttavia questo non è uno standard ma solo un dettaglio presente in alcune vecchie versioni di Debian, *c'è ancora qualcuno che usa i lettori DVD?*.

Modificare lo schema delle partizioni è una operazione complessa ad *alto* rischio di perdita di dati; la mia esperienza mi ha portato a non modificare mai le partizioni dei dischi se su questo è installato il sistema operativo o se ci sono dati importanti, quando si deve modificare una qualsiasi partizione contenente dati, conviene sempre eseguire una copia di backup di tutte le partizioni comprese quelle non modificate. Le cose si complicano ancora di più quando nello stesso disco ci sono più partizioni di tipo diverso come quelle di Windows (con filesystem di tipo NTFS o FAT32) e partizioni GNU Linux (con filesystem di tipo le Ext3 o Ext4), questo perché i programmi di partizionamento di un sistema operativo difficilmente trattano al meglio le partizioni degli altri sistemi con l'ovvio rischio di perdere partizioni che un programma non riconosce, per evitare questi contrasti fra sistemi operativi si possono usare programmi specializzati che cercano di gestire al meglio le partizioni di tutti i tipi, su Debian è disponibile il programma GParted per permette di gestire e modificare la struttura delle partizioni dei dischi.


Per la gestione delle partizioni di tipo **swap**, è possibile configurare le partizioni fisiche nel file `fstab` come le normali partizioni, per esempio la riga:
```
/dev/sda2 none swap sw 0 0
```
Per visualizzare l'elenco delle partizioni swap si possono usare i comandi del sistema operativo:
```
$ free -h
$ df -h
# swapon --show
```
Le ultime versione del Kernel Linux permettono di creare e montare dei file come fossero delle partizioni swap, per creare e montare il file si possono eseguire i comandi:
```
# fallocate -l 1G /swapfile
# ls -lh /swapfile
# chmod 600 /swapfile
# mkswap /swapfile
# swapon /swapfile
```
infine è possibile inserire la configurazione nel file `fstab` impostando il path assoluto del file swapfile creato, per esempio con il comando
```
# echo '/swapfile none swap sw 0 0' >> /etc/fstab
```

Il parametro di configurazione `swappiness` indica al sistema operativo quanto spesso eseguire l'operazione di trasferimento dalla memoria RAM verso lo spazio swap, è una percentuale da zero a cento e di default è impostata a sessanta, può essere verificata e modificata con i comandi:
```
$ cat /proc/sys/vm/swappiness
# sysctl vm.swappiness=10
# echo 'vm.swappiness=10' > /etc/sysctl.d/99-swappiness.conf
```
il comando `sysctl` modifica il valore solo fino al successivo riavvio, per renderlo permanente bisogna salvarlo in un file della cartella `/etc/sysctl.d/` come nell'ultimo comando: in Debian 13 il vecchio file `/etc/sysctl.conf` non viene più letto.



## Come gestire i pacchetti

Per utilizzare al meglio i sistemi Debian è indispensabile padroneggiare la gestione dei pacchetti. Questi sono insiemi di file organizzati e compressi in directory, progettati per essere installati nel sistema rapidamente e con un ordine rigoroso. Debian adotta uno standard specifico per la creazione e distribuzione del software, facilmente riconoscibile dall'estensione `.deb`, distinguendosi così da altre distribuzioni che utilizzano formati differenti come `rpm`. Uno dei motivi del successo di Debian è proprio l'eccellenza in questo campo: nonostante gli oltre 69.000 pacchetti nei repository ufficiali, il sistema gestisce le dipendenze in modo semplice e ordinato. Ogni pacchetto include metadati sulla propria versione e una lista di relazioni, specificando quali altri pacchetti siano necessari per il funzionamento o con quali entri in conflitto.

Per fare un esempio pratico: se un pacchetto a dipende dal pacchetto b ed entra in conflitto con il pacchetto c, il sistema ne terrà conto basandosi anche sulle versioni. Se nel sistema è installata la versione 2.2.8-3 del pacchetto a, ciò indica che il software è alla versione 2.2.8, ma si tratta della terza compilazione (revisione) specifica per Debian. Fortunatamente, gli strumenti di gestione automatizzano queste operazioni con estrema precisione, sollevando l'utente dall'onere di risolvere manualmente i conflitti tra i pacchetti.

Il cuore della gestione dei pacchetti è **DPKG** (abbreviazione di **Debian PacKaGe**), un tool di basso livello utilizzato per installare, rimuovere e interrogare singoli file .deb. A questo si affianca **APT** (acronimo di **Advanced Packaging Tool**), il gestore standard di alto livello che permette di interagire con sorgenti remote come mirror su internet o i vecchi supporti fisici come CD-ROM/DVD. Di seguito i comandi principali:


- ```# apt-get update``` aggiornare la lista dei pacchetti dopo la configurazione di un nuovo mirror
- ```# apt-get install nomepacchetto``` installare il pacchetto nel sistema, scegliendo l'ultima versione disponibile e risolvendo le dipendenze in maniera automatica (installando i pacchetti necessari e evitando i pacchetti in conflitto)
- ```# apt-get remove nomepacchetto``` rimuovere il pacchetto e tutti i pacchetti che dipendono da esso
- ```# apt-get --purge remove nomepacchetto``` rimuovere il pacchetto e tutti i pacchetti che dipendono da esso compresi anche tutti i file di configurazione eventualmente presenti
- ```# apt-get upgrade``` aggiornare tutti i pacchetti se sono disponibili aggiornamenti e verifica tutte le dipendenze delle nuove versioni
- ```# apt-get clean``` cancellare tutti i file temporanei di apt-get cioè i file deb scaricati e già installati
- ```# apt-get install -f``` verificare che tutti i pacchetti siano installati e configurati correttamente, in caso di errori sistema automaticamente le dipendenze
- ```# dpkg --configure -a``` completare la configurazione dei pacchetti rimasti a metà, per esempio dopo un'installazione o un aggiornamento interrotto
- ```# dpkg-reconfigure pacchetto``` riconfigurare un pacchetto già installato
- ```# dpkg -i pacchetto.deb``` installare un pacchetto da un file deb
- ```# dpkg -r pacchetto``` rimuovere un pacchetto
- ```# dpkg --get-selections > nomefile.txt``` salvare su un file l'elenco dei pacchetti installati
- ```# dpkg --set-selections < nomefile.txt``` impostare i pacchetti presenti sul file
- ```# apt-get moo``` un simpatico messaggio all'utente

Oltre ad `apt-get` è disponibile il comando **apt**, pensato per l'uso interattivo con un output più leggibile e una barra di avanzamento, i principali comandi sono:
- ```# apt update``` aggiornare la lista dei pacchetti
- ```# apt upgrade``` aggiornare i pacchetti installati senza rimuovere nulla
- ```# apt full-upgrade``` aggiornare i pacchetti installati anche quando è necessario installare nuovi pacchetti o rimuoverne altri (usato anche per il passaggio ad una nuova versione di Debian)
- ```# apt autoremove``` rimuovere i pacchetti installati come dipendenze e non più necessari
- ```$ apt search parola``` cercare un pacchetto per nome o descrizione
- ```$ apt show nomepacchetto``` visualizzare le informazioni di un pacchetto
- ```$ apt list --upgradable``` visualizzare l'elenco dei pacchetti aggiornabili

Le sorgenti del software sono elencate nei file contenuti nella cartella 
```/etc/apt/sources.list.d/```
e, nelle versioni precedenti, nel file principale 
```/etc/apt/sources.list```
Dalla versione 13 di Debian il formato consigliato è il formato **deb822**, nel quale ogni sorgente è descritta da un blocco di righe del tipo chiave-valore in un file con estensione `.sources`, per esempio il file `/etc/apt/sources.list.d/debian.sources` creato dal programma di installazione:
```
Types: deb
URIs: http://deb.debian.org/debian
Suites: trixie trixie-updates trixie-backports
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

Types: deb
URIs: http://security.debian.org/debian-security
Suites: trixie-security
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
```
dove:
- `Types`: indica se l'archivio contiene pacchetti binari (`deb`) o codici sorgente (`deb-src`).
- `URIs`: la posizione del mirror.
- `Suites`: il ramo di sviluppo (es. stable, testing, unstable) o il nome in codice della versione (es. trixie per Debian 13, forky per la futura Debian 14, sid per unstable o *la mitica* sarge); oltre al ramo principale sono presenti:
  - `trixie-updates` aggiornamenti importanti rilasciati prima della successiva versione minore
  - `trixie-security` aggiornamenti di sicurezza, disponibili nel mirror dedicato `security.debian.org`
  - `trixie-backports` versioni più recenti di alcuni pacchetti ricompilate per la versione stabile, che vengono installate solo se richieste esplicitamente con il comando `apt install -t trixie-backports nomepacchetto`
- `Components`: le sezioni che definiscono la natura del software:
  - `main` contiene software libero
  - `contrib` software libero che dipende da componenti non liberi
  - `non-free` software con licenze restrittive
  - `non-free-firmware` firmware non liberi necessari per il funzionamento di molti dispositivi (come schede wifi e schede video), introdotta con Debian 12
- `Signed-By`: la chiave usata per verificare l'autenticità dei pacchetti.

Il vecchio formato, ancora supportato, prevede invece una riga per ogni sorgente con la sintassi:
```
deb http://host/debian distribuzione sezione1 sezione2 sezione3
deb-src http://host/debian distribuzione sezione1 sezione2 sezione3
```
e, se nel sistema sono presenti file nel vecchio formato, è possibile convertirli automaticamente nel nuovo formato con il comando
```
# apt modernize-sources
```

Dopo ogni modifica a questi file, è fondamentale eseguire il comando di aggiornamento 
```
# apt-get update
```

Mentre in passato era comune modificare questi file manualmente, oggi si preferiscono procedure più semplici che verranno introdotte all'occorrenza per installare pacchetti non presenti nei mirror ufficiali predefiniti.


I programmi di gestione APT & DPKG non sono stati studiati per essere interfacciati graficamente, quindi sono stati sviluppati e sono presenti in Debian diversi strumenti grafici che permettono di gestire i pacchetti attraverso una interfaccia grafica che può risultare più intuitiva all'utente meno esperto: il più importante programma per desktop per la gestione dei pacchetti è **Synaptic** che spesso si può trovare nei menù anche con il nome in italiano di **Gestore pacchetti**, la potenza di questo programma è la semplicità d'uso rispetto ad altri programmi simili. Con Synaptic è possibile vedere la lista dei pacchetti divisi in sezione per argomento (sistema, grafici, editor,...), per stato (installati, aggiornabili, non installati, corrotti), per origine (DVD, debian.org, ecc...) e la possibilità di cercare i pacchetti con una semplice ricerca testuale sui nomi e sulle descrizioni dei pacchetti stessi. La comodità principale di questo programma è la possibilità di gestire gli aggiornamenti del sistema con un semplice click su pulsante.


## Il pannello di controllo WebMin

Nei sistemi Debian è possibile trovare diversi programmi che permettano la configurazione del sistema, nei vari menu dei desktop si possono trovare diverse voci all'interno della categoria Strumenti di sistema però per GNU Linux è stato sviluppato un potentissimo programma per il controllo generale: **WebMin** che prevede moltissimi moduli al proprio interno e permette all'utente di amministrare tutti i componenti del sistema, uno dei grandi vantaggi di questo pacchetto è che si tratta di un'applicazione web quindi viene usata tramite browser anche da remoto. Rispetto alle precedenti versioni, WebMin non è più all'interno dei mirror ufficiali di Debian e quindi bisogna configurare una sorgente esterna.

Come indicato nel [sito ufficiale webmin.com](https://webmin.com/download/) i comandi per l'installazione in Debian 13 sono:
```
# curl -o webmin-setup-repo.sh https://raw.githubusercontent.com/webmin/webmin/master/webmin-setup-repo.sh
# sh webmin-setup-repo.sh
# apt-get install webmin --install-recommends
```
In precedenti versioni era anche necessario configurare le porte di rete con i comandi
```
# ufw allow 10000/tcp
# ufw reload
# ufw enable
```
Se non dovesse essere avviato è possibile lanciare lo start con il comando:
```
# systemctl start webmin
# systemctl status webmin
```
Per poter accedere al pannello di controllo basta lanciare da un browser l'url:
```
https://localhost:10000/
```
All'interno delle ultime versioni di Webmin, c'è la possibilità di collegarsi alla console shell con l'icona >_ presente nel menù di sinistra al tab "dashboard" questo permette di usare il terminale da remoto anche se io lo ritengo molto scomodo.

⚠️🔶 $\textcolor{orange}{\textsf{Nota importante}}$: WebMin è uno strumento molto potente ma anche troppo! Bisogna sempre prestare attenzione alle configurazioni eseguite e controllare più volte le operazioni potenzialmente distruttive per il sistema 🔶⚠️

# Come gestire i desktop e le applicazioni

Il programma di installazione prevede la creazione di un primo utente che viene utilizzato al primo accesso, attraverso i vari tool di controllo disponibili è possibile creare e configurare altri utenti se necessario con la possibilità di raggrupparli e gestire l'accesso. Il gestore della login che compare all'avvio del sistema grafico si chiama **GDM** (abbreviazione di GNOME Display Manager), esistono anche altri gestori ma è sconsigliato l'utilizzo per utenti non esperti. Per la creazione di altri utenti è possibile usare i vari programmi disponibili ma è consigliato usare WebMin appena installato visto che ha una interfaccia molto semplice e intuitiva per la gestione degli utenti e dei gruppi. Il pannello di controllo WebMin è molto utile anche per la gestione di tutte le parti di un sistema: lo schedulatore di sistema CronTab, le configurazioni di rete, la gestione dei backup, il monitoraggio dei log e i demoni/server come sarà descritto in una sezione dedicata ma questo tool è *sconsigliato* per alcuni temi specifici che si interfacciano con l'hardware, come la gestione delle partizioni perché esistono tool specifici dedicati come **Gparted**.

**Wayland** è il protocollo di comunicazione moderno concepito per gestire la visualizzazione degli elementi grafici nei sistemi operativi basati su Linux, definendo le regole fondamentali attraverso le quali le varie applicazioni trasmettono i propri dati visivi all'hardware. Offre prestazioni nettamente più solide e prive di micro-scatti o lacerazioni dell'immagine, una gestione nativa e impeccabile per i contesti multi-monitor con frequenze o ridimensionamenti differenti, e un livello di sicurezza incomparabilmente più alto che isola le singole finestre impedendo a software malevoli di spiare la tastiera o la scrivania. Progettato da zero per superare i limiti strutturali accumulati in oltre quattro decenni di sviluppo tecnologico, questo standard ha gradualmente rimpiazzato lo storico ma ormai obsoleto `X Window System`, noto anche come `X11` o `X.org`.

Diversi desktop possono essere installati ed usati parallelamente: è possibile passare da un desktop all'altro selezionando il nome nella schermata di login all'avvio del sistema; tutte le applicazioni installate possono essere eseguite da qualsiasi tipo di desktop. I principali desktop per GNU Linux sono: **GNOME**, **KDE** detto **Plasma** e **XFCE** mentre quelli leggeri e studiati per essere veloci sono **MATE**, **LXQt** e **LXDE**; è consigliata la prova di tutti i sei appena elencati in modo che un utente possa scegliere il più adatto alle proprie necessità. 

Il più famoso desktop per il mondo GNU Linux è **GNOME** che di default viene attivato in fase di installazione di Debian, il gestore è ormai riconosciuto come il miglior gestore con un numero lunghissimo di applicazioni disponibili, le principali saranno elencate in questa sezione. Una delle proprietà di questo desktop è la possibilità di installare delle estensioni molto comode e integrate nel sistema che possono essere facilmente attivate e disattivate da una applicazione specifica oppure andando sul sito
```
extensions.gnome.org
```
da un browser da dentro il desktop.
Le più famose e consigliate estensioni sono
- App Icons Taskbar
- AppIndicator and KStatusNotifierItem Support
- Apps menu
- Extensions list
- Indicator
- Just perfection
- User themes
- Windows list

Inoltre è disponibile anche un'applicazione di personalizzazione studiata per permettere agli utenti di modificare l'aspetto grafico del desktop.

## Gestione e installazione applicazioni

Uno degli errori più frequenti degli utenti comuni è pensare che non esistono applicazioni per il normale utilizzo di un computer, la verità è l'esatto opposto: esistono migliaia di applicazioni che rendono i sistemi GNU Linux completi e perfettamente utilizzabili. Basta infatti aprire il programma di gestione dei pacchetti **Synaptic** e usare la funzionalità di raggruppamento per categoria per rendersi conto delle migliaia di applicazioni disponibili nei repository Debian: oltre alla numerosità delle applicazioni, grazie a Synaptic, è possibile sfruttare la gestione dei pacchetti di Debian per evitare il problema delle dipendenze quindi un utente non deve preoccuparsi di nulla e non deve nemmeno preoccuparsi del desktop utilizzato. Tutti i pacchetti disponibili sui server mirror di Debian sono totalmente gratuiti e scaricabili dai mirror internet, su altri mirror non ufficiali è possibile scaricare altri programmi gratuitamente, per esempio il mirror di Google permette il download e l'installazione del browser Chrome. Purtroppo non esiste un elenco completo ed ufficiale di tutti i programmi disponibili, questo perché i programmi vengono creati quotidianamente e certi progetti chiudono per l’insuccesso di una applicazione o la sua scarsa utilità.

In aggiunta al repository ufficiale Debian e ai repository proprietari, come quello di Google, è possibile usare anche il gestore **snapd**: un servizio web che mette a disposizione pacchetti scaricabili e funzionanti. Il consiglio è di usare questo servizio solo per quelle applicazioni o quei pacchetti che non si trovano nei repository ufficiali Debian ed è quello che verrà fatto in seguito. Per installare Snapd basta installare il pacchetto snapd, da non confondere con il pacchetto snap che invece riguarda una applicazione scientifica. Una volta installato il pacchetto è possibile vedere l'elenco dei pacchetti installati sul sistema con Snapd con il comando:
```bash
$ snap list
$ snap list --all
$ snap list --all | grep disabled
```
correttamente senza la lettere "d" finale in quanto il pacchetto ha la lettere finale per indicare che si tratta di un demone mentre il comando è senza la finale. Per installare un programma con questo servizio basta usare il comando:
```bash
$ snap install nomeprogramma
```
l'elenco di tutte le migliaia di programmi disponibili si trova nel sito ufficiale snapcraft.io, un esempio di applicazione consigliata su questo sistema è Spotify. Il sistema potrebbe riempirsi di immagini vecchie e deprecate, per liberare spazio è possibile lanciare il comando di pulizia
```bash
# snap list --all | grep disabled | awk '!/Name|----/ {print $1 " --revision " $3}' | xargs -n1 snap remove
```

Sulla nuova versione di Debian sono presenti due timer di sistema che si occupano degli aggiornamenti: `apt-daily.timer` scarica periodicamente la lista e i pacchetti aggiornati, mentre `apt-daily-upgrade.timer` li installa, ma solo se è installato e configurato il pacchetto **unattended-upgrades** (di default installa solo gli aggiornamenti di sicurezza); nei desktop come GNOME gli aggiornamenti vengono invece proposti all'utente dall'applicazione Software. Si può vedere lo stato degli aggiornamenti automatici con i comandi:
```
# systemctl status apt-daily.timer
# systemctl status apt-daily-upgrade.timer
```
mentre per attivare l'installazione automatica degli aggiornamenti di sicurezza bisogna installare e configurare il pacchetto dedicato:
```
# apt install unattended-upgrades
# dpkg-reconfigure -plow unattended-upgrades
```
Sempre con il gestore del sistema è possibile disattivare/attivare gli aggiornamenti automatici agendo solo sui timer (i servizi `.service` vengono avviati dai timer e non serve disattivarli):
```
# systemctl disable --now apt-daily.timer
# systemctl disable --now apt-daily-upgrade.timer
# systemctl status apt-daily.timer
```
Per modificare gli orari di esecuzione non bisogna modificare i file presenti nella cartella `/lib/systemd/system/`, che vengono sovrascritti ad ogni aggiornamento, ma creare una configurazione aggiuntiva con il comando
```
# systemctl edit apt-daily.timer
```
il contenuto originale del timer si può visualizzare con il comando `systemctl cat apt-daily.timer`.

## Editor di testo

Gli utenti di GNU Linux devono aver confidenza con i file di testo per modificare alcuni vari file di configurazione, anche se può sembrare antiquato agli utenti meno esperti, in realtà è molto più semplice e veloce di quanto possa sembrare. Sui sistemi basati su Debian è possibile trovare facilmente alcuni editor di testo più o meno complicati a seconda delle esigenze: per la shell da riga di comando esistono i famosi (e storici) programmi vim e emacs (troppo complicati per utenti poco esperti), il programma più semplice da usare da riga di comando è **nano** (richiamabile anche con il vecchio nome **pico**), che risulta molto semplice da usare visto che i comandi principali sono elencati in basso nella schermata e si richiamano con il tasto CTRL (per esempio CTRL+O per salvare e CTRL+X per uscire). Negli ambienti grafici desktop sono disponibili molti programmi, tipicamente ogni desktop ha il proprio programma di default ma nessuno vieta di usare altri programmi anche di altri desktop, per esempio il programma di default di GNOME è **GNOME Text Editor** (chiamato semplicemente "Editor di testo" nei menù, che ha sostituito lo storico **gEdit**), quello di KDE è **KWrite** mentre quello di XFCE è **mousepad**. Tuttavia il programma più completo è **Kate** che, oltre ad essere un semplice editor di testo, può essere usato per programmare grazie al suo plugin di riconoscimento dei linguaggi di programmazione oppure può essere usato per la scrittura di documenti. Come già visto più volte, i file possono avere nomi ed estensioni *strane* e molti file di testo non hanno estensione il classico txt che di solito si trova su altri sistemi operativi, dobbiamo sempre tenere a mente che sui sistemi basati su GNU Linux le estensioni non hanno molto valore se non per pura naming-convention o estetica: molti file hanno estensione conf e tipicamente si trovano nella cartella /etc o una sottodirectory ma alcuni file hanno nomi non parlanti o possono essere senza estensione come il file `fstab`. Da snapd è possibile scaricare il famoso Notepad++ oppure nei repository ufficiali è possibile selezionare **jEdit**, questi due programmi sono i più famosi e potenti programmi per la modifica di file di testo.

Per esplorare e navigare tra le varie cartelle del sistema, oltre che alla riga di comando, è possibile utilizzare i tanti programmi file manager, tipicamente ogni Desktop ha il proprio file manager di default e spesso in un desktop è possibile trovarne anche più di uno: il programma predefinito del desktop GNOME è **Nautilus** (chiamato "File" nei menù), semplice e integrato con il desktop, che permette di gestire anche le cartelle di rete e i dispositivi esterni. Il programma predefinito del Desktop KDE è **Dolphin** che presenta una interfaccia molto semplice e veloce, rimane il più intuitivo programma per navigare tra le cartelle, sono disponibili i plugin per visualizzare l'albero delle cartelle, ovviamente questo è compatibile con tutti i Desktop e permette anche di avere una shell in basso alla finestra che segue l'utente nella navigazione nelle cartelle. Nel desktop KDE è disponibile anche lo *storico* **Konqueror**, che in passato era il file manager predefinito e oggi è usato principalmente come browser web, può essere usato anche in altri desktop e permette di visualizzare l’albero delle cartelle, inoltre sono integrati anche un visualizzatore di immagini, un piccolo editor di testo e il sistema veloce per gestire i file archivi (come zip e tar). Ovviamente un utente può benissimo usare un qualsiasi altro programma disponibile sui Desktop oppure basta aprire Synaptic per installarne decine, lo storico commander può essere trovato con il nome di Midnight Commander oppure **GNOME Commander**. Per le traduzioni di testi è possibile usare il semplicissimo ma utilissimo programma **Dialect** che permette di tradurre testi e file di testo con pochi click usando i servizi remoti.


## Compressione ZIP e simili

Gli standard di compressione del mondo GNU Linux si chiamano `tar` (che raggruppa più file in uno solo senza comprimerli), `gz`, `bz2`, `xz` e il più recente `zst` (zstd, molto veloce), ma possono essere usati anche altri formati come i più famosi `zip`, `7z` e `rar`, per riconoscere in quale formato è compresso un file basta guardare l’estensione del file, da notare che le estensioni possono essere composte: per esempio un file può avere estensione `nomefile.tar.gz` oppure il semplice `nomefile.zip`. Per i file `7z` è disponibile il pacchetto `7zip`, mentre visto che il formato rar è un algoritmo proprietario e non free, per poterlo usare è necessario installare il pacchetto `unrar` dal repository "non free" del mirror oppure il pacchetto libero `unar`, che permette di estrarre i file rar e molti altri formati.

Per usare lo standard TAR da riga di comando, i principali comandi sono:
```bash
$ tar -cf namefiletar.tar file1 file2 ... per creare un file non compresso nel formato tar
$ tar -xf namefiletar.tar per estrarre un file non compresso nel formato tar
$ tar -czf namefiletar.tar.gz file1 file2 ... per creare un file compresso nel formato tar e gzip
$ tar -xzf namefiletar.tar.gz per estrarre un file compresso nel formato tar e gzip
$ tar -tf namefiletar.tar.gz per vedere la lista dei file contenuti nell'archivio
$ tar -cJf namefiletar.tar.xz file1 file2 ... per creare un file compresso nel formato tar e xz
$ tar --zstd -cf namefiletar.tar.zst file1 file2 ... per creare un file compresso nel formato tar e zstd
```
I principali parametri del comando tar sono:
- c per creare
- x per estrarre
- t per vedere la lista dei file contenuti in un TAR
- v (verbose) per visualizzare i nomi dei file mentre vengono elaborati
- f per indicare il nome del file archivio
- z per creare/estrarre un file compresso con gzip
- j per creare/estrarre un file compresso con bzip2
- J per creare/estrarre un file compresso con xz
- --zstd per creare/estrarre un file compresso con zstd

in fase di estrazione non è necessario indicare il tipo di compressione, perché le versioni recenti di tar lo riconoscono automaticamente.

Per chi usa invece un desktop ci sono varie possibilità, il migliore programma che avete a disposizione è un programma chiamato *Gestore di archivi* che potete trovare sul menù Accessori di tutti i desktop, con questo semplice programma potete creare, comprimere e decomprimere file compressi in tutti i formati. Se invece usate Konqueror o Dolphin, potete usare il sistema integrato per la gestione dei sistemi di compressione chiamato **ark** che deve essere installato dal gestore dei pacchetti Synaptic e vi permetterà di gestire tutti i formati con pochi click: basta cliccare con il tasto destro del mouse su file o directory per avere la funzionalità "Comprimi" o su un singolo file compresso per avere la funzionalità di decompressione.

## Browser e mail

Nel mondo GNU Linux e Debian potete trovare moltissimi programmi per la navigazione internet e la gestione delle mail, il browser più famoso in assoluto per GNU Linux è **Firefox** che è installato di default su tutte le distribuzioni Debian recenti nella versione ESR (Extended Support Release, pacchetto `firefox-esr`), cioè la versione con supporto esteso che riceve gli aggiornamenti di sicurezza ma cambia funzionalità meno spesso. Nei sistemi GNU Linux potete usare anche altri programmi come Konqueror ed Epiphany (chiamato **GNOME Web** nei menù).

Per installare il browser **Opera** è necessario aggiungere il repository proprietario e poi installare il pacchetto con i comandi:
```
# wget -qO- https://deb.opera.com/archive.key | gpg --dearmor -o /usr/share/keyrings/opera-archive-keyring.gpg
# add-apt-repository "deb [arch=i386,amd64 signed-by=/usr/share/keyrings/opera-archive-keyring.gpg] https://deb.opera.com/opera-stable/ stable non-free"
# apt install opera-stable
```
Per installare il browser **Google Chrome** è consigliato scaricare e installare la versione dal repository proprietario di google:
```
# wget -qO - https://dl.google.com/linux/linux_signing_key.pub | gpg --dearmor -o /usr/share/keyrings/googlechrome-linux-keyring.gpg
# echo "deb [arch=amd64 signed-by=/usr/share/keyrings/googlechrome-linux-keyring.gpg] https://dl.google.com/linux/chrome/deb/ stable main" | tee /etc/apt/sources.list.d/google-chrome.list
# apt update
# apt install -y google-chrome-stable
```
da notare che questa installazione va automaticamente ad aggiungere il repository per i successivi aggiornamenti. Nei repository ufficiali di Debian è disponibile anche **Chromium**: un web browser open source da cui deriva Google Chrome, inizialmente l'idea di Google era quella di mantenere un solo progetto ma alla fine si sono creati due progetti paralleli che hanno sviluppi simili ma non uguali tanto che i browser hanno comportamenti differenti a volte. Per quanto riguarda i programmi per gestire le mail c'è molta scelta, il mio preferito è **Thunderbird Mail** (ex progetto **IceDove** derivante da *Firefox*), però potete usare anche altri programmi nativi come Evolution, Balsa, Gnus e Alpine (evoluzione dello storico Pine). 


Per quanto riguarda il browser **Microsoft Edge** è disponibile la versione stabile, oltre alle versioni di prova *beta* e *dev*, scaricabile come pacchetto deb dal sito ufficiale di microsoft
```
https://www.microsoft.com/edge/download
```
oppure è possibile procedere con l'installazione tramite il gestore dei pacchetti, configurando la sorgente corretta con i comandi:
```
# curl https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > microsoft.gpg
# install -o root -g root -m 644 microsoft.gpg /usr/share/keyrings/
# echo "deb [arch=amd64 signed-by=/usr/share/keyrings/microsoft.gpg] https://packages.microsoft.com/repos/edge stable main" > /etc/apt/sources.list.d/microsoft-edge.list
# rm microsoft.gpg
# apt update
# apt install microsoft-edge-stable
```
Si rimanda alla pagina ufficiale per tutte le informazioni e i dettagli tecnici.

Per installare l'applicazione **Discord** basta scaricare il pacchetto dal sito ufficiale, con i comandi:
```
# wget "https://discord.com/api/download?platform=linux&format=deb" -O discord.deb
# apt install ./discord.deb
```

Nelle precedenti versioni di questo documento era presente una guida per installare **skype** ma purtroppo il servizio non è più disponibile quindi è il pacchetto è stato rimosso dai repository.

## Applicazioni multimediali

Anche per quanto riguarda la multimedialità nei sistemi GNU Linux sono presenti moltissimi programmi, non solo per la visualizzazione dei video ma anche per l'editing video e sono disponibili plugin per tutti i formati; inoltre in tutte le distribuzioni sono presenti i programmi e i driver per vedere la TV con il computer, ovviamente questo è possibile se nel pc è presente un dispositivo di acquisizione TV come le chiavette USB. 
Nelle precedenti versioni di Debian era necessario installare le librerie multimediali manualmente ma ora l'installazione è automatica, la lista dei pacchetti è libavcodec61, libavdevice61, libavformat61, libdvdnav4, libdvdread8t64,libxvidcore4.

La base del sistema audio è il sottosistema **ALSA**, cioè la parte del Kernel Linux che comunica con le schede audio, ad oggi non ci sono più problemi per la compatibilità con le varie schede audio delle tante marche di computer quindi automaticamente il sistema installerà ALSA e vi installerà anche una serie di pacchetti per l'uso della stessa scheda, compreso il programma per gestire i volumi e la riproduzione dei suoni base, è possibile trovare la lista dei programmi nella categoria Multimedia. Sopra ad ALSA, dalla versione 12 di Debian, il server audio predefinito è **PipeWire**, che ha sostituito il precedente PulseAudio: gestisce il mix dei suoni di tutte le applicazioni, i dispositivi Bluetooth, il passaggio tra cuffie e altoparlanti e anche i flussi video, come la condivisione dello schermo nelle sessioni Wayland. Lo stato del server audio si può verificare con i comandi `wpctl status` e `systemctl --user status pipewire`, mentre le applicazioni pensate per PulseAudio continuano a funzionare grazie al livello di compatibilità `pipewire-pulse`. Per la visualizzazione dei video c'è l'imbarazzo della scelta: il più famoso è **Totem** anche se nelle recenti versioni è disponibile con fantastico nome **Videos**, lettore molto semplice e comodo, in tutti i desktop è il programma di default. La lista dei player di file multimediali è lunghissima ed eviterò di annoiare il lettore (come sempre ho cercato di fare in questo documento), sono elencati solo i programmi degni di nota:

- **VLC** famoso player gratuito disponibile anche su altre piattaforme
- **mpv** player video leggerissimo e velocissimo, controllabile da tastiera e da riga di comando
- **Celluloid** interfaccia grafica semplice e moderna per mpv, ben integrata con il desktop GNOME
- **Rhythmbox** programma per ascoltare e organizzare la musica, predefinito in GNOME
- **Elisa** programma per ascoltare e organizzare la musica, predefinito in KDE
- Amarok programma per ascoltare musica avendo la possibilità di creare una playlist, storico programma di KDE oggi poco aggiornato
- Kaffeine programma per guardare video e TV digitale
- MPlayer player di video da riga di comando, *deprecato* e sostituito da mpv
- Codeine programma molto semplice e con le scalette di produzione, *deprecato* e non più disponibile
- KPlayer simile a Totem anche se incompleto in alcuni punti, *deprecato* e non più disponibile
- RealPlayer programma ormai in disuso e *finalmente rimosso*

Chi dispone di una scheda di acquisizione TV di tipo DVB-T (digitale terrestre) può tranquillamente vedere i canali: Debian contiene dei programmi per guardare la tv e registrare i propri programmi preferiti, una lista parziale dei programmi a disposizione come Kaffeine, MythTV e XawTV (quest'ultimo *deprecato* perché pensato per le vecchie schede analogiche). Per GNU Linux esistono anche una lunga lista di programmi per la manipolazione e l'editing audio e video, i tre programmi storici sono Kwave, **Audacity** e **Avidemux**, i primi due sono utili per modificare file audio come mp3, il terzo è un semplice programma che serve per modificare, concatenare i file video, anche se è conveniente usare programmi da riga di comando come **FFmpeg**. Per il montaggio video vero e proprio sono disponibili programmi più recenti e completi come **Kdenlive** e **Shotcut**, che permettono di lavorare su più tracce con transizioni, titoli ed effetti.

Per Debian è disponibile anche il famoso programma **OBS**, questo permette di eseguire registrazioni video e di eseguire streaming su alcune piattaforme come Twitch. Il programma è disponibile nel repository ufficiale di Debian con il nome di **obs-studio**. Per chi volesse creare il proprio DVD può provare ad usare il programma mandvd (*deprecato* e non più disponibile nei repository, l'alternativa attuale è **DVDStyler**), questo programma permette di aggiungere i tuoi video al progetto del DVD, assegnare un immagine per creare il tasto di selezione di ciascun video, creare dei video slideshow delle tue foto (con o senza musica di sottofondo); alla fine del progetto, si converte il tutto nella classica struttura DVD, e si sceglie se masterizzare il progetto con K3B oppure creare un immagine ISO, scelta utile in caso ci sia la necessita di fare più copie. Per chi volesse invece copiare un DVD sul disco può usare **HandBrake**, programma che permette di convertire i DVD e i file video in formati moderni come mp4 e mkv.

Per **Spotify** è consigliato l'uso del gestore snapd
```bash
$ snap install spotify
```
Su Synaptic potete trovare un elenco completo di tutte le applicazioni disponibili su Debian per la visualizzazione e l'editing di immagini e foto, dovete tenere presente anche che ogni desktop manager ha il proprio programma di visualizzazione delle immagini, è consigliato provare tutti i programmi già disponibili prima di scegliere un uno specifico. Per prima cosa dovete sapere che lo standard di GNU Linux per le immagini è il png anche se potete trovare e usare tranquillamente i formati jpg o gif. Tra i programmi per la modifica delle immagini è disponibile il famoso programma **GIMP (GNU Image Manipulation Program)**, che è il più famoso programma di GNU Linux per la modifica delle immagini e uno dei più usati al mondo visto che è disponibile su tutte le piattaforme ed è completamente gratuito, le ultime versioni sono veramente all'altezza dei rivali. Per la grafica 3D è disponibile il famoso **Blender** anche se, in questo caso, conviene usare la versione su Snapd in quanto è una versione più recente; mentre è possibile usare Dia che permette di creare diagrammi di flusso, circuiti elettrici, grafici UML, diagrammi di rete, diagrammi E-R ed altri ancora.

All'interno dei desktop manager principali è possibile trovare installati automaticamente dei PDF reader, come **Evince** (chiamato "Visualizzatore di documenti", sostituito dal nuovo **Papers** nelle versioni più recenti di GNOME) e **Okular** in KDE, però si possono installare anche altri programmi: kPDF e pdfedit (entrambi *deprecati* e non più disponibili) sono stati sostituiti da **PDF Arranger**, che permette di unire, dividere, ruotare e riordinare le pagine dei file PDF, e da **Xournal++**, che permette di scrivere, evidenziare e firmare i documenti PDF.

Senza alcun dubbio **K3B** è la migliore applicazione per GNU Linux per la masterizzazione di CD-ROM e DVD, sorprende sempre la velocità e la semplicità d'uso di questa applicazione anche se per masterizzare è possibile scegliere anche altri programmi come **Brasero** nel desktop GNOME, GnomeBaker e Nero for GNU Linux (entrambi *deprecati* e non più disponibili), oppure i comandi da riga di comando cdrecord e growisofs mentre per creare dischi-video potete provare VCDImager.

## Dropbox

Per i servizi **Dropbox** esiste il pacchetto dedicato ufficiale, purtroppo non è nei repository ufficiali è necessario scaricare il pacchetto manualmente perché non esiste repository dedicato, è possibile seguire la [guida ufficiale](https://www.dropbox.com/install-linux) che indica di eseguire i seguenti comandi:
```
cd ~ && wget -O - "https://www.dropbox.com/download?plat=lnx.x86_64" | tar xzf -
~/.dropbox-dist/dropboxd
```
Da aggiungere due annotazioni: la prima è che l'icona del sistema compare nei desktop GNOME solo se è installata la estensione "Appindicator", la seconda è che l'icona non funziona molto bene, bisogna infatti bloccare il computer e poi ri-eseguire la login. Alla prima esecuzione il programma vi aprirà la schermata di autenticazione in un browser. 

Per avviare il demone Dropbox all'avvio del sistema bisogna eseguire una configurazione manuale creando il file
```
nano ~/.config/autostart/dropbox.desktop
```
con il contenuto:
```
[Desktop Entry]
Name=Dropbox
GenericName=File Synchronizer
Comment=Sync your files across computers and to the web
Exec=/home/nomeutente/.dropbox-dist/dropboxd
Terminal=false
Type=Application
Icon=dropbox
Categories=Network;FileTransfer;
StartupNotify=false
```

Può succedere che dopo questa configurazione, all'avvio di un desktop il sistema chieda una login come utente root, questo problema si verifica perché nella cartella locale di Sync sono presenti file non *assegnati* all'utente ma ad altri (come l'utente root). Per risolvere questo problema bisogna eseguire un comando `chown` sui file incriminati, per trovarli si può eseguire il comando
```
# find /mnt/Dati/Dropbox/ ! -user alnao -exec chown alnao:alnao "{}" \;
```

## Giochi e Steam

A differenza di quello che si pensa, GNU Linux ha una grandissima varietà di giochi ed è ormai superfluo dire che questi giochi possono funzionare indipendentemente dal desktop usato, questa lista comprende passatempi, come solitari e arcade, oppure giochi più complicati, come gare d'auto e sparatutto, non poteva mancare anche una versione di Mame, il famoso emulatore di ROM di giochi delle vecchie console, ricordando che è illegale giocare con ROM se non si possiede il gioco originale. Una lista completa di tutti i giochi disponibili è disponibile nel sito ufficiale.

Il gioco **Minecraft** è disponibile per GNU LINUX: dal sito ufficiale è possibile scaricare che risulta molto veloce, una volta scaricata la versione basta lanciare il pacchetto-jar auto-installante per avere il gioco disponibile nel proprio sistema. Il pacchetto di Minecraft è disponibile per l'installazione anche da Snapd.

Cedega è stato un progetto per far funzionare giochi e programmi compilati per Microsoft Windows sui sistemi GNU Linux, il progetto era a pagamento acquistabile direttamente dal sito ufficiale, purtroppo da qualche anno il progetto è stato abbandonato e non è più consigliato usare tale programma. Oggi per eseguire giochi e programmi Windows sono disponibili diversi progetti gratuiti:
- **Wine** è il livello di compatibilità storico che permette di eseguire i programmi Windows su GNU Linux senza bisogno di una macchina virtuale, è disponibile nei repository ufficiali di Debian e sta alla base di quasi tutti gli altri progetti.
- **Proton** è la versione di Wine sviluppata da Valve e integrata in Steam, permette di avviare direttamente dal launcher migliaia di giochi pensati per Windows attivando l'opzione "Steam Play" nelle impostazioni.
- **Lutris** è una piattaforma che raccoglie in un'unica interfaccia giochi nativi, emulatori e giochi Windows, con script di installazione già pronti preparati dalla comunità.
- **Heroic Games Launcher** è un launcher alternativo per i giochi acquistati sugli store di Epic Games, GOG e Amazon Prime Gaming, che usa Wine e Proton in automatico senza configurazioni manuali.
- **Bottles** permette di creare e gestire ambienti Wine separati (detti *bottiglie*) per ogni programma o gioco, in modo che le configurazioni di uno non interferiscano con gli altri.

Per i sistemi GNU Linux e Debian è disponibile l'installer del launcher **Steam** scaricabile da snap con il solito comando
```bash
$ snap install steam
```
È possibile installare anche il launcher di EpicGames, si rimanda al sito ufficiale in quanto è necessario scaricare e usare Wine come emulatore, tuttavia io sconsiglio l'uso di Wine se non strettamente necessario.


Esistono altri di tipi di launcher e/o piattaforme di gaming, per esempio il recente gioco **hytale** è disponibile nella piattaforma **flatpak**, per procedere con i passi
- per poter giocare è necessario aver acquistato il gioco tramite il sito ufficiale [hytale.com](https://www.hytale.com)
- scaricare il file dal sito ufficiale [hytale.com/download](https://accounts.hytale.com/download) dopo aver verificato i requisiti minimi
- installare il pacchetto flatpak
  ```
  # apt install flatpak
  ```
- avviare il download di flatpak con il comando
  ```
  $ flatpak --user install ~/Downloads/hytale-launcher-latest.flatpak
  ```
  - nota: prestare attenzione perché questo comando scarica e installa diversi Gb di pacchetti
- avviare il gioco con il comando
  ```
  flatpak run com.hypixel.HytaleLauncher
  ```
- eventualmente creare l'icona nel desktop GNOME creando il file `~/.local/share/applications/HytaleLauncher.desktop` con il contenuto
  ```
   [Desktop Entry]
    Encoding=UTF-8
    Name=Hytale
    Exec=flatpak run com.hypixel.HytaleLauncher
    Icon=/usr/share/icons/hicolor/scalable/apps/org.gnome.Settings-wellbeing-symbolic.svg
    Terminal=false
    Type=Application
    Categories=Gaming;
  ```



# Come gestire i demoni di Debian

In informatica non esiste uno standard che definisca esattamente cosa è un server e cosa è un servizio, la differenza spesso non è così evidente e i termini vengono spesso confusi anche a causa di traduzioni non precisissime, in questo documento non sono presenti definizioni o trattati tecnici a riguardo e verrà usato il termine **demoni**, traduzione dal termine inglese `daemon`, termine usato quasi sempre nel mondo GNU LINUX per identificare sia i server sia i servizi. Con le dovute cautele prendiamo per vera la definizione più usata cioè che un demone è un processo in esecuzione in background sempre attivo, senza il bisogno di un gestione diretta dell'utente e che risponde quando viene invocato, un esempio classico è il demone CUPS che gestisce le stampanti: questo rimane attivo in background e resta in ascolto finché qualcuno non lo invoca lanciando un processo di stampa.

GNU Linux e Debian forniscono una numerosa proposta di demoni e anche di programmi per l'iterazione con i quelli attivi sul sistema, per esempio il programma **ss** (che ha sostituito il vecchio netstat, non più installato di default) permette di monitorare le connessioni di rete e di elencare tutte le informazioni utili (socket aperti, porte in ascolto, processi associati, ecc...) visto la maggior parte dei demoni è disponibile via rete con i protocolli TCP/IP, per ottenere l'elenco di tutte le porte in ascolto con il nome del processo (cioè del demone) che le ha aperte basta lanciare il comando:
```
# ss -tulpn
```
dove le opzioni indicano rispettivamente le connessioni TCP (`t`) e UDP (`u`), solo le porte in ascolto (`l`), il processo associato (`p`) e gli indirizzi in formato numerico (`n`). L'elenco dei nomi standard associati alle porte di rete è disponibile nel file:
```
/etc/services
```
dove ad ogni porta numerica è associato il nome del servizio che la usa tipicamente (per esempio la porta 22 al servizio ssh e la porta 80 al servizio http), da notare che questo file non indica quali demoni sono installati o attivi nel sistema.

Una caratteristica base di tutti i sistemi operativi derivati da Unix (tra i quali appunto GNU Linux e Debian) è che qualsiasi elemento del sistema viene visto come se fosse un file, anche i demoni sono dei file anche se un bel po' speciali e si possono osservare in maniera dettagliata: lo strumento principe per questo scopo è lsof (LiSt Open Files), per esempio se con ss abbiamo visto che una porta è in ascolto sul nostro sistema, basta lanciare il comando:
```
# lsof -i
```
per avere in risposta l'elenco dettagliato di tutti i demoni in esecuzione con tutte le informazioni, per esempio il server web apache è descritto con le informazioni:
```
apache2    1701 www-data   4u  IPv6  14275      0t0  TCP *:http (LISTEN)
```
E' anche possibile lanciare il comando:
```
# lsof -i | grep www
```
per vedere se il demone Apache è attivo nel sistema.

In realtà, in GNU Linux quasi tutto è un demone, il sistema di stampa e la condivisione di file in rete sono gli esempi più semplici e in questo capitolo vedremo come installare i più semplici e utili demoni disponibili nella nostra distribuzione, notare che quando abbiamo installato il sistema base, abbiamo già installato alcuni demoni tra cui il gestore della schermata di login grafica (GDM con il desktop GNOME) e il demone systemd che gestisce l'avvio di tutti gli altri. Per quanto riguarda i demoni specifici di web-server e database vengono presentati nella sezione dedicata alla programmazione, in questa sezione sono presentati solo i demoni utili per l'utilizzo generico in modo da permettere ad un lettore di poter saltare il capitolo della programmazione se non interessato all'argomento.

## Sistema di stampa CUPS

In GNU Linux la gestione dei servizi per stampare e la gestione delle stampanti come periferiche viene gestito dal progetto **CUPS** che mette a disposizione un insieme di demoni e programmi per stampare, il problema principale è che non tutte le case produttrici di stampanti sviluppano driver per i sistemi GNU Linux, la situazione è molto migliorata nell'ultimo decennio e ormai quasi tutte le stampanti di rete e USB di ultima generazione sono **driverless**, cioè supportano lo standard IPP Everywhere (o AirPrint) e vengono riconosciute e configurate automaticamente senza installare alcun driver; per i modelli più vecchi sono disponibili i pacchetti dei driver delle varie marche, con nomi del tipo `printer-driver-*` (per esempio `printer-driver-hpcups` per le stampanti HP) oppure è possibile usare un driver generico che funziona su tutti i modelli di una generazione. Il demone CUPS (acronimo di Common UNIX Printing System) è semplice come installare tutte le applicazioni che abbiamo già visto: con Synaptic bisogna installare i pacchetti `cups`, `cups-browsed` (che rileva automaticamente le stampanti di rete) e `foomatic-db` senza il pacchetto lpr (una vecchia alternativa a CUPS ormai in disuso), inoltre per poter gestire le stampanti senza essere root bisogna aggiungere il proprio utente al gruppo `lpadmin` con il comando `usermod -aG lpadmin nomeutente`.

Una volta installati i pacchetti necessari il tutto, basta aprire un browser e andare all'indirizzo:
```
http://localhost:631/
```
per accedere al programma web di gestione del server di stampa. Da questa comoda interfaccia si possono gestire le stampanti (installarle, cancellarle, fermarle) e si possono anche gestire i processi di stampa. Oltre all'interfaccia web di CUPS, i vari Desktop manager mettono a disposizione vari programmi per la configurazione le stampanti oppure è possibile usare il pannello di controllo WebMin. Per condividere una stampante collegata al computer con gli altri computer della rete locale basta attivare l'opzione di condivisione nella pagina di amministrazione di CUPS: la stampante viene pubblicata in rete con il protocollo IPP ed è utilizzabile sia dagli altri sistemi GNU Linux sia da Windows e macOS, senza bisogno di installare il demone Samba.


## Condivisioni di rete con Samba

Se nella rete sono presenti nodi con altri sistemi operativi è possibile usare il servizio di rete **Samba** che permette di condividere file e stampanti tra i vari sistemi operativi, per attivarlo vi basta installare il pacchetto Samba: il demone della condivisione con il protocollo SMB (chiamato anche CIFS), il protocollo usato dal sistema operativo Windows per condividere cartelle e stampanti e supportato anche dai sistemi operativi di Apple; il vecchio protocollo NetBIOS, usato in passato per trovare i computer nella rete, è ormai superato. Nelle vecchie versioni di Debian era presente anche un software web per la configurazione di Samba ma `swat` è stato tolto dai repository quindi vi sconsiglio di installarlo perché non più aggiornato. La configurazione del demone può essere fatta in due modi:
- modificando il file di configurazione 
  ```
  /etc/samba/smb.conf
  ```
  aggiungendo a mano le configurazioni
  ```
  [global]
    # set di caratteri usato per i nomi dei file
    unix charset = UTF-8
    # interfacce di rete su cui il demone resta in ascolto (il nome della scheda di rete si legge con il comando ip addr)
    interfaces = 127.0.0.0/8 enp1s0
    bind interfaces only = yes
    # gli accessi con un utente sconosciuto vengono trattati come ospite (guest)
    map to guest = bad user

  # nome della condivisione, a scelta
  [Share]
    # cartella condivisa
    path = /mnt/Dati/share
    # permette la scrittura
    writable = yes
    # permette l'accesso senza password come utente ospite (nobody)
    guest ok = yes
    # tutti gli accessi vengono eseguiti come utente ospite
    guest only = yes
    # permessi assegnati ai file creati
    force create mode = 777
    # permessi assegnati alle cartelle create
    force directory mode = 777
  ```
  e poi riavviare il demone con il comando
  ```
  # systemctl restart smbd
  ```
  - ⚠️🔶 $\textcolor{orange}{\textsf{Nota importante}}$: questa configurazione è molto base e permette a chiunque sia collegato alla rete di leggere, modificare e cancellare i file della condivisione senza password, quindi va usata solo in una rete domestica fidata e non è adatta ad un server reale o ad una rete aziendale, si rimanda alla documentazione per tutte le configurazioni 🔶⚠️
  - le versioni recenti di Windows 11 (dalla 24H2) bloccano di default l'accesso come ospite alle condivisioni di rete, quindi è consigliata la variante con utente autenticato, che sostituisce la sezione `[Share]` precedente:
    ```
    [Share]
      path = /mnt/Dati/share
      writable = yes
      # solo gli utenti indicati possono accedere, con la password impostata con il comando smbpasswd (vedi sotto)
      valid users = nomeutente
      # permessi assegnati ai file e alle cartelle create
      create mask = 0664
      directory mask = 0775
    ```
- usare WebMin nella sezione "Samba Windows File Sharing" e aggiungendo le configurazioni di autenticazione e file-share options.

In un'installazione standard di Debian non è attivo nessun firewall, tuttavia se nel sistema è stato installato e abilitato un firewall come **ufw** (lo stato si verifica con il comando `ufw status`) questo blocca di default tutte le connessioni in ingresso "sconosciute", comprese le connessioni generate dalla rete nella LAN, quindi una volta configurate le condivisioni SAMBA è consigliato di controllare il firewall e autorizzare i computer della propria rete locale. È consigliato aprire il servizio solo alla propria rete locale e non a tutti, indicando l'indirizzo della propria rete nel comando:
```
# ufw allow from 192.168.1.0/24 to any app Samba
```
L'alternativa, sconsigliata, è permettere a chiunque di accedere al servizio Samba aprendo il firewall a tutte le connessioni con i comandi:
```
# ufw allow 139
# ufw allow 445
```
Da notare che l'accesso è limitato agli utenti del computer in cui è in esecuzione il demone, quindi si dovrà fare l'autenticazione con username e password, anche se si è all'interno di un dominio di rete. Se non si è all'interno di un dominio gestito bisogna, per ogni utente abilitato alla connessione, settare la password di accesso via Samba con il comando:
```
# smbpasswd -a <nomeUtente>
```
così sarà possibile accedere via Explorer inserendo nella barra degli indirizzi l'indirizzo IP preceduto da due barre oppure eseguendo il mount con il comando dalla console dei comandi di Windows:
```
net use L: \\myserver\myshare /u:myuser mypassword
```


## I RunLevel

Un runlevel è uno stato logico del sistema in cui è possibile eseguire un insieme di operazioni (per esempio lo spegnimento, la modalità di manutenzione o la modalità normale con o senza desktop grafico). Nelle versioni di Debian precedenti alla 8 questi stati erano gestiti dal sistema SysV, mentre oggi sono gestiti da **systemd** con il concetto di **target**.

- ⚠️🔶 $\textcolor{orange}{\textsf{Nota storica}}$: nel vecchio sistema SysV esistevano 7 livelli: 0 per lo spegnimento, 1 per la modalità di manutenzione con un solo utente, da 2 a 5 per le modalità normali (in Debian senza distinzioni tra loro, di default veniva utilizzato il 2), 6 per il riavvio e S eseguito sempre all'avvio della macchina. I livelli erano configurati nel file `/etc/inittab` e basati sugli script della cartella `/etc/init.d/`, che dovevano prevedere almeno i parametri start, stop e restart e venivano collegati con dei link nelle cartelle `/etc/rcX.d/` (dove X è il numero del livello) con nomi che iniziano per "S" (start) o "K" (kill) seguiti da un numero che ne indicava l'ordine di esecuzione. Nelle recenti versioni di Debian il sistema `inittab` è stato rimosso, alcuni script sono ancora presenti nella cartella `/etc/init.d/` solo per compatibilità e vengono gestiti anch'essi da systemd, queste note rimangono in questo documento per storia 🔶⚠️

Il nuovo sistema di gestione si chiama **Systemd** e ha sostituito completamente inittab, al posto dei runlevel definisce dei **target**, cioè gruppi di servizi da avviare insieme; i principali target con il corrispondente vecchio runlevel sono:
- `poweroff.target` (runlevel 0): spegnimento del sistema
- `rescue.target` (runlevel 1): modalità di manutenzione, con un solo utente e quasi nessun servizio attivo
- `multi-user.target` (runlevel 2, 3 e 4): modalità normale con tutti i servizi ma senza desktop grafico, tipica dei server
- `graphical.target` (runlevel 5): modalità normale con il desktop grafico, tipica dei computer desktop
- `reboot.target` (runlevel 6): riavvio del sistema

I target si gestiscono con i comandi:
```
$ systemctl get-default
# systemctl set-default multi-user.target
# systemctl isolate rescue.target
```
il primo comando visualizza il target usato all'avvio, il secondo imposta l'avvio senza desktop grafico (con `graphical.target` si ripristina l'avvio con il desktop) mentre il terzo passa immediatamente alla modalità di manutenzione.

Il demone systemd per la gestione centralizzata del sistema definisce alcuni comandi molto utili:
- ```$ systemctl``` la lista di tutti i demoni e le unità caricate
- ```$ systemctl status``` mostra lo stato del sistema generale
- ```$ systemctl status apache2``` mostra lo stato di un particolare demone
- ```# systemctl start apache2``` lancia l'avvio di un demone
- ```# systemctl stop apache2``` ferma immediatamente un demone in esecuzione
- ```# systemctl restart apache2``` ferma e poi avvia un demone in esecuzione
- ```# systemctl enable --now apache2``` abilita l'avvio automatico del demone all'accensione del sistema e lo avvia subito
- ```# systemctl disable --now apache2``` disabilita l'avvio automatico del demone e lo ferma
- ```$ systemctl is-enabled apache2``` verifica se un demone viene avviato automaticamente all'accensione
- ```$ systemctl --failed``` elenca i demoni che non sono riusciti ad avviarsi
- ```# systemctl daemon-reload``` ricarica la configurazione dopo la modifica o la creazione di un file di servizio
- ```$ journalctl -u apache2``` visualizza i log di un particolare demone

per maggiori informazioni su questo sistema di gestione dei demoni è disponibile la [pagina ufficiale](https://systemd.io/).

In Debian 13 così come nelle versioni recenti precedenti, `/etc/rc.local` è deprecato perché il sistema di init predefinito è systemd, che gestisce l'avvio dei servizi in modo parallelo e basato su unità. Sebbene systemd offra una compatibilità limitata tramite systemd-rc-local-generator, la pratica raccomandata è creare un'apposita systemd service unit per eseguire script o comandi all'avvio, questo verrà mostrato in una sezione dedicata.

## Schedulazioni con Cron

Un demone base di tutti i sistemi GNU Linux si chiama **cron** (e spesso chiamato **crontab**), questo permette la schedulazione e l'esecuzione di comando ad un orario e/o frequenze prefissati, tale demone viene lanciato in background all'avvio del sistema e si basa sul file di configurazione
```
/etc/crontab
```
per le voci di sistema (chiamate entry) e i file contenuti nelle cartelle:
```
/etc/cron.d/
/var/spool/cron/crontabs
```
in questa ultima cartella si trova un file per ogni utente dove sono contenute le schedulazioni personalizzate dall'utente visto che di default tutti gli utenti su Debian possono eseguire il comando crontab e possono schedulare script o programmi a meno che non siano censiti nel file `/etc/cron.deny`; il demone controlla ogni minuto se i file sono stati modificati, quindi le modifiche diventano attive senza bisogno di riavviarlo. I file della cartella `/var/spool/cron/crontabs` non vanno modificati a mano ma sempre tramite il comando **crontab**:
```
$ crontab -e
$ crontab -l
```
il primo comando apre con l'editor di testo le schedulazioni dell'utente (alla prima esecuzione viene chiesto quale editor usare) e al salvataggio ne verifica la correttezza, il secondo visualizza le schedulazioni configurate; da root è possibile gestire le schedulazioni di un altro utente aggiungendo il parametro `-u nomeutente`.

Ci sono alcune cartelle di Cron molto importanti:

- ```/etc/cron.hourly```: in questa directory sono contenuti gli script da eseguire ogni ora
- ```/etc/cron.daily```: in questa directory sono contenuti gli script da eseguire ogni giorno
- ```/etc/cron.weekly```: in questa directory sono contenuti gli script da eseguire ogni settimana
- ```/etc/cron.monthly```: in questa directory sono contenuti gli script da eseguire ogni mese

queste cartelle non contengono righe di schedulazione ma script eseguibili completi, che vengono lanciati tutti insieme dal programma `run-parts` alla frequenza indicata dal nome della cartella: da notare che `run-parts` ignora i file il cui nome contiene un punto, quindi uno script chiamato `backup.sh` non verrebbe mai eseguito e va rinominato in `backup`.

Nei file di schedulazione degli utenti (quelli modificati con `crontab -e`) ogni riga corrisponde ad un comando da eseguire e deve seguire il seguente schema:
```
* * * * * comando
```
mentre nel file `/etc/crontab` e nei file della cartella `/etc/cron.d/` è presente una colonna in più, prima del comando, che indica l'utente con cui eseguire il comando, per esempio:
```
* * * * * root comando
```
dove in questo schema ogni carattere * corrisponde ad una "colonna" di schedulazione:

- la prima colonna sono i minuti (indicata con m) con il range 0-59
- la seconda colonna sono le ore (indicata con h) con il range 0-23
- la terza colonna è il giorno del mese (indicato con dom) con il range 1-31
- la quarta colonna è il mese (indicato con mon) con il range 1-12
- la quinta colonna è il il giorno della settimana (indicato con dow) con il range 0-6 dove 0 è la domenica

per esempio la riga:
```
12 * * * * /mnt/Dati/daEseguire.sh
```
esegue il comando tutti i giorni, a tutte le ore al minuto 12, un altro esempio di schedulazione:
```
30 * 7 * * /mnt/Dati/daEseguire.sh
```
esegue il comando il settimo giorno del mese a qualsiasi ora ma al minuto 30.

Si possono anche mettere combinazioni di numeri, per esempio un range indicando "1-10" si indica tutti i minuti da 1 al 10; un elenco per esempio "1,21,31" avvia ai minuti 1,21 e 31; indicare la frequenza per esempio "*/2" indica da eseguire ogni due minuti, un esempio pratico è:
```
6-12 */2 1,3,6,10 * * /comando/da/eseguire
```
dove vengono indicati tutti i minuti da 6 a 12, ogni due ore, nei giorni 1,3,6,10 del mese, di tutti i mesi. Altro esempio:
```
*/30 13,20 * 1-7,9-12 1-5 /comando/da/eseguire
```
il comando verrà eseguito nei giorni feriali (da lunedì a venerdì) di tutti i mesi tranne agosto, alle 13,00 - 13,30 - 20,00 - 20,30. Quando si scrivono questi comandi bisogna ricordarsi di analizzare anche dove vengono eseguiti: di default vengono eseguiti in background e un utente eventualmente collegato al sistema non si accorge di nulla, per eseguire applicazioni nei desktop degli utenti bisogna seguire delle configurazioni ulteriori descritte in una sezione dedicata.

- ⚠️🔶 $\textcolor{orange}{\textsf{Nota importante}}$: spesso è complicato districarsi tra le varie schedulazioni configurate in un sistema, è consigliato l'uso di WebMin che permette di eseguire le configurazioni graficamente nella sezione "Scheduled Cron Jobs"  🔶⚠️

In alternativa a cron, nei sistemi Debian recenti è possibile usare i **timer** di systemd: ogni schedulazione è composta da un file `.service` con il comando da eseguire e da un file `.timer` con l'orario (per esempio `OnCalendar=*-*-* 23:00:00` per tutti i giorni alle 23), i vantaggi rispetto a cron sono che i log di ogni esecuzione vengono salvati nel journal, che un'esecuzione saltata perché il computer era spento può essere recuperata alla successiva accensione (opzione `Persistent=true`) e che l'elenco di tutte le schedulazioni con la data della prossima esecuzione si ottiene con il comando `systemctl list-timers`. Un esempio completo di timer è descritto nella sezione dedicata a Notify e Zenity.


## LAMP 

Quando si pensa ai sistemi GNU Linux si pensa anche al *matrimonio del secolo* chiamato **LAMP**: l'unione perfetta tra GNU Linux, **Apache**, **MySQL** & **PHP**. Questi quattro compongono uno stack tecnologico gratuito e open source utilizzabile per creare un server web completo, uno dei più usati nella storia dell'informatica. Possono essere installati separatamente selezionando i vari pacchetti ma è consigliato eseguire l'installazione in un unico comando *cioè non separare ciò che Dio ha unito*, i pacchetti da installare sono:
```
# apt-get install apache2 mariadb-client mariadb-server php php-mysql libapache2-mod-php
```
I pacchetti `php`, `php-mysql` e `libapache2-mod-php` installano automaticamente la versione di PHP presente nel repository ufficiale, in Debian 13 la versione 8.4 (corrispondente ai pacchetti `php8.4`, `php8.4-mysql` e `libapache2-mod-php8.4`), in questo modo all'aggiornamento di Debian verrà installata automaticamente la nuova versione di PHP; è sconsigliato usare versioni di pacchetti non ufficiali.

Una volta installati i pacchetti questi vengono auto-configurati tanto che il server web viene attivato automaticamente e risulta disponibile all'indirizzo:
```
http://localhost/
```

### Apache 

La configurazione di **Apache** in Debian è suddivisa in più file: il file principale `/etc/apache2/apache2.conf`, che normalmente non va modificato, e alcune cartelle che contengono le configurazioni specifiche:
- `/etc/apache2/sites-available/` i siti (virtual host), che si attivano e disattivano con i comandi `a2ensite` e `a2dissite`
- `/etc/apache2/conf-available/` le configurazioni aggiuntive, che si attivano e disattivano con i comandi `a2enconf` e `a2disconf`
- `/etc/apache2/mods-available/` i moduli del server, che si attivano e disattivano con i comandi `a2enmod` e `a2dismod`

i comandi di attivazione creano dei link nelle corrispondenti cartelle `sites-enabled`, `conf-enabled` e `mods-enabled`, che sono quelle effettivamente lette dal server. Il pacchetto `libapache2-mod-php` configura automaticamente l'esecuzione dei file `.php` e la pagina `index.php`, quindi non è necessario aggiungere altre configurazioni per PHP. Per impostare il nome del server, ed evitare il messaggio di avviso all'avvio di Apache, si può creare il file `/etc/apache2/conf-available/servername.conf` con la riga
```
ServerName localhost
```
e attivarlo con il comando
```
# a2enconf servername
```
Se si vuole configurare una cartella web nella home per ogni utente basta attivare il modulo dedicato con il comando
```
# a2enmod userdir
```
il modulo contiene già la configurazione necessaria nel file `/etc/apache2/mods-available/userdir.conf`:
```
UserDir public_html
<Directory /home/*/public_html>
  Options Indexes SymLinksIfOwnerMatch IncludesNoExec
</Directory>
```
con questa configurazione è stata attivata una cartella web per ogni utente configurato nel sistema, cioè basterà andare sulla home di un utente, creare una cartella con il nome public_html e questo sarà accessibile dal web all'indirizzo:
```
http://localhost/~nomeutente/
```
da notare che per sicurezza in Debian l'esecuzione dei file PHP nelle cartelle `public_html` degli utenti è disabilitata di default, si può abilitare commentando le righe indicate nel file `/etc/apache2/mods-available/php8.4.conf`. Dopo aver modificato la configurazione, per rendere effettive le modifiche, è consigliato verificare la correttezza dei file e poi riavviare il server con i comandi:
```
# apachectl configtest
# systemctl restart apache2
```
La cartella web virtuale di default è la cartella `/var/www/html/`, questa è consigliata in fase di sviluppo ma è possibile configurare altre cartelle specifiche: per creare/aggiungere un path specifico esposto dal webserver, basta creare un file di configurazione, per esempio `/etc/apache2/conf-available/php-dati.conf`, con un blocco di codice specifico indicando i path e il nome:
```
Alias "/Php/" "/mnt/Dati/Php/"
<Directory "/mnt/Dati/Php/">
  Options Indexes FollowSymLinks Includes
  AllowOverride All
  Require all granted
</Directory>
```
e attivarlo con i comandi
```
# a2enconf php-dati
# systemctl reload apache2
```
*Bisogna sempre ricordarsi di prestare la massima attenzione alla differenza maiuscole/minuscole sia per i nomi delle cartelle sia per i parametri di configurazione, i browser non sono case-sensitive ma il webserver e i protocolli di rete lo sono!*.

⚠️🔶 $\textcolor{orange}{\textsf{Nota importante}}$: questa sezione è una introduzione alla configurazione base di Apache e non copre tutti gli aspetti del web server. Essendo Apache un server web aperto e accessibile dalla rete, la **configurazione della sicurezza** è un aspetto fondamentale che non deve essere trascurato: è indispensabile informarsi adeguatamente riguardo alla gestione dei permessi, alla configurazione HTTPS/SSL, alla protezione contro attacchi comuni e alle best practice di hardening del server. Si rimanda alla [documentazione ufficiale di Apache sulla sicurezza](https://httpd.apache.org/docs/current/misc/security_tips.html) per approfondire questo argomento critico 🔶⚠️


### MySQL

Il demone database **MySQL** è il più utilizzato al mondo per la creazione di applicazioni, per Debian i pacchetti sono disponibili nella versione **MariaDB** che è la versione *open-source* e sono previsti due pacchetti principali (`mariadb-client` e `mariadb-server`), alla fine della fase di installazione il demone è sprovvisto di password e bisogna sempre ricordarsi di eseguire la configurazione base con il comando:
```
# mysql_secure_installation
```
Da notare che con il comando mysql è possibile accedere alla console del database con il quale è possibile lanciare comandi e query, in console viene usato il carattere ```>``` per indicare che ci si trova nella console del database e non in una shell bash di GNU Linux. Dopo aver configurato la password dell'amministratore bisogna riavviare il demone con il comando:
```
# systemctl restart mariadb
```
per rendere effettive le modifiche alla password di root. Un semplice esempio di utilizzo della console del database:
```bash
$ mysql
> USE test;
> SHOW TABLES;
> CREATE TABLE prova (Nome char(120), Sito char(120));
> INSERT INTO prova (Nome,Sito) VALUES ('Alberto Nao','www.alnao.it');
> SELECT * FROM prova;
```
Con questi comandi è stata creata una piccola tabella nel database test, inserita una riga sulla tabella e l'ultima query visualizza la riga appena inserita, in questo modo sono state eseguite tutte le istruzioni base del demone MySQL. Per quanto riguarda l'applicazione-sito phpMyAdmin, potrebbe essere disponibile nei repository ufficiali con il pacchetto `phpmyadmin` (la disponibilità si verifica con il comando `apt policy phpmyadmin`) oppure può essere scaricato manualmente dal sito ufficiale e posizionato in una cartella per poi lanciare i comandi di configurazione (per la configurazione dei permessi e del apache.conf), tuttavia il suo uso è sconsigliato perché espone via web l'accesso completo al database ed è spesso bersaglio di attacchi. In alternativa all'ormai obsoleto phpMyAdmin è consigliabile usare programmi più evoluti per la gestione del database come **MySQL Workbench**, per installarlo basta usare il repository snap e lanciare il comando:
```bash
$ snap install mysql-workbench-community
```
Il demone MySQL prevede anche alcuni comandi speciali per la gestione da riga di comando del demone, per esempio per effettuare il backup di un database si può usare il comando:
```bash
$ mysqldump -u user -p nomeDatabaseSorgente > file.sql
```
il backup viene salvato in un file con estensione `.sql`, per eseguire il restore (dallo stesso file `.sql`) basta eseguire il comando mysql base:
```bash
$ mysql -u user -p nomeDatabaseDestinazione < file.sql
```
l'opzione `-p` senza valore fa chiedere la password all'avvio del comando: se si vuole indicarla direttamente va scritta attaccata all'opzione (`-pPassword`), con lo spazio invece la password verrebbe interpretata come nome del database; da notare che una password scritta nel comando resta visibile nella cronologia della shell.
Da notare che il comando `mysqldump` permette di collegare due server MySQL per trasferire dati tra i due server, per questo e tutti gli altri comandi si rimanda alla documentazione ufficiale di MySQL.

Per quanto riguarda la programmazione web con i linguaggi di scripting PHP o gli altri linguaggi, ci sono moltissimi programmi grafici che permettono lo sviluppo, alcuni esempi sono: screem, BlueFish, QuantaPlus ma sono disponibili ambienti di sviluppo evoluti come **Eclipse** e **Visual Studio Code**.

Il più semplice esempio di file PHP è il classico file con le informazioni base:
```bash
$ echo '<?php phpinfo(); ?> ' > /var/www/html/test.php
```
che risulta disponibile nel server Apache. I moduli PHP sono installabili dal gestore dei pacchetti e l'elenco dei moduli installati sono consultabili nell'elenco dei pacchetti. Si rimanda alla documentazione ufficiale per maggiori informazioni riguardo alla configurazione dell'interprete PHP e della sua integrazione con il web server Apache!

### Nginx
**Nginx** (si legge “engine-x”) è un web server e reverse proxy molto leggero e performante, ampiamente usato sia per servire siti statici sia come “front-end” per applicazioni backend (Node.js, Python, Java, PHP-FPM). In Debian è una scelta eccellente perché è stabile, ben integrato con systemd e la struttura di configurazione è pulita e modulare. Spesso è usato come alternativa veloce e snella di Apache, ovviamente i due server possono essere attivi nello stesso momento se **NON** configurati con la stessa porta di esposizione. Per l'installazione basta installare il pacchetto dedicato:
```
# apt install nginx -y
# systemctl enable --now nginx
# systemctl status nginx
```
Verifica rapida da locale: `$ curl -I http://localhost`
I file di configurazione principali sono:
- `/etc/nginx/nginx.conf`: config principale
- `/etc/nginx/sites-available/`: elenco di tutti i virtual-host
  - è possibile modificare il file `/etc/nginx/sites-available/default` per impostare una porta diversa dalla 80 (se si volesse) e si può modificare la cartella radice predefinita del webserver
- `/etc/nginx/sites-enabled/`: configurazione dei vhost attivi tramite symlink
- `/var/www/html/`: cartella radice predefinita del sito “default” (attenzione che è la, stessa cartella usata da Apache!)
- `/var/log/nginx/access.log` e `/var/log/nginx/error.log`: files di log

Si riporta qui un un file di configurazione di esempio di un sito:
```
# filepath: /etc/nginx/sites-available/miosito.conf
server {
    listen 80;
    listen [::]:80;

    server_name miosito.local;

    root /var/www/miosito;
    index index.html;

    access_log /var/log/nginx/miosito.access.log;
    error_log  /var/log/nginx/miosito.error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
# /etc/hosts
# echo "127.0.0.1 miosito.local" >> /etc/hosts
# $ curl http://miosito.local
```
e i comandi di configurazione:
```
# ln -s /etc/nginx/sites-available/miosito.conf /etc/nginx/sites-enabled/miosito.conf
# nginx -t
# systemctl reload nginx
```
Oppure un file di configurazione del reverse proxy verso una app per un tipo server Node.js avviato su porta 3000 ma da esporre con Nginx su porta 80/443:
```
# filepath: /etc/nginx/sites-available/app-proxy.conf
server {
    listen 80;
    listen [::]:80;

    server_name app.local;

    access_log /var/log/nginx/app.local.access.log;
    error_log  /var/log/nginx/app.local.error.log;

    location / {
        proxy_pass http://127.0.0.1:3000;

        # header fondamentali per mantenere info client
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # (opzionale) per websocket / upgrade
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```
con i comandi di attivazione di questa configurazione:
```
# ln -s /etc/nginx/sites-available/app-proxy.conf /etc/nginx/sites-enabled/app-proxy.conf
# nginx -t
# systemctl reload nginx
```

## Database
Debian 13 consolida la sua reputazione di piattaforma server eccellente offrendo pacchetti aggiornati e stabili per MariaDB 11, PostgreSQL 17 e Redis ottimizzati e pronti all'uso anche senza tante conoscenze tecniche. 


**DBeaver** è un potente strumento di gestione database universale, gratuito e open source, progettato per semplificare la vita a sviluppatori e analisti di dati. Grazie alla sua interfaccia grafica intuitiva, permette di esplorare, modificare e amministrare decine di sistemi diversi (come PostgreSQL, MySQL o SQLite) attraverso un'unica applicazione. È la soluzione ideale per chi cerca un ambiente di lavoro professionale, fluido e versatile, capace di sostituire i numerosi client specifici per ogni singolo database. L'installazione su Debian 13 prevede l'uso del repository snap oppure i repository dei pacchetti debian, i comandi per configurare il repository e l'installazione della *community edition* è:
```
# curl -fsSL https://dbeaver.io/keys/gpg.key | gpg --dearmor -o /etc/apt/trusted.gpg.d/dbeaver.gpg
# echo "deb https://dbeaver.io/debs/dbeaver-ce /" | tee /etc/apt/sources.list.d/dbeaver.list
# apt update && apt install dbeaver-ce
```


**SQLite** offre una soluzione zero-config l'ideale per i database locali, memorizzando tutto in un singolo file compatto e portabile. Non richiede un processo server separato, garantendo un'integrazione immediata e una manutenzione minima per gestire salvataggi e impostazioni utente. Per usare la riga di comando si devono installare i due pacchetti `sqlite3` e `sqlite3-tools`. Poi sarà possibile creare un database con il comando:
```bash
$ sqlite3 /percorso/nomefile.db
```
E per eseguire uno script con la CLI:
```bash
$ sqlite3 /tmp/database.sqlite < script/init-database/init-sqlite.sql
```


### PostgreSQL
Per quanto riguarda il demone **PostgreSQL**, è disponibile nei repository ufficiali con dei pacchetti pronti per l'uso, basta installare i pacchetti base:
```
# apt-get install postgresql ufw
```
e poi bisogna modificare il file di configurazione:
```
# pico /etc/postgresql/17/main/postgresql.conf
```
verificando che siano presenti le righe non commentate (senza il cancelletto iniziale)
```
listen_addresses='localhost'
port = 5432
```
da notare che di default è permesso solo l'accesso da locale, è possibile modificare questa impostazione valorizzando con asterisco per l'apertura a tutta la rete internet; per accettare connessioni da altri computer bisogna anche autorizzare la rete nel file `/etc/postgresql/17/main/pg_hba.conf` aggiungendo una riga del tipo `host all all 192.168.1.0/24 scram-sha-256` (indicando la propria rete locale). Successivamente bisogna aprire le porte di rete e configurare le utenze, nei comandi `postgres$` indica i comandi eseguiti come utente di sistema postgres mentre `testdb=>` indica i comandi eseguiti nella console psql
```
# ss -tunelp | grep 5432
# /sbin/ufw allow 5432/tcp
# systemctl restart postgresql
# su - postgres
postgres$ psql -c "alter user postgres with password 'parolaSegreta'"
postgres$ createuser dbuser1
postgres$ psql -c "alter user dbuser1 with password 'DBPassword'"
postgres$ createdb testdb -O dbuser1
postgres$ exit
$ psql -h localhost -U dbuser1 -d testdb
testdb=> create table testtable ( id int, firstname text, lastname text );
testdb=> insert into testtable (id,firstname,lastname) values (1,'Alberto','Nao');
testdb=> select * from testtable;
testdb=> \q
```
con questi semplici comandi si sono eseguite delle configurazioni base del server tra cui la creazione di un utente del database, la creazione di un database di sua proprietà e di una tabella, le query finali son un semplice esempio di verifica del corretto funzionamento del database. Per collegarsi al database PostgreSQL è possibile usare qualunque programma come DBeaver oppure più specifici come **PgAdmin4**.


### MongoDB

Per quanto riguarda il demone **MongoDB** si può installare utilizzando il repository dedicato che necessita di una piccola configurazione come spiegato nel [sito ufficiale](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-debian/):
```
# apt update && apt install -y curl gnupg
# curl -fsSL https://www.mongodb.org/static/pgp/server-8.0.asc | gpg -o /usr/share/keyrings/mongodb-server-8.0.gpg --dearmor
# echo "deb [signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg] https://repo.mongodb.org/apt/debian bookworm/mongodb-org/8.0 main" | tee /etc/apt/sources.list.d/mongodb-org-8.0.list
# apt update
# apt install -y mongodb-org
# systemctl enable mongod
# systemctl start mongod
# systemctl status mongod
# mongosh --eval 'db.runCommand({ connectionStatus: 1 })'
```
- nota: il repository indicato è quello per Debian 12 (`bookworm`) perché al momento della scrittura MongoDB non pubblica un repository specifico per Debian 13 (`trixie`), i pacchetti funzionano comunque anche su Debian 13 ma è consigliato verificare sul sito ufficiale se è disponibile il repository per la nuova versione e, in tal caso, sostituire `bookworm` con `trixie`; anche il numero di versione (`8.0`) va verificato sul sito ufficiale perché viene aggiornato periodicamente.
se si vuole accedere al demone da altri nodi diversi dal nodo in esecuzione bisogna modificare il file di configurazione:
```
/etc/mongod.conf
```
nel quale bisogna verificare ed eventualmente modificare le configurazioni base di rete nei punti:
```yaml
net:
  port: 27017
  bindIp: 127.0.0.1,indirizziIpCheUsanoMongo
#security:
#  authorization: enabled
```
il file è in formato YAML quindi l'indentazione con gli spazi è importante, la sezione `security` (qui commentata) abilita l'autenticazione degli utenti.

⚠️🔶 $\textcolor{orange}{\textsf{Nota importante}}$: se nel parametro `bindIp` vengono indicati indirizzi diversi da `127.0.0.1`, il database diventa raggiungibile dagli altri computer della rete: in questo caso è indispensabile abilitare anche la sezione `security` (dopo aver creato un utente amministratore con `mongosh`), altrimenti chiunque riesca a raggiungere la porta 27017 può leggere, modificare e cancellare i dati senza password. 🔶⚠️

se viene modificato il file di configurazione, bisogna ricordarsi di riavviare il server con il comando:
```
# systemctl restart mongod
```
Per l'accesso da riga di comandi è disponibile una console, un semplice esempio di utilizzo di questo comando:
```bash
$ mongosh 
  > db.runCommand({ connectionStatus: 1 })
  > use collectiondemo
  > db.elenco.insertOne({nome:"Alberto"})
  > db.elenco.find()
  > exit 
```
Un tool grafico per poter usare e gestire un database MongoDB è **Mongo-Compass**, disponibile come pacchetto nel [sito ufficiale](https://www.mongodb.com/docs/compass/install/) che può essere scaricato ed installato molto velocemente con pochi comandi:
```
# wget https://downloads.mongodb.com/compass/mongodb-compass_1.46.6_amd64.deb
# apt install ./mongodb-compass_1.46.6_amd64.deb
$ mongodb-compass
```
- nota: il numero di versione indicato nel comando (`1.46.6`) è fisso e viene aggiornato spesso, conviene sempre verificare l'ultima versione disponibile nella pagina di download del sito ufficiale; il comando `apt install ./` installa il pacchetto scaricato risolvendo automaticamente anche le dipendenze.


## Accesso e controllo remoto

Il protocollo **SSH** è lo standard per l'accesso remoto da riga di comando ai sistemi GNU Linux ed è disponibile grazie ai pacchetti ```openssh-client```, installato di default per collegarsi ad altri computer, e ```openssh-server```, da installare sul computer al quale ci si vuole collegare (il programma di installazione di Debian lo propone come opzione "server SSH" nella selezione del software). Per collegare due o più nodi con i sistemi GNU Linux basta collegarsi usando il protocollo ssh o sftp, standard ormai usato in tutti i sistemi. 
Per installare, attivare e controllare il demone di rete SSH 
```
# apt install openssh-server
# systemctl enable ssh
# systemctl start ssh 
# systemctl status ssh
# ss -tlnp | grep ssh
```
Per abilitare la connessione in ingresso in modo sicuro, cioè con l'accesso tramite chiavi invece che con la password, si devono eseguire una serie di passaggi:
- modificare il file 
  ```
  /etc/ssh/sshd_config
  ```
  aggiungendo o modificando la configurazione della porta di accesso e disabilitando l'accesso diretto dell'utente root
  ```
  Port 7022
  PermitRootLogin no
  ```
  configurando la porta nel firewall solo per la propria rete locale
  ```
  # ufw allow from 192.168.1.0/24 to any port 7022 proto tcp
  ```
- riavviare il server
  ```
  # systemctl restart ssh
  ```
- dal computer client, generare una coppia di chiavi (se non già presente) e copiare la chiave pubblica sul server, per quest'ultimo passaggio viene chiesta per l'ultima volta la password dell'utente
  ```
  $ ssh-keygen -t ed25519
  $ ssh-copy-id -p 7022 utente@yourIP
  ```
- provare la connessione con il protocollo ssh, che ora non chiede più la password dell'utente ma usa la chiave
  ```
  $ ssh utente@yourIP -p 7022
  ```
- una volta verificato che l'accesso con la chiave funziona, disabilitare l'accesso con password nel file `/etc/ssh/sshd_config` e riavviare il server con `systemctl restart ssh`
  ```
  PasswordAuthentication no
  ```
- nota: in questo esempio è stata usata la porta 7022 per mostrare la configurazione specifica con una porta diversa dalla default.
- nota: prima di disabilitare l'accesso con password è indispensabile verificare che l'accesso con la chiave funzioni, altrimenti su un server remoto si rischia di non potersi più collegare.

Per il controllo da remoto di altri sistemi è consigliato il programma **Remmina**, client grafico che supporta i protocolli RDP (il desktop remoto di Windows), VNC e SSH, oppure da riga di comando il client **FreeRDP** (comando `xfreerdp3` o `wlfreerdp3`); lo storico client **rdesktop** è ormai *deprecato* e non più sviluppato. Inoltre potete provare il programma TeamViewer o l'alternativa open source **RustDesk**, che permettono di controllare da remoto in maniera indipendente senza configurare la rete.

Per permettere ad altri computer di collegarsi al proprio desktop esistono due possibilità:
- nelle impostazioni del sistema GNOME, nel programma **Impostazioni**, è possibile trovare la sezione "Desktop remoto" (nel menù Sistema), tramite questa semplice configurazione è possibile attivare la condivisione dello schermo della sessione in corso con il protocollo RDP, definendo anche il nome utente e la password di collegamento; questa funzionalità è gestita dal servizio `gnome-remote-desktop` integrato nel desktop GNOME e funziona anche con Wayland
- il pacchetto **xrdp** è una implementazione per GNU Linux del protocollo RDP sviluppato da Microsoft, grazie a questo demone è possibile utilizzare un sistema GNU Linux come server RDP che crea una nuova sessione desktop per ogni collegamento, dando la possibilità ad un sistema Windows di collegarsi con il suo client di Remote-Desktop. Ovviamente per funzionare correttamente, il sistema xrdp necessita del server grafico X e di un desktop manager configurato, e funziona meglio con desktop leggeri come XFCE piuttosto che con GNOME. Il file di configurazione base è il `/etc/xrdp/xrdp.ini` ma è fortemente sconsigliato modificarlo se non strettamente necessario.

Tipicamente la porta usata dal server RDP è la 3389, che nei sistemi GNU Linux potrebbe essere bloccata dal firewall, per sbloccarla solo per la propria rete locale basta modificare la configurazione del firewall con i comandi
```
# systemctl enable --now xrdp
# ufw allow from 192.168.1.0/24 to any port 3389 proto tcp
```
da notare che il servizio desktop remoto di GNOME e xrdp usano la stessa porta 3389, quindi non possono essere attivi contemporaneamente.

Una alternativa a RDP è il *vecchio ma sempre funzionante* **VNC**, per condividere lo schermo con VNC è possibile installare il pacchetto `x11vnc` (solo per le sessioni X11) oppure il server **TigerVNC** con il pacchetto `tigervnc-standalone-server`, mentre per collegarsi è possibile usare Remmina oppure il client `tigervnc-viewer`.


## Monitoraggio e Logging
Il monitoraggio e la gestione dei log sono elementi fondamentali per mantenere un sistema Debian efficiente, sicuro e diagnosticare tempestivamente eventuali problematiche. Questa sezione copre gli strumenti essenziali per il controllo del sistema e l'analisi dei log.

**Journalctl** è il comando principale per interrogare e visualizzare i log del sistema gestiti da systemd. A differenza dei tradizionali file di log in formato testo nella cartella `/var/log`, systemd memorizza i log in formato binario nel journal, salvato nella cartella `/var/log/journal`. I comandi base di journalctl sono:
```bash
# Visualizza tutti i log del sistema
$ journalctl

# Log degli ultimi boot
$ journalctl -b
$ journalctl -b -1  # boot precedente
$ journalctl -b -2  # boot di due avvii fa

# Log di un servizio specifico
$ journalctl -u apache2
$ journalctl -u ssh

# Log in tempo reale (simile a tail -f)
$ journalctl -f

# Log delle ultime ore/giorni
$ journalctl --since "2024-01-01 00:00:00"
$ journalctl --since "1 hour ago"
$ journalctl --since today
$ journalctl --until "2024-01-01 12:00:00"

# Log per priorità (errori, warning, etc.)
$ journalctl -p err
$ journalctl -p warning

# Dimensione del journal
$ journalctl --disk-usage

# Pulizia dei log
$ journalctl --vacuum-time=7d    # mantieni solo 7 giorni
$ journalctl --vacuum-size=100M  # mantieni solo 100MB

# Recupero di log di uno specifico giorno
$ journalctl --since "2026-01-01" --until "2026-01-02" > daily_logs.txt

```
Per configurare la gestione del journal, modificare il file:
```
/etc/systemd/journald.conf
```
Configurazioni utili:
```
# Limitare la dimensione del journal
SystemMaxUse=100M
SystemKeepFree=1G

# Persistenza dei log su disco (da Debian 12 è già il comportamento predefinito, con volatile i log vengono tenuti solo in memoria e persi ad ogni riavvio)
Storage=persistent

# Compressione dei log
Compress=yes

# Inoltro verso syslog tradizionale
ForwardToSyslog=yes
```
Dopo le modifiche, riavviare il servizio:
```
# systemctl restart systemd-journald
```

- ⚠️🔶 $\textcolor{orange}{\textsf{Nota importante}}$: è possibile che journalctl occupi molto spazio nella cartella `/var/log`, è consigliato impostare un limite nel file di configurazione per evitare di salvare tanti log inutili 🔶⚠️

**Rsyslog** è il vecchio sistema di logging tradizionale di Debian che gestisce i file di log in formato testo nella cartella `/var/log`. Funzionava in parallelo con systemd-journald per fornire compatibilità con il sistema di log classico. A partire da Debian 12 (e proseguendo nella 13), rsyslog non è più installato di default nella maggior parte delle installazioni standard. Il sistema si affida nativamente a systemd-journald per la gestione dei log (che puoi consultare con il comando journalctl), è comunque possibile installarlo con il pacchetto `rsyslog` e verificarne lo stato con i comandi:
```
# apt install rsyslog
# systemctl enable --now rsyslog
# systemctl status rsyslog
```
Una volta installato, rsyslog funzionerà in parallelo a journald, scrivendo i log nei file tradizionali a cui sei abituato. I principali file di log gestiti da rsyslog sono:
- `/var/log/syslog`: Log generale del sistema
- `/var/log/auth.log`: Log di autenticazione
- `/var/log/kern.log`: Log del kernel Linux
- `/var/log/mail.log`: Log del sistema mail
- `/var/log/cron.log`: Log del demone cron (se abilitato nella configurazione)
- `/var/log/ufw.log`: Log del firewall UFW

nelle versioni recenti di Debian i vecchi file `/var/log/daemon.log` e `/var/log/messages` non vengono più creati, perché il loro contenuto è già presente nel file `syslog`. Alcuni demoni invece scrivono i propri file di log direttamente nella cartella `/var/log`, indipendentemente da rsyslog e dal journal, per esempio:
- `/var/log/apache2/access.log`: Log degli accessi HTTP di Apache
- `/var/log/apache2/error.log`: Log degli errori di Apache
- `/var/log/nginx/access.log`: Log degli accessi HTTP di Nginx
- `/var/log/nginx/error.log`: Log degli errori di Nginx
- `/var/log/postgresql/postgresql-17-main.log`: Log di PostgreSQL
- `/var/log/mysql/error.log`: Log degli errori di MariaDB, se configurato (di default in Debian i log di MariaDB vengono salvati nel journal e si leggono con `journalctl -u mariadb`)

Nota: questi file potrebbero non essere presenti nel sistema perché dipende dai demoni effettivamente installati e attivi.

Per il monitoraggio delle risorse del sistema, oltre al classico comando `top`, sono disponibili alcuni programmi molto comodi da riga di comando, tutti installabili dai repository ufficiali con l'omonimo pacchetto:
- **htop** versione migliorata di top, a colori, con la possibilità di ordinare, cercare e terminare i processi usando la tastiera e il mouse
- **btop** monitor delle risorse completo e grafico che mostra in un'unica schermata processore, memoria, dischi, rete e processi
- **ncdu** analizzatore dello spazio occupato dalle cartelle, molto utile per trovare cosa sta riempiendo un disco
- **iotop** mostra quali processi stanno leggendo e scrivendo sui dischi in tempo reale (da eseguire come root)
- **lm-sensors** legge le temperature e la velocità delle ventole del computer con il comando `sensors`, dopo aver lanciato una prima volta il comando `sensors-detect`
- **smartmontools** controlla lo stato di salute dei dischi tramite il sistema SMART, per esempio con il comando `smartctl -a /dev/sda` (o `/dev/nvme0` per i dischi NVMe) da eseguire come root

# Programmazione in Debian

Il tema della programmazione rappresenta il fulcro di questo documento *visto che chi scrive questo documento è un bel programmatore*. L'argomento è sempre attuale e in continua evoluzione quindi ci sono frequenti aggiornamenti. È importante chiarire che questo non è un manuale teorico riguardo alla programmazione né una guida esaustiva ai linguaggi di programmazione, ma è *solamente* una raccolta pratica di strumenti, comandi e tecniche che un programmatore ha a disposizione per lavorare efficacemente e, perché no, *divertirsi* nel processo di sviluppo. Gli esempi di codice presentati nei vari linguaggi sono volutamente semplici e finalizzati esclusivamente alle verifiche di base e al testing dell'ambiente di sviluppo.

L'ecosistema di programmazione su Debian offre una ricchezza e una varietà di strumenti che poche altre piattaforme possono vantare. La filosofia open source del sistema operativo si riflette perfettamente nell'ampia disponibilità di compilatori, interpreti, debugger e ambienti di sviluppo, tutti facilmente installabili tramite il sistema di gestione dei pacchetti APT.

La base di qualsiasi attività di programmazione inizia con la scelta dell'ambiente di sviluppo appropriato. Debian offre una gamma impressionante di opzioni, dai più semplici editor testuali agli IDE più sofisticati. Anche gli editor più basilari come Gedit e Mousepad offrono funzionalità avanzate come la formattazione automatica e il syntax highlighting per i vari linguaggi di programmazione, riconoscendo automaticamente il tipo di linguaggio in base all'estensione del file o al contenuto.

Per la compilazione e l'esecuzione del codice, la riga di comando rimane sempre disponibile e spesso rappresenta la soluzione più veloce e flessibile; tuttavia, per progetti più complessi e per aumentare la produttività è possibile scegliere tra numerosi SDK e IDE specializzati.
- Eclipse rimane una scelta eccellente per Java e altri linguaggi enterprise, installabile con snap
- Visual Studio Code (VSCode di Microsoft), installabile come indicato qua sotto
- VSCodium fork di Visual Studio Code, installabile da snap con il comando 
  `snap install codium --classic`

I linguaggi nativi con cui è costruito GNU Linux e la stragrande maggioranza dei programmi di sistema sono il **C** e il **C++**. Questi linguaggi rappresentano il DNA del sistema operativo: la maggior parte delle funzionalità del Kernel Linux, le librerie di sistema fondamentali e molti dei tool di base sono scritti in questi linguaggi. Questa scelta non è casuale, ma deriva dalla necessità di avere prestazioni ottimali, controllo granulare delle risorse hardware e massima compatibilità con l'architettura UNIX.

La documentazione per questi linguaggi è vastissima e facilmente reperibile online, dalle specifiche ufficiali ISO ai tutorial per principianti, dalle guide avanzate per l'ottimizzazione alle reference complete delle API di sistema. Tuttavia, l'evoluzione del panorama della programmazione ha portato alla diffusione di linguaggi di più alto livello che, pur mantenendo un'eccellente integrazione con le API del sistema operativo, offrono maggiore produttività e semplicità di sviluppo.

Negli ultimi anni, linguaggi come **Java**, **Python**, **Perl**, **Ruby** e **Go** hanno guadagnato terreno anche nell'ambiente GNU Linux, offrendo la massima compatibilità con le API del sistema operativo e spesso prestazioni comparabili ai linguaggi nativi per molte tipologie di applicazioni. Debian include supporto nativo per tutti questi linguaggi, con compilatori, interpreti e librerie mantenuti e aggiornati costantemente.


## Ambienti di sviluppo
Debian 13 si presenta come una piattaforma eccezionale per gli sviluppatori, offrendo nei suoi repository ufficiali un'ampia gamma di editor di codice pronti all'uso per qualsiasi linguaggio. Spesso questi programmi sono detti **Ambienti di sviluppo integrati** abbreviato con la sigla **IDE**. 

Per chi apprezza l'interfaccia e la potenza di Visual Studio Code ma preferisce una soluzione libera dalla telemetria e dal branding di Microsoft, **VSCodium** è la scelta ideale. È una build pulita del codice sorgente di VS Code, totalmente Open Source e compatibile con la maggior parte delle estensioni, perfetta per la filosofia Debian.

Nei sistemi Debian è possibile usare anche il programma originale da cui deriva VSCodium, cioè **Visual Studio Code** rilasciato da Microsoft gratuitamente: il codice sorgente del progetto è pubblicato con la licenza libera MIT, mentre il programma distribuito da Microsoft è rilasciato con una licenza proprietaria e contiene la telemetria e alcune estensioni esclusive. Ad oggi è considerato il miglior programma per tanti linguaggi come Java, PHP, Javascript e Typescript. Può essere facilmente scaricato dal sito di microsoft come pacchetto deb (che durante l'installazione propone di aggiungere automaticamente il repository per gli aggiornamenti), le istruzioni per l'installazione variano spesso quindi bisogna sempre controllare alla [pagina ufficiale](https://code.visualstudio.com/docs/setup/linux) la sezione dedicata a Debian.

Ad oggi esistono più modi di configurare il repository e installare il programma, per esempio configurando il repository con il nuovo formato `.sources`:
```
# apt-get install wget gpg
# wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor -o /usr/share/keyrings/microsoft.gpg
# echo "Types: deb
URIs: https://packages.microsoft.com/repos/code
Suites: stable
Components: main
Architectures: amd64
Signed-By: /usr/share/keyrings/microsoft.gpg" > /etc/apt/sources.list.d/vscode.sources
# apt-get update
# apt-get install code
```
Nel programma sono disponibili diversi plug-in per usare GIT ed è disponibile una console integrata per il lancio dei server NPM e NG per React e Angular. Come per gli altri sistemi operativi anche su GNU Linux è possibile scaricare i plug-in disponibili per tutti i linguaggi come Java o C. Un elenco incompleto dei plugin indispensabili:
- github copilot (attenzione: l'uso di GitHub Copilot può prevedere una registrazione obbligatoria e/o un abbonamento a pagamento)
- git graph
- git history
- intellicode (*deprecato* sostituito da GitHub Copilot)
- extension pack for java
- language support for java
- maven for java
- project manager for java
- test runner for java
- spring boot tools
- pylance
- python
- docker
- aws toolkit
- sqLite viewer
- shell script command completion
- github action
- live server (per eseguire un server web locale su un progetto)
- claude code (per chi ha abbonamento a Claude)
- ACP client (per chi necessita di integrare ACP - Agent Client Protocol, il protocollo aperto che permette di collegare gli agenti AI agli editor)
- Kiro (per chi ha abbonamento con AWS-Kiro)
- Cline (agente autonomo per il coding)
- docker & container tools

Esistono anche diverse alternative, per esempio Eclipse e IntelliJ per il linguaggio Java e altri ma possono risultare difficili da usare e piuttosto pesanti durante l'uso. Alternative come Geany (libero e molto leggero) e Cursor (gratuito nella versione base ma non libero) sono molto più facili da usare e più facili da personalizzare. Si descrivono di seguito le alternative che ho provato:
- **Lapce** si distingue per la sua incredibile velocità e per l'architettura nativa che punta sulle performance pure, integrando funzionalità moderne come il supporto LSP senza la pesantezza dei motori web-based, facilmente installabile con snap.
- **Zed** è l'editor di nuova generazione creato dai fondatori di Atom, progettato per sfruttare l'accelerazione GPU e offrire un'esperienza di scrittura fluida combinata con potenti strumenti di collaborazione in tempo reale. Installabile con il semplice comando
  - ```curl -fsSL https://zed.dev/install.sh | sh```
- **Cursor** è un editor di nuova generazione che, partendo dalla solida base di VS Code, integra profondamente l'intelligenza artificiale nel workflow, permettendo di generare, correggere e rifattorizzare codice comprendendo l'intero contesto del progetto. Installabile con i semplici comandi
  - `curl -L https://api2.cursor.sh/updates/download/golden/linux-x64-deb/cursor/2.4 -o cursor.deb`
  - `dpkg -i ./cursor.deb`
  - nota: il numero di versione indicato nell'indirizzo di download (`2.4`) è fisso, conviene sempre verificare l'ultima versione disponibile nella pagina di download del sito ufficiale
  - attenzione: l'uso di Cursor può prevedere una registrazione obbligatoria e/o un abbonamento a pagamento
- **Antigravity** è l'assistente AI agentico sviluppato da Google, capace non solo di rispondere a domande ma di agire autonomamente sull'ambiente di lavoro per risolvere task complessi con uno specifico agente, gestire file e accelerare drasticamente il ciclo di sviluppo. Il [sito di riferimento](https://antigravity.google/download) indica come scaricare il pacchetto di installazione della seconda versione chiamata `Antigravity-IDE` che comunque necessita di `Antigravity-CLI` per funzionare, il comando da eseguire per l'installazione della cli è indicato nella pagina ed è 
  ```
  curl -fsSL https://antigravity.google/cli/install.sh | bash
  ```
  Il pacchetto di installare della seconda versione NON è un pacchetto in formato standard `.deb` ma è un file compresso in formato `tar` che può essere scaricato con wget ed estratto in qualsiasi punto
  - esistono delle guide e installer non ufficiali come nel repository 
      ```
      https://github.com/opensnap/antigravity/blob/main/install.sh
      ```
  - *speriamo facciano un pacchetto deb standard e ufficiale*
  - attenzione: Nel sito ufficiale esiste ancora la [guida](https://antigravity.google/download/linux) che indica i passi da eseguire per l'installazione della prima versione ormai deprecata:
    ```
    # curl -fsSL https://us-central1-apt.pkg.dev/doc/repo-signing-key.gpg | gpg --dearmor --yes -o /etc/apt/keyrings/antigravity-repo-key.gpg
    # echo "deb [signed-by=/etc/apt/keyrings/antigravity-repo-key.gpg] https://us-central1-apt.pkg.dev/projects/antigravity-auto-updater-dev/ antigravity-debian main" | tee /etc/apt/sources.list.d/antigravity.list > /dev/null
    # apt update
    # apt install antigravity
    ```
  - attenzione: l'uso di Antigravity può prevedere una registrazione obbligatoria e/o un abbonamento a pagamento

- **Kiro** è un IDE basato su VS Code arricchito da agenti AI autonomi, integrazione nativa con i servizi AWS e un approccio innovativo allo sviluppo guidato dalle specifiche. Sotto il cofano utilizza i modelli Claude di Anthropic, lo stesso motore che alimenta strumenti come Claude Code e GitHub Copilot Chat. Il [sito di riferimento](https://kiro.dev/downloads/) indica i passi da eseguire per l'installazione:
  - bisogna installare la Kiro-cli (come indicato nella [guida ufficiale](https://kiro.dev/docs/cli/authentication/))
    ```
    $ curl -fsSL https://cli.kiro.dev/install | bash
    $ kiro-cli login
    $ kiro-cli whoami
    $ kiro-cli settings chat.defaultModel claude-opus-4.7
    ```
  - dal sito bisogna scaricare il pacchetto deb e installarlo con il comando
    ```
    # dpkg -i ./kiro*.deb
    ```  
  - Essendo un prodotto in forte evoluzione, il processo di installazione potrebbe cambiare nel tempo, quindi è sempre consigliato consultare la pagina ufficiale per avere le informazioni più aggiornate, si rimanda sempre al [sito ufficiale](https://kiro.dev/docs/).
  - Attenzione: l'uso di Kiro può prevedere una registrazione obbligatoria e/o un abbonamento a pagamento su AWS come indicato nella [pagina dedicata](https://kiro.dev/pricing/).



## Bash e scripting

Oltre ai linguaggi di programmazione tradizionali, Debian offre potenti strumenti di scripting attraverso la shell, in particolare con **Bash** (Bourne Again Shell). Il linguaggio di scripting shell rappresenta un elemento unico e fondamentale nell'ecosistema GNU Linux, permettendo di automatizzare task complessi, creare tool personalizzati per l'amministrazione del sistema e sviluppare veri e propri programmi per la gestione e il monitoraggio.

Gli script shell sono dei semplici file di testo che devono avere i permessi di esecuzione, per convenzione si usa l'estensione `.sh` ma, come già visto, l'estensione non è obbligatoria e non ha alcun effetto sull'esecuzione. Per rendere un file eseguibile, è sempre possibile utilizzare il comando `chmod`:
```bash
$ chmod a+x file.sh
```
I file di script sono immediatamente riconoscibili perché iniziano con la sequenza **shebang**:
```
#!/bin/bash
```
Questa sequenza indica al kernel che il file è direttamente eseguibile e deve essere processato dall'interprete specificato immediatamente dopo. Da notare che in Debian l'interprete `/bin/sh` non è bash ma **dash**, una shell più leggera e veloce che supporta solo le funzionalità standard POSIX: per gli script che usano funzionalità specifiche di Bash (come gli array, il costrutto `[[ ]]` o la sintassi `${variabile//testo/sostituto}`) bisogna quindi indicare esplicitamente `/bin/bash`, altrimenti lo script potrebbe generare errori. È possibile specificare anche altri interpreti come `/usr/bin/python3` per script Python, rendendo il sistema estremamente flessibile.

Per scrivere script più robusti è consigliato aggiungere, subito dopo la riga iniziale, l'istruzione
```bash
set -euo pipefail
```
che interrompe lo script al primo comando che termina con errore (`-e`), segnala l'uso di variabili non definite (`-u`) e considera fallita una sequenza di comandi collegati con il carattere `|` se fallisce uno qualsiasi dei comandi (`-o pipefail`). Inoltre è disponibile il programma **shellcheck**, installabile dall'omonimo pacchetto, che analizza uno script e segnala errori comuni e possibili problemi, per esempio le variabili non racchiuse tra virgolette:
```bash
$ shellcheck file.sh
```


Gli script Bash offrono un ricco set di funzionalità che vanno ben oltre i semplici comandi di sistema. È possibile utilizzare variabili utilizzando il prefisso `$`, gestire parametri da riga di comando attraverso variabili speciali come `$#` (numero di parametri), `$1`, `$2`, ecc. (parametri posizionali), `$@` (tutti i parametri), `$0` (nome dello script), `$?` (codice di uscita dell'ultimo comando), `$$` (PID del processo corrente) e molte altre.

Per l'interazione con l'utente, il comando `read` permette di catturare input da tastiera, rendendo possibile la creazione di script interattivi. Ecco un esempio più elaborato:

```bash
#!/bin/bash
echo "=== Script di esempio ==="
echo "Inserisci il tuo nome: "
read nome
echo "Inserisci la tua età: "
read eta
echo "Ciao $nome, hai $eta anni!"
echo "Script completato il $(date)"
```

Gli script possono includere strutture di controllo complesse (if/then/else, while, for), funzioni personalizzate, gestione degli errori e molto altro. La potenza degli script Bash risiede nella possibilità di combinare facilmente comandi di sistema, operazioni su file, elaborazione di testo e logica di controllo in un unico strumento coeso e potente. Per approfondimenti dettagliati sulla sintassi avanzata, le best practice e le tecniche di debugging degli script Bash, si rimanda alla documentazione ufficiale e alle numerose guide specializzate disponibili online.

## C

I linguaggi **C** e il **C++** sono i due linguaggi base di tutto il mondo GNU Linux, chiunque voglia scrivere e/o modificare programmi deve conoscere un po' di questi linguaggi.

I compilatori principali e più usati sono quelli del progetto GNU GCC: **gcc** per il linguaggio C e **g++** (g plus plus) per il linguaggio C++. I compilatori non vengono installati con il sistema base, per poter compilare dei sorgenti bisogna installare il pacchetto `build-essential`, che comprende gcc, g++, il programma **make** e le librerie di sviluppo di base:
```
# apt install build-essential gdb
```
Esistono due metodi principali per eseguire la compilazione di un file C/C++: via terminale oppure utilizzare un ambiente di sviluppo integrato, dopo aver installato i pacchetti potete tranquillamente scrivere il vostro codice in un editor di testo qualunque, per esempio un file `ciao.c` con il contenuto:
```c
#include <stdio.h>

int main(void) {
    printf("Ciao dal linguaggio C!\n");
    return 0;
}
```
e poi eseguire il comando:
```bash
$ gcc -Wall -o ciao ciao.c
```
comando che lancia la compilazione del file .c e, se la compilazione non da errori, genera un file chiamato `ciao` che è il nostro eseguibile (senza il parametro `-o` il file generato si chiamerebbe `a.out`), mentre il parametro `-Wall` attiva tutti gli avvisi del compilatore, molto utili per trovare errori nel codice; per lanciarlo basta eseguire
```bash
$ ./ciao
```
ed ecco il nostro programma in esecuzione nel terminale. Per i sorgenti C++ con estensione `.cpp` si usa lo stesso procedimento con il comando `g++`, per esempio `g++ -Wall -o programma programma.cpp`. Per i progetti composti da più file si usa il programma **make**, che legge le istruzioni di compilazione da un file chiamato `Makefile` e ricompila solo i file modificati, mentre per cercare gli errori durante l'esecuzione si usa il debugger **gdb**, compilando il programma con il parametro `-g` per includere le informazioni di debug.

Essendo C e C++ molto usati in GNU Linux, esistono moltissimi ambienti di sviluppo grafici (IDE o SDK) che permetto all'utente di scrivere progetti, anche di grandi dimensioni, e di compilare senza dover usare la riga di comando, alcuni presentano anche dei correttori automatici, auto-complete (nel caso del C++) ed altre funzionalità molto utili.

*Per fortuna non ho mai lavorato molto in C quindi questa sezione non è molto ricca di esempi*


## Python

Il linguaggio **Python** è uno dei più usati a livello mondiale per la sua semplicità, il pacchetto principale è indispensabile per il corretto funzionamento di molti programmi ed è presente nei sistemi fin dalla'installazione del sistema, su Debian 13 è usata la recentissima versione 3.13 di python, *una coincidenza bellissima*. Per installare il pacchetto di enviroment e di sviluppo per eseguire script scritti nel linguaggio python basta lanciare il comando di installazione del pacchetto venv (abbreviazione di vistual-environment):
```
# apt-get install python3-venv
```
Si può testare l'ambiente di sviluppo con i comandi che creano un semplice file e lo eseguono:
```bash
$ echo "import random" > a.py
$ echo "print ( random.choice(['Sasso','Forbice','Carta']) )" >> a.py
$ python3 -m venv venv
$ source venv/bin/activate
(venv) $ python a.py
(venv) $ deactivate
```
il comando `source` attiva l'ambiente virtuale (il prompt mostra il prefisso `(venv)`) e i pacchetti installati con pip finiscono nella cartella `venv` invece che nel sistema, mentre il comando `deactivate` torna all'ambiente normale.
Come ambiente di sviluppo IDE è possibile usare Eclipse, Code, PyCharm o tanti altri.

Inoltre è consigliato creare un alias py al comando python, infatti basta aggiungere sul file .bashrc un alias
```
alias py='python3'
```
così sarà possibile usare l'abbreviazione `py` da riga di comando per eseguire i file di questo tipo.

Per quanto riguarda il tool di pacchetti **pip**, nei sistemi Debian oltre al pacchetto base è possibile installare i pacchetto specifico:
```
# apt-get install python3-pip
```
Per installare una libreria, per esempio la libreria boto3 di AWS, esistono tre soluzioni, elencate in ordine di preferenza:
- usare il pacchetto Debian della libreria, che contiene la stessa libreria disponibile con pip ma viene installato e aggiornato dal gestore dei pacchetti insieme al resto del sistema:
  ```
  # apt-get install python3-boto3 -y
  ```
- usare un ambiente virtuale (venv) come visto sopra, in questo modo la libreria viene installata nella cartella del progetto senza toccare il sistema:
  ```
  $ python3 -m venv venv
  $ source venv/bin/activate
  (venv) $ pip install boto3
  ```
  mentre per i programmi da riga di comando scritti in Python è disponibile il comando **pipx**, che crea in automatico un ambiente virtuale dedicato per ogni programma:
  ```
  # apt-get install pipx
  $ pipx install nomeprogramma
  ```
- installare la libreria direttamente nel sistema con pip, forzando il blocco previsto da Debian:
  ```
  # pip install boto3 --break-system-packages
  ```
- ⚠️🔶 $\textcolor{orange}{\textsf{Nota importante}}$: nei sistemi Debian è fortemente sconsigliato l'uso di `pip` fuori da un ambiente virtuale, perché le librerie installate possono andare in conflitto con quelle dei pacchetti Debian e rompere programmi di sistema; l'opzione `--break-system-packages` va usata solo come ultima risorsa, quando la libreria non è disponibile come pacchetto Debian e non è possibile usare un ambiente virtuale, *a volte non dovrebbe significare spesso*. 🔶⚠️

Essendo GNU/Linux una piattaforma di riferimento negli ambienti universitari e nei centri di ricerca, l'ecosistema del software scientifico si è evoluto enormemente. Se un tempo si parlava di singole applicazioni isolate, oggi Linux è il cuore pulsante della Data Science, dell'intelligenza artificiale e della simulazione avanzata. Per la didattica e la ricerca, ecco un elenco aggiornato delle applicazioni più utilizzate nelle scuole e nelle università di tutto il mondo, divise per ambito:
- Avogadro: Un avanzato editor e visualizzatore di molecole in 3D, successore spirituale di vecchi strumenti come Ghemical. È essenziale per la chimica computazionale, la modellazione molecolare e la bioinformatica.
- Jmol / JSmol: Visualizzatore open source per strutture chimiche in 3D, standard de facto per la didattica sul web e desktop.
- Kalzium: Molto più di una tavola periodica (evoluzione di GPeriodic); include calcolatori di massa molecolare, un editor di molecole 3D e strumenti per il bilanciamento delle equazioni.
- Stellarium: Il planetario open source per eccellenza. Renderizza un cielo fotorealistico in 3D in tempo reale. È usato non solo dagli amatori, ma anche nei proiettori dei planetari professionali.
- KStars: Un potente software di simulazione astronomica che include Ekos, una suite completa per l'astrofotografia e il controllo automatizzato dei telescopi e delle camere CCD direttamente da Linux.
- KiCad: Oggi è lo standard industriale open source per l'automazione della progettazione elettronica (EDA). Permette di disegnare schemi elettrici e progettare circuiti stampati (PCB) professionali, sostituendo ampiamente vecchi tool come Oregano per usi avanzati.
- Fritzing: Ottimo per la didattica e i maker, permette di documentare i prototipi elettronici su breadboard e creare layout PCB semplici.
- Jupyter Notebook / JupyterLab: Non è un semplice programma, ma l'ambiente standard mondiale per la didattica scientifica. Permette di creare documenti che contengono codice vivo (Python, Julia, R), equazioni, visualizzazioni e testo narrativo. Ha sostituito il vecchio approccio "write-compile-run" in molte facoltà.
- Scratch: L'evoluzione moderna del concetto di LOGO (come KTurtle). Sebbene sia nato per il web, la versione desktop su Linux è fondamentale per insegnare il pensiero computazionale nelle scuole primarie e secondarie.

Il panorama del calcolo numerico è cambiato radicalmente. Sebbene Mathematica e MATLAB rimangano giganti proprietari nel settore accademico (spesso con licenze costose), il mondo Open Source offre alternative potentissime che sono diventate standard industriali:
- Python (SciPy Stack): Più che un singolo software, è l'ecosistema dominante. La combinazione di NumPy, SciPy, Pandas e Matplotlib rende Python l'alternativa gratuita numero uno a MATLAB per l'analisi dati e il calcolo scientifico.
- GNU Octave: Rimane l'alternativa open source più compatibile con la sintassi di MATLAB. È ideale per chi ha script legacy o vuole un ambiente simile a MATLAB senza costi di licenza.
- R: L'ambiente di riferimento assoluto per la statistica e l'analisi dei dati complessi, usato massicciamente nella ricerca bio-statistica ed econometrica.
- Scilab: Continua ad essere una valida alternativa open source per la simulazione numerica e l'ingegneria dei sistemi.

L'adozione di questi strumenti liberi su Linux permette agli studenti non solo di imparare i concetti teorici, ma di utilizzare gli stessi strumenti che troveranno nel mondo della ricerca professionale e dell'industria moderna.



## LaTeX

Per chi utilizza il famosissimo linguaggio **LaTeX** per creare documenti, ci sono alcuni programmi che lo aiuteranno notevolmente alla gestione dei documenti, per prima cosa bisogna andare ad installare tutti i pacchetti necessari: la distribuzione LaTeX presente in Debian si chiama **TeX Live** e i pacchetti iniziano per `texlive`, evitando di selezionare le estensioni per le lingue orientali se non servono; una installazione completa per i documenti in italiano si ottiene con il comando
```
# apt install texlive-latex-extra texlive-lang-italian latexmk
```
dove il programma `latexmk` permette di compilare automaticamente un documento eseguendo tutti i passaggi necessari (per esempio le compilazioni multiple per indici e riferimenti) con il comando `latexmk -pdf miodocumento.tex`. Poi si può lanciare la compilazione da riga di comando oppure usare un ambiente grafico che esegua la compilazione con un semplice click su un bottone. Per la compilazione manuale di un documento è eseguita con il comando:
```bash
$ latex miodocumento.tex
```
Il risultato saranno alcuni file (con estensione .aux, .log, .idx) e viene generato anche un file con estensione e formato DVI, questo file può essere letto direttamente tramite il programma di visualizzazione documenti oppure può essere aperto grazie all'interprete di Konqueror o comunque da qualunque visualizzatore di documenti, se si desidera invece ottenere un file PostScript, bisogna, dopo aver prodotto il DVI, lanciare il comando
```bash
$ dvips -t -o miodocumento.ps miodocumento.dvi
```
che permette di ottenere il file PostScript con estensione ps ma bisogna tener presente che è necessario aver installato un interprete PostScript come GhostScript. Per ottenere un documento in formato PDF bisogna processare il file sorgente con il comando
```bash
$ pdflatex miodocumento.tex
```
Un'altra opzione è quella di usare l'utilissimo programma **Kile**: uno dei migliori programmi per GNU Linux per la scrittura di documenti in linguaggio LaTeX: consigliato e indispensabile per chi vuole scrivere documenti di grandi dimensioni, da usare anche la possibilità di creare dei progetti in modo tale da dividere i documenti in file più piccoli e più semplici da gestire, notare anche che con la seconda barra in alto si evita di dover andare a scrivere i comandi sulla shell ma basta fare un click con il mouse. Un'alternativa molto diffusa a Kile è **TeXstudio**, editor completo con anteprima del PDF affiancata al codice, controllo ortografico e completamento automatico dei comandi, disponibile nei repository ufficiali con l'omonimo pacchetto.

La versione PDF di questo documento di precedenti versioni di Debian è stata scritta in LaTeX utilizzando l'editor Kile. *Tanti ricordi*


## Node e NPM

Per quanto riguarda la programmazione di applicazioni web **Node.js** e **NPM** hanno cambiato il mondo facilitando il lavoro degli sviluppatori: Node.js è lo strumento che consente agli sviluppatori di eseguire script al di fuori del browser web mentre NPM è il gestore di pacchetti per la gestione dei moduli Nodejs. L'installazione di questi due tool in una distribuzione Debian è facile e prevede l'installazione di due pacchetti
```
# apt-get install nodejs npm curl -y
```
Al termine dell'installazione, per permettere ad ogni utente di installare i moduli globali con Npm (opzione `-g`) senza bisogno dei permessi di amministratore, è consigliato configurare una cartella dedicata nella home dell'utente, con i comandi eseguiti come utente normale:
```
$ mkdir ~/.npm-global
$ npm config set prefix ~/.npm-global
$ echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.profile
$ source ~/.profile
```
in questo modo i moduli globali vengono installati nella cartella `~/.npm-global` di ciascun utente e i relativi comandi (come `ng` di Angular) sono disponibili nel PATH dell'utente: subito grazie all'ultimo comando e in automatico dai login successivi. In passato si assegnavano i permessi `777` alle cartelle `/usr/local/lib/node_modules` e `/usr/local/bin`, pratica da evitare perché permette a qualsiasi utente o programma di sostituire i comandi presenti in `/usr/local/bin`, cartella che nel PATH viene prima di quelle di sistema.

Inoltre può essere necessario impostare la variabile:
```
$ export NODE_OPTIONS=--openssl-legacy-provider
```
questa istruzione è da inserire nel file `.bashrc` presente nella home di ogni utente, si rimanda alla documentazione per maggiori dettagli. 
Esistono molte guide che descrivono il processo di installazione di nuove versioni da repository esterni che spesso sono più aggiornate ma per un ambiente di sviluppo stabile è consigliato l'uso dei repository ufficiali. Per creare e provare una applicazione basata sulla libreria Angular basta lanciare i comandi:
```bash
$ npm install -g @angular/cli
$ ng new prova
$ cd prova
$ ng serve
```
Mentre per testare il funzionamento di un piccolo progetto basato sul framework React è possibile creare un progetto con Vite (il vecchio comando `create-react-app` è deprecato dal 2025):
```bash
$ npm create vite@latest prova -- --template react
$ cd prova
$ npm install
$ npm run dev
```
e poi andare all'indirizzo della applicazione web locale. Si rimanda alla documentazione dei tool e delle librerie per maggior in formazioni.

Per l'aggiornamento di node bisogna procedere con il download della versione dal sito ufficiale tramite **nvm** (Node Version Manager), che viene installato nella home dell'utente quindi i comandi vanno eseguiti come utente normale e non come root:
```
$ export NODE_OPTIONS=--openssl-legacy-provider
$ curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
$ export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
$ [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
$ nvm install --lts
$ nvm use --lts
$ nvm version
```
aggiornamenti che vengono rilasciati molto di frequente e spesso i pacchetti Debian non sono aggiornati. Da notare che il numero di versione di nvm indicato nell'indirizzo dello script di installazione (`v0.40.3`) è fisso, conviene sempre verificare l'ultima versione disponibile nella [pagina del progetto](https://github.com/nvm-sh/nvm).

## Java e Tomcat

Il rapporto tra GNU Linux e Java è sempre stato un po' conflittuale, questo perché le società che hanno i diritti sul linguaggio e sui compilatori non rilasciavano versioni open-source andando in contrasto con le politiche open di GNU Linux e in particolare con la filosofia di comprendere nei repository Debian solamente pacchetti coperti da licenza GNU-GPL, il fatto che Java non era coperto da licenze open portò molte distribuzioni a togliere le versioni ufficiali di Java e comprendere alcune JVM (Java Virtual Machine) e compilatori alternativi e liberi (come Cacao e Gcj). Fortunatamente, sono state create nel tempo versioni open dell'ambiente JDK, queste sono state nuovamente inserite nei repository ufficiali ed oggi sono disponibili pacchetti con il nome "openjdk". L'ambiente Java runtime in Debian, cioè il famoso JRE necessario per eseguire i programmi, può essere trovato nei pacchetti `openjdk-21-jre` mentre per sviluppare e compilare i programmi è necessario il JDK, disponibile nel pacchetto `openjdk-21-jdk`:
```
# apt install openjdk-21-jdk
$ java -version
$ javac -version
```
Se nel sistema sono installate più versioni di Java, è possibile scegliere quella predefinita con il comando
```
# update-alternatives --config java
```
mentre molti programmi di sviluppo (come Maven, Gradle e gli IDE) richiedono la variabile d'ambiente `JAVA_HOME` con il percorso del JDK, da impostare nel file `~/.profile` dell'utente:
```
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
```

Se presente un ambiente LAMP, è possibile aggiungere il *mitico* demone **Tomcat** per utilizzare le vostre applicazioni web che usano servlet e applicazioni in Java (come le semplici JSP). Per l'installazione i passi da seguire sono veloci: Debian mette a disposizione dei pacchetti già preconfigurati con delle impostazioni base adatte a chi vuole programmare in locale, è ovvio che Tomcat necessita di configurazioni avanzate se il server deve essere usato come server di produzione ma, se lo scopo è usarlo come server di sviluppo, è possibile sfruttare le configurazioni base che Debian vi mette a disposizione; dopo aver verificato di aver installato il LAMP correttamente, vi basta installare tutti i pacchetti che iniziano con il nome `tomcat11` e l'installazione è terminata, poi dovete modificare il file:
```
/etc/tomcat11/tomcat-users.xml
```
dove vengono censiti gli utenti che possono accedere alla console di amministrazione di Tomcat, per esempio dovete aggiungere la riga:
```
<role rolename="manager-gui" />
<role rolename="admin-gui" />
<user username="root" password="mypassword" roles="manager-gui,admin-gui"/>
```
ovviamente all'interno del root-tag <tomcat-users>, fatto questo dovete riavviare Tomcat con il comando:
```
# systemctl restart tomcat11
```
e provare ad accedere alla console all'indirizzo web
```
http://localhost:8080/manager/html
```
potete installare le vostre applicazioni web sotto forma di file WAR (Web Application ARchives) oppure nel formato EAR (Enterprise ARchives) oppure all'indirizzo `http://localhost:8080/docs/manager-howto.html` è possibile trovare una piccola documentazione su Tomcat. 

L'ambiente di sviluppo **Eclipse** è disponibile nei repository ufficiali e disponibile tramite snap ma io consiglio l'installazione tramite il pacchetto scaricato dal sito ufficiale [eclipse.org/downloads](https://www.eclipse.org/downloads) visto che il pacchetto risulta più aggiornato. Grazie a Tomcat è potete collegare il vostro ambiente di sviluppo con il server web per gestire il demone direttamente dalla vista Server di Eclipse, bisogna infatti configurare il server nelle preferenze ma, per praticità e semplicità, è consigliato creare un duplicato del server installato: in questo modo ci saranno due demoni Tomcat attivi nel sistema (quello del sistema già auto-configurato automaticamente e quello gestito da Eclipse per lo sviluppo), per configurare questa logica basta creare una cartella di link virtuali da di comando:
```
# mkdir /usr/share/tomcat11b
# cd /usr/share/tomcat11b
# ln -s /var/lib/tomcat11/conf conf
# ln -s /etc/tomcat11/policy.d/03catalina.policy conf/catalina.policy
# ln -s /var/log/tomcat11 log
# ln -s /var/lib/tomcat11/common common
# ln -s /var/lib/tomcat11/server server
# ln -s /var/lib/tomcat11/shared shared
# cp /usr/share/tomcat11/* /usr/share/tomcat11b/ -r
# chmod -R 777 /usr/share/tomcat11b/conf
```
e bisogna poi impostare nelle preferenze di Eclipse un server di tipo "Tomcat 11" nella cartella
```
/usr/share/tomcat11b/
```
così facendo nel workspace viene creato in automatico un progetto Servers con alcuni file di configurazione del demone, in questo progetto è presente un file ```server.xml``` dove è indispensabile impostare le porte HTTP diverse da quelle di default perché sono già occupate dal demone del sistema, per esempio basta cambiare 8080 in 8081 (per le porte dedicate alle applicazioni) e 8005 in 8082 (per la porte riservate alla sezione amministrativa del demone).

Per Eclipse sono consigliati i seguenti plugin scaricabili dal marketplace ufficiale:
- Eclipse Web developer tools
- Tomcat plugin
- Eclipse enterprise java and web dev tools
- Eclipse JST server adapters
- Spring tools
- GitHub copilot
- PHP development tools

Il tool **maven**, usato per la compilazione e la gestione delle dipendenze dei progetti Java, è disponibile nel pacchetto ufficiale e può essere facilmente scaricato dai repository di Debian tramite i programmi di gestione dei pacchetti con il pacchetto `maven`.

## GIT

Il tool **GIT** è il programma per il controllo delle versioni di software e distribuzione più usato al mondo, inizialmente proprio creato per la gestione degli sviluppi del Kernel Linux, ad oggi è usato in tutto il mondo anche delle grandi aziende per i progetti di grandissimi progetti. Il sistema può essere installato con l'omonimo pacchetto e per la configurazione basta lanciare i comandi
```bash
$ git config --global user.email "you@example.com"
$ git config --global user.name "Your Name"
```
per poi usare GIT per scaricare e inviare file basta lanciare i comandi:
```bash
$ git clone https://gitlab.com/name/name.git
$ cd name
$ touch README.md
$ git add README.md
$ git commit -m "add README"
$ git push -u origin master
```
è possibile anche usare i vari plugin dedicati nei vari IDE come VsCode per la gestione dei repository e la gestione dei commit/push. Inoltre esistono dei piccoli grandi tool grafici come **git-cola** o gitweb, sono sicuramente da provare ed è da notare anche la simpatica descrizione del Git-Cola in Synaptic.

### Jenkins
Jenkins è un server di automazione open source che consente l'integrazione continua (CI) e la distribuzione continua (CD) di software, facilitando la gestione e l'automazione dei processi di build, test e deploy.

I passi per l'installazione di Jenkins in un sistema Debian sono: 
- Aggiunta la chiave GPG di Jenkins e configurazione del repository
  ```
  # wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null
  # echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/ | tee /etc/apt/sources.list.d/jenkins.list > /dev/null
  ```
- Aggiornamento e installazione Jenkins, che necessita di Java come prerequisito
  ```
  # apt update
  # apt install fontconfig openjdk-21-jre
  # apt install jenkins -y
  ```
- Jenkins di default è reso disponibile alla porta 8080 (la stessa usata da Tomcat), per cambiarla bisogna creare una configurazione aggiuntiva del servizio systemd con il comando
  ```
  # systemctl edit jenkins
  ```
  aggiungendo nell'editor il blocco (il vecchio file `/etc/default/jenkins` non viene più letto dalle versioni recenti di Jenkins)
  ```
  [Service]
  Environment="JENKINS_PORT=9090"
  ```
- Avvio Jenkins
  ```
  # systemctl daemon-reload
  # systemctl start jenkins
  ```
- Abilitare Jenkins all'avvio del sistema
  ```
  # systemctl enable jenkins
  ```
- Verifica dello stato del server
  ```
  # systemctl status jenkins
  ```
- La password dell'amministratore viene creata nel file
  ```
  $ cat /var/lib/jenkins/secrets/initialAdminPassword
  ```
- Per completare la configurazione iniziale, visitare l’indirizzo indicato `http://localhost:8080` (o la porta configurata) e seguire le istruzioni indicate nella pagina
- Un esempio di task di tipo pipeline creata in jenkins è:
  ```
  pipeline {
    agent any
    stages {
      stage('Checkout') {
        steps {
          git credentialsId: 'github-token', url: 'https://github.com/alnao/JavaSpringBootExample', branch: 'master'
        }
      }
      stage('Build') {
        steps {
          sh 'mvn clean package -DskipTests'
        }
      }
      stage('Deploy to EC2') {
        steps {
          sh """
          cp application/target/application-1.0.0.jar /tmp
          """
        }
      }
    }
  }
  ```
- Comandi utili per il monitoraggio del demone jenkins
  ```
  systemctl edit jenkins
  systemctl cat jenkins
  journalctl -u jenkins.service -n 250 --no-pager
  journalctl -xeu jenkins.service
  ```

## Postman e Bruno

Anche per **Postman** non esiste il pacchetto Debian ufficiale e per poterlo installare esistono due possibilità: scaricarlo dai server di snap con un semplice click oppure scaricare l'installer in formato tar.gz dal sito ufficiale e poi installare il programma con i comandi:
```
# rm -rf /opt/Postman
# tar -C /tmp/ -xzf <(curl -L https://dl.pstmn.io/download/latest/linux64) && mv /tmp/Postman /opt/
$ mkdir -p ~/.local/share/applications
$ cat > ~/.local/share/applications/postman.desktop <<EOF
[Desktop Entry]
Encoding=UTF-8
Name=Postman
Exec=/opt/Postman/Postman
Icon=/opt/Postman/app/resources/app/assets/icon.png
Terminal=false
Type=Application
Categories=Development;
EOF
```
con l'ultimo comando si è creata, nella cartella personale dell'utente e quindi senza bisogno dei permessi di root, la voce di menù da cui è possibile accedere al programma velocemente, poi gli aggiornamenti vengono scaricati automaticamente dal programma stesso.


Una alternativa a Postman è **Bruno**, un client API open source e gratuito, che può essere installato tramite snap con il comando:
```
# snap install bruno
```
oppure installabile tramite il pacchetto debian scaricabile dal [sito ufficiale](https://www.usebruno.com/downloads), pacchetto che purtroppo non si trova ancora nel repository ufficiale di Debian.



## Docker

Per la installazione del demone dei **Docker** basta installare i pacchetti omonimi: `docker.io`, `docker-compose` e `docker-cli` presenti nei repository ufficiali e poi possono i vari comandi dei docker per gestire il demone:
```
# systemctl status docker
# systemctl start docker
```
e per abilitare un utente ad usare e gestire il demone si devono eseguire i comandi
```
# usermod -aG docker <utente>
# newgrp docker
# chmod 666 /var/run/docker.sock
```
- ⚠️🔶 $\textcolor{orange}{\textsf{Nota importante}}$: il comando `chmod 666` sul socket di Docker permette a qualsiasi utente e programma del sistema di controllare il demone Docker e quindi, di fatto, di ottenere i privilegi di root; normalmente non è necessario perché basta l'appartenenza al gruppo `docker`, che diventa attiva dopo un nuovo login (o con il comando `newgrp`), inoltre il permesso viene perso al riavvio del demone. Da notare che anche l'appartenenza al gruppo `docker` equivale a dare all'utente i privilegi di root, quindi va concessa solo agli utenti fidati. 🔶⚠️

Si può analizzare le immagini docker in esecuzione con il comando:
```
# docker ps
```
Per fermare una esecuzione dell'immagine bisogna lanciare il comando:
```
# docker stop NUMERO
```
dove il NUMERO è l'identificativo (CONTAINER ID) oppure il nome del container ritornato dal comando ps che mostra l'elenco di tutti i docker attivi nel demone.

Per configurare correttamente l'accesso alla rete da dentro i container è possibile modificare il file di `/etc/docker/daemon.json` inserendo i DNS e le configurazioni di rete:
```
{
  "default-address-pools": [
    {
      "base": "172.31.0.0/16",
      "size": 24
    }
  ]
  ,"dns": ["8.8.8.8", "1.1.1.1"]
}
```
dopo la modifica del file di configurazione bisogna riavviare il demone-Docker con il comando
```
# systemctl restart docker
```


### Esempio con Pgadmin4
Gli esempi completi per avviare PgAdmin4 e PostgreSQL con Docker, sia con il comando `docker run` sia con Docker Compose, sono descritti nel documento [Docker annotations](./Docker.md), al quale si rimanda per evitare di duplicare le istruzioni. In breve PgAdmin4 si avvia con il comando:
```
# docker run --name pgadmin-container -p 8044:80 -e "PGADMIN_DEFAULT_EMAIL=user@domain.com" -e "PGADMIN_DEFAULT_PASSWORD=admin" -d dpage/pgadmin4
```
e la console è disponibile all'indirizzo `http://localhost:8044`, dove bisogna inserire username e password indicati in creazione del docker; ovviamente bisogna prestare attenzione che la porta indicata non sia già occupata da altri server, per questo c'è il mapping dalla porta 80 del container alla porta 8044 del computer.

Se invece si vuole collegare PgAdmin4 avviato in Docker al server PostgreSQL installato direttamente nel sistema, bisogna tenere presente che dentro al container `localhost` indica il container stesso e non il computer, quindi bisogna configurare il server PostgreSQL per accettare le connessioni provenienti dalla rete dei container:
- nel file di configurazione del server PostgreSql `/etc/postgresql/17/main/postgresql.conf` è necessario aggiungere la riga
  ```
  listen_addresses = '*'
  ```
- autorizzare la rete dei container Docker nel file di configurazione `/etc/postgresql/17/main/pg_hba.conf` (eventualmente anche la propria rete locale, come `192.168.1.0/24`) con il metodo di autenticazione `scram-sha-256` che è più sicuro del vecchio `md5`
  ```
  host all all 172.17.0.0/16 scram-sha-256
  ```
  da evitare la riga `host all all 0.0.0.0/0` che permette a qualsiasi indirizzo di tentare l'accesso al database
- riavviare il server Postgresql: 
  ```
  # systemctl restart postgresql
  ```
- in PgAdmin4 registrare il server usando come host l'indirizzo IP del computer nella rete Docker, tipicamente `172.17.0.1`, e la porta `5432`.


### Configurazione di rete di Docker
Docker è uno strumento potente per la containerizzazione delle applicazioni, e la gestione della rete è un aspetto fondamentale per consentire ai container di comunicare tra loro e con il mondo esterno. È buona pratica creare reti definite dall'utente invece di affidarsi alla rete bridge predefinita, questo offre i seguenti vantaggi:
- Isolamento Migliore: I container sono isolati sulla propria rete definita dall'utente.
- Risoluzione dei Nomi: I container all'interno della stessa rete definita dall'utente possono comunicare tra loro usando il nome del container come hostname (risoluzione DNS automatica).
- Portabilità: Le configurazioni di rete possono essere incluse nei file Docker Compose, rendendo più facile spostare le applicazioni tra ambienti.


I principali comandi di Docker per la gestione della rete sono:
- `docker network ls`: Elenca le reti disponibili
- `docker network create <nome_rete>`: Crea una nuova rete
- `docker run --network=<nome_rete> <immagine>`: Avvia un container collegandolo a una rete specifica
- `docker network connect <nome_rete> <nome_container>`: Collega un container in esecuzione a una rete.
- `docker network rm <nome_rete>`: Rimuove una rete.


Per rendere una porta esposta accessibile dall'esterno dell'host Docker, è necessario utilizzare il flag -p (o --publish) con il comando docker run. Questo mappa una porta dell'host a una porta del container. Per esempio:
```bash
$ docker run -p 8080:80 <immagine>
``` 
mappa la porta 8080 dell'host verso la porta 80 del container.


E' possibile che le reti create da docker vadano in contrasto con indirizzi ip di reti locali, è possibile identificare quali indirizzi di rete sono "occupati" con il comando 
```
# ip route
```
che ritorna righe del tipo
```
172.18.0.0/16 dev br-24119fc62408 proto kernel scope link src 172.18.0.1 linkdown 
```
Tipicamente le reti `br-xxxxxxx` sono quelle occupate dal demone-Docker che *tipicamente* iniziano con `172.18.x.x` o `172.20.x.x`. 


### Creazione ed avvio di una immagine

Per la creazione di una immagine è indispensabile creare un `Dockerfile` (*file senza estensione*). Un Dockerfile è un file di testo che contiene una serie di istruzioni per creare un'immagine Docker automatizzando il processo di configurazione e installazione, consentendo di definire l'ambiente di esecuzione per un'applicazione in modo riproducibile e consistente. Alcuni semplici esempi di file sono:
- immagine Debian con installata l'ultima versione python3 disponibile nel repository:
  ```
  FROM debian:trixie-slim
  RUN apt-get update && apt-get install -y python3 && rm -rf /var/lib/apt/lists/*
  CMD ["python3"]
  ```
- una piccola applicazione python che esegue uno script con la libreria pandas:
  ```
  FROM python:3.13-slim
  COPY script.py .
  RUN pip install --no-cache-dir pandas
  CMD ["python","./script.py"]
  ```
- nota: le immagini base indicate nella riga `FROM` hanno una versione fissa che va aggiornata periodicamente, perché le versioni non più supportate non ricevono gli aggiornamenti di sicurezza; le versioni disponibili si possono verificare su [Docker Hub](https://hub.docker.com/).
I comandi per preparare e avviare una immagine sono:
```bash
$ docker build -t nome-immagine .
$ docker images
$ docker run nome-immagine
```
Mentre è possibile "entrare" direttamente nell'immagine con il comando 
```bash
$ docker run -it nome-immagine /bin/bash
```
Il comando **docker exec** serve per eseguire un comando all'interno di un container Docker già in esecuzione . È particolarmente utile quando vuoi interagire con un container attivo senza doverlo fermare o riavviare. La sintassi è:
```bash
$ docker exec [OPZIONI] NOME_CONTAINER COMANDO [ARGOMENTI]
```
come per esempio
```bash
$ docker exec -it NOME_CONTAINER /bin/bash
```


### Docker compose

Docker Compose è uno strumento che semplifica la gestione e l'orchestrazione di applicazioni multi-container, permette infatti di definire e avviare più servizi, reti e volumi in un unico file YAML (chiamato per convenzione `compose.yaml`, è accettato anche il vecchio nome `docker-compose.yml`) e gestirli con un solo comando. Nelle versioni recenti Compose è integrato nella CLI di Docker come plugin e si usa con il comando `docker compose` (con lo spazio), mentre il vecchio comando `docker-compose` (con il trattino) è la versione 1 ormai deprecata; altri esempi sono disponibili nel documento [Docker annotations](./Docker.md).
Per esempio una applicazione python con collegato un database PostgreSql:
```
services:
  web:
    build: .
    ports:
      - "5000:5000"
    environment:
      - FLASK_DEBUG=1
      - DATABASE_URL=postgresql://user:password@db:5432/mydatabase
    depends_on:
      - db
    volumes:
      - .:/app

  db:
    image: postgres:17
    environment:
      POSTGRES_DB: mydatabase
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

Dove il progetto web è definito da un Dockerfile del tipo:
```
# Usa un'immagine Python ufficiale
FROM python:3.13-slim
# Imposta la directory di lavoro
WORKDIR /app
# Copia i file necessari
COPY requirements.txt .
# Installa le dipendenze
RUN pip install --no-cache-dir -r requirements.txt
# Copia il resto dell'applicazione
COPY . .
# Espone la porta su cui gira l'app Flask
EXPOSE 5000
# Avvia l'applicazione
CMD ["python", "app/routes.py"]
```
Per avviare il progetto basta lanciare il comando:
```
# docker compose up -d
```
Mentre per spegnere il tutto bisogna usare il comando:
```
# docker compose down
```


### Kubernetes
Il famoso **Kubernetes** è una piattaforma open source per l’orchestrazione automatica di container, progettata per gestire, scalare e distribuire applicazioni in ambienti cloud e on-premise. `kubectl` è lo strumento da linea di comando che consente agli utenti di interagire con cluster Kubernetes per amministrare risorse e applicazioni. Questa mini-guida fa riferimento alla versione 1.32 presente nei repository ufficiali ma esiste anche la versione su snapd e altre versioni più recenti non pienamente compatibili con Debian.  
```
# systemctl status docker
# curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.32/deb/Release.key | gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
# chmod 644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg
# echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.32/deb/ /' | tee /etc/apt/sources.list.d/kubernetes.list
# cat /etc/apt/sources.list.d/kubernetes.list
# chmod 644 /etc/apt/sources.list.d/kubernetes.list
# apt-get update 
# apt-get install kubeadm kubelet kubectl containernetworking-plugins
# apt-mark hold kubeadm kubelet kubectl
# systemctl enable --now kubelet
# systemctl status kubelet
```
Bisogna ricordare che il demone kubectl può essere molto pesante e rallentare il sistema, se non deve essere usato costantemente è consigliato disattivare l'avvio del demone all'avvio del sistema, è possibile disattivare con il comando:
```
# systemctl disable kubelet
```
Prima di avviare kube per la prima volta bisogna eseguire questi passi:
- Per il corretto funzionamento di Kubernetes è **fondamentale** che sia disattivato il sistema di swap del sistema operativo, se attivo è possibile disattivare *temporaneamente* il sistema di gestione della memoria swap con i comandi:
  ```
  # swapoff -a
  # sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
  # systemctl start kubelet
  ```
- Per il corretto avvio del sistema, sono necessarie alcune configurazioni in alcuni files di sistema del sistema container per permettere a kubectl di avviare immagini:
  ```
  # echo "overlay" >> /etc/modules-load.d/containerd.conf
  # echo "br_netfilter" >> /etc/modules-load.d/containerd.conf
  # cat /etc/modules-load.d/containerd.conf
  # modprobe overlay
  # modprobe br_netfilter
  # ls /usr/lib/cni/
  # mkdir -p /opt/cni/bin
  # ln -s /usr/lib/cni/* /opt/cni/bin/
  # echo "net.bridge.bridge-nf-call-ip6tables = 1" >> /etc/sysctl.d/kubernetes.conf
  # echo "net.bridge.bridge-nf-call-iptables = 1" >> /etc/sysctl.d/kubernetes.conf
  # echo "net.ipv4.ip_forward = 1" >> /etc/sysctl.d/kubernetes.conf
  # cat /etc/sysctl.d/kubernetes.conf
  # nano /etc/containerd/config.toml
    se presente una riga di disabled_plugins commentarla e impostare SystemdCgroup = true nella sezione runc.options
  # cat /etc/containerd/config.toml
  # echo 'KUBELET_EXTRA_ARGS="--cgroup-driver=systemd"' >> /etc/default/kubelet
  # cat /etc/default/kubelet
  # nano /etc/docker/daemon.json
    aggiungere la chiave "exec-opts": ["native.cgroupdriver=systemd"] all'oggetto JSON già presente nel file, senza accodare un secondo oggetto altrimenti il file non è più valido e Docker non si avvia
  # cat /etc/docker/daemon.json
  # systemctl daemon-reload && systemctl restart docker
  # systemctl restart containerd
  # hostnamectl
  ```
- In caso di errori sui plugin di Kubernetes visualizzati con il comando `journalctl -u kubelet -f` bisogna eseguire i comandi:
  ```
  # journalctl -u kubelet -f
  # kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
  # cp /opt/cni/bin/flannel /usr/lib/cni
  ```
  - in alternativa a Flannel è possibile usare Calico, ma nel cluster va installato **un solo** plugin di rete (CNI) perché due plugin attivi insieme vanno in conflitto; con Calico il parametro `--pod-network-cidr` del comando `kubeadm init` va adattato alla rete prevista da Calico
    ```
    # kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/calico.yaml
    # cp /opt/cni/bin/calico-ipam /usr/lib/cni
    # cp /opt/cni/bin/calico /usr/lib/cni
    ```
- Con questo ultimo comando è possibile recuperare il nome dell'host, indispensabile per i successivi passi, è possibile modificarlo con il comando
  ```
  # hostnamectl set-hostname nomehost
  ```
  Per avviare e configurare il servizio è necessario lanciare il comando
  ```
  # kubeadm init --control-plane-endpoint=cirilla --upload-certs --pod-network-cidr=10.244.0.0/16
  ```
- Per avviare un cluster e configurare una rete Container Network Interface (CNI):
  ```bash
  $ mkdir -p $HOME/.kube
  $ cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  $ chown $(id -u):$(id -g) $HOME/.kube/config
  $ kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
  $ kubectl taint nodes --all node-role.kubernetes.io/control-plane-	
  $ kubectl taint nodes --all node.kubernetes.io/disk-pressure-
  $ kubectl get nodes	
  ```
- Il cluster è ora pronto. Per aggiungere nodi worker, per esempio è possibile eseguire il comando `kubeadm join` per la gestione dei nodi. 
- Un esempio di avvio di un server Nginx su un nodo dedicato:
  ```bash
  $ kubectl create deployment nginx --image=nginx
  $ kubectl expose deployment nginx --type=NodePort --port=80
  $ kubectl get nodes
  $ kubectl get pods
  $ kubectl get deployment nginx
  $ kubectl get service nginx
  $ curl http://<node-ip>:<node-port>
    
  $ kubectl delete all -l app=nginx
  $ kubectl get all -l app=nginx
  ```
- Un esempio di sequenza utile per l'avvio di un servizio è:
  ```bash
  $ kubectl apply -f deployment.yml 
  $ kubectl apply -f service.yml
  ```
- Per rimuovere i servizi è possibile usare il comando:
  ```bash
  $ kubectl delete all -l app=esempio01
  ```
  mentre per eliminare completamente il cluster creato con kubeadm (operazione irreversibile) si usa il comando:
  ```
  # kubeadm reset
  ```
- I log e i dettagli possono essere recuperati con i comandi:
  ```bash
  $ kubectl get all -l app=esempio01

  $ cat /var/log/syslog | grep kubelet
  $ kubectl get nodes	
  $ kubectl get pods
  $ kubectl get events -A
  $ kubectl get events --sort-by='.lastTimestamp'
  $ kubectl describe node | grep -i capacity -A 5
  $ kubectl logs -f deployment/esempio01

  $ journalctl -u kubelet -f
  ```


### Minikube
**Minikube** è uno strumento che permette di eseguire un cluster Kubernetes locale su una singola macchina, ideale per un ambiente di sviluppo e/o di test, è possibile usarlo per provare applicazioni Kubernetes senza dover configurare un vero cluster cloud o on-premise su Server fisici molto grandi e costosi.


Per installare minikube conviene usare il pacchetto disponibile da google, la sequenza di istruzioni da eseguire è
```
# curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube_latest_amd64.deb
# dpkg -i minikube_latest_amd64.deb
# chmod 666 /var/run/docker.sock
$ minikube version
$ docker version --format {{.Server.Os}}-{{.Server.Version}}:{{.Server.Platform.Name}}
$ minikube start --memory=4096 --cpus=2
$ minikube status
$ minikube stop
```
da notare che il pacchetto va installato come root mentre il cluster va avviato come utente normale: con il driver Docker minikube rifiuta di essere avviato dall'utente root (a meno di usare il parametro `--force`, sconsigliato). Esistono diverse guide con diverse sorgenti, conviene sempre controllare il [sito ufficiale](https://minikube.sigs.k8s.io/docs/start/). Il comando `chmod 666` sul socket di Docker presente in questa sequenza ha gli stessi rischi descritti nella nota della sezione Docker: normalmente basta che l'utente appartenga al gruppo `docker`.


Per avviare un cluster esistono diversi modi, si riportano alcuni esempi:
- Avvio di un server nginx 
  ```bash
  $ minikube start --driver=docker --memory=2048 --cpus=2
  $ kubectl create deployment nginx --image=nginx
  $ kubectl get pods
  $ kubectl expose deployment nginx --type=NodePort --port=80
  $ kubectl get services
  $ curl http://$(minikube ip):$(kubectl get service nginx -o jsonpath='{.spec.ports[0].nodePort}')
  $ kubectl delete service nginx
  $ kubectl delete deployment nginx
  $ minikube stop
  ```
- Avvio di un server nginx con file service dedicato
  - File `nginx-service.yaml`
    ```
    apiVersion: v1
    kind: Service
    metadata:
      name: nginx
    spec:
      type: NodePort
      ports:
      - port: 80
        targetPort: 80
        nodePort: 30042   # 👈 Porta esterna (deve essere tra 30000-32767)
      selector:
        app: nginx
    ```
  - Comandi per la creazione
    ```
    minikube start --driver=docker --memory=2048 --cpus=2
    kubectl create deployment nginx --image=nginx
    kubectl apply -f nginx-service.yaml
    curl http://$(minikube ip):$(kubectl get service nginx -o jsonpath='{.spec.ports[0].nodePort}')
    kubectl delete service nginx
    kubectl delete deployment nginx
    minikube stop
    ```
Per la creazione di servizi con kubectl sviluppati in Java e Python si rimanda alle varie guide:
- Microservizi sviluppati con Java Spring Boot
  ```
  https://github.com/alnao/JavaSpringBootExample  
  ```
- Microservizi sviluppati con Python
  ```
  https://github.com/alnao/PythonExamples/tree/master/Docker
  ```

Da notare che assieme a minikube conviene usare anche **freelens**: un programma grafico indipendente (derivato dal progetto OpenLens) che funziona con qualsiasi cluster Kubernetes, compreso quello di Minikube, e che permette di ispezionare e gestire facilmente i servizi, le risorse e i log del cluster Kubernetes in locale, con FreeLens è possibile visualizzare dashboard, analizzare pod e debuggare applicazioni senza dover usare molti comandi a terminale. L'installazione è molto semplice utilizzando snap con il comando
```bash
$ snap install freelens --classic
```
La configurazione è praticamente automatica per il server in locale, per server remoti la configurazione può essere complicata perché regolata dal file
```
~/.kube/config
```
si rimanda alle varie guide in internet per la configurazione di questo files.


### Helm
**Helm** è un package manager per Kubernetes, simile a apt o yum nei sistemi Linux. Consente di installare, configurare e gestire facilmente applicazioni su un cluster Kubernetes. Gli **Helm Charts** sono pacchetti predefiniti che descrivono come un'applicazione deve essere distribuita.
Installare e configurare helm non è una cosa semplice, qui si riportano i passi più importanti. Per l'installazione si può configurare una sorgente: 
```
# curl https://baltocdn.com/helm/signing.asc | gpg --dearmor | tee /usr/share/keyrings/helm.gpg > /dev/null
# apt-get install apt-transport-https --yes
# echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/helm.gpg] https://baltocdn.com/helm/stable/debian/ all main" | tee /etc/apt/sources.list.d/helm-stable-debian.list
# apt-get update
# apt-get install helm
```


### Portainer
**Portainer** è una piattaforma leggera, open-source, progettata per semplificare la gestione di ambienti Docker, Docker Swarm e Kubernetes attraverso una interfaccia grafica *web-based*. Consente di controllare, monitorare e configurare container, immagini, volumi, reti e stack, senza necessità di ricorrere esclusivamente alla riga di comando. L’uso di Portainer consente di:
- Ridurre la complessità operativa nella gestione dei container
- Visualizzare lo stato dell’infrastruttura Docker/Kubernetes in tempo reale
- Creare, modificare e rimuovere risorse: in pochi clic (container, immagini, stack, reti, volumi)
- Gestire stack Docker Compose: tramite un'interfaccia web
- Controllare più ambienti: (locali e remoti) da un'unica dashboard


Per installare Portainer si può usare lo stesso docker, con i comandi:
```bash
$ docker volume create portainer_data
$ docker run -d -p 9001:9000 --name portainer -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce
```
Oppure basta aggiungere un `--restart=always` per averlo disponibile ad ogni avvio del sistema. Una volta installata l'interfaccia web è disponibile all'indirizzo `http://localhost:9001` (in questo esempio è stata scelta la porta 9001 perché la 9000 potrebbe essere già occupata). Al primo avvio, verrà richiesto di configurare un utente amministratore e selezionare l’ambiente Docker da gestire.


Portainer supporta **Kubernetes** a partire dalla versione 1.11 in poi ed è in grado di collegarsi a un cluster Kubernetes locale oppure a cluster remoti (su cloud o in infrastrutture on-premise) fornendo una dashboard semplificata per workload, namespace, pod, ingress, storage, ecc. È possibile installare Portainer direttamente nel cluster tramite Helm o manifest YAML:
```bash
$ kubectl apply -n portainer -f https://downloads.portainer.io/ce2-17/portainer.yaml
```
È possibile aggiungere un ambiente Kubernetes remoto in Portainer con un *Agent remoto Portainer* da installare nel cluster remoto per facilitare la connessione oppure con Kubeconfig: fornendo manualmente un file kubeconfig con credenziali e endpoint API.


## Cloud
Debian offre integrazione nativa con i principali provider cloud come AWS, Azure e Google Cloud, grazie a pacchetti ufficiali e strumenti CLI facilmente installabili tramite il gestore di pacchetti APT. Le immagini Debian sono disponibili nei marketplace dei cloud più diffusi, consentendo il deploy rapido di macchine virtuali, container e servizi gestiti direttamente dall’infrastruttura cloud. Debian supporta strumenti multi-cloud come Terraform, Ansible e rclone, permettendo l’automazione, la gestione e la sincronizzazione di risorse cloud in modo sicuro e standardizzato.



**Google Cloud SDK** mette a disposizione un repository ufficiale per l'installazione dei componenti:
```
# curl -fsSL https://packages.cloud.google.com/apt/doc/apt-key.gpg | gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg
# echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | tee -a /etc/apt/sources.list.d/google-cloud-sdk.list
# apt update && apt install google-cloud-cli
```

**OpenStack** è una piattaforma di cloud computing open source che permette di creare e gestire cloud privati e pubblici, fornendo un'alternativa libera ai servizi cloud proprietari come AWS, Azure o Google Cloud. OpenStack è particolarmente popolare in ambito enterprise e tra i service provider che vogliono mantenere controllo completo sulla propria infrastruttura cloud.
Il modo più semplice per provarlo è **DevStack**, uno script che installa un ambiente OpenStack completo per sviluppo e test; lo script non va eseguito da root ma da un utente dedicato chiamato `stack`:
```
# apt update
# apt install git sudo
# useradd -s /bin/bash -d /opt/stack -m stack
# chmod +x /opt/stack
# echo "stack ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/stack
# su - stack
$ git clone https://opendev.org/openstack/devstack
$ cd devstack
$ ./stack.sh
```
prima di lanciare `stack.sh` è necessario creare nella cartella `devstack` il file `local.conf` con le password dei servizi, come indicato nella [guida ufficiale](https://docs.openstack.org/devstack/latest/). Oppure è possibile procedere con l'installazione manuale dei componenti dai repository ufficiali di Debian:
```
# apt install nova-compute nova-api keystone glance-api neutron-server
```
⚠️🔶 $\textcolor{orange}{\textsf{Nota importante}}$: DevStack modifica profondamente il sistema (rete, servizi, pacchetti), quindi è consigliato eseguirlo in una macchina virtuale dedicata e non sul proprio computer di lavoro; inoltre non bisogna mai aggiungere a Debian i repository di Ubuntu (come quelli di Ubuntu Cloud Archive), perché mescolare pacchetti di distribuzioni diverse può rendere il sistema instabile e impossibile da aggiornare. 🔶⚠️

### AWS

Per chi usa il cloud **AWS** è indispensabile usare i comandi da riga di comando Command Line interface **AWS-CLI** e **AWS-SAM**, entrambi sono facilmente configurabili in pochi istanti grazie ai tool messi a disposizione direttamente da AWS. L'installazione della CLI è facilissima e basta seguire i passi descritti nella documentazione ufficiale:
```
$ curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
$ unzip awscliv2.zip
# ./aws/install
$ aws --version
```
In caso di errore di questo ultimo passaggio basta aggiungere al file .bashrc il path /usr/local/bin/ dove viene installato il CLI di AWS. Per configurare il profilo il metodo consigliato è usare l'accesso **SSO** tramite il servizio IAM Identity Center, che usa credenziali temporanee al posto di chiavi permanenti salvate sul disco, con i comandi:
```bash
$ aws configure sso --profile nomeProfilo
$ aws sso login --profile nomeProfilo
```
durante la configurazione vengono richiesti l'indirizzo del portale SSO (Start URL), la region del servizio, l'account e il ruolo da usare, la zona di default (come eu-west-1) e il formato delle risposte (come json); il login apre il browser per l'autenticazione e le credenziali scadono dopo alcune ore, quindi il comando `aws sso login` va ripetuto periodicamente. In alternativa è possibile creare un utente di tipo programmatico con la key nel servizio IAM di AWS e lanciare il comando:
```bash
$ aws configure --profile nomeUtente
```
in questi passi saranno richieste le due chiavi dell'utente, la zona di default e il formato delle risposte; questo metodo è più semplice ma meno sicuro perché le chiavi non scadono e restano salvate nel file `~/.aws/credentials`. Una volta configurato la CLI, per provare il corretto funzionamento e collegamento basta lanciare il comando:
```bash
$ aws s3 ls
```
per visualizzare l'elenco dei bucket presenti nel servizio S3 nella region impostata di default in fase di configurazione. L'elenco dei comandi specifici della CLI è disponibile negli articoli dedicati al servizio AWS.


Per avere una lista di tutte le risorse disponibili nel cloud si può lanciare lo script
```
https://github.com/alnao/AwsCloudFormationExamples/blob/master/aws_panoramic.bash
```


Per quanto riguarda il gruppo di comandi della CLI dedicati ai servizi serverless, chiamati **CLI-SAM**, si necessita di una installazione dedicata come indicato nel [sito ufficiale](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html), che elenca i seguenti comandi:
```
# wget https://github.com/aws/aws-sam-cli/releases/latest/download/aws-sam-cli-linux-x86_64.zip
# unzip aws-sam-cli-linux-x86_64.zip -d sam-installation
# ./sam-installation/install
$ sam --version
```
Una guida completa di SAM può essere trovata al sito ufficiale mentre esempi di utilizzo di questo comando si possono trovare nella sezione di AWS del sito alnao.it.


L'installazione di **SLS** (detta anche serverless-cli) si basa sul sistema di package NPM e bisogna lanciare il comando di installazione del pacchetto dedicato:
```bash
$ npm install -g serverless
```
e poi bisogna configurare le credenziali programmatiche di accesso con il comando:
```bash
$ serverless config credentials --provider aws --key <key> --secret <secret> --profile serverless-admin
```
Per verificare che sia tutto configurato correttamente basta lanciare il comando:
```bash
$ serverless
```
oppure:
```bash
$ sls
```


#### Gestione EC2 con Debian
Il ciclo di vita di una istanza EC2 con Debian si compone di quattro fasi: la scelta dell'immagine e la creazione dell'istanza, il collegamento, la configurazione e infine lo spegnimento o l'eliminazione; tutte le fasi possono essere eseguite con la AWS-CLI.


Il cloud AWS mette a disposizione le immagini **AMI** ufficiali di Debian 13, pubblicate direttamente dal progetto Debian con l'account AWS `136693071363`, sia per i processori Intel/AMD (`amd64`) sia per i processori ARM Graviton (`arm64`). L'elenco delle ultime immagini e l'identificativo della più recente si recuperano con i comandi:
```bash
$ aws ec2 describe-images --owners 136693071363 --filters "Name=name,Values=debian-13-amd64-*" --query 'sort_by(Images,&CreationDate)[-5:].[ImageId,Name,CreationDate]' --output table
$ aws ec2 describe-images --owners 136693071363 --filters "Name=name,Values=debian-13-amd64-*" --query 'sort_by(Images,&CreationDate)[-1].ImageId' --output text
$ aws ssm get-parameter --name /aws/service/debian/release/13/latest/amd64 --query Parameter.Value --output text
```
il secondo e il terzo comando restituiscono lo stesso identificativo: il terzo legge un parametro pubblico mantenuto da AWS che punta sempre all'ultima versione, comodo da usare negli script. Per le immagini ARM basta sostituire `amd64` con `arm64`; da notare che gli identificativi delle AMI cambiano da una region all'altra. Nel marketplace di AWS (`--owners aws-marketplace`) sono disponibili anche immagini di terze parti con software già installato (per esempio server LAMP), che possono prevedere un costo orario aggiuntivo rispetto all'istanza: prima di usarle conviene verificarne il prezzo nella pagina del marketplace.


Per creare una istanza si usa il comando `run-instances`: il parametro `--tag-specifications` assegna un nome all'istanza, utile per ritrovarla nella console e negli script, mentre il parametro `--user-data` indica uno script che il servizio cloud-init, presente nelle AMI Debian, esegue con i permessi di amministratore al primo avvio, così da installare i pacchetti senza doversi collegare. Un esempio di script `init.sh` è:
```bash
#!/bin/bash
apt-get update
apt-get upgrade -y
apt-get install -y apache2 mariadb-server php
```
e i comandi per creare l'istanza, attendere che sia avviata e recuperarne l'indirizzo IP pubblico sono:
```bash
$ INSTANCE_ID=$(aws ec2 run-instances --image-id ami-XXXXXXXXXXXXXXXXX --instance-type t3.micro --key-name your-key-pair --security-group-ids sg-XXXXXXXXXXXXXXXXX --subnet-id subnet-XXXXXXXXXXXXXXXXX --count 1 --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=debian-prova}]' --user-data file://init.sh --query 'Instances[0].InstanceId' --output text)
$ aws ec2 wait instance-running --instance-ids $INSTANCE_ID
$ aws ec2 describe-instances --instance-ids $INSTANCE_ID --query 'Reservations[0].Instances[0].PublicIpAddress' --output text
```
il risultato dello script di avvio si può controllare sull'istanza nel file `/var/log/cloud-init-output.log`. Se in un secondo momento non si ha più a disposizione la variabile `INSTANCE_ID`, l'istanza si ritrova grazie al nome assegnato con il tag, escludendo le istanze già eliminate:
```bash
$ aws ec2 describe-instances --filters "Name=tag:Name,Values=debian-prova" "Name=instance-state-name,Values=pending,running,stopping,stopped" --query 'Reservations[].Instances[].[InstanceId,State.Name,InstanceType,PublicIpAddress]' --output table
```
Per quanto riguarda i costi, il tipo `t3.micro` usa processori Intel mentre il tipo `t4g.micro` usa processori ARM Graviton con la stessa memoria (1 GiB) ma costa meno, a patto di usare una AMI `arm64`. Da febbraio 2024 anche l'indirizzo IPv4 pubblico assegnato all'istanza è a pagamento (circa 0,005 dollari all'ora) per tutto il tempo in cui l'istanza è accesa.


Per potersi collegare ovviamente bisogna ricordarsi di aprire la porta SSH 22 nel security group dell'istanza, i comandi possibili sono:
- permettere accesso SSH solo dall'IP pubblico del proprio computer (scelta consigliata)
  ```bash
  $ aws ec2 authorize-security-group-ingress --group-id sg-XXXXXXXXXXXXXXXXX --protocol tcp --port 22 --cidr $(curl -s https://checkip.amazonaws.com)/32
  ```
- permettere accesso SSH da un range di IP pubblici (per esempio la rete di un ufficio)
  ```bash
  $ aws ec2 authorize-security-group-ingress --group-id sg-XXXXXXXXXXXXXXXXX --protocol tcp --port 22 --cidr 203.0.113.0/24
  ```
- permettere accesso SSH da qualsiasi IP (sconsigliato)
  ```bash
  $ aws ec2 authorize-security-group-ingress --group-id sg-XXXXXXXXXXXXXXXXX --protocol tcp --port 22 --cidr 0.0.0.0/0
  ```

da notare che nel security group bisogna indicare gli indirizzi IP pubblici con cui ci si collega a internet e non quelli della rete locale (come `192.168.x.x`); l'apertura a `0.0.0.0/0` espone la porta SSH a tutta la rete internet ed è da evitare, l'indirizzo pubblico del proprio computer si può recuperare con il comando `curl https://checkip.amazonaws.com`.


Una volta aperta la porta è possibile collegarsi all'istanza e configurarla, qui riportati alcuni dei principali comandi (non necessari se i pacchetti sono già stati installati con lo script di avvio):
```bash
$ ssh -i /path/to/your-key-pair.pem admin@your-instance-public-ip
# apt update
# apt upgrade -y
# apt install -y apache2 mariadb-server php
```
da notare che nelle AMI ufficiali di Debian l'utente per il collegamento si chiama `admin`, i comandi successivi vanno eseguiti con i permessi di amministratore sull'istanza remota.


Se lo spazio del disco principale non è sufficiente si può creare un volume EBS aggiuntivo e collegarlo all'istanza: il volume deve essere creato nella stessa zona (availability zone) dell'istanza, che si recupera dalla descrizione dell'istanza stessa:
```bash
$ AZ=$(aws ec2 describe-instances --instance-ids $INSTANCE_ID --query 'Reservations[0].Instances[0].Placement.AvailabilityZone' --output text)
$ VOLUME_ID=$(aws ec2 create-volume --volume-type gp3 --size 20 --availability-zone $AZ --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=debian-prova-dati}]' --query VolumeId --output text)
$ aws ec2 wait volume-available --volume-ids $VOLUME_ID
$ aws ec2 attach-volume --volume-id $VOLUME_ID --instance-id $INSTANCE_ID --device /dev/sdf
```
Il volume collegato è vuoto e va formattato e montato sull'istanza. Nelle istanze di nuova generazione (come i tipi `t3` e `t4g`) i dischi sono di tipo NVMe e il volume collegato come `/dev/sdf` compare con un nome diverso, di solito `/dev/nvme1n1`, che va verificato con il comando `lsblk`. I comandi da eseguire sull'istanza sono:
```bash
$ lsblk
# mkfs.ext4 /dev/nvme1n1
# mkdir /mnt/dati
# blkid /dev/nvme1n1
# echo 'UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx /mnt/dati ext4 defaults,nofail 0 2' >> /etc/fstab
# mount -a
$ df -h /mnt/dati
```
nel file `/etc/fstab` va indicato l'UUID restituito dal comando `blkid` e non il nome del dispositivo, che può cambiare ad ogni avvio; l'opzione `nofail` permette all'istanza di avviarsi anche se il volume è stato scollegato. Maggiori dettagli sul montaggio dei dischi sono disponibili nella sezione [Il mounting](#Il-mounting).


Per controllare lo stato dell'istanza e monitorarne l'utilizzo si possono usare i comandi:
```bash
$ aws ec2 describe-instance-status --instance-ids $INSTANCE_ID
$ aws ec2 wait instance-status-ok --instance-ids $INSTANCE_ID
$ aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization --dimensions Name=InstanceId,Value=$INSTANCE_ID --start-time $(date -u +"%Y-%m-%dT%H:%M:%SZ" --date "1 hour ago") --end-time $(date -u +"%Y-%m-%dT%H:%M:%SZ") --period 300 --statistics Average
```
il primo comando mostra lo stato dei controlli di salute dell'istanza, il secondo attende che tutti i controlli siano superati e il terzo legge la metrica CloudWatch della CPU media dell'ultima ora, a intervalli di 5 minuti.


Quando l'istanza non serve è possibile spegnerla e riaccenderla in seguito con i comandi:
```bash
$ aws ec2 stop-instances --instance-ids $INSTANCE_ID
$ aws ec2 wait instance-stopped --instance-ids $INSTANCE_ID
$ aws ec2 start-instances --instance-ids $INSTANCE_ID
```
un'istanza spenta non ha costi di calcolo, ma i volumi EBS collegati continuano ad essere addebitati; inoltre ad ogni riaccensione l'indirizzo IP pubblico cambia, a meno di usare un indirizzo fisso (Elastic IP) che però è a pagamento anche quando l'istanza è spenta. Prima di eliminare una istanza configurata è possibile salvarne una copia come AMI personalizzata, da usare per creare nuove istanze già pronte:
```bash
$ aws ec2 create-image --instance-id $INSTANCE_ID --name "My-Debian-AMI" --description "AMI personalizzata basata su Debian"
$ aws ec2 terminate-instances --instance-ids $INSTANCE_ID
$ aws ec2 wait instance-terminated --instance-ids $INSTANCE_ID
$ aws ec2 delete-volume --volume-id $VOLUME_ID
```
il comando `create-image` di default riavvia l'istanza per avere una copia coerente del disco, con il parametro `--no-reboot` il riavvio viene evitato ma la copia potrebbe non essere coerente; le AMI personalizzate sono salvate come snapshot dei volumi e hanno un costo, quando non servono più vanno rimosse con i comandi `aws ec2 deregister-image` e `aws ec2 delete-snapshot`. L'eliminazione dell'istanza cancella anche il suo disco principale, mentre i volumi aggiuntivi creati separatamente restano e vanno eliminati con il comando `delete-volume` per non continuare a pagarli.


Script per automatizzare la creazione, l'avvio, lo spegnimento e l'eliminazione di una istanza sono disponibili nella cartella [scripts/aws_dev_server](./Scripts/aws_dev_server/), mentre un esempio di creazione di istanze EC2 e security group con un template CloudFormation è disponibile nel repository [AwsCloudFormationExamples](https://github.com/alnao/AwsCloudFormationExamples/tree/master/Esempio02istanzeEC2).




#### Creazione di un proxy con Ec2
Il protocollo SOCKS5 è un protocollo di rete che permette di instradare pacchetti di dati attraverso un server proxy, in questo modo è possibile mascherare il proprio indirizzo IP e la propria posizione geografica.


Grazie ad AWS è possibile creare un piccolo *server*: i passi da eseguire sono
- creare una piccola Ec2 di tipo `t3.micro` con configurata una chiave PEM per l'accesso e con public IP
- configurare il security group per permettere il protocollo ssh dal IP del proprio pc
- collegarsi alla Ec2 con il comando
  ```bash
	ssh -i $PEM_PATH -D 7070 -N -f ec2-user@$PUBLIC_IP
  ```
  - il parametro `-D 7070` apre una porta locale (la 7070) che funge da tunnel verso il server
  - il parametro `-N` dice a SSH di non eseguire comandi remoti (serve solo per il tunnel)
  - il parametro `-f` esegue il processo in background così da non bloccare la shell di esecuzione
	
Nei browser bisogna configurare il salto tramite la configurazione nelle `impostazioni di rete` impostando il proxy url `127.0.0.1` con la porta `7070` (la stessa indicata nel parametro `-D` del comando ssh) e il protocollo `SOCKS v5`. In alcuni browser è presente anche una opzione avanzata molto consigliata: "Inviare le query DNS tramite SOCKS v5", in questo modo anche le ricerche dei siti vengono eseguite tramite il proxy. Alcuni browser prevedono anche delle estensioni come "FoxyProxy Standard" per firefox.


Script per creazione e gestione di istanze AWS-EC2 utili a questo scopo sono disponibili nella cartella [scripts/aws_dev_server](./Scripts/aws_dev_server/).

- nota: nel comando ssh l'utente da indicare dipende dal sistema operativo dell'istanza: `ec2-user` per le istanze Amazon Linux (come quelle create dagli script indicati), `admin` per le istanze Debian e `ubuntu` per le istanze Ubuntu.
- nota: nella cartella [scripts/aws_proxy_lightsail](./Scripts/aws_proxy_lightsail/) è disponibile uno script alternativo che crea su richiesta un piccolo server Debian con il servizio AWS Lightsail e collega il computer con un tunnel VPN WireGuard (al posto del proxy SOCKS), insieme alla guida [CloudflareWARP.md](./Scripts/aws_proxy_lightsail/CloudflareWARP.md); mentre nelle cartelle [scripts/paperclip_aws](./Scripts/paperclip_aws/) e [scripts/paperclip_docker](./Scripts/paperclip_docker/) sono disponibili gli script per eseguire Paperclip AI su una istanza EC2 oppure in locale con Docker.




#### Montare un bucket S3 con Mountpoint
**Mountpoint for Amazon S3** è un client open source sviluppato da AWS (basato su FUSE, il sistema che permette di creare file system senza essere amministratori) che permette di montare un bucket S3 come se fosse una cartella del computer: i file del bucket diventano accessibili con i normali comandi (`ls`, `cat`, `cp`) e da qualsiasi applicazione, senza dover usare la CLI. È pensato per leggere file anche molto grandi e per scrivere file nuovi, ma non è un file system completo: non permette di modificare un file a metà, di rinominare file e cartelle, di cambiare i permessi o di creare link simbolici; per questi casi conviene usare i comandi `aws s3` della CLI oppure strumenti come rclone.


AWS distribuisce un pacchetto `.deb` ufficiale e firmato. Le dipendenze richieste (`fuse` e `libfuse2`) in Debian 13 sono già soddisfatte dai pacchetti `fuse3` e `libfuse2t64`. I comandi per scaricare il pacchetto, verificarne la firma e installarlo sono:
```bash
$ wget https://s3.amazonaws.com/mountpoint-s3-release/latest/x86_64/mount-s3.deb
$ wget https://s3.amazonaws.com/mountpoint-s3-release/latest/x86_64/mount-s3.deb.asc
$ wget https://s3.amazonaws.com/mountpoint-s3-release/public_keys/KEYS
$ gpg --import KEYS
$ gpg --verify mount-s3.deb.asc mount-s3.deb
# apt install ./mount-s3.deb
$ mount-s3 --version
```
La verifica deve rispondere `Good signature from "Mountpoint for Amazon S3"` con l'impronta `8AEF E705 EBE3 29C0 948C 75A6 6F1C 3B3A EF4B 030B`; per i computer ARM basta sostituire `x86_64` con `arm64` negli indirizzi.


Mountpoint usa le stesse credenziali della AWS-CLI (il file `~/.aws/credentials`, i profili SSO oppure le variabili d'ambiente) e non richiede i permessi di amministratore: il bucket si monta come utente normale in una cartella della propria home. È importante indicare la region in cui si trova il bucket, che si può recuperare con la CLI:
```bash
$ aws s3api get-bucket-location --bucket nome-bucket
$ mkdir -p ~/s3/nome-bucket
$ mount-s3 nome-bucket ~/s3/nome-bucket --region eu-central-1 --read-only
$ ls -la ~/s3/nome-bucket
$ df -h ~/s3/nome-bucket
$ umount ~/s3/nome-bucket
```
il comando `df` mostra una dimensione di 8.0E (exabyte) perché lo spazio di un bucket S3 non ha limiti, mentre le "cartelle" mostrate sono i prefissi delle chiavi degli oggetti del bucket. I principali parametri del comando `mount-s3` sono:
- `--read-only` monta il bucket in sola lettura, scelta consigliata per le prove e per i bucket usati da altri servizi (per esempio quelli di CloudFormation); senza questo parametro è possibile leggere i file e crearne di nuovi, ma non cancellarli né sovrascriverli
- `--allow-delete` permette di cancellare i file con il comando `rm`
- `--allow-overwrite` permette di sovrascrivere un file esistente riscrivendolo completamente da capo
- `--prefix cartella/` monta solo una sottocartella del bucket, il prefisso deve terminare con il carattere `/`
- `--profile nomeProfilo` usa un profilo specifico della CLI al posto di quello di default
- `--cache /percorso/cartella` e `--max-cache-size 1024` salvano in una cache locale (dimensione in MiB) i file letti, utile per rileggere più volte gli stessi file risparmiando tempo e richieste ad S3
- `--uid`, `--gid`, `--file-mode` e `--dir-mode` impostano proprietario e permessi mostrati per file e cartelle, mentre `--allow-other` permette l'accesso anche agli altri utenti del sistema (richiede la riga `user_allow_other` nel file `/etc/fuse.conf`)
- `-f` oppure `--foreground` esegue il comando in primo piano mostrando i messaggi nel terminale, utile per capire eventuali errori

Bisogna ricordare che ogni lettura e ogni elenco di una cartella genera delle richieste al servizio S3, che vengono addebitate: conviene quindi evitare che programmi che scansionano tutto il disco (come backup o indicizzatori) entrino nella cartella montata. Inoltre gli editor di testo come vim o gedit, quando si apre un file, creano dei file temporanei (come `.nomefile.swp`) e salvano rinominando o riscrivendo i file: modificare direttamente un file nella cartella montata può quindi fallire oppure lasciare file temporanei nel bucket. Il metodo corretto è copiare il file in locale, modificarlo e poi ricopiarlo nella cartella montata con il parametro `--allow-overwrite` attivo.


Per montare il bucket automaticamente ad ogni accesso si può creare un servizio utente di systemd, che non richiede i permessi di amministratore, creando il file `~/.config/systemd/user/mount-s3-nome-bucket.service` con il contenuto:
```ini
[Unit]
Description=Mountpoint S3 nome-bucket

[Service]
Type=forking
ExecStartPre=/usr/bin/mkdir -p %h/s3/nome-bucket
ExecStart=/usr/bin/mount-s3 nome-bucket %h/s3/nome-bucket --region eu-central-1 --read-only
ExecStop=/usr/bin/fusermount3 -u %h/s3/nome-bucket
Restart=on-failure
RestartSec=30

[Install]
WantedBy=default.target
```
il tipo `forking` serve perché il comando `mount-s3` dopo il montaggio si sposta in background, `%h` indica la home dell'utente e il riavvio automatico copre il caso in cui la rete non sia ancora disponibile al momento dell'accesso. Il servizio si attiva e si controlla con i comandi:
```bash
$ systemctl --user daemon-reload
$ systemctl --user enable --now mount-s3-nome-bucket.service
$ systemctl --user status mount-s3-nome-bucket.service
$ journalctl --user -u mount-s3-nome-bucket.service
```
- nota: se si usa un profilo SSO le credenziali scadono dopo alcune ore e da quel momento le letture dalla cartella montata falliscono; bisogna rifare il login con `aws sso login` e, se l'errore rimane, smontare e rimontare il bucket (oppure riavviare il servizio con `systemctl --user restart`).
- nota: la [documentazione ufficiale](https://github.com/awslabs/mountpoint-s3) riporta l'elenco completo delle operazioni supportate e la configurazione alternativa tramite il file `/etc/fstab`.



### Azure
**Azure** è la piattaforma cloud di Microsoft che offre servizi di computing, storage, networking e intelligenza artificiale, permettendo di distribuire e gestire applicazioni e infrastrutture su scala globale attraverso datacenter distribuiti worldwide.L'integrazione con Debian si realizza tramite Azure CLI (installabile via apt), Azure PowerShell e SDK specifici per vari linguaggi di programmazione.
Per installare la Azure-CLI in Debian è disponibile uno script automatico messo a disposizione dalla [guida ufficiale](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-linux?view=azure-cli-latest), tuttavia questo usa il comando `sudo`, se non disponibile è possibile procedere manualmente con tutti i passi per l'installazione configurando il repository specifico:
```
# apt-get update
# apt-get install apt-transport-https ca-certificates curl gnupg lsb-release
# mkdir -p /etc/apt/keyrings
# curl -sLS https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor | tee /etc/apt/keyrings/microsoft.gpg > /dev/null
# chmod go+r /etc/apt/keyrings/microsoft.gpg
# AZ_DIST=$(lsb_release -cs)
# echo $AZ_DIST
# echo "Types: deb
URIs: https://packages.microsoft.com/repos/azure-cli/
Suites: ${AZ_DIST}
Components: main
Architectures: $(dpkg --print-architecture)
Signed-by: /etc/apt/keyrings/microsoft.gpg" | tee /etc/apt/sources.list.d/azure-cli.sources
# cat  /etc/apt/sources.list.d/azure-cli.sources
	verificare che non ci siano spazi, con il copia incolla è possibile
# apt-get update
# apt-get install azure-cli
```
Dopo l'installazione è possibile verificare il corretto funzionamento della cli ed è possibile effettuare la login con i comandi
```
$ az --version
$ az login
```
questo aprirà la videata di login in un browser. Dalla login sarà possibile eseguire comandi della AZ-CLI come
```
$ az vm list --output table
$ az storage account list --query "[].{Name:name, Location:location, Kind:kind}" --output table
```


### Terraform
Terraform è uno strumento gratuito per l'automazione della creazione, gestione e aggiornamento di infrastrutture cloud tramite codice dichiarativo (nato come progetto open source, dal 2023 è distribuito da HashiCorp con la licenza BSL - Business Source License, che ne permette l'uso gratuito ma pone alcune limitazioni all'uso commerciale in prodotti concorrenti): è possibile definire risorse cloud, server, reti e servizi in file di configurazione leggibili e versionabili. Questo approccio, chiamato Infrastructure as Code (IaC), permette di automatizzare la creazione, modifica e distruzione delle risorse in modo sicuro e ripetibile. Terraform supporta numerosi provider, tra cui AWS, Azure, Google Cloud e molti altri, rendendolo estremamente versatile. 


L’installazione su Debian è semplice e richiede pochi passaggi configurando un repository specifico:
```
# apt update
# apt install -y gnupg software-properties-common curl
# curl -fsSL https://apt.releases.hashicorp.com/gpg | gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
# echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | tee /etc/apt/sources.list.d/hashicorp.list
# apt update
# apt install terraform
$ terraform -v
```
Grazie a questo comando sarà possibile scrivere un file di configurazione con estensione .tf e, con i comandi terraform init e terraform apply, si può avviare la gestione automatizzata dell’infrastruttura. 


Terraform si integra perfettamente con AWS grazie al provider AWS ufficiale che supporta centinaia di servizi, dalle istanze EC2 ai database RDS, dai bucket S3 alle funzioni Lambda. L'utilizzo di Terraform con AWS permette di gestire l'intera infrastruttura cloud attraverso file di configurazione dichiarativi, garantendo consistenza, versionamento e possibilità di replicare ambienti identici con il semplice comando:


```bash
$ terraform apply
```


### Cloudflare WARP
Cloudflare WARP è un servizio gratuito che cifra tutto il traffico Internet del tuo dispositivo sfruttando la velocità del protocollo WireGuard. A differenza delle VPN tradizionali orientate all'anonimato e al geo-spoofing, WARP reindirizza i dati attraverso la rete globale di Cloudflare per ottimizzare la latenza e proteggere la navigazione sulle reti non sicure. È la soluzione ideale se cerchi privacy immediata e una connessione stabile senza sacrificare la velocità di banda.

Per installare e configurare il client ufficiale Cloudflare WARP su Debian 13 (Trixie), esegui i seguenti passaggi da terminale:
```bash
# Installa le dipendenze necessarie
# apt update && apt install -y curl gnupg lsb-release

# Aggiungi la chiave GPG di Cloudflare
# curl -fsSL https://pkg.cloudflareclient.com/pubkey.gpg | gpg --yes --dearmor -o /usr/share/keyrings/cloudflare-warp-archive-keyring.gpg
# . /etc/os-release

# Aggiungi il repository: il nome della versione (trixie) viene letto da /etc/os-release, se il repository non supporta ancora la versione sostituire $VERSION_CODENAME con bookworm
# echo "deb [signed-by=/usr/share/keyrings/cloudflare-warp-archive-keyring.gpg] https://pkg.cloudflareclient.com/ $VERSION_CODENAME main" | tee /etc/apt/sources.list.d/cloudflare-client.list
# apt update && apt install cloudflare-warp

```
Una volta completata l'installazione, registra il dispositivo e avvia la connessione:
```bash
# Registra il client (operazione da eseguire solo la prima volta)
$ warp-cli registration new
# Connetti il dispositivo alla rete WARP
$ warp-cli connect
$ warp-cli status
```



## Android

Esistono molti metodi per eseguire la cattura di un sistema esterno Android, è possibile persino prendere il controllo, il sistema più famoso è **scrcpy** che permette di catturare il display di un altro dispositivo. Il programma è disponibile nei repository ufficiali di Debian e si può installare con il comando `apt install scrcpy`, anche se la versione presente nei repository potrebbe non essere la più recente. Si può installare anche tramite il sistema snap con il comando:
```bash
$ snap install scrcpy
```
Oppure installare il pacchetto direttamente da GitHub:
```
# apt install ffmpeg libsdl2-2.0-0 adb wget gcc git pkg-config meson ninja-build libsdl2-dev libavcodec-dev libavdevice-dev libavformat-dev libavutil-dev libswresample-dev libusb-1.0-0 libusb-1.0-0-dev
# git clone https://github.com/Genymobile/scrcpy
# cd scrcpy
# ./install_release.sh
$ scrcpy --version
$ adb devices
```
Se il dispositivo è correttamente collegato e configurato l'ultimo comando visualizza il dispositivo disponibile, per avviare il sistema di condivisione basta lanciare il programma o il comando
```bash
$ scrcpy
```
Prima di eseguire questo processo bisogna ricordarsi che è necessario attivare la modalità *developer* sul sistema android cliccando sette volte sul "build number" nelle impostazioni del dispositivo ("about device" in alcune versione) e successivamente bisogna attivare anche l'opzione "USB debugging", senza questa configurazione il programma adb non visualizza il dispositivo e non è possibile condividere le videate dei dispositivi.


Tramite il programma è possibile condividere la camera, registrare video/audio e altre operazioni, si riportano alcuni esempi:
```bash
$ scrcpy --video-source=camera
$ scrcpy --audio-source=mic # or --audio-source=output
$ scrcpy --video-source=camera --no-audio # audio isn't forwarded
$ scrcpy --record=file.mp4
$ scrcpy --no-audio --record=file.mp4 # to only record the video
$ scrcpy --no-video --audio-codec=raw --record=file.wav # to only record the audio
$ scrcpy --new-display=1920x1080 --start-app=org.videolan.vlc
```
Si rimanda alla documentazione ufficiale per i dettagli di tutti i comandi e i dettagli.


## Blockchain

⚠️🔶 $\textcolor{orange}{\textsf{Nota importante}}$: Non condividere mai chiavi private, seed phrase o file di wallet con nessuno (né online né offline), non copiarli in chat o screenshot e non fare operazioni “a caso”, perché basta un errore o una fuga di credenziali per perdere definitivamente l’accesso ai fondi e quindi soldi reali. 🔶⚠️


**MetaMask** è un wallet non-custodial per blockchain EVM (es. Ethereum) disponibile come estensione browser e app mobile, usato per gestire account, chiavi e firme delle transazioni.  È spesso la “porta di ingresso” per interagire con dApp e smart contract, perché inietta un provider Web3 nel browser e consente di autorizzare operazioni con conferma esplicita dell’utente. In sviluppo si usa anche per collegarsi a reti locali (Hardhat/Ganache) o testnet, importando account di test e verificando comportamenti di firma e invio transazioni. Per installarlo e configurarlo è consigliato usare il plugin di Chrome.


**Hardhat** è un framework di sviluppo per smart contract Solidity basato su Node.js, pensato per compilare, testare, fare debug e deploy in modo ripetibile. Include (o integra facilmente) una rete locale di sviluppo e strumenti di introspezione, consentendo test automatizzati e simulazioni di scenari complessi prima del deploy su testnet/mainnet. È molto usato in progetti moderni perché si integra bene con TypeScript, ethers.js e plugin per coverage, gas reporting e deploy scripts. Per creare un nuovo progetto basta lanciare i comandi:
```bash
$ mkdir progetto-hardhat && cd progetto-hardhat
$ npm init -y
$ npm install --save-dev hardhat
$ npx hardhat --init
```


**Foundry** è un insieme di strumenti per lo sviluppo di smart contract scritto in Rust, molto veloce, nel quale anche i test vengono scritti in linguaggio Solidity; comprende i comandi `forge` (compilazione, test e deploy), `cast` (interazione con la blockchain da riga di comando) e `anvil` (una blockchain locale per sviluppo e test che sostituisce Ganache). Per l'installazione e la creazione di un nuovo progetto basta lanciare i comandi:
```bash
$ curl -L https://foundry.paradigm.xyz | bash
$ foundryup
$ forge init progetto-foundry
$ cd progetto-foundry
$ forge test
```


⚠️🔶 $\textcolor{orange}{\textsf{Nota importante}}$: i progetti Truffle e Ganache descritti di seguito sono stati dismessi da Consensys nel 2023 e non ricevono più aggiornamenti, rimangono in questo documento per storia ma per i nuovi progetti è consigliato usare Hardhat o Foundry 🔶⚠️

**Truffle** è una suite “storica” per lo sviluppo di smart contract che fornisce scaffolding di progetto, compilazione, migrazioni (deployment) e test. Organizza i deploy tramite script di **migrations** e gestisce l’ABI/artefatti per interazioni client, rendendo semplice portare un contratto da locale a testnet.  È spesso usato insieme a Ganache e richiede configurazioni di rete e account nel file di progetto, tipicamente `truffle-config.js`. Per l'installazione basta lanciare i comandi:
```bash
npm install -g truffle
truffle init
```


**Ganache** è una blockchain locale (EVM) per sviluppo e test: crea un ambiente isolato con account pre-caricati e fondi “finti” per provare deploy e transazioni senza costi reali. Consente di ispezionare blocchi, transazioni, log degli eventi e stato degli account in modo immediato, rendendo più semplice il debugging di smart contract e dApp. Si usa spesso come rete RPC locale per Truffle (e talvolta per MetaMask) quando vuoi un ambiente prevedibile e riproducibile.


**Electrum** è un wallet Bitcoin leggero (SPV) che permette di gestire BTC senza dover scaricare l’intera blockchain, basandosi su server Electrum per sincronizzazione e query. Nel contesto Debian è utile come componente “operativo” per Bitcoin (gestione fondi e transazioni), distinto dagli strumenti EVM per smart contract (Hardhat/Truffle/Ganache). Per l'installazione si può seguire la [guida ufficiale](https://electrum.org/#download), infatti basta lanciare i comandi:
```
# apt-get install python3-pyqt6 libsecp256k1-dev python3-cryptography
$ wget https://download.electrum.org/4.6.2/Electrum-4.6.2.tar.gz
$ wget https://download.electrum.org/4.6.2/Electrum-4.6.2.tar.gz.asc
$ wget https://raw.githubusercontent.com/spesmilo/electrum/master/pubkeys/ThomasV.asc
$ gpg --import ThomasV.asc
$ gpg --verify Electrum-4.6.2.tar.gz.asc
$ tar -xvf Electrum-4.6.2.tar.gz
$ python3 Electrum-4.6.2/run_electrum
```
il comando `gpg --verify` controlla che il pacchetto scaricato sia stato firmato dallo sviluppatore, la cui chiave pubblica viene importata con il comando precedente: se la verifica non risulta corretta ("Good signature") il pacchetto non va usato. Il programma va avviato come utente normale e non come root, i wallet vengono salvati nella cartella `~/.electrum` dell'utente. Il numero di versione indicato nei comandi (`4.6.2`) è fisso, conviene sempre verificare l'ultima versione disponibile nella pagina di download del sito ufficiale.


Il **Web3** è l’idea di un web in cui l’utente non si limita a consumare servizi centralizzati, ma può possedere asset digitali (token/NFT), interagire con applicazioni decentralizzate (dApp) e validare operazioni tramite crittografia e smart contract, riducendo (in parte) la dipendenza da intermediari. In ambiente Web3 si usa JavaScript principalmente per:
- connettersi a un endpoint **RPC** (locale o remoto),  
- leggere stato e eventi da smart contract (**read**),  
- inviare transazioni firmate (**write**) tramite un wallet/provider.
Come prerequisto c'è l'uso di `npm` e `node` e l'installazione delle librerie con il comando `npm install web3 ethers`.


Uno script di esempio di utilizzo con `geth` per leggere alcune informazioni:
```javascript
const fs = require('fs');
const { Web3 } = require('web3');

async function main() {
  const keyfile = fs.readFileSync('/home/utente/mychain/keystore/UTC--<nome-nel-keystore>').toString();
  const password = '<la-tua-password>';
  const web3 = new Web3();
  // decrypt è asincrono: bisogna attendere il risultato con await
  const account = await web3.eth.accounts.decrypt(JSON.parse(keyfile), password);
  console.log('Address:', account.address);
  // la chiave privata è in account.privateKey: non stamparla mai a video e non salvarla nei log
}

main().catch(console.error);
// per lanciare questo script si esegue il comando: "node web3.js"
```


## Intelligenza artificiale
L'intelligenza artificiale è il tema più scottante e presente in questi anni, in Debian 13 sono molte le possibili integrazioni con strumenti di IA: la più semplice è usare librerie come PyTorch o TensorFlow e strumenti di inferenza leggeri (ONNX Runtime). Un'altra integrazione è quella di usare Docker con immagini specifiche, si trovano esempi pratici nella sezione AI del repository [PythonExamples](https://github.com/alnao/PythonExamples/tree/master/AI).


### LibreTranslate
**LibreTranslate** è un servizio di traduzione automatica open source e self-hosted che permette di effettuare traduzioni tra diverse lingue senza dipendere da API commerciali esterne. Il software si basa su modelli di traduzione neurale e può essere facilmente distribuito su Debian 13 tramite Docker o installazione diretta via pip, garantendo completa autonomia e privacy dei dati tradotti. La configurazione consente di limitare i modelli linguistici caricati alle sole lingue necessarie, ottimizzando così l'utilizzo delle risorse di sistema.
- Opzione 1: Installa LibreTranslate con pip in un ambiente virtuale (in Debian 13 il comando pip non può installare librerie direttamente nel sistema) e poi eseguilo:
  ```
  $ python3 -m venv ~/libretranslate-venv
  $ source ~/libretranslate-venv/bin/activate
  (libretranslate-venv) $ pip install libretranslate
  (libretranslate-venv) $ libretranslate --host 0.0.0.0 --port 5000
  ```
- Opzione 2: Usando Docker (consigliato)
  ```bash
  $ docker run -ti --rm -p 5000:5000 libretranslate/libretranslate
  ```
- Opzione 3: Installazione da sorgente GitHub per avere l'ultima versione:
  ```bash
  $ git clone https://github.com/LibreTranslate/LibreTranslate.git
  $ cd LibreTranslate
  $ python3 -m venv venv
  $ source venv/bin/activate
  (venv) $ pip install -e .
  (venv) $ libretranslate --host 0.0.0.0 --port 5000
  ```
Note importanti: Al primo avvio, LibreTranslate scaricherà i modelli di traduzione necessari (può richiedere diversi GB e tempo) Se vuoi solo italiano-inglese, puoi specificare solo quelle lingue per risparmiare spazio: `--load-only en,it`, per esempio con il comando:
```bash 
$ docker run -ti --rm -p 5001:5000 libretranslate/libretranslate --load-only en,it
```
Il servizio sarà disponibile su http://localhost:5001 (dato che è mappato la porta 5001 sulla tua macchina alla porta 5000 del container). Per una installazione persistente con volume:
```bash
docker run -ti --rm -p 5001:5000 -v libretranslate-data:/home/libretranslate/.local libretranslate/libretranslate --load-only en,it
```


### Llama e Ollama

Uno degli strumenti più usati al mondo è **llama**, si tratta di un gruppo di modelli di LLM scaricabili e usabili, per maggiori informazioni si rimanda alla [documentazione ufficiale](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct). Oltre ai modelli Llama di Meta sono disponibili molti altri modelli liberamente scaricabili, come Gemma di Google, Qwen di Alibaba, Mistral, Phi di Microsoft e DeepSeek. I vari modelli sono scaricabili in formato `gguf` dal sito [Hugging Face](https://huggingface.co/) e possono essere integrati con script python oppure eseguiti con il server **llama.cpp**, installabile con i comandi
```bash
# apt install build-essential cmake git
$ git clone https://github.com/ggml-org/llama.cpp.git
$ cd llama.cpp
$ cmake -B build
$ cmake --build build --config Release
$ ./build/bin/llama-server -m /mnt/path/qwen2.5-coder-7b-instruct-q4_k_m.gguf --port 8090
```
da notare che bisogna precedentemente scaricare il pacchetto gguf del modello, in questo caso si usa il modello `qwen2.5-coder` pensato proprio per lo sviluppo di codice (in precedenza veniva usato il modello `codellama`, ormai superato). Il server llama.cpp funziona anche senza scheda video, usando solo il processore, e può scaricare direttamente i modelli da Hugging Face con il parametro `-hf`, per esempio `./build/bin/llama-server -hf ggml-org/gemma-3-1b-it-GGUF --port 8090`. Una volta eseguito il server, è possibile interagirci con un browser all'indirizzo `http://localhost:8090` oppure via API con il comando curl:
```bash 
$ curl -X POST http://127.0.0.1:8090/v1/completions -H "Content-Type: application/json" -d '{"model": "llama","prompt": "Write to me a aws lambda function to save a record into dynamo table" ,"max_tokens": 100  }'
```
Il sistema **ollama** è uno specifico server evoluto per llama facilmente installabile con il comando
```bash
$ curl -fsSL https://ollama.com/install.sh | sh
```
il vantaggio di usare ollama è che scarica in autonomia i pacchetti gguf (o altri formati), infatti basta lanciare i comandi
```bash
$ ollama pull llama3.3
$ ollama list
$ ollama run llama3.3
$ ollama rm llama3.3
```
per scaricare, avviare in una chat da riga di comando e gestire un modello specifico, bisogna però prestare attenzione perché questi modelli possono essere molto grandi e richiedere molte risorse (il modello llama 3.3 richiede 40Gb di spazio disponibile e più di 30Gb di memoria RAM libera). Per un uso domestico di laboratorio è consigliato l'uso di modelli più piccoli e recenti, l'elenco completo e aggiornato è disponibile nel sito [ollama.com/library](https://ollama.com/library):
- modelli di medie dimensioni (da 4 a 10 GB, consigliata una scheda video con almeno 8 GB di memoria): `gemma3:12b`, `qwen3:8b`, `llama3.1:8b` e per lo sviluppo di codice `qwen2.5-coder:7b`
- modelli molto leggeri, che funzionano anche senza scheda video su un normale computer con pochi GB di RAM: `gemma3:1b`, `qwen3:1.7b`, `llama3.2:3b` e `phi4-mini`, il più piccolo `qwen3:0.6b` occupa meno di 1 GB ed è adatto anche a computer datati o a un Raspberry Pi

per esempio per provare un modello leggero basta lanciare il comando `ollama run gemma3:1b`. Per usare i modelli con una interfaccia web simile a ChatGPT è possibile installare **Open WebUI**, che si collega automaticamente al server ollama locale e si può avviare con Docker:
```bash
$ docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui ghcr.io/open-webui/open-webui:main
```
l'interfaccia è poi disponibile all'indirizzo `http://localhost:3000`.

⚠️🔶 $\textcolor{orange}{\textsf{Nota importante}}$: Prima di usare un modello, verificare sempre la modalità di utilizzo e la licenza perché alcuni modelli hanno delle limitazioni 🔶⚠️


### GitHub Copilot

**GitHub Copilot** è un assistente di programmazione basato su intelligenza artificiale che suggerisce completamenti di codice, snippet e funzioni contestuali direttamente nell'editor. Integrato con IDE come Visual Studio Code, aiuta a velocizzare lo sviluppo riducendo il lavoro ripetitivo, pur richiedendo revisione umana per garantire correttezza, sicurezza e aderenza alle pratiche del progetto. E' disponibile anche la versione agente/CLI del motore per interagire con la riga di comando o script automatizzati

⚠️🔶 $\textcolor{orange}{\textsf{Nota importante}}$: Il comando copilot in modalità agente può accedere al sistema e leggere/manipolare files all'interno del sistema, prestare sempre attenzione a quello che si fa, consigliato non usare questo sistema se non strettamente necessario  🔶⚠️
    
Le CLI di GitHub e GitHub Copilot sono facilmente installabili con la sequenza di comandi:
```
# apt install gh
$ gh --version
$ gh auth status
    You are not logged into any GitHub hosts. To log in, run: gh auth login
$ gh auth login
$ curl -fsSL https://gh.io/copilot-install | bash
$ copilot -i "genera un file prova.py con dentro un metodo python per generare un numero casuale da 1 a 100"
```
Per tutti i dettagli e i possibili parametri della CLI, si rimanda alla [documentazione ufficiale](https://github.com/features/copilot/cli). 

⚠️🔶 $\textcolor{orange}{\textsf{Nota importante}}$: GitHub Copilot è un servizio a pagamento, bisogna sempre prestare attenzione a quali modelli si usano per evitare costi indesiderati 🔶⚠️


### Assistenti AI da terminale
Oltre a GitHub Copilot esistono diversi assistenti di programmazione basati su intelligenza artificiale che funzionano direttamente nel terminale: si avviano nella cartella di un progetto, leggono i file del codice sorgente e, su richiesta dell'utente, possono modificare i file, eseguire comandi e test, creare commit e spiegare il funzionamento del codice. I principali sono:
- **Claude Code** è l'assistente di Anthropic basato sui modelli Claude, disponibile da terminale e come estensione per Visual Studio Code e altri IDE, installabile con il comando
  ```bash
  $ curl -fsSL https://claude.ai/install.sh | bash
  $ claude
  ```
- **Gemini CLI** è l'assistente open source di Google basato sui modelli Gemini, installabile tramite NPM con il comando
  ```bash
  $ npm install -g @google/gemini-cli
  $ gemini
  ```
- **Codex CLI** è l'assistente open source di OpenAI basato sui modelli GPT, installabile tramite NPM con il comando
  ```bash
  $ npm install -g @openai/codex
  $ codex
  ```

Tutti questi programmi richiedono un account del rispettivo servizio e al primo avvio aprono il browser per effettuare la login; i comandi NPM vanno eseguiti come utente normale, avendo configurato la cartella dei moduli globali come descritto nella sezione Node e NPM. Le procedure di installazione e i comandi cambiano spesso, quindi è sempre consigliato consultare la documentazione ufficiale di ciascun programma.

⚠️🔶 $\textcolor{orange}{\textsf{Nota importante}}$: questi assistenti possono leggere, modificare e cancellare i file e lanciare comandi nel sistema con i permessi dell'utente, quindi è consigliato usarli solo nelle cartelle dei progetti, controllare sempre le modifiche proposte prima di accettarle e non eseguirli mai come root; inoltre sono servizi che possono prevedere un abbonamento a pagamento o un costo in base all'utilizzo 🔶⚠️


# I comandi della shell

Questo articolo vuole essere un riassunto il più possibile completo e chiaro riguardo ai comandi di GNU Linux e le varie possibilità di utilizzo della shell.

La shell bash mette a disposizione una serie di scorciatoie che è possibile usare da riga di comando:

- tasto TAB espande il nome di un file o di un comando
- ```!!``` ri-esegue l'ultimo comando eseguito
- ```!n``` riesegue l'ennesimo comando presente nella storia, dove 'n' e' il numero del comando da rieseguire
- ```!stringa``` riesegue l'ultimo comando che inizia con i caratteri specificati in stringa
- ```!stringa:p``` visualizza l'ultimo comando che inizia con i caratteri specificati in stringa
- ```!?comando?``` ricerca il comando specificato tra punti interrogativi
- ```history``` visualizza l'elenco di tutti i comandi eseguiti
- ```CTRL-R``` ricerca all'indietro nella cronologia dei comandi: si digita una parte del comando e si preme di nuovo CTRL-R per passare al risultato precedente
- ```CTRL-U``` cancella tutta la riga dalla posizione del cursore all'inizio della riga
- ```CTRL-K``` cancella tutta la riga dalla posizione del cursore alla fine della riga
- ```CTRL-W``` cancella una parola dalla posizione del cursore all'inizio della riga
- ```ALT-D``` cancella una parola dalla posizione del cursore alla fine della riga
- ```CTRL-A``` sposta il cursore all'inizio della riga
- ```CTRL-E``` sposta il cursore alla fine della riga
- ```ALT-F``` sposta il cursore alla fine della parola successiva (F sta per forward)
- ```ALT-B``` sposta il cursore all'inizio della parola precedente (B sta per backward)
- ```CTRL-T``` inverte gli ultimi due caratteri a sinistra del cursore (T sta per transpose)
- ```ALT-T``` inverte le ultime due parole a sinistra del cursore
- ```ALT-U``` trasforma in maiuscolo la parola su cui si trova il cursore (U sta per uppercase)
- ```ALT-L``` trasforma in minuscolo la parola su cui si trova il cursore (L sta per lowercase)

## Configurazione del Path e alias

Nei sistemi basati su GNU Linux, tutte le shell hanno un **path** base spesso detto semplicemente path utilizzato per abbreviare i comandi ed evitare all'utente di dover inserire il path base ogni volta che esegue un comando; per esempio il comando cp, utilizzato per copiare files o cartelle, si trova quasi sempre nella cartella ```/bin/``` e, per evitare che l'utente inserisca il path ogni volta, viene impostato nel path base la cartella bin così la shell cerca i comandi inseriti dall'utente anche in quella cartella. In poche parole il path base è l'elenco delle cartelle dove la shell deve cercare un comando inserito dall'utente, questo elenco è modificabile e personalizzabile: un utente può aggiungere e togliere cartelle da questo elenco visto che questo valore è salvato in una variabile d'ambiente chiamata
```
$PATH
```
e il cui contenuto può essere visualizzato con il comando:
```bash
$ echo $PATH
```
e si visualizza l'elenco delle cartelle in sequenza con il separatore due-punti, per esempio:
```
/usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games
```
Se si vuole aggiungere all'elenco una cartella basta lanciare il comando
```bash
$ export PATH=$PATH:/cartella/da/aggiungere
```
ma eseguendo questo comando la modifica sarebbe solo temporanea e vale solo per il terminale in cui è stato lanciato, fino alla sua chiusura, per rendere definitiva la modifica al path base bisogna modificare il file
```
~/.profile
```
aggiungendo lo stesso comando, in questo modo verrà eseguito ad ogni login dell'utente e la modifica sarà disponibile in tutti i terminali e anche nei programmi avviati dal desktop (dopo un nuovo login); in alternativa si può usare il file `~/.bashrc`, che viene eseguito ad ogni apertura di un nuovo terminale bash. Da notare che il file `~/.profile` di Debian aggiunge già automaticamente al path le cartelle `~/bin` e `~/.local/bin`, se presenti, quindi basta creare una di queste cartelle per avere a disposizione i propri script personali.

Gli alias sono dei comandi personalizzati che la shell bash permette di creare a piacimento dell'utente, questo può essere una chiamata ad un comando standard GNU Linux o ad un comando eseguibile (come uno script sh). Un semplice esempio è creare un nuovo alias che elenca in dettaglio i file di una cartella, basta lanciare il comando:
```
alias ll='ls -la'
```
poi nella bash basta lanciare il comando ll per eseguire l'alias che eseguirà il comando indicato. La definizione di alias viene però persa al riavvio del sistema e/o alla log-out dell'utente, per rendere permanente un comando occorre modificare il file:
```
~/.bash_aliases
```
che si trova dentro la cartella home dell'utente (~) e viene letto automaticamente dal file `~/.bashrc` di Debian (in alternativa si possono scrivere gli alias direttamente nel file `~/.bashrc`), quindi capite che ogni utente può avere i propri alias compreso l'utente root, si può aggiungere in questo file una riga per ogni alias, per esempio (se non esistono già) si possono aggiungere queste righe:
```
alias ls='ls --color=auto'
alias ll='ls -la'
alias spazio='df -h'
```
è sconsigliato creare alias che cancellano file (come `rm -fr`), perché basta digitare per errore il nome dell'alias per perdere i dati senza possibilità di recupero.
dopo aver salvato il file, basterà che scriviate sul terminale il nuovo alias affinché venga eseguito il comando, si può utilizzare questa semplice procedura potete crearvi tutti i comandi che vi servono, comprese alias che richiamino script sh oppure programmi eseguibili non standard della shell bash.

## Operazioni su files

Esistono dei comandi specifici per ogni esigenza: se è necessario rinominare un gruppo di file dentro una cartella specifica, per farlo è possibile con un semplice script per la shell Bash per evitare di dover ripetere l'operazione per ogni file, per esempio per modificare l’estensione di tutti i file si può usare:
```
$ for i in *.from; do mv "$i" "$(basename "$i" .from).to"; done
```
oppure lo script:
```
for file in *.from; do
mv "$file" "${file%.from}.to"
done
```
da notare che le variabili vanno sempre racchiuse tra virgolette, altrimenti i comandi non funzionano correttamente con i file il cui nome contiene degli spazi. Un'altra alternativa è il comando **rename** (dall'omonimo pacchetto), che rinomina più file usando le espressioni regolari del linguaggio Perl, per esempio `rename 's/\.from$/.to/' *.from`; con il parametro `-n` il comando mostra solo le modifiche che verrebbero eseguite senza rinominare nulla, molto utile per verificare il risultato prima di procedere.
In alternativa allo script in bash, esiste un comando molto più veloce e sicuro, mmv (Multiple Move) che serve a spostare o copiare file multipli e che possano essere raggruppati con un carattere jolly, questa azione viene effettuata in modo sicuro, ovvero non ci sono cancellazioni di file inaspettate dovute a collisioni dei nomi dei file di destinazione con nomi di file già esistenti, inoltre non ci sono problemi nel caso in cui i nomi dei file contengano spazi. Un esempio di utilizzo è:
```bash
$ mmv 'aaa*bbb?' 'pinco#1pallino#2'
```
e con questo comando vengono rinominati tutti i file contenenti le stringhe "aaa" e "bbb" e terminanti con un carattere e verrà dato il nome "pinco" + ciò che trova l'asterisco + "pallino" + ciò che trova il punto di domanda. Un esempio più semplice:
```bash
$ mmv '*.ps' '#1.eps'
```
per rinominare tutti i file da .ps a .eps, per maggiori informazioni e una guida completa potete vedere il comando man di mmv. Il metodo più semplice rimangono i programmi di gestione file del desktop, che hanno una propria funzionalità di rinomina multipla: basta selezionare più file e scegliere la voce "Rinomina" per eseguire l'operazione con un semplice click, è possibile provare in Nautilus, Dolphin, Konqueror o qualsiasi altro filemanager presente nel sistema Debian.


## Manipolazione video

Per la manipolazione di file video si possono usare diversi comandi, il principale è **ffmpeg** che permette di manipolare file video da riga di comando con una sintassi molto complessa, si rimanda al sito ufficiale per tutti i dettagli e l'elenco di tutte le funzionalità messe a disposizione da questo tool.
Le principali operazioni disponibili sono:
- Ruotare un video (per esempio se ripreso in verticale):
  ```bash		
  $ ffmpeg -i input.mp4 -vf "transpose=1" output.mp4
  ```
  il valore `transpose=1` ruota di 90° in senso orario mentre `transpose=2` in senso antiorario; il filtro `rotate` invece ruota di un angolo qualsiasi ma mantiene le dimensioni originali del video tagliando gli angoli
- Tagliare un video da un punto ad un altro indicando il minutaggio di partenza e di fine taglio:
  ```bash
  $ ffmpeg -i input.mkv -ss 00:00:00 -t 00:02:30 -acodec copy -vcodec copy output.mkv
  ```
- Unire più files in uno unico file, con questo modo i video sorgenti possono avere dimensioni e risoluzioni diverse, convertendo tutto in MP4 poi in TS per poterli unire nonostante le dimensioni diverse:
  ```bash
  $ ffmpeg -i file1.mp4 -c copy -bsf:v h264_mp4toannexb -f mpegts fileInt1.ts
  $ ffmpeg -i file2.mp4 -c copy -bsf:v h264_mp4toannexb -f mpegts fileInt2.ts
  $ ffmpeg -i file3.ogv -vcodec libx264 "file3.mp4"
  $ ffmpeg -i file3.mp4 -c copy -bsf:v h264_mp4toannexb -f mpegts fileInt3.ts
  $ ffmpeg -i "concat:fileInt1.ts|fileInt2.ts|fileInt3.ts" -c copy -bsf:a aac_adtstoasc mergedVideo.mp4
  ```
- Ridurre le dimensioni di video mp4 (per esempio registrati da cellulare), tutti i files di una cartella:
  ```bash
  $ mkdir compressi
  $ for f in *.mp4; do ffmpeg -i "$f" -vcodec libx265 -crf 28 -acodec copy "compressi/${f%.mp4}_small.mp4"; done
  ```
	- aggiungere `-preset faster`: Meno tempo per convertire, file leggermente più grande.
	- aggiungere `-preset slow`: Molto tempo per convertire, compressione massima (file più piccolo)
- Convertire file `mkv` in formato `mp4` mantenendo la qualità originale:
  ```bash
  $ ffmpeg -i File.mkv -c copy File.mp4
  ```
  l'opzione `-c copy` copia le tracce audio e video senza ricodificarle, quindi la conversione è veloce e senza perdita di qualità; se il lettore non supporta i codec contenuti nel file mkv è necessario ricodificare, per esempio con le opzioni `-c:v libx264 -pix_fmt yuv420p -c:a aac`


## Il bootloader GRUB

Durante l'installazione al passo Copia del sistema base e impostazioni finali è stato installato nel proprio sistema il sistema **GRUB**, questo è il componente della piattaforma GNU Linux che avvia il sistema operativo all'accensione del sistema: dopo l'accensione infatti compare con una schermata che permette di avviare il sistema GNU Linux in diverse modalità ed eventualmente sistemi operativi diversi se sono installate diverse versioni del Kernel Linux o altri sistemi operativi, un utente non esperto deve evitare di eseguire modifiche lasciando i valori di default ma un utente più esperto potrà avviare il sistema ottimizzato a seconda delle proprie esigenze.

Questo pacchetto è importante perché permette di installare più sistemi operativi nello stesso sistema e poi scegliere quale avviare al momento dell'accensione (chiamato appunto boot del sistema oppure bootloader), in tutti gli altri sistemi operativi (come MS Windows e macOS) questo componente non è presente per questo un utente non abituato a GRUB non riesce a capirne l'utilità, è persino possibile installare più versioni di Debian o diverse distribuzioni nel sistema e poi gestirne l'avvio di sistemi operativi con GRUB. Per gli utenti Debian di oggi, GRUB viene installato durante la fase di installazione del sistema base e viene auto-configurato quindi l'utente non deve inserire nessuna configurazione: l'auto-configurazione rileva la presenza di altri sistemi operativi e li inserisce nell'elenco di quelli che GRUB può avviare, ovviamente se il sistema operativo è stato installato dopo l'installazione di GRUB bisogna rilanciarne la configurazione.

Il menù di avvio viene regolato dal file
```
/boot/grub/grub.cfg
```
ma non bisogna MAI modificarlo a mano visto che ci sono una serie di comandi che permettono di modificare le configurazioni, come per esempio lo sfondo e il carattere usato infatti di default viene usato uno sfondo semplice e un tema base. Per maggiori dettagli sulla configurazione del bootloader vi rimando al sito ufficiale oppure ad una guida italiana. Il problema principale di GRUB è che, se si cambiano i componenti del sistema come gli hard disk, può succedere che rimanga disallineato rispetto all'effettiva architettura del sistema, per ripristinare il bootloader bisogna seguire una guida molto chiara dove sono spiegati tutti i passi per il ripristino e la riattivazione, in particolare il comando
```
# grub-install --boot-directory=/mnt/boot /dev/sdX
```
ripristina GRUB2 nel sistema montato nella cartella `/mnt`, ovviamente i parametri mnt e sdX devono essere modificati con la configurazione del sistema. Questo comando vale per i sistemi con BIOS legacy: nei sistemi UEFI, oggi i più diffusi, la procedura consigliata è avviare una live, montare le partizioni del sistema in `/mnt` (compresa la partizione EFI in `/mnt/boot/efi`), entrare nel sistema con il comando `chroot` ed eseguire `grub-install` seguito da `update-grub`.


Se è necessario aggiungere un sistema operativo non presente su GRUB è possibile lanciare il comando
```
# update-grub
```
Tuttavia alcuni sistemi operativi recenti sono bloccati di default, se non presenti bisogna modificare il file di configurazione:
```
/etc/default/grub
```
aggiungendo, o decommentando la riga:
```
GRUB_DISABLE_OS_PROBER=false
```
Se questa configurazione non è attiva (quindi impostata su "true" o assente), GRUB non rileverà automaticamente gli altri sistemi operativi installati sul computer.


## Gestione del cestino

La gestione del **cestino** viene gestita dai vari Desktop (GNOME, KDE o XFCE), e come per altri sistemi, anche in Debian il cestino in realtà è una semplice cartella particolare dove vengono parcheggiati temporaneamente i file in attesa di una cancellazione definitiva, in realtà il Kernel di GNU Linux non gestisce nativamente il cestino, infatti se un utente usa i comandi:
```bash
$ rm
$ rmdir
```
la cancellazione di file o delle cartelle è definitiva e il file non viene spostato in nessun cestino temporaneo quindi bisogna sempre prestare attenzione quando si usano questi comandi. Bisogna sempre tenere conto che il cestino dei Desktop può lasciare della sporcizia nei sistemi, cioè il cestino potrebbe non essere svuotato oppure capita che alcuni desktop non eseguano la cancellazione definitiva ma postano i file in un altra cartella nascosta nonostante il lancio della funzione di svuota il cestino, questa sporcizia può essere lasciata in una cartella specifica che potete trovare al path:
```
/home/nomeutente/.local/share/Trash/files/
```
che dovrebbe essere controllata e svuotata periodicamente con il comando
```bash
$ rm -rf ~/.local/share/Trash/files/*
```
per esempio è possibile inserire questo comandi nello script rc.local per svuotare il cestino (in maniera definitiva) ad ogni avvio del sistema. Se avete dei dischi montati con il comando mount, i vari desktop manager e i programmi di gestione dei file come Dolphin creano delle directory Trash (cestino) all'interno dei volumi montati, per esempio
```
/mnt/Dati/.Trash-1000/files
```
e anche in questo caso basta pulire queste cartelle a mano oppure semplicemente svuotare il cestino dal desktop.


## Il comando Sudo

Il comando **sudo** consente agli utenti senza privilegi di amministratore, di eseguire i comandi come super-utente senza dover effettuare la login come super-utente e senza conoscere la password dell'utente amministratore, in alcune distribuzioni derivate da Debian come Knoppix o Ubuntu questo comando è impostato di default perché non viene usato l'utente root. In Debian il comando sudo viene configurato automaticamente durante l'installazione solo se non viene impostata la password dell'utente root, altrimenti per averlo a disposizione basta installare il pacchetto sudo e aggiungere l'utente al gruppo `sudo`, con i comandi:
```
# apt-get install sudo
# usermod -aG sudo nomeutente
```
dove ovviamente nomeutente è l'username dell'utente da abilitare, il nuovo gruppo diventa attivo dal login successivo. In alternativa è possibile modificare direttamente la configurazione con il comando
```
# visudo
```
e inserire alla fine del file la riga
```
nomeutente ALL=(ALL:ALL) ALL
```
questo comando va a scrivere un file sudoers che contiene le impostazioni del comando. Ogni volta che viene lanciato il comando sudo viene chiesta una password, che non è la password dell'utente root, ma è la password dell'utente. In questo documento il comando sudo non viene usato: i comandi da eseguire come amministratore sono indicati con il simbolo `#` e possono essere lanciati sia dall'utente root sia con sudo.

Un esempio classico di uso di sudo è la modifica veloce di un file di sistema come il file fstab: il metodo consigliato è il comando `sudoedit`, che apre una copia del file con l'editor dell'utente e la salva con i permessi di amministratore, funzionando anche con Wayland dove gli editor grafici avviati come root spesso non partono:
```
$ sudoedit /etc/fstab
```
Se invece uno script deve eseguire un comando da amministratore senza chiedere la password, non bisogna mai scrivere la password nello script (per esempio con il comando `echo password | sudo -S`), perché resterebbe in chiaro nel file e nella cronologia della shell: la soluzione corretta è autorizzare solo quel comando specifico, creando un file con il comando
```
# visudo -f /etc/sudoers.d/nomeutente
```
contenente la riga
```
nomeutente ALL=(root) NOPASSWD: /usr/bin/apt-get update
```
in questo modo lo script potrà eseguire `sudo apt-get update` senza chiedere la password, ma per tutti gli altri comandi la password verrà comunque richiesta. Se la installazione del sistema Debian viene avviata dalla versione live, il comando sudo viene installato di default e non viene impostata la password dell'utenza root, per impostarla basta lanciare il comando:
```bash
$ sudo passwd root
```
il comando chiede di inserire due volte la nuova password (che non può essere passata come parametro),
questo perché in quasi tutte le live il comando sudo viene usato al posto dell'utenza root e questo viene ereditato nelle installazioni che vengono avviate da sistemi live.


## Comandi per il controllo del sistema

Esistono dei comandi specifici e dedicati al controllo di parti specifiche del sistema, questo articolo vuole essere un riassunto incompleto di questa categoria di comandi per Gnu Linux. Da ricordare che quasi tutte questi sistemi possono essere sostituiti da WebMin, pannello di controllo completo e facile da usare molto più semplice di tanti programmi divisi che possono risultare complessi da imparare ed usare.

Esistono molti programmi per la gestione dell'intero sistema e che permettono di monitorare le risorse e lo stato del proprio sistema, soprattutto se state usando Debian come server: nella shell potete usare il programma top, utilissimo programma che permette di monitorare tutti processi attivi sul sistema, l'elenco delle funzionalità viene elencata semplicemente premendo il tasto "h". Se utilizzate un desktop, potete provare a configurare i vari widget di controllo sulla barra delle applicazioni e potete provare il programma Monitor di sistema che trovate sul menù Sistema, tramite questo programma potete monitorare memoria e processore, avete anche la possibilità di vedere ed eventualmente uccidere i vari processi e programmi in esecuzione nel vostro sistema. Un programma storico è **phpSysInfo**, per funzionare necessita il demone web Apache e dopo aver installato l'omonimo pacchetto, basta accedere all'indirizzo:
```
http://localhost/phpsysinfo/
```
tramite queste viste di tipo web, il programma permette di recuperare tutte le informazioni utili sul vostro sistema, dalle periferiche al processore, dalla ram agli hard disk e monitorare i livelli di utilizzo; oggi è poco aggiornato e per il monitoraggio via web sono consigliati strumenti più moderni come **Cockpit** (pacchetto `cockpit`, disponibile all'indirizzo `https://localhost:9090`) o lo stesso WebMin, mentre da riga di comando sono consigliati i programmi htop e btop descritti nella sezione Monitoraggio e Logging.

Per la gestione e il monitoraggio dei processi in esecuzione su un sistema GNU Linux esiste una lunghissima lista di comandi, l'elenco di tutti i processi attivi ed in esecuzione è visualizzabile con il comando ps ma viene quasi sempre usato con il parametro aux che filtra tutti i processi attualmente attivi sul proprio sistema, quindi basta lanciare il comando
```
$ ps aux
```
Per avere un task-manager sulla shell basta si può usare il programma **top** che mostra visione in tempo reale del sistema compreso l'utilizzo delle risorse come la CPU e la memoria, il comando systemctl permette di gestire i vari demoni attivi, come apache, per lo stato basta lanciare il comando
```
# systemctl status nomedemone
```
mentre per le varie operazioni basta usare il parametro "stop" oppure "start" per fermare o far partire un servizio (il vecchio comando `service nomedemone status` funziona ancora per compatibilità ma richiama a sua volta systemctl).

Il comando **kill** consente di interrompere l'esecuzione di un processo conoscendo il numero PID del processo da fermare mentre killall permette di bloccare l'esecuzione di un processo utilizzando il suo nome e non attraverso il suo PID, per chi usa un desktop manager può usare il comando **xkill** che permette di uccidere un programma "visuale" in esecuzione sul server X facendo click sulla finestra del programma con il puntatore del mouse che assume la forma di un teschio simile al classico Jolly Roger dei pirati; da notare che nelle sessioni Wayland (la modalità predefinita in Debian 13) xkill funziona solo con i programmi che usano ancora X11, per gli altri bisogna usare il programma Monitor di sistema oppure i comandi kill e killall.

Per la gestione della memoria RAM, è possibile usare il comando **free** per avere una visione completa della situazione e che offre inoltre dettagli sulla memoria libera nella partizione di swap, utilizzata come supplemento alla memoria RAM disponibile sul sistema, è suggerito l'uso del parametro "-h" che visualizza i valori in un formato leggibile (in MB o GB a seconda della dimensione), in alternativa "-m" visualizza l'output in MByte e "-g" in GByte. Per la gestione dei dischi esiste il comando df che permette di eseguire un'operazione simile a free ma sui dispositivi di archiviazione: il suo scopo è infatti quelli di fornire informazioni sullo stato dell'hard disk del computer in uso e di ogni altro file system montato (pen drive, hard disk esterni e qualsiasi altra periferica esterna montata). Il comando df può essere eseguito sia senza alcun dispositivo target che seguito dal percorso di determinati file system: nel primo caso mostra lo spazio libero su ogni file system montato, nel secondo invece si limita a quelli selezionati manualmente; anche in questo caso è consigliato il parametro "-h" (`df -h`), mentre per conoscere lo spazio occupato da una cartella si usa il comando `du -sh nomecartella`.


## Configurazione di rete

Esistono diversi tool per configurare il demone di rete: editare i singoli file di configurazione, usare comandi shell come **ip** e **nmcli**, usare gli strumenti con interfaccia grafica oppure l'uso di WebMin. Nei sistemi Debian con desktop la rete è gestita dal demone **NetworkManager**, che si configura dalle impostazioni del desktop oppure da riga di comando con i comandi `nmcli` e `nmtui` (quest'ultimo con una semplice interfaccia testuale a menù), mentre nei server senza desktop la configurazione si trova nel file `/etc/network/interfaces` gestito dal demone networking; GNU Linux e Debian mettono a disposizione moltissimi comandi per la gestione della rete, in particolare si può fare qualsiasi cosa anche senza ambiente grafico o Desktop, ovviamente bisogna ben sapere cosa fare e quindi conoscere tutte le teorie sulla rete, i protocolli (IP/TCP) e le impostazioni di sicurezza. In questo documento elenco solo alcuni comandi base che possono essere utili a tutti gli usi, i principali file di configurazione del demone di rete sono:
 
- ```/etc/hosts``` contiene il mapping fra indirizzi e hostname ed alias
- ```/etc/services``` contiene il mapping tra i numeri di porta e i nomi dei servizi
- ```/etc/resolv.conf``` contiene gli indirizzi dei server DNS usati dal sistema (normalmente generato automaticamente da NetworkManager)

Mentre i principali comandi lanciabili della shell sono (i vecchi comandi `ifconfig` e `route` del pacchetto net-tools non sono più installati di default e sono stati sostituiti dal comando `ip`):

- ```ip addr``` visualizza tutte le interfacce di rete attive e le relative impostazioni
- ```ip addr add 192.168.0.56/24 dev eth2``` configura l'interfaccia di rete eth2 con indirizzo ip indicato (vecchio comando: `ifconfig eth2 192.168.0.56 netmask 255.255.255.0`)
- ```ip route``` visualizza informazioni di routing (vecchio comando: `route -n`)
- ```ip route add default via 192.168.0.1``` imposta 192.168.0.1 come default gateway (vecchio comando: `route add -net 0.0.0.0/0 gw 192.168.0.1`)
- ```nmcli device status``` visualizza lo stato di tutte le schede di rete gestite da NetworkManager
- ```nmcli device wifi list``` visualizza le reti wifi disponibili
- ```hostnamectl``` visualizza e modifica il nome del computer
- ```systemctl restart networking``` riavvia il demone di rete (nei sistemi desktop la rete è gestita da NetworkManager e si riavvia con `systemctl restart NetworkManager`)

da notare che le configurazioni eseguite con il comando `ip` sono temporanee e vengono perse al riavvio, per renderle permanenti bisogna usare NetworkManager oppure il file `/etc/network/interfaces`.

Per il firewall il kernel Linux mette a disposizione il sistema **nftables**, successore dello storico **IPTables**: in Debian 13 il comando `iptables` è ancora disponibile ma in realtà converte le regole nel formato di nftables. Per la gestione quotidiana è consigliato il programma **ufw** (Uncomplicated Firewall), già usato in altre sezioni di questo documento, che permette di gestire le regole con comandi molto semplici:
```
# apt install ufw
# ufw allow ssh
# ufw enable
# ufw status verbose
```
da notare che bisogna autorizzare l'accesso ssh prima di attivare il firewall su un server remoto, altrimenti si rischia di non potersi più collegare. Per chi conosce IPTables, l’elenco delle policy presenti è disponibile tramite:
```
# iptables -L
```
Mentre per modificare le configurazioni del firewall si usano dei parametri particolari del comando:
```
# iptables -A INPUT -p [PROTOCOLLO] --dport [PORTA] -j ACCEPT
```
dove PROTOCOLLO è il tipo di protocollo da abilitare (udp oppure tcp). Volendo,è possibile anche aprire alcune porte solo a determinati IP, tramite il passaggio di un apposito parametro seguito dall’IP o dal range di IP, in questo modo:
```
# iptables -A INPUT -p [PROTOCOLLO] --dport [PORTA] -s 192.168.1.0/24 -j ACCEPT
```
in questo modo verrà abilitato il traffico proveniente dagli IP del tipo 192.168.1.X sulla porta selezionata mentre per abilitare un solo IP è necessario inserirlo per intero (al posto dello zero); da notare che le regole inserite con il comando iptables vengono perse al riavvio, a meno di installare il pacchetto `iptables-persistent`. Per monitorare una eventuale rete wireless c'è a disposizione il comando wavemon che mostra la banda, la qualità del segnale, statistiche e le informazioni base, programma molto utile se si deve monitorare la rete senza fili da riga di comando. Non mi dilungo molto in questi discorsi visto che non è il mio campo e conviene sempre avere sottomano WebMin o i tool grafici dei vari desktop che risultano sempre più comodi, come **gufw** (l'interfaccia grafica di ufw) per la configurazione del firewall, che ha sostituito lo storico firestarter non più disponibile. Può inoltre capitare di dover impostare un limite all'uso della rete, cioè impostare che un sistema utilizzi al massimo un valore costante di banda in download o upload, per questo si può usare il comando **wondershaper** installabile dal gestore dei pacchetti e poi da riga di comando basta lanciare il comando
```bash
$ wondershaper -a nomeInterfaccia -d limiteDownload -u limiteUpload
```
per esempio:
```bash
$ wondershaper -a enp3s0 -d 10000 -u 6500
```
da notare che i limiti sono in Kbps.


## Gestione dei backup

Qualsiasi uso si faccia di un sistema informatico è sempre importante disporre di un sistema di backup ed eventualmente il restore dei dati, grazie ai tanti cloud come Dropbox o Google-Drive è possibile fare tutto tramite internet in maniera veloce, nel mondo GNU Linux esistono molti strumenti che servono proprio per eseguire i backup dei sistema, una lista incompleta di strumenti disponibili su Debian:

- **amanda**: Advanced Maryland Automatic Network Disk Archiver cioè un sistema di archiviazione dei dischi
- **backupninja**: sistema di meta-backup leggero ed estensibile
- **bacula**: backup, ripristino e verifica in rete
- **duplicity**: backup automatici incrementali
- **dump**: lo storico programma per eseguire backup e dump dei dischi
- **xfsdump**: programma per eseguire backup e dump dei dischi

Tra gli strumenti più moderni e consigliati, tutti disponibili nei repository ufficiali, ci sono:
- **rsync**: il comando classico per copiare e sincronizzare cartelle, anche verso un altro computer via ssh, copiando solo i file modificati; per esempio `rsync -av --delete ~/Documenti/ /mnt/Backup/Documenti/` crea una copia identica della cartella (l'opzione `--delete` cancella dalla destinazione i file eliminati dalla sorgente)
- **restic** e **borgbackup**: programmi di backup da riga di comando che salvano più versioni dei file nel tempo occupando poco spazio (grazie alla deduplicazione) e cifrando i dati, adatti anche per salvare i backup su dischi esterni, server remoti o servizi cloud
- **Déjà Dup**: programma grafico di backup del desktop GNOME (chiamato "Backup" nei menù), semplice da usare, che salva periodicamente la cartella home su un disco esterno o in cloud
- **Timeshift**: programma che crea delle istantanee (snapshot) dei file di sistema, escludendo i dati degli utenti, e permette di riportare il sistema allo stato precedente in caso di problemi dopo un aggiornamento o una configurazione errata

E' possibile anche costruire un mini script personalizzato, scritto in linguaggio sh, per la copia di backup dei file base, questo script più essere utile per salvare solamente le configurazioni e non tutto il sistema. Per prima cosa per un backup delle configurazione bisogna salvare i file di sistema che possono essere modificati come visto nei precedenti capitoli e poi si elencano alcune dei principali componenti che è possibile salvare in un backup:

- La configurazione del browser Firefox se usato (come segnalibri, cronologia, password e cookies) nella cartella /home/nomeutente/.mozilla/firefox/
- La posta di Thunderbird se usato: tutte le mail e tutte le impostazioni nella cartella /home/nomeutente/.thunderbird/ (nelle versioni molto vecchie la cartella si chiamava .mozilla-thunderbird)
- La cartella di Chrome se usato, se il sistema di sincronizzazione con google-drive è attivo questa cartella può non essere compresa in un eventuale backup, nella cartella /home/nomeutente/.config/google-chrome
- Tutta la cartella home di ogni utente se ci sono dati interessanti
- Se si usa il MySQL/MariaDB come demone per lo sviluppo non bisogna dimenticarsi di comprendere nel
proprio backup anche i database usati, l'esportazione dei dati viene eseguita con il comando:
```
$ mysqldump -u root -p --databases nomedatabase > nomefile.sql
```
(dove poi bisogna inserire la password di root o dell'utente indicato), viene eseguito in salvataggio nel file sql di tutto il db compresa la struttura e gli indici. Per eseguire il ripristino si può usare il comando da riga di comando oppure si può usare più comodamente un tool per l'importazione dello script di backup.

Il kernel mette a disposizione anche il comando **dd** che è possibile usare per copiare una intera partizione che poi conviene comprimere per evitare di occupare troppo spazio con il backup:
```
dd if=/dev/partizione bs=32M | gzip -c > /mnt/Dati/FileBackup.dd.gz
```

Il comando **dd** può essere utilizzato anche per preparare DVD o chiavette USB live, partendo da una immagine in formato iso è possibile trasferire l'immagine in un dispositivo con il comando 
```bash
# dd if=/mnt/Virtuali/debian-live-13.2.0-amd64-gnome.iso of=/dev/sdc bs=4M status=progress conv=fsync
```
- ⚠️🔶 $\textcolor{orange}{\textsf{Nota importante}}$: Il comando `dd` sovrascrive tutto il contenuto di un dispositivo senza chiedere conferma, prestare attenzione quando si lancia questo comando per evitare di cancellare dati 🔶⚠️


## Gestione delle macchine virtuali
Per GNU Linux esistono diversi sistemi di virtualizzazione, il sistema nativo è composto da **KVM**, il modulo del Kernel Linux che sfrutta le funzionalità di virtualizzazione del processore, e da **Qemu**, il programma che emula l'hardware delle macchine virtuali; le macchine virtuali vengono gestite dal demone **libvirt**, con il comando da riga di comando **virsh** oppure con il programma grafico **virt-manager** (Virtual Machine Manager), che permette di creare e gestire le macchine virtuali con pochi click. Si tratta della soluzione di virtualizzazione più integrata e performante su Debian, completamente libera e disponibile nei repository ufficiali, installabile con i comandi:
```
# apt install virt-manager qemu-system-x86 libvirt-daemon-system
# usermod -aG libvirt nomeutente
```
dove il secondo comando permette all'utente di gestire le macchine virtuali senza i permessi di root (dopo un nuovo login). Per chi cerca una soluzione ancora più semplice, nel desktop GNOME è disponibile il programma **GNOME Boxes** (pacchetto `gnome-boxes`), che usa la stessa tecnologia KVM con un'interfaccia essenziale. Per tutti i dettagli si rimanda alla [documentazione ufficiale](https://wiki.debian.org/KVM).

Per quanto riguarda il programma **VMware** è possibile scaricarlo dal sito ufficiale, il file messo a disposizione è nel formato bundle, come già visto più volte l'estensione è solo una descrizione, infatti questo è uno script auto-installante, prima però di lanciare l'installazione bisogna verificare l'installazione di alcuni pacchetti:
```
# apt-get install gcc-6-locales gcc-6-cross-base linux-headers-X.Y.Z-A-amd64 build-essential
```
e poi procedere con l'installazione vera e propria con i comandi
```
# chmod +x VMware-Player*.bundle
# ./VMware-Player*.bundle
```
questo processo installa il programma e crea la voce di menù nel desktop, il programma poi verifica le dipendenze necessarie e visualizza un messaggio di errore all'avvio che indica i pacchetti mancanti (per esempio il pacchetto linux-headers alla versione richiesta da VmWare).
- nota informativa: i pacchetti `gcc-6` indicati nel comando si riferiscono a vecchie versioni di Debian e non sono più disponibili, oggi bastano i pacchetti `build-essential` e `linux-headers-amd64`; inoltre dal 2024 VMware Player non esiste più ed è stato sostituito da **VMware Workstation Pro**, che è diventato gratuito per uso personale e si scarica dal sito di Broadcom (l'attuale proprietario di VMware) dopo la registrazione di un account.

Per quanto riguarda il programma **VirtualBox** non esiste un repository aggiornato per Debian ma solo per la versione per Debian 10 considerata obsoleta. Il programma comunque può essere scaricato dal sito del programma dalla versione per tutte le distribuzioni GNU Linux ed installata facilmente con pochi comandi:
```
# apt install build-essential linux-headers-amd64
# modprobe -r kvm-intel
# wget https://download.virtualbox.org/virtualbox/7.2.4/VirtualBox-7.2.4-170995-Linux_amd64.run
# chmod +x VirtualBox*
# ./VirtualBox*
```
Da notare che esiste anche il pacchetto deb ma la maggior parte delle guide online sconsigliano questa strada nonostante il pacchetto sia costantemente in aggiornamento, bisogna sempre controllare l'ultima versione disponibile dal sito ufficiale di VirtualBox per rimanere aggiornati.


## Notify e Zenity

Se si utilizza un sistema con un gestore desktop è possibile usare dei comandi base per visualizzare dei messaggi tramite notifiche o tramite piccole finestre di dialogo, per esempio per visualizzare una notifica nel desktop basta lanciare il comando
```bash
$ notify-send 'Titolo' 'Messaggio'
```
e comparirà una notifica nel desktop (ogni desktop manager visualizza la notifica in maniera diversa).

Per quanto riguarda le finestre di dialogo, se si vuole visualizzare una finestra nella shell (e non nel desktop) si può usare il comando whiptail, per esempio:
```bash
$ whiptail --title "Esempio" --msgbox "Messaggio nella shell" 8 78
```
Mentre per visualizzare finestre di dialogo esiste il programma base xmessage, per esempio:
```bash
$ xmessage -center "Messaggio da visualizzare"
```
oppure è possibile usare il programma grafico evoluto zenity, permette di visualizzare finestre informative e anche domande, per esempio

La sintassi dei comandi prevede anche la possibilità di personalizzare il messaggio visualizzato e il tipo di finestra:
```bash
$ zenity --info --text="Messaggio da visualizzare" --title="Info" --width=600
$ zenity --error --text="An error occurred!" --title="Warning"
$ zenity --question --text="What to do?"
```
Tuttavia se si vuole schedulare una finestra creata con zenity con Crontab (o via webmin) è necessario indicare il display sul quale visualizzare il messaggio altrimenti il popup non comparirà, sintassi della riga di comando da inserire nel comando da eseguire dallo schedulatore è:
```
DISPLAY=:0.0 zenity --question --title="Title" --text="What to do?"
```
per procedere con la schedulazione ripetitiva si può configurare con la sintassi
```
killall zenity; DISPLAY=:0 zenity --question --width=500 --title="Andare a letto" --text="Non ignorare questo messaggio"
```
Bisogna sempre tenere conto che cron esegue i comandi fuori dalla sessione grafica dell'utente: il comando non sa su quale schermo disegnare la finestra e non ha i permessi per accedere al desktop, per questo è necessario indicare la variabile `DISPLAY`. Questo metodo funziona nelle sessioni grafiche X11, mentre nelle sessioni Wayland (la modalità predefinita in Debian 13) spesso la finestra non compare comunque. In passato si risolveva il problema con il comando `xhost +local:`, che però è sconsigliato perché permette a qualsiasi programma del computer di leggere e controllare lo schermo e la tastiera dell'utente e non funziona con Wayland.

La soluzione consigliata è usare un **timer utente** di systemd al posto di cron: i timer utente vengono eseguiti dentro la sessione dell'utente, quindi conoscono già lo schermo e i permessi del desktop e le finestre compaiono senza configurazioni aggiuntive. Per esempio per visualizzare il messaggio ogni giorno alle 23:00 bisogna creare il file `~/.config/systemd/user/promemoria.service` con il comando da eseguire:
```
[Unit]
Description=Promemoria serale

[Service]
Type=oneshot
ExecStart=/usr/bin/zenity --question --width=500 --title="Andare a letto" --text="Non ignorare questo messaggio"
```
e il file `~/.config/systemd/user/promemoria.timer` con l'orario di esecuzione (la sintassi di `OnCalendar` indica anno-mese-giorno e ora, l'asterisco indica qualsiasi valore):
```
[Unit]
Description=Promemoria serale ogni giorno alle 23

[Timer]
OnCalendar=*-*-* 23:00:00

[Install]
WantedBy=timers.target
```
e poi attivare il timer con i comandi, eseguiti come utente normale e non come root:
```bash
$ systemctl --user daemon-reload
$ systemctl --user enable --now promemoria.timer
$ systemctl --user list-timers
```
l'ultimo comando mostra l'elenco dei timer attivi con la data della prossima esecuzione.


## Creazione di un demone
Per avviare un demone personalizzato all'avvio del tuo sistema Debian è possibile creare un demone manualmente, questo esempio va a rimpiazzare il `rc.local` rimosso dalle ultime versioni di Debian, in poche parole questo demone esegue uno script e poi si ferma.
I passi da eseguire sono:
- Creare il file `/etc/rc.local` con dentro i comandi da eseguire, in questo esempio vengono puliti la cache e i file temporanei dell'utente indicato (sostituire `nomeutente` con il proprio nome utente)
  ```
  #!/bin/bash
  dmesg -n 1
  modprobe -r kvm-intel
  apt-get clean

  docker container prune -f
  docker image prune -f
  docker volume prune -f
  docker network prune -f
  docker image prune -a -f

  docker rm  $(docker ps -q -a)
  docker rmi $(docker images -q)

  rm -fr ~nomeutente/.local/share/Trash/files/*
  rm -r  ~nomeutente/.cache/google-chrome/Default/Cache/*
  rm -r  ~nomeutente/".config/google-chrome/Default/Service Worker/CacheStorage/"*
  rm -r  ~nomeutente/.minikube/cache/*
  rm -r  ~nomeutente/.cache/google-chrome/*

  echo "$(date '+%Y-%m-%d %H:%M:%S') - Avvio completato"
  exit 0
  ```
  - da notare che lo script viene eseguito dall'utente root, quindi il simbolo `~` da solo indicherebbe la cartella `/root` e non la home dell'utente: per questo motivo si usa la sintassi `~nomeutente` che indica la cartella home dell'utente specificato
  - il messaggio finale scritto con `echo` viene salvato nel journal di sistema grazie all'opzione `StandardOutput=journal` del servizio e si può leggere con il comando `journalctl -u rc-local.service`, senza bisogno di scrivere un file di log con permessi aperti a tutti
  - il comando `modprobe -r kvm-intel` disattiva il modulo di virtualizzazione KVM ed è utile solo se si usa VirtualBox, che non può funzionare con KVM attivo (sui processori AMD il modulo si chiama `kvm-amd`)
  - ⚠️🔶 $\textcolor{orange}{\textsf{Nota importante}}$: i comandi `docker image prune -a`, `docker rm $(docker ps -q -a)` e `docker rmi $(docker images -q)` cancellano ad ogni avvio **tutti** i container e **tutte** le immagini Docker presenti nel sistema, compresi quelli usati per lo sviluppo e i container di database con i relativi dati se non salvati in un volume, quindi vanno inseriti solo se si vuole davvero ripartire ogni volta da un Docker vuoto; allo stesso modo `docker volume prune` cancella i volumi non utilizzati e i relativi dati 🔶⚠️
- Rendere eseguibile questo script 
  ```
  # chmod +x /etc/rc.local
  ```
- Definizione del servizio nel file `/etc/systemd/system/rc-local.service` con il contenuto
  ```
  [Unit]
  Description=/etc/rc.local Compatibility
  ConditionPathExists=/etc/rc.local
  After=network.target

  [Service]
  Type=oneshot
  ExecStart=/etc/rc.local start
  TimeoutSec=0
  StandardOutput=journal
  RemainAfterExit=yes

  [Install]
  WantedBy=multi-user.target
  ```
- Installazione del servizio
  ```
  # systemctl daemon-reload
  # systemctl enable rc-local.service
  # systemctl start rc-local.service
  # systemctl status rc-local.service
  ```
Da notare che questo servizio termina dopo aver eseguito le istruzioni indicate e non rimane in ascolto di nulla

Questo si deve intendere come esempio, *chiamarlo servizio/demone è forse un po' troppo*


## Come preparare una chiavetta USB avviabile su e con Debian

Su Debian esistono due strumenti principali per scrivere un'immagine ISO su chiavetta USB: il classico `dd`, integrato nel sistema, e **Ventoy**, che permette di gestire più ISO sulla stessa chiavetta senza riscriverla ogni volta. Prima di procedere con entrambi i metodi, è fondamentale identificare il dispositivo corretto con `lsblk` o `fdisk -l`, facendo attenzione a non confondere la chiavetta con il disco di sistema.

Usare **dd** significa eseguire un singolo comando da terminale, senza installare nulla di aggiuntivo. Se la chiavetta è già montata, è necessario smontarla e poi eseguire il comando:

```
# dd if=/percorso/immagine.iso of=/dev/sdX bs=4M status=progress oflag=sync
```
Il parametro `bs=4M` velocizza la scrittura, mentre `oflag=sync` garantisce che tutti i dati vengano effettivamente salvati prima della chiusura. Attendere il completamento del comando senza interromperlo: `dd` non mostra un avanzamento visivo a meno di non includere `status=progress`. Per ogni nuova ISO sarà necessario riscrivere completamente la chiavetta da capo.


Installare **Ventoy** significa preparare la chiavetta una volta sola: scaricare l'archivio dal sito ufficiale [ventoy.net](https://www.ventoy.net) oppure con il comando :
```bash
$ wget https://github.com/ventoy/Ventoy/releases/download/v1.0.99/ventoy-1.0.99-linux.tar.gz
$ tar -xzf ventoy-1.0.99-linux.tar.gz
$ cd ventoy-1.0.99
```
- nota: il numero di versione indicato nei comandi (`1.0.99`) è fisso, conviene sempre verificare l'ultima versione disponibile nella [pagina dei rilasci](https://github.com/ventoy/Ventoy/releases) e sostituire il numero nei comandi.

Per installare ventoy su una chiavetta USB eseguire il comando:
```bash
# ./Ventoy2Disk.sh -i /dev/sdX
```
dove X è la lettera del dispositivo da utilizzare (per esempio `/dev/sdb`), da verificare con il comando `lsblk`.

Dopo l'installazione, Ventoy crea una partizione dati (exFAT) chiamata **Ventoy**. E' possibile aggiungere il parametro ` -r 28528 ` per riservare alla fine della chiavetta uno spazio (indicato in MB) che non viene usato da Ventoy, lasciando quella parte della memoria disponibile libera per creare altre partizioni. Nella partizione è possibile copiare i file `.iso` come normali file, la partizione viene montata automaticamente dal desktop nella cartella `/media/nomeutente/Ventoy`:

```bash
$ cp ~/Scaricati/debian-13.2.0-amd64-netinst.iso /media/$USER/Ventoy/
```
All'avvio Ventoy mostra automaticamente un menu con tutte le ISO presenti, infatti questo sistema permette di avere più immagini nel dispositivo e sono supportati tutti i sistemi: sia BIOS legacy che UEFI. Per aggiungere o rimuovere immagini non è necessario riformattare: basta copiare o cancellare i file dalla partizione.


Note importanti:
- Per avviare una ISO live, accedere al menu di boot del BIOS/UEFI (solitamente premendo F12, F2 o ESC all'avvio) e selezionare la chiavetta USB come dispositivo di avvio.
- ⚠️🔶 $\textcolor{orange}{\textsf{Nota importante}}$: I comandi `dd` e `Ventoy2Disk` cancellano tutto il contenuto di un dispositivo, prestare attenzione quando si lanciano questi comandi per evitare di cancellare dati 🔶⚠️


## Come recuperare una chiavetta USB corrotta

Tra i software open source più potenti per far fronte a perdita accidentale di dati o la corruzione della tabella delle partizioni di una chiavetta USB spicca **TestDisk**: uno strumento a riga di comando estremamente efficace. 

Dopo aver installato e avviato il programma con i privilegi di amministrazione tramite i comandi
```
# apt install testdisk
# testdisk
```
occorre selezionare il supporto di memoria danneggiato dalla lista. Il software analizza la struttura del disco e identifica automaticamente la tipologia di partizione, permettendo di accedere al menu delle funzioni avanzate.

Selezionando l'opzione `Advanced` e successivamente il comando `List`, TestDisk è in grado di mostrare l'elenco completo di file e cartelle ancora presenti sul supporto. 
- Per salvare i propri dati non è necessario riparare la partizione guasta: la combinazione di tasti vincente risiede infatti nell'uso diretto di a e C. 
- Premendo il tasto a (oppure spostandosi sui singoli file), si selezionano tutti gli elementi visualizzati nell'interfaccia. 
- Subito dopo, la combinazione fondamentale Shift + c (ossia la lettera C maiuscola) attiva la modalità di copia verso una nuova destinazione.
- A questo punto è sufficiente navigare nelle cartelle del proprio computer per scegliere dove posizionare i file salvati e premere nuovamente C per confermare.
Con questa semplice procedura, TestDisk si conferma una risorsa indispensabile per mettere al sicuro i propri documenti anche dai dispositivi apparentemente illeggibili.

Se invece la struttura del filesystem è troppo danneggiata e TestDisk non riesce a mostrare l'elenco dei file, nello stesso pacchetto è disponibile il programma **PhotoRec**, avviabile con il comando `photorec`: invece di leggere la tabella dei file, analizza direttamente il contenuto della memoria alla ricerca di file riconoscibili (foto, video, documenti, archivi) e li salva in una cartella a scelta; i file recuperati perdono il nome originale e la struttura delle cartelle, ma è spesso l'unico modo per recuperare i dati da una chiavetta o una scheda di memoria formattata per errore. È importante salvare i file recuperati su un disco diverso da quello che si sta analizzando, per non sovrascrivere i dati ancora da recuperare.




# &lt; AlNao /&gt;
Tutti i codici sorgente e le informazioni presenti in questo repository sono frutto di un attento e paziente lavoro di sviluppo da parte di AlNao, che si è impegnato a verificarne la correttezza nella massima misura possibile. Qualora parte del codice o dei contenuti sia stato tratto da fonti esterne, la relativa provenienza viene sempre citata, nel rispetto della trasparenza e della proprietà intellettuale. 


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
