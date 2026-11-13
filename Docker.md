# Docker annotations by AlNao

Docker è una piattaforma open source che permette di creare, distribuire ed eseguire applicazioni all'interno di container. I container sono ambienti isolati che contengono tutto il necessario per eseguire un'applicazione, inclusi il codice, le librerie, le dipendenze e gli strumenti di sistema. 

Per la documentazione completa e approfondita si rimanda al [sito ufficiale di Docker](https://docs.docker.com/), per l'installazione su Debian si rimanda alla sezione Docker del [Debian Handbook](./DEBIAN.md#Docker).


## Cos'è Docker
Docker nasce nel 2013 e ha reso popolare la containerizzazione, cioè l'idea di impacchettare un'applicazione insieme a tutto ciò che le serve per funzionare. A differenza di una macchina virtuale, un container non emula un intero sistema operativo ma condivide il kernel dell'host, isolando processi, file system e rete grazie ai *namespace* e ai *cgroup* di Linux: per questo si avvia in pochi secondi e consuma poche risorse. Un'**immagine** è il modello di sola lettura, costruito a strati a partire da un Dockerfile, mentre un **container** è un'istanza in esecuzione di quell'immagine. Le immagini vengono condivise tramite dei registry come [Docker Hub](https://hub.docker.com/), da cui è possibile scaricare con un solo comando database, web server e intere applicazioni pronte all'uso. Il grande vantaggio è la portabilità: lo stesso container gira in modo identico sul PC dello sviluppatore, su un server di test e in cloud, eliminando il classico problema del "sul mio computer funziona".


## Avvio dei container
```bash
# Avviare un container in background (-d) pubblicando la porta 80 del container sulla porta 8080 dell'host
docker run -d -p 8080:80 --name my-container my-image
# Avviare un container in modalità interattiva con un terminale (-it)
docker run -it --name my-container my-image
# Avviare un container "usa e getta", rimosso automaticamente quando termina (--rm)
docker run --rm my-image
# Elencare i container in esecuzione (con -a anche quelli fermi)
docker ps -a
# Seguire i log di un container e aprire una shell al suo interno
docker logs -f my-container
docker exec -it my-container bash
# Fermare e rimuovere un container
docker stop my-container
docker rm my-container
```


## Dockerfile
Un Dockerfile è un file di testo che contiene una serie di istruzioni per creare un'immagine Docker. Le istruzioni sono eseguite in ordine, dall'alto verso il basso, e ogni istruzione crea un nuovo layer nell'immagine. 
- Esempio di Dockerfile per una applicazione Node.js
    ```dockerfile
    FROM node:24
    WORKDIR /app
    # Copiando prima solo i file delle dipendenze, il layer di npm viene riusato se il codice cambia ma le dipendenze no
    COPY package*.json ./
    RUN npm ci
    COPY . .
    EXPOSE 3000
    CMD ["npm", "start"]
    ```
- Creazione dell'immagine e avvio del container
    ```bash
    docker build -t my-node-app .
    docker run -d -p 3000:3000 --name my-node-app my-node-app
    ```


## Esempi di applicativi via Docker
- **OpenProject**
    ```bash
    docker volume create openproject-data
    docker run -d \
      -p 8050:80 \
      -v openproject-data:/var/openproject/assets \
      -e SECRET_KEY_BASE=supersegreta \
      -e OPENPROJECT_HOST__NAME=IP_PUBBLICO \
      -e OPENPROJECT_HTTPS=false \
      openproject/openproject:17
    ```
    - per poi accedere a `http://IP_PUBBLICO:8050/login` con credenziali `admin` / `admin` (al primo accesso viene chiesto di cambiare la password)
    - in un ambiente reale il valore di `SECRET_KEY_BASE` deve essere una stringa casuale lunga, generabile con `openssl rand -hex 64`

- **PostgreSQL**
    ```bash
    docker run --name postgres-local \
      -e POSTGRES_DB=pathsgames \
      -e POSTGRES_USER=pathsgames \
      -e POSTGRES_PASSWORD=pathsgames \
      -p 5432:5432 \
      -v postgres-data:/var/lib/postgresql/data \
      -d postgres:17
    ```
    Spiegazione parametri:
    - `--name postgres-local`: nome del container
    - `-e POSTGRES_DB=pathsgames`: crea il database pathsgames
    - `-e POSTGRES_USER=pathsgames`: utente personalizzato (default: postgres)
    - `-e POSTGRES_PASSWORD=pathsgames`: password dell'utente
    - `-p 5432:5432`: mappa la porta 5432 del container su localhost:5432
    - `-v postgres-data:/var/lib/postgresql/data`: salva i dati in un volume, così non vengono persi se il container viene rimosso
    - `-d`: esegue in background
    - `postgres:17`: immagine ufficiale PostgreSQL, conviene fissare la versione invece di usare `latest` per evitare aggiornamenti di versione maggiore non voluti
    
    Comandi utili:
    ```bash
    # Eseguire una query
    docker exec postgres-local psql -U pathsgames -d pathsgames -c "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema = 'public';"
    # Aprire una console psql interattiva
    docker exec -it postgres-local psql -U pathsgames -d pathsgames
    ```

- **PgAdmin4**
    ```bash
    docker run --name pgadmin-container -p 8044:80 \
      -e "PGADMIN_DEFAULT_EMAIL=user@domain.com" \
      -e "PGADMIN_DEFAULT_PASSWORD=admin" \
      -d dpage/pgadmin4
    ```
    - la console è disponibile su `http://localhost:8044`: la porta nel browser deve coincidere con la prima porta del parametro `-p`
    - per collegarsi al PostgreSQL dell'esempio precedente non bisogna usare `localhost` come host, perché dentro al container di pgAdmin `localhost` è il container stesso: usare l'IP della macchina oppure mettere i due container nella stessa rete come nell'esempio Docker Compose qui sotto
    - personalmente preferisco usare DBeaver!


## Docker Compose
**Docker Compose** permette di descrivere in un unico file YAML un'applicazione composta da più container (servizi, volumi e reti) e di gestirla con un solo comando. Compose crea automaticamente una rete condivisa tra i servizi, all'interno della quale ogni container è raggiungibile usando il nome del servizio come hostname. Nelle versioni recenti Compose è integrato nella CLI come plugin e si usa con il comando `docker compose` (con lo spazio), il vecchio comando `docker-compose` (con il trattino) è la versione 1 ormai deprecata. Il file si chiama per convenzione `compose.yaml` (è accettato anche il vecchio nome `docker-compose.yml`) e la chiave `version:` in testa al file non è più necessaria.

- **Comandi principali**, da eseguire nella cartella che contiene il file `compose.yaml`
    ```bash
    # Avviare tutti i servizi in background
    docker compose up -d
    # Ricostruire le immagini (servizi con "build") e avviare
    docker compose up -d --build
    # Stato dei servizi e log
    docker compose ps
    docker compose logs -f
    docker compose logs -f nome-servizio
    # Eseguire un comando dentro un servizio
    docker compose exec nome-servizio bash
    # Fermare e riavviare senza rimuovere i container
    docker compose stop
    docker compose start
    # Aggiornare le immagini all'ultima versione del tag indicato
    docker compose pull
    # Fermare e rimuovere container e reti (i volumi restano)
    docker compose down
    # Rimuovere anche i volumi (ATTENZIONE: cancella i dati!)
    docker compose down -v
    ```

- **Esempio 1: PostgreSQL e pgAdmin**, la versione Compose degli esempi precedenti: il database viene avviato per primo e pgAdmin parte solo quando il database risponde
    ```yaml
    services:
      db:
        image: postgres:17
        container_name: postgres-local
        restart: unless-stopped
        environment:
          POSTGRES_DB: pathsgames
          POSTGRES_USER: pathsgames
          POSTGRES_PASSWORD: pathsgames
        ports:
          - "5432:5432"
        volumes:
          - postgres-data:/var/lib/postgresql/data
        healthcheck:
          test: ["CMD-SHELL", "pg_isready -U pathsgames -d pathsgames"]
          interval: 10s
          timeout: 5s
          retries: 5

      pgadmin:
        image: dpage/pgadmin4
        restart: unless-stopped
        environment:
          PGADMIN_DEFAULT_EMAIL: user@domain.com
          PGADMIN_DEFAULT_PASSWORD: admin
        ports:
          - "8044:80"
        depends_on:
          db:
            condition: service_healthy

    volumes:
      postgres-data:
    ```
    - in pgAdmin, su `http://localhost:8044`, registrare il server usando come host il nome del servizio `db` e porta `5432`

- **Esempio 2: applicazione Node.js con database**, l'immagine dell'applicazione viene costruita dal Dockerfile visto sopra e le credenziali vengono lette da un file `.env` nella stessa cartella (da non salvare nel repository GIT)
    - file `.env`
        ```bash
        DB_NAME=myapp
        DB_USER=myapp
        DB_PASSWORD=cambiami
        ```
    - file `compose.yaml`
        ```yaml
        services:
          app:
            build: .
            ports:
              - "3000:3000"
            environment:
              DATABASE_URL: postgres://${DB_USER}:${DB_PASSWORD}@db:5432/${DB_NAME}
            depends_on:
              db:
                condition: service_healthy

          db:
            image: postgres:17
            environment:
              POSTGRES_DB: ${DB_NAME}
              POSTGRES_USER: ${DB_USER}
              POSTGRES_PASSWORD: ${DB_PASSWORD}
            volumes:
              - db-data:/var/lib/postgresql/data
            healthcheck:
              test: ["CMD-SHELL", "pg_isready -U ${DB_USER} -d ${DB_NAME}"]
              interval: 10s
              retries: 5

        volumes:
          db-data:
        ```
    - il database non pubblica nessuna porta (`ports`): è raggiungibile solo dall'applicazione tramite la rete interna di Compose con l'hostname `db`
    - per verificare il file dopo la sostituzione delle variabili si può usare il comando `docker compose config`

- **Esempio 3: WordPress con MariaDB**, per avere un sito WordPress di sviluppo funzionante in pochi secondi
    ```yaml
    services:
      wordpress:
        image: wordpress:latest
        restart: unless-stopped
        ports:
          - "8090:80"
        environment:
          WORDPRESS_DB_HOST: db
          WORDPRESS_DB_USER: wordpress
          WORDPRESS_DB_PASSWORD: wordpress
          WORDPRESS_DB_NAME: wordpress
        volumes:
          - wp-data:/var/www/html
        depends_on:
          - db

      db:
        image: mariadb:11
        restart: unless-stopped
        environment:
          MARIADB_DATABASE: wordpress
          MARIADB_USER: wordpress
          MARIADB_PASSWORD: wordpress
          MARIADB_RANDOM_ROOT_PASSWORD: "1"
        volumes:
          - db-data:/var/lib/mysql

    volumes:
      wp-data:
      db-data:
    ```
    - il sito è disponibile su `http://localhost:8090` dove parte la procedura guidata di installazione di WordPress
    - `depends_on` senza `condition` garantisce solo l'ordine di avvio e non che il database sia già pronto: se al primo avvio WordPress non riesce a collegarsi basta attendere qualche secondo e ricaricare la pagina


## Pulizia ambiente
```bash
# Rimuovere tutti i container fermi
docker container prune
# Rimuovere i volumi non utilizzati (dalla versione 23 solo quelli anonimi, con -a anche quelli con nome)
docker volume prune
# Rimuovere le immagini non utilizzate da nessun container (con -a anche quelle con tag)
docker image prune
# Rimuovere le reti non utilizzate
docker network prune
# Rimuovere container fermi, reti e immagini non utilizzate e la cache di build (i volumi solo aggiungendo --volumes)
docker system prune
# Verificare lo spazio occupato da immagini, container, volumi e cache
docker system df
```
- ⚠️🔶 $\textcolor{orange}{\textsf{Nota importante}}$: la rimozione dei volumi cancella definitivamente i dati in essi contenuti (per esempio i database), verificare sempre cosa si sta eliminando prima di lanciare i comandi di prune 🔶⚠️


## Kubernetes
Esecuzione di un semplice webserver nginx che pubblica una piccola pagina html, con tre repliche, un service e un ingress. L'esempio è pensato per un cluster locale come Minikube (vedi la sezione Minikube del [Debian Handbook](./DEBIAN.md#Minikube)).
- Creazione del file `index.html`:
    ```html
    <!DOCTYPE html>
    <html>
    <head>
        <title>Kubernetes Test</title>
    </head>
    <body>
        <h1>Kubernetes Test</h1>
        <p>Se vedi questa pagina, Kubernetes funziona!</p>
    </body>
    </html>
    ```
- Creazione della ConfigMap che contiene la pagina, che verrà montata nella cartella pubblica di nginx:
    ```bash
    kubectl create configmap webserver-html --from-file=index.html
    ```
- Creazione del file `deployment.yaml`:
    ```yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: webserver-test
    spec:
      replicas: 3
      selector:
        matchLabels:
          app: webserver-test
      template:
        metadata:
          labels:
            app: webserver-test
        spec:
          containers:
            - name: webserver-test
              image: nginx:stable
              ports:
                - containerPort: 80
              volumeMounts:
                - name: html
                  mountPath: /usr/share/nginx/html
          volumes:
            - name: html
              configMap:
                name: webserver-html
    ```
- Creazione del file `service.yaml`:
    ```yaml
    apiVersion: v1
    kind: Service
    metadata:
      name: webserver-test
    spec:
      selector:
        app: webserver-test
      ports:
        - protocol: TCP
          port: 80
          targetPort: 80
    ```
- Creazione del file `ingress.yaml`:
    ```yaml
    apiVersion: networking.k8s.io/v1
    kind: Ingress
    metadata:
      name: webserver-test
    spec:
      ingressClassName: nginx
      rules:
        - host: webserver-test.local
          http:
            paths:
              - path: /
                pathType: Prefix
                backend:
                  service:
                    name: webserver-test
                    port:
                      number: 80
    ```
    - l'Ingress funziona solo se nel cluster è presente un ingress controller, con Minikube si attiva con il comando `minikube addons enable ingress`
- Esecuzione dei comandi:
    ```bash
    kubectl apply -f deployment.yaml
    kubectl apply -f service.yaml
    kubectl apply -f ingress.yaml
    ```
- Test
    ```bash
    kubectl get pods
    kubectl get services
    kubectl get ingress
    # Test tramite ingress: aggiungere il nome host nel file /etc/hosts (richiede i permessi di root)
    echo "$(minikube ip) webserver-test.local" | sudo tee -a /etc/hosts
    curl http://webserver-test.local
    # Test diretto sul service, senza ingress, su http://localhost:8080
    kubectl port-forward service/webserver-test 8080:80
    ```
- Rimozione totale
    ```bash
    kubectl delete -f ingress.yaml
    kubectl delete -f service.yaml
    kubectl delete -f deployment.yaml
    kubectl delete configmap webserver-html
    ```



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
